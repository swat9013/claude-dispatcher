# claude-dispatcher

tracker 上の issue と CL を見張り、project が宣言した trigger に当たったものへ Claude Code のセッションを無人で起動する仕組みの文脈。機械は tracker を読むだけで、状態を書くのは起動されたセッションと人である。

## 機構と実行単位

**dispatcher**:
trigger に当たった作業対象へ無人で worker を起動する機構の総称。実体は CLI と、それが起動する LLM セッション群。
_Avoid_: agent runner, orchestrator

**project**:
dispatcher を回す単位。1 つの issue 置き場と、1 つの CL 置き場、1 つの workflow 定義、1 つの実装 repo の clone に対応する。CL 置き場は、github・gitlab では issue 置き場と同じ場所、jira では workflow 定義の `cl:` が宣言した場所 (ADR 0015)。clone と CL 置き場は複数の project で共有してよい。issue 置き場と workflow 定義は共有しない。
_Avoid_: workspace, repo (実装 repo と置き場を指す語と紛れる)

**workflow 定義**:
project の trigger・共通 prompt・起動の仕方をまとめた宣言。実装 repo の中に置き、repo と一緒に版を管理する。
_Avoid_: config, 宣言 config

**loop**:
人が起動してから人が止めるまで、1 つの project の tick を周期ごとに回し続ける CLI の process。claim を持ち、worker の親になる。落ちても自分では起き直さない。
_Avoid_: daemon, scheduler (監督を持つ常駐物と紛れる)

**並列上限**:
1 つの loop が同時に塞いでおける並列の枠の数。走っている worker のほか、再起動待ちの claim と生きている orphan も枠を塞ぐ。project の宣言ではなく、loop を回すマシンの資源で決まる値。
_Avoid_: 並列数 (走っている worker の数と紛れる), concurrency (同時に走っている状態全般に広がり、上限を呼び出さない)

**usage limit**:
Claude の契約が 5 時間と週の window ごとに決める使用量の上限。loop は worker の stream から、window ごとの使用率とリセット時刻を読む。
_Avoid_: rate limit (tracker の rate limit と紛れる), token 制限 (上限は token 数ではなく使用率で届く), quota (Claude の docs の語でなく、意味が広い)

**admission control**:
loop が usage limit の使用率を閾値と比べ、新しい worker の起動と再起動を止める判定。走っている worker は止めず、loop も回り続け、window のリセット時刻を過ぎると解ける。
_Avoid_: 起動の見合わせ・launch hold (定義なしでは意味が定まらない), throttling (速度を絞る語で、起動を完全には止めない), circuit breaker (下流の障害の遮断に定着した語), 停止要求 (loop の process を止める別の操作)

**tick**:
loop の 1 周期分の仕事。走っている worker を外部 store と突き合わせ、作業対象を読み直し、trigger を評価して、空いている分だけ worker を起動する。
_Avoid_: run, cycle, poll

**停止要求**:
人が loop に送る停止の合図。1 回目は走っている worker の終了を待ってから loop を止め、2 回目は worker も止めてから loop を止める。
_Avoid_: kill, shutdown

**snapshot**:
1 tick で読んだ外部 store の正規化像。tick を跨いで持ち越さない。
_Avoid_: state, cache

**外部 store**:
状態の正本が置かれる tracker (issue と label) と CL host (CL・review thread・checks・branch) の総称。
_Avoid_: 台帳, database, 保存先 (CLI は外部 store に書かず、読んで写すだけ)

**利用者のセッション**:
利用者が対話で動かす LLM のセッション。dispatcher の導入と workflow 定義の編集を手伝う。dispatcher が起動するものではなく、worker とは別物。
_Avoid_: エージェント (単独では worker と紛れる)

## 置き場

**tracker**:
issue 置き場を持つ外部 store のサービス (GitHub・GitLab・Jira)。issue と label の置き場になる。
_Avoid_: issue tracker (tracker で足りる)

**CL host**:
CL 置き場を持つ外部 store のサービス (GitHub・GitLab)。CL・review thread・checks・branch の置き場になる。1 つのサービスが tracker と CL host を兼ねることがある (GitHub・GitLab)。Jira は tracker にだけなれる。
_Avoid_: forge (GitHub や GitLab を指し、Jira を含まない語なので、役割の名前にならない)

**issue 置き場**:
dispatcher が issue を読む tracker 上の場所。
_Avoid_: issue repo (tracker が GitHub 以外でも通る語にする)

**CL 置き場**:
dispatcher が CL を読む CL host 上の場所。

**scope key**:
issue 置き場を tracker の種類を問わずに一意に指す識別子。どの粒度で指すかは tracker ごとに決まる。GitHub は owner と repo の組、GitLab は host と repo の path (group と subgroup を含み、段数を問わない path) の組、Jira は site と project key の組になる。同じマシンの中では、同じ scope key の loop は 1 本しか立たない。
_Avoid_: project 名, repo 名

**CL**:
PR / MR の中立語。
_Avoid_: PR, MR (特定 host の語)

## 作業対象と trigger

**作業対象**:
worker を起動する単位。open な issue か open な CL のどちらか。claim・workspace・attempt はこの単位で数える。
_Avoid_: work item, task, job

**終端**:
作業対象がもう起動の対象にならない状態。issue なら close、CL なら merge か close。

**trigger**:
workflow 定義が宣言する、作業対象に対する述語と action の組。issue 側の述語は label などで書き、CL 側の述語は dispatcher が定める CL の状態の語彙と絞り込みで書く。
_Avoid_: event, 指示, 条件, rule

**CL の状態の語彙**:
CL 側の trigger が参照できる、dispatcher が定めた CL の状態。conflict・未解決の review・CI の失敗・承認済みの 4 つ。
_Avoid_: CL event

**action**:
trigger に当たった作業対象について、worker に渡す prompt。先頭に skill の呼び出しを書ける。
_Avoid_: playbook, command, spawn prompt

**共通 prompt**:
workflow 定義の本文。どの action にも添えて worker に渡す、project 共通の文面。
_Avoid_: 契約, system prompt

**当たる / 外れる**:
作業対象が trigger の述語を満たすことを「当たる」、満たさなくなることを「外れる」と言う。
_Avoid_: 述語が真 / 偽になる, match, 解消

**候補**:
いずれかの trigger に当たり、claim も打ち切りもされていない作業対象。
_Avoid_: queue, backlog

**曖昧な CL**:
同じ head branch から複数の open CL が開いている状態。CL 側の trigger の対象から外し、観測できる形で残す。
_Avoid_: anomaly, error

## 起動と終わり方

**worker**:
loop が 1 つの作業対象について子 process として起動する、使い切りの LLM セッション。action を実行し、作業対象を trigger から外して終わる。
_Avoid_: agent, runner

**単発起動**:
loop を立てずに、人が指名した 1 つの trigger と 1 つの作業対象で worker を 1 回だけ起動し、完了したかを確かめて終わる CLI の実行。作業対象がその trigger に当たっているときだけ起動し、retry も打ち切りもしない。
_Avoid_: 試運転 (起動せずに候補を示すだけの `--dry-run`), tick (loop の 1 周期分の仕事), dispatch (loop が行う起動全般を指す)

**claim**:
loop が作業対象に worker を起動中または再起動待ちであることを記憶に持つこと。tracker には書かず、loop が止まれば消える。
_Avoid_: wip, lock, assignee

**workspace**:
作業対象ごとに機械が用意する作業場所。attempt を跨いで残し、作業対象が終端になったら消す。
_Avoid_: worktree (作り方の 1 つにすぎない), sandbox

**完了**:
worker が終わった後に、作業対象が起動した trigger から外れていること。外すのは action の責務である。
_Avoid_: done, success

**attempt**:
同じ作業対象について、完了するまでに worker を起動した回数。worker が失敗するか、終わっても trigger に当たったままなら 1 つ進む。

**打ち切り**:
attempt が上限に達した作業対象を、loop がどの trigger でもそれ以上起動しないこと。打ち切ったときの trigger から作業対象が一度外れたのを観測すると解ける。
_Avoid_: give up, dead letter

**orphan**:
起動した loop が止まった後も、まだ生きている worker の claude。止められないまま loop が止まったときと、loop が落ちたときに残る。どの loop の claim にも無いが、その作業対象の workspace と session を使い続けうる。
_Avoid_: zombie (終わったが回収されていない process の意味に定着), 残留 claude・取り残された claude (作語), stray (意味が広く、親を失ったことを呼び出さない)

## マシンを跨いだ分担

**coordination board**:
別々のマシンの loop が同じ issue 置き場を分担するときに、着手宣言と生存報告を置き合い、読み合う場。実装 repo の git remote に置き、workflow 定義で指したときだけ使う。tracker には置かない。常に「coordination board」の全体で書く。
_Avoid_: 調停 remote (旧称。ADR の本文に残る), board (単独では Jira・GitHub Projects の board と紛れる), 共有スレッド, 連絡 issue, lock server

**loop 名**:
coordination board の上で loop を見分ける名前。loop を起動するたびに新しくなるので、起動し直した loop は前の loop とは別の者として扱う。
_Avoid_: machine id, host 名 (同じマシンでも起動ごとに変わる)

**着手宣言**:
loop が作業対象を引き受けたことを coordination board に示したもの。1 つの作業対象には 1 つしか立たず、worker を起動してよいのは着手宣言の持ち主の loop だけ。ふつうは立てた loop の claim の写しにあたり、その loop が claim を解くまで残る (claim はその loop の記憶にある)。引き継ぎで置き換えたものや作ったものは claim の写しではない (引き継ぎを参照)。
_Avoid_: 取得, lock, 予約

**生存報告**:
loop が生きていることを coordination board に示す、周期ごとに新しくなる合図。新しくならなくなった loop は死んだとみなされる。
_Avoid_: heartbeat (worker の stream の通知行と紛れる), ping

**乗っ取り**:
死んだとみなした loop の着手宣言を、別の loop が自分の着手宣言に置き換え、claim を立てて worker を起動すること。claim を立てない置き換えは引き継ぎで、乗っ取りではない。乗っ取られた loop が実は生きていた場合は、気づいた時点でその作業対象の worker を止める。
_Avoid_: takeover, 横取り

**引き継ぎ**:
同じマシンで起動し直した loop が、生きている orphan の作業対象を、claim を立てずに自分の名前の着手宣言で守ること。死んだ loop の宣言を置き換えるか、宣言が無ければ無いときだけ作る (ADR 0027・0034)。引き継いだ loop は worker を起動せず、自分の生存報告でその着手宣言を守り、orphan が終わったら消す。その生存報告が新しい間、別のマシンの loop は引き継いだ着手宣言を生きている loop のものとして扱い、乗っ取らない。引き継いだ loop が orphan を残して止まると着手宣言は残り、同じマシンで loop を起動し直さない間は別のマシンの loop に乗っ取られうる (ADR 0027)。
_Avoid_: 乗っ取り (claim を立てる別の操作), 継承

## 観測

**段階**:
claim がどこまで進んだか。worker が走っている・止めている・終わりを確かめ待ち・再起動待ちのどれか。
_Avoid_: 状態 (状態 file と紛れる)

**活動**:
worker が今何をしているかを、worker の stream のうち worker の発話か行動 (tool の呼び出し・結果、開始・終わり) を表す最新の行から要約したもの。経過や通知 (heartbeat・rate limit) の行では変わらない。人が worker の様子を読む手掛かりで、stall の判定には使わない (progress を見る)。
_Avoid_: 進捗, event

**progress**:
worker の stream のうち、worker が前に進んでいる兆候として数える行。止まっていても書かれる行 (heartbeat・rate limit の通知) と、中身を判定できない行を除いたすべて。途絶えた時間で stall を判定する。
_Avoid_: liveness (heartbeat を含む「生きている」の意味とずれる), 活動 (表示のための要約で、数える行が違う), 進捗

**stall**:
worker の progress が、決めた時間 (stall の上限) のあいだ途絶えること。loop はその worker を止め、失敗として扱う。
_Avoid_: hang, timeout (worker 1 回分の上限時間と紛れる)

**ログの行**:
loop が人に向けて出す 1 行。tick・起動・終了・再起動・停止・error などの出来事を 1 件ずつ書く。機械向けの記録とも、worker の stream とも別物。
_Avoid_: 事象, ログ (単独では機械向けの記録・worker の stream と紛れる)

**要対処**:
人が手当てしないと進まないものの総称。何が当たるかは `docs/design/formats.md` §7.2 の `要対処` が正本で、用語集には写さない。
_Avoid_: alert, warning
