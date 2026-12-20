# システム構成

- 本 file が構造の正本
  - ユースケースは [`usecases.md`](usecases.md)
  - 外から観測できる形式 (状態 file・log・出力) は [`formats.md`](formats.md)
  - workflow 定義の書き方 (項目・述語・template・何が誤りになるか) は、binary に埋め込んだ案内 [`internal/guide/guide.md`](../../internal/guide/guide.md) (`claude-dispatcher guide` が出す。ADR 0012)。検査で CLI が何を出すかは formats.md §2.8・§2.9
- 用語は [`CONTEXT.md`](../../CONTEXT.md)、決定の理由は [`docs/adr/`](../adr/)
- 構造は [openai/symphony の `SPEC.md`](https://github.com/openai/symphony/blob/main/SPEC.md) を土台にする (ADR 0009)
  - 本 file の「SPEC §n」はその節を指す
  - SPEC から意図して外れるところは ADR 0009 に理由とともに置く

## 1. システム境界

機械システムは次の 2 つだけ。worker (LLM)・人間・外部 store はすべて境界の外のアクター。

- CLI `claude-dispatcher` 1 つ
- その入出力: workflow 定義・snapshot・状態 file・log・worker log・workspace

CLI の subcommand は、役割で 3 群に分かれる。

| 群 | subcommand | 書くもの |
|---|---|---|
| 駆動 | `loop` (と単発起動 `run`) | state dir (状態 file・log・worker log・lock・共通 prompt の描画結果) と workspace。外部 store には書かない。例外は、`coordination.remote` を書いた project の coordination board の `refs/dispatcher/*` (着手宣言と生存報告。§4) |
| 観測 | `status` / `paths` | 何も書かない (読み取り専用) |
| 導入 | `setup` / `doctor` / `guide` | `setup` だけが書く。書くのは workflow 定義の雛形で、無いときだけ作り、既存は上書きしない。Claude Code の settings はどれも書かない。`guide` は案内を出すだけで、workflow 定義も state dir も読まない |

| アクター | 方向 | 関わり |
|---|---|---|
| tracker | ← 観測 / worker と人が書く | issue と label の置き場。CLI は**読むだけ** |
| CL host | ← 観測 / worker と人が書く | CL の置き場。CLI は**読むだけ**。例外は、coordination board を指した project で、実装 repo の git remote の `refs/dispatcher/*` に着手宣言と生存報告を書くこと (§4、ADR 0011) |
| worker (LLM) | ← 起動される / → stream | loop の子 process。action を実行し、結果は外部 store と workspace に残す。loop へは stream (進行の event) を流すだけで、問い合わせの往復は持たない |
| 人間 | → | workflow 定義を書き、triage と、自分の手に残した merge を行う。機械システムとの接点は次のものだけ<br>- `loop` の起動と停止<br>- loop の画面・`status`・log の読み<br>- `doctor` |

- 見直し条件: 置かない (CLI・worker・人・外部 store の責務の切り方を比較できる量が実行記録に無い)

## 2. 全体図

```
 人間 ── workflow 定義 (実装 repo の中) / triage / merge
   │                                     ▲
   │ label・CL                           │ label・コメント・CL (action の結果)
   ▼                                     │
 ┌──────────────────── 外部 store (現実) ──────────────────────┐
 │  tracker (issue / label)      CL host (CL / thread / CI)    │
 └──────▲─────────────────────────────────────────▲────────────┘
        │観測 (読むだけ)                             │書く
        │                                           │
 loop ──┤ tick (周期ごと)                           │
        │  1. 突き合わせ: stall・終端の検知          │
        │  2. workflow 定義の読み直しと事前検査      │
        │  3. snapshot: 作業対象 (issue / CL)        │
        │  4. trigger の評価 → 候補                  │
        │  5. 空いている分だけ起動 ──▶ workspace ──▶ worker (claude -p、loop の子)
        │                                (hooks)     stream-json ──▶ loop
        │  worker の終了 → 外れたか確かめる → 完了 / attempt+1 → backoff / 打ち切り
        └─ 状態 file・log を書く ──▶ status / loop の画面
```

- 見直し条件: 置かない (図は各節の規則と接点を示す。見直しは規則を持つ節の条件に従う)

## 3. 解く問題と解き方

issue や CL を起点に無人で作業を回す機構は、次の 4 つの失敗に陥りやすい。

1. **要素過剰**: 台帳・dashboard・pane 管理を持つと、目的に対して構成が重くなる。改善のたびに、全要素との整合を払うことになる
2. **往復プロトコル**: 判断する役と実行する役の間で質問を中継すると、返信先の受け渡しと再起動後の送り直しが複雑さの大半を占める
3. **drift**: 台帳 (意図) と外部 store (現実) が食い違い、その解消を恒常的に管理し続ける
4. **silent な機械遷移**: 宣言の綴り誤りを根拠に機械が状態を書き換え、稼働中の作業を壊す

解き方は「**状態を外部 store に置き、機械は読むだけにする。何を起動するかは宣言で決める**」。

- **機械は tracker に書かず、CL host には coordination board の独自 ref (`refs/dispatcher/*`) だけを書く** (ADR 0011)。label・CL・review・branch には書かないので、silent な機械遷移は起きない
- **loop の memory に持つのは claim と retry と usage limit の観測だけ**
  - coordination board を指した project では、claim を持つ間はその着手宣言も remote に置く (§4)。着手宣言は他のマシンの loop との分担のためのもので、loop は claim を remote から読み戻さない
  - どちらも loop の process と寿命を共にする。loop が止まっても、走っていた claude は止まらずに orphan として残りうる (§7)
  - 起動し直した loop は外部 store を読み直すので、drift は tick を跨いで残らない
- **起動は trigger の宣言で決定的に決める**。判断する役を別に置かないので、往復は生まれない
- **判断が要ること (見送る・人へ返す) は action が行う**。判断の根拠は成果物 (CL 説明文・コメント) に残す

- 見直し条件: 置かない (以前の判断と起動時の外部 store の状態を対にした記録が無く、食い違いによる誤起動を数えられない)

## 4. 状態の表現

dispatcher は、状態の意味を定めない。issue の label が何を表すか (着手可・人待ち・レビュー待ち) は、project の workflow 定義が trigger の述語で決める。dispatcher が扱う状態は次の表だけ。

| 状態 | 表現 | 書き手 | 寿命 |
|---|---|---|---|
| 作業対象 | open な issue と open な CL | 人 / worker | 外部 store |
| 終端 | issue の close、CL の merge か close | 人 / worker | 外部 store |
| claim (起動中・再起動待ち) | loop の memory | loop | loop の process |
| attempt・打ち切り | loop の memory | loop | loop の process |
| usage limit の観測 (window ごとの使用率とリセット時刻) | loop の memory | loop | loop の process |
| workspace | workflow 定義が決める root の下の作業場所 (既定は clone 配下) | loop (hooks) | 作業対象が終端になるまで |
| orphan の生死 | worker log に掛けた flock | kernel (claude が持つ fd) | claude の process |
| 着手宣言 | coordination board の `refs/dispatcher/<scope dir>/claims/<作業対象>` (下の「マシンを跨いだ分担」) | loop / 単発起動 | claim を持つ間。落ちた loop のものは、気づいた loop が消すまで |
| 生存報告 | coordination board の `refs/dispatcher/<scope dir>/loops/<loop 名>` | loop / 単発起動 | loop の process。落ちた loop のものは、気づいた loop が消すまで |

- **候補 = いずれかの trigger に当たり ∧ claim されておらず ∧ 打ち切られておらず ∧ orphan が生きていない ∧ 他の loop の着手宣言が立っていない作業対象**
  - 他の loop の着手宣言は、coordination board を指した project でだけ数える。持ち主の loop が死んだとみなした着手宣言は、立っていないものとして数える (下の「マシンを跨いだ分担」)
- **完了 = worker が終わった後に、作業対象が起動した trigger から外れていること**
  - 外すのは action の責務 (SPEC の handoff state と同じ)
  - 例: 実装の action は、CL を開いたら着手可の label を外す
- **途中成果は remote branch と workspace に残る**。workspace は attempt を跨いで残すので、2 回目以降の worker は前の状態から続ける
- **issue と CL を機械は紐づけない**
  - 「実装済み」は、紐づく CL の有無ではなく、action が label で表す
  - CL が merge されずに close されても、issue は自動では候補に戻らない。戻すなら、人が label を付け直す
- **claim は tracker に書かない**。同じ issue 置き場に 2 本の loop が立つと、次の 2 つが無ければ二重に起動する
  - 同じマシンの中では、scope key の lock で 2 本目の loop を拒む (§9)
  - マシンを跨いでは、workflow 定義で coordination board (`coordination.remote`) を指した project に限り、下の「マシンを跨いだ分担」で分担する。指さない project はマシンを跨いだ排他を持たないので、1 つの issue 置き場は 1 台から回す

**マシンを跨いだ分担** (ADR 0011・0017・0023・0025・0027)。coordination board を指した project では、loop と単発起動は、着手宣言と生存報告を実装 repo の git remote の独自 ref に置き合って、作業対象を分け合う。leader は持たない。

- **coordination board は、workflow 定義のある clone の git remote の名前で指す**。名前はその clone で解き、URL と認証はその clone の設定 (`git remote`・credential helper・ssh の鍵) をそのまま使う。dispatcher は認証を持たない。読む URL と書く URL (`pushurl`・`pushInsteadOf`) が違うか、どちらかが複数ある remote は使えない (自分の置いた ref を読めない・push の勝ち負けが読む URL の状態と食い違う) ので、起動時の確認で落とす
- **ref は scope dir (formats.md §1) の 1 段の下に置く**。着手宣言は作業対象ごとに 1 本 (`refs/dispatcher/<scope dir>/claims/<作業対象>`)、生存報告は loop ごとに 1 本 (`refs/dispatcher/<scope dir>/loops/<loop 名>`)。どちらも空の tree の commit を指し、形式の版・持ち主の loop 名・生存報告の間隔は commit message に書く (綴りは formats.md §12)
- **loop 名は `<hostname を無害化したもの>-<乱数 8 hex>`** で、起動ごとに新しくする。無害化は scope dir と同じ規則 (formats.md §1)。起動し直した loop を、前の loop と別の持ち主として扱う (前の loop の着手宣言を、落ちた loop のものとして片付ける)
- (B4) 運用者は、同じ coordination board を共有する別々のマシンに、無害化した後も異なる hostname を付ける。
  - 同じマシンで起動し直したときに死の判定を待たずに引き継げる条件は §7 (B8) を引く。
- (B5) 無害化した hostname が重複するマシン間では、着手宣言による二重起動の防止を保証しない。
  - hostname が重複すると、一方の loop が他方の生きている loop を同じマシンの旧 loop とみなし、orphan のための引き継ぎで着手宣言を置き換えうる (§7、ADR 0027)。
- **先着は条件付きの push で決める**。候補を起動するときは、着手宣言を「ref が無いときだけ作る」で push し、通った loop だけが claim を立てて worker を起動する。負けたら claim を立てず、log に行を残すだけにする (他のマシンが作業しているのは正常な状態)
  - 負けたと判定するのは、push の exit code が非 0 で、porcelain の行が `!` で始まり `[remote rejected]` か `[rejected]` を含むとき。理由の文言 (`cannot lock ref ...`・`stale info`) は判定に使わない。`[remote rejected]` は server が old-oid の照合で拒んだとき、`[rejected]` は push の前に読んだ remote の ref が期待値と違い、git が送らずに拒んだときに出る (ADR 0025)
  - それ以外の失敗 (network・認証・権限) は error の行を残し、claim を立てずにその tick では起動しない。次の tick で候補になれば試み直す
- **生存報告は、生存報告の間隔ごとに新しい commit で置き直す**。間隔は「`polling.interval` と 1 分の長いほう」で、push の回数を GitHub の推奨 (repo あたり 6 push/分) に収める (§9 の駆動)。書くのは持ち主の loop だけなので、条件を付けずに置き直す (他の loop に消された後も置き直せる)
- **生存報告が「その報告に書かれた間隔の 3 倍」新しくならない loop は死んだとみなす**。新しくなったかは ref の sha が変わったかで見て、経過は観測した側の時計だけで数える (sha が変わったのを最後に見た時刻から)。マシン間の時計は比べない。持ち主の生存報告が無い着手宣言は、着手宣言の sha が自分の生存報告の間隔の 3 倍変わらなければ、持ち主は死んだとみなす
- **死んだ loop の着手宣言は、旧 sha を期待値にした置き換えで乗っ取る**。候補になった作業対象の着手宣言の持ち主が死んでいれば、作るときと同じく push が通った loop だけが claim を立てる。候補にならない作業対象の着手宣言と、死んだ loop の生存報告は、気づいた loop が旧 sha を期待値にして消す (落ちた loop の ref の掃除)
- **自分の着手宣言が乗っ取られていたら (sha が変わったか、消えていたら)、その作業対象の worker を止めて claim を解く**。network が切れた loop が、生きたまま死んだとみなされたときに通る経路で、まれな二重実行は受け入れる (self-fencing は持たない)。落ちた loop の orphan の作業対象は、同じマシンで起動し直した loop が着手宣言を引き継いで守る。引き継ぎが成立する前に別のマシンが乗っ取るか新たに着手宣言を置いた場合の二重実行も受け入れる (ADR 0027・0034)。止める前に push した成果は残りうるので、要対処に出して人が見る
  - 見直し条件 (orphan の保護) — §7 の引き継ぎと合わせて見直す
- **自分の ref は claim を解いたときと loop を止めたときに消す**。消すときは、自分が置いた sha を期待値にする。消せなかった着手宣言は、自分の loop 名の着手宣言のうち claim の無いものとして、次の tick で消し直す
- **形式の版を commit message に書き、自分の知る版より新しい版の ref (版を読めない ref を含む) を見たら、その scope では worker を起動しない** (再起動も含む)。走っている worker は止めない。dispatcher を上げることを要対処に出す。新しい版の loop は古い版の ref も読む
- **coordination board への `refs/dispatcher/*` の push は、すべて `git push --no-verify` で撃ち、実装 repo の pre-push hook (husky・lefthook・pre-commit など) を通さない** (ADR 0017)。push するのは利用者のコードを含まない空の tree の commit なので、利用者のコードの変更を検査する hook を飛ばしても守るものを失わない
- **attempt と打ち切りは loop ごとに数え、マシンを跨いで共有しない**。打ち切った作業対象は、claim を解くので着手宣言も消える。マシン A が打ち切った作業対象を、マシン B の loop が attempt 1 から拾い直しうる
- **試運転 (§9) は coordination board を読みも書きもしない**。他のマシンの loop が持つ作業対象も、起動するはずの作業対象として示しうる

- 見直し条件: 置かない (状態ごとの置き場・書き手・寿命の割り当てを比較できる量が実行記録に無い)

## 5. 機械と LLM の線

| 主体 | やってよいこと | やらないこと |
|---|---|---|
| CLI (`loop`) | 外部 store の観測と正規化<br>trigger の評価<br>claim・attempt・打ち切りの記憶<br>coordination board の着手宣言と生存報告 (§4)<br>workspace の作成と削除 (hooks を撃つ)<br>worker の起動・監視・停止<br>状態 file と log を書くこと<br>usage limit の観測と admission control (§7) | tracker・CL・review・branch への書き込み<br>宣言にない判断 (見送り・優先順位の変更) |
| worker | action の実行 (実装・CL 作成・コメント・label の付け替えなど)<br>作業対象を trigger から外すこと<br>見送ること・人へ返すこと | loop への問い合わせ<br>permission が止めた操作の迂回 |
| 人間 | workflow 定義を書くこと・triage・merge (workflow 定義で worker に任せない限り) | — |

宣言の誤りによる事故は、次の 2 段で塞ぐ。

- **機械が書かない線**: 宣言が誤っても、機械が tracker の状態を壊すことはない。CL host に書くのは `refs/dispatcher/` の下の独自 ref だけ
- **workflow 定義の loud な検査** (§8): 誤りを黙って通さない

誤った trigger が起こしうる最悪の事態は「当たるべきでない作業対象へ worker を起動すること」で、その先で何をするかは action の文面が決める。

- 見直し条件: 置かない (実行記録だけでは、外部 store の書き込みや見送りの判断を担った主体を特定できない)

## 6. trigger

trigger は、作業対象に対する述語と action の組。workflow 定義に並べて宣言する。

| 項目 | 中身 |
|---|---|
| 名前 | log・状態 file・template 変数で trigger を指す |
| 対象 | `issue` か `cl` |
| 述語 | 対象ごとの文法で書く条件。すべて AND で評価する |
| action | worker に渡す prompt の template |

**issue 側の述語**。SPEC §5.3.1 の `required_labels` / `active_states` を広げた形。

- label の all / any / none
- assignee (未割当・特定の人)
- 作者の立場 (collaborator か否か)
- milestone
- blocked by (未解決の依存先があるか / 無いか)
- status と issue type (`jira` でだけ書ける)
  - Jira の project は、triage の役割を label でなく status で表すことが多い。label の述語だけでは trigger を書けない
  - status 名と issue type 名が実在するかは、loop の起動時・試運転・`doctor` で確かめる (tick の中では確かめない)

**CL 側の述語**。CL の状態の語彙と、絞り込みを書く。

| 語彙 | 当たる状態 |
|---|---|
| `cl.conflict` | CL が merge conflict を持つ |
| `cl.review_unresolved` | collaborator が書いた未解決の review thread が 1 本以上ある |
| `cl.ci_failed` | head commit の checks が失敗している |
| `cl.approved` | CL が承認済みである |

- 絞り込み: label の all / any / none・head branch の pattern・head が同じ repo の branch か (fork でないか)・作者の立場・draft か否か
- **語彙の値は dispatcher の語彙で、CL host の綴りではない**。CL 置き場の adapter が host の応答をこの語彙へ写す (§13)
- **`cl.review_unresolved` は collaborator の thread だけを数える**
  - public repo では誰でも review comment を残せる
  - 書き手を見ずに数えると、第三者の書き込みが push 権限を持つ worker を起動する
- **作者では、人の CL と worker の CL を区別できない**
  - worker は利用者本人の認証で CL を開くため
  - 区別したい project は、head branch の pattern か label で絞る
- **head branch の pattern で絞るときは、同じ repo の branch に限る**
  - fork からは、誰でも同じ綴りの head branch を作れる
  - 同じ repo に限らないと、第三者が fork から開いた CL が、push 権限を持つ worker を起動する
- **`cl.approved` に action を当てるかは project が決める**
  - merge を人の最終 gate にする運用では、当てない

**評価の規則**。

- **作業対象ごとに trigger を宣言順に評価し、最初に当たった 1 つだけを起動する**
  - 1 つの作業対象で同時に走る worker は 1 本
  - 残りの trigger は、その worker が終わった後の tick で改めて評価する
- **起動の順序は trigger の宣言順を先に、同じ trigger の中では作成日時の古い順**
  - 宣言の先頭に置いた trigger ほど優先される (既存の CL の手直しを新規の実装より先にする、など)
  - SPEC §8.2 の priority は使わない。GitHub の issue に priority の field は無い
  - `jira` では、作成日時の代わりに番号の小さい順にする。acli の一覧は作成日時を返さない (ADR 0010)
- **claim されている作業対象 (走っている・再起動待ち) の workspace で checkout されている branch を head に持つ CL には、CL 側の trigger を当てない**
  - issue の worker が CL を開いた後も作業を続けている間や、その issue が再起動を待っている間に、同じ branch へ CL の worker を重ねないため
  - 雛形の規約との 2 段で防ぐ。雛形の CL 側の trigger は draft でない CL だけに当て、実装の action は CL を draft で開いて、終わる直前に ready にする
- **曖昧な CL (同じ head branch から複数の open CL がある) は CL 側の trigger の対象から外し、log と `status` に出す**
  - どの CL を作業対象にするか決まらないため
  - SPEC §11.3 の「正規化できない記録は外して log に出す」と同じ扱い
- **dedup は持たない**
  - 完了した作業対象は trigger から外れているので、再び当たらない
  - 当たったまま残った作業対象は、retry (§7) が扱う

- 見直し条件: `log.jsonl` の `reason` が `earlier_trigger` の `recheck_skip` ごとに、その tick を締めくくる `tick.launched` に同じ `target` が載った件数。1 件でもあれば、起動直前に trigger の宣言順を確かめる規則を見直す。同じ loop の記録を行順に読み、次の `tick` 行を使う。対応する `tick` 行が残っていない場合は集計から外す

## 7. 起動・retry・打ち切り

SPEC §7・§8・§16 の状態機械を土台にする。claim の段階と打ち切りが、どの出来事でどう遷移するか (と、遷移を置かない組み合わせの理由) は [`statechart.puml`](statechart.puml) が正本。本節は、遷移の条件と効果を決める規則を持つ。

**tick の手順**。

1. **突き合わせ**
   - 走っている worker ごとに、progress (formats.md §6。worker が進んでいる兆候として数える stream の行) が最後に書かれてからの経過を見る。heartbeat (`tool_progress`) など止まっていても書かれる行では経過は戻らない
   - stall の上限を超えた worker は止め、失敗として扱う
   - 起動からの経過が worker 1 回分の上限時間 (既定 1 時間。0 で無効) を超えた worker も止め、失敗として扱う。progress を書き続けて stall にかからない worker が、並列の枠を塞ぎ続けないようにする
   - 走っている作業対象を外部 store で読み直し、終端になっていれば worker を止めて workspace を消す
   - trigger から外れただけでは止めない (ADR 0009「走っている worker は終端でだけ止める」)
   - 止めた worker が止められて終われば claim を解く。止める前に worker が終わっていた (stall・上限時間で止まったか、自分で終わった) ときは、止めなかった worker と同じく終わりを確かめる (worker の 1 回分の手順 5)
   - worker を止めようとして SIGKILL を送れず、claude がまだ終わっていなければ、worker は終わりの代わりに「止められない」ことを loop へ知らせ、claude が終わるのを待ち続ける。loop はその間、worker は終わっていないものとして扱う。`after_run` を撃たず、終わりを確かめず、再起動もせず、workspace も消さない。claude がその workspace と session を使い続けうるので、後始末と次の attempt が claude と重ならないようにする
   - その claim は「止めている」段階のまま持ち続ける。claim を持つので、同じ作業対象は候補にならず、workspace は掃除されない。並列の枠も 1 つ使い続ける (claude が走り続けうるため)
   - **止められなかった claude の終了通知**。worker は「止められない」と知らせた後に claude の終了を確認したときだけ、後始末に入る前に独立した `worker.Event` で知らせる。claim はこの通知を「止めている」段階で受け、同じ段階で並列の枠を保つ
   - worker は `after_run` の後、終わり方を `Ended` で 1 回だけ送る。loop はこのとき初めて、止めている worker の終わりとして扱う
   - 停止要求の後も、loop は終了通知を受けた worker の `Ended` を待つ。ほかの worker を待つ間に通知を受けたものも含む
   - 待つ worker がなくなり loop の停止を決めた時点で、「止められない」と知らされたまま終了通知を受けていない worker は待たない。実際には claude が既に終わっていても、後始末は保証しない
   - loop は停止判断・終了のログ・状態 file・着手宣言と生存報告の後片付け (§9) に同じ受信状態を使う。停止を決めた後に生死を調べ直さない。pid は再利用されるため、生死の判定に使わない。未受信なら終了未確認と記録し、生き残った claude は次の loop が orphan として確かめる
   - 見直し条件 (停止判断) — 終了通知を受けた worker の後始末を待たずに loop が停止要求で止まった件数。1 件でもあれば待つ worker の決め方を見直す
2. **workflow 定義の読み直しと事前検査** (§8)
   - 読めない・文法に合わないときは、この tick は何も起動しない。突き合わせは続ける
   - subcommand で渡した並列上限 (§8) も読む。読めない・1 以上の整数でないときも、この tick は何も起動しない。突き合わせは続ける。黙って前の値を使い続けると、渡したつもりの値が効いていないことに気づけない
   - action の template の先頭の `/名前` が見つからない trigger だけは、その trigger を評価から外し、再起動もしない。他の trigger は評価する
   - coordination board を指した project では、採った版で coordination board の ref を読む (下の「coordination board の突き合わせ」)。読めなければ、その tick は掃除も起動 (再起動を含む) もしない。突き合わせ (手順 1) は続ける
3. **snapshot を作る**: open な issue と open な CL を読み、正規化する
   - 一覧は、全件の trigger の評価に要る項目だけを 1 往復で読める単位で読む。作業対象ごとに往復が要る重い項目 (GitLab の merge request の discussion など) は、その項目を条件に書いた trigger の、ほかの条件をすべて満たす作業対象だけ読み足す。読み足さなかった作業対象のその項目は、どの trigger の評価も変えない
   - 読むのは trigger に現れる種類 (issue・CL) の一覧だけで、種類ごとの一覧は並べて読み、すべての種類を読み終わってから次へ進む。issue 置き場と CL 置き場が別のサービスでも、tick が待つのは遅いほうの一覧だけになる。issue 置き場の部品と CL 置き場の部品はこのとき同時に呼ばれる (§13)
   - 種類の順は、trigger の宣言順で種類が初めて現れる順。snapshot の作業対象はこの順に並べ、読み終わった順には依らない
   - ある種類の一覧が致命的に失敗しても、ほかの種類の読み出しを止めず、読み終わるのを待ってから、種類の順で先の失敗を 1 つ返す。致命的な失敗があれば snapshot を作らず、その tick はそこで終える。打ち切りを解く確かめ・orphan の確かめ・掃除・再起動・起動のどれもしない (読めない一覧で決めない)。失敗した時点で返さずに待つ理由は ADR 0028
   - 処理を続けられる失敗 (non-fatal。§13) だけなら、種類を跨いでまとめて一覧とともに返し、tick を続ける
4. **打ち切りの解除・orphan の確認と掃除・再起動**。この順に進める (formats.md §6 の tick の手順 4〜6)
   - **orphan**
     - (B1) loop は、止められないまま loop が止まった場合と loop が落ちた場合の両方について、前の loop が起動した claude (orphan) の生死を tick ごとに確かめる。対象は、claim の無い workspace の作業対象と、生存を最後に確認してから終了を確認していない作業対象 (起動直前に見つけた orphan も含む) のうち、claim の無いもの
     - (B6) tick の初めの orphan の確かめを飛ばすか、確かめに失敗したときは、生きていた orphan の集合を次の tick に持ち越す
     - loop が落ちても claude が止まらないのは、claude の process group を分け、stdout を file で渡すため
     - process の生死は pid でなく、その process が受け継いだ fd の flock で確かめる (pid を見に行くと、再利用された pid を claude と取り違える)。loop は claude の stdout (worker log) の fd に排他の flock を掛けてから起動し、claude はその fd を受け継ぐ。共有の flock を待たずに取れなければ orphan が生きている。印の file は workspace に置かない (hooks が作る worktree の中では untracked な file になる)
     - claude の子孫がその fd を受け継げば、子孫が終わるまで生きているとみなす (子孫もその workspace を使い続けうる)。fd を受け継がずに残った子孫は扱わない
     - orphan が生きている間は、その workspace を掃除せず、その作業対象を候補にしない。その workspace で checkout されている branch を head に持つ CL にも CL 側の trigger を当てない (claim している作業対象の branch と同じ理由。§6)。並列の枠を 1 つ数える。候補の起動でも再起動でも数える (止めている claim と同じく、claude が走り続けうるため)。claim の無い workspace の一覧に無い作業対象 (別の clone から起動した・`workspace.root` を変えた・人が workspace を消した) でも、起動の直前に候補の worker log を確かめ直し、orphan が生きていれば起動しない (その tick の並列の枠にも数える)。この確かめに失敗したときは、その候補だけを起動せず、次の tick で試み直す (tick の初めの確かめと違い、tick は止めない)。`要対処` に出し、見つけたときと終わったのを見たときに log へ 1 行ずつ書く。orphan の分の `after_run` は撃たない
     - 確かめられない (排他されている以外の失敗) ときは orphan とみなし、その tick は掃除も起動 (再起動を含む) もしない。error を log に残す。claim の無い workspace の一覧を読めないときも同じ。打ち切りを解く確かめは続ける (orphan と関わらない)
     - worker は起動の前、hooks を撃つ前に worker log の lock を取る。取れなければ (検出を漏れた orphan や、前の attempt の claude の fd を受け継いで残った子孫が持っている) hooks を撃たずに attempt の失敗にする
     - 急ぐなら、人が lock を持つ process (worker log を開いている process) を止める
     - orphan が終われば、その作業対象は普通の掃除と候補の扱いに戻る
5. **空いている分だけ起動する**。並列上限から、走っている worker と再起動待ちと生きている orphan の数を引いた分 (事前検査に落ちた trigger の再起動待ちは数えない)
   - 起動の直前に、候補を 1 件ずつ外部 store で読み直す。終端になっているか、起動しようとした trigger から外れていれば起動しない。open な一覧の検索は書き込みの直後に古い結果を返しうる (Jira の JQL 検索など) ので、完了した直後の作業対象を起動し直さないようにする
   - 読み直せなかった候補 (error として log に残す) と、trigger に当たるかをまだ決められない候補も、その tick では起動しない。次の tick で候補になれば試み直す
   - 読み直すと宣言順で先の trigger に当たるようになっていれば、その tick では起動しない。次の tick の評価が先の trigger で拾う
   - 起動しなかった分の空きは、次の候補に回す
   - admission control (下の「admission control」) が閉じていれば、候補を起動しない。候補の定義は変えない (閉じている間も候補として数え、log に出す)

**coordination board の突き合わせ** (coordination board を指した project だけ。§4 の「マシンを跨いだ分担」)。

- tick ごとに `refs/dispatcher/<scope dir>/` の下の ref を読み、新しく見た sha の commit message を読む。読んだ sha の中身は loop の memory に持ち、読み直さない
- **自分の着手宣言が乗っ取られていたら** (sha が自分の置いたものと違うか、消えていたら)、その作業対象の claim に「乗っ取られた」を渡す (段階ごとの行き先は statechart.puml)
  - 乗っ取られた claim の worker は、終わり方 (止められたか・止める前に終わっていたか) に依らず、終わりを確かめずに claim を解き、再起動しない。乗っ取った loop が同じ作業対象を作業している
  - 着手宣言はもう自分のものではないので消さない。要対処に出し、loop を起動し直すまで残す
  - 今の持ち主の commit message を読めなければ、持ち主を読めないものとして要対処に出す (乗っ取られたことは sha で決まる)
- 自分の loop 名の着手宣言で、自分が claim を持たない作業対象のもの (消し損ねた着手宣言) は消す (orphan のために引き継いだ着手宣言は除く)
- 生存報告の `interval` を読めない ref と、持ち主の `loop` を読めない着手宣言は、初めて見た tick に error の行を残す。前者の loop は死を判定せず、後者の着手宣言は生きている loop のものとして扱う (起動も掃除もしない)
- 走っている間に workflow 定義の `coordination.remote` が起動時と変われば、scope key と同じく、その tick は何も起動しない (loop を起動し直す。§9。起動時に固定する項目の一覧は formats.md §6)
- 再起動 (下の「失敗の扱い」) は tick の中でだけ試みる。tick の外で backoff が明けても、乗っ取られたかを確かめるまで待つ
- 自分の知る版より新しい版の ref があれば、その tick は候補を起動せず、再起動も待ち直させる。走っている worker は止めない。要対処に出す。新しい版の ref がある間は、死んだ loop の判定・掃除と orphan のための引き継ぎもしない (読めない形の生存報告を死んだとみなさないため)
- 死んだ loop (§4) の着手宣言のうち、その tick の候補の起動で乗っ取らなかったものと、死んだ loop の生存報告を、候補の起動の後に消す。消すときの push に負けたら (他の loop が先に消したか乗っ取った)、何も書かずに読み飛ばす。ただし、この tick で生存を確認した orphan の作業対象は掃除から除く
- **orphan のための引き継ぎ**。候補の起動を終えたら、この tick で生存を確認した orphan ごとに、次の条件で着手宣言を自分の名前にする。起動直前の確かめで見つけた orphan も含む
  - (B7) 生きている orphan のために死んだ loop の着手宣言を引き継ぐときは、旧 sha を期待値にして置き換える
  - (B8) 生きている orphan のために別の loop の着手宣言を引き継ぐとき、持ち主の loop 名と自分の loop 名で、無害化後の hostname 部分の綴りが一致すれば、同じマシンの旧 loop とみなし、死の判定を待たない (ADR 0027)
  - (B2) 生きている orphan の作業対象に着手宣言が無ければ、loop は「無いときだけ作る」で push する (ADR 0034)
  - (B3) 生きている orphan のための条件付き作成で別の loop に先を越されたら、loop はその push で相手の着手宣言を上書きも削除もしない (ADR 0034)
  - 自分の宣言、別のマシンで生きている loop の宣言、持ち主を読めない宣言はそのままにする
  - どちらの push でも、通ったら claim を立てずに自分の生存報告で守る。worker は起動しない。結果が分からないときは次の tick で照合する (formats.md §12)
  - orphan の終了を確認した tick の候補の起動前に、自分が引き継いだ sha を期待値にして消す
  - 引き継いだ着手宣言の sha が変わったか消えていたら忘れる (claim が無いので止める worker が無い)。置き換わっていたら、orphan と二重に動きうることを error として log に残す
  - 見直し条件 (引き継ぎ) — 引き継いだ宣言と有効な生存報告がある間に他の loop が同じ作業対象で worker を起動した件数。1 件でもあれば引き継ぎの規則を見直す
- 候補の起動 (手順 5) では、claim を立てる直前に着手宣言を push する。作業対象に他の生きている loop の着手宣言があれば push しない (候補の定義。§4)。持ち主が死んだ着手宣言があれば旧 sha を期待値に、無ければ「無いときだけ作る」で push する。負けたら claim を立てない
- 再起動 (下の「失敗の扱い」) は、claim を持つ間の着手宣言をそのまま使い、push し直さない

**admission control**。loop が人の知らない間に token を消費し続けないよう、usage limit の使用率が閾値に達したら、新しい worker の起動を止める。閾値は loop の引数で渡す (§8)。

- **観測**: loop は走っている worker の stream の `rate_limit_event` から、window (5 時間・週) ごとの使用率とリセット時刻を読み、window ごとに最新の値を memory に持つ。event に無い window は前の値のまま残す
- **閉じる条件**: リセット時刻がまだ来ていない最新の観測で、どれかの window の使用率が閾値以上なら閉じている。閉じている間は候補の起動と再起動をしない。走っている worker は止めない (手順 1 と同じく、worker は終端でだけ止める)。そのため使用率は、走っている worker の分だけ閾値を超えうる
- **解ける**: 閾値以上の window のリセット時刻を過ぎると、人の操作なしに解ける。閉じている間は新しい worker を起動せず、新しい観測が来るとは限らないので、最後に読んだリセット時刻で決める
- **観測が無いとき**: event がまだ来ていない window は未観測で、閉じない。API key や Bedrock など event の来ない環境と区別できないので、分岐しない。loop の起動後の最初の worker は、使用率を知らずに起動する
- **読めない event**: どの window も読めない `rate_limit_event` を見たら、loop は閉じて要対処に出す。閾値が黙って効かなくなるのを防ぐため。読める event が来るか、loop を起動し直すと解ける
- **loop ごとに判定する**: 観測はほかの loop と共有しない。event の値はアカウント全体の使用率なので、どの loop も自分の worker の次の event で閾値に気づく
- **単発起動には当てない**: 人が作業対象を指名して 1 回だけ起動するので、知らない間の消費に当たらない
- 決定の理由と退けた案、見直し条件は ADR 0033

**worker の 1 回分**。

1. workspace を用意する。無ければ作って `after_create` を撃ち、run の前に `before_run` を撃つ
2. action と共通 prompt を描画する (§10)
3. `claude -p` を子 process として起動し、stream を読む
   - 最初の attempt は CLI が発行した session id を `--session-id` で渡す。attempt が 2 回目以降なら、同じ id を `--resume` に渡して前の session を続ける。session id は同じ作業対象の attempt を通して 1 つで、log と状態 file にも同じ id を載せる
   - 上限時間・stall・停止要求で止めた session も続けられる。Claude Code は session を進むごとに保存しており、process group ごと止めても、止めた時点までの会話が `--resume` で戻る
   - Claude Code は session を cwd ごとに保存するので、続きの worker は同じ workspace の path で起動する
   - `--append-system-prompt-file` は `--resume` のときも毎回渡す
4. 終了後に `after_run` を撃つ。claude を止められずに終わっていなければ、撃たずに手順 5 へも進まない (tick の手順 1)
5. 作業対象を読み直し、起動した trigger から外れたかを確かめる
   - 確かめに使うのは claim が起動したときに持った trigger の述語で、workflow 定義から引き直さない (その trigger が workflow 定義から消えていても同じ)
   - 読み直しに失敗したら、完了とも失敗とも数えない。error として log に残し、claim を持ったまま次の tick で確かめ直す
   - 外れていれば **完了**。claim を解く
   - 当たったままなら、worker が正常終了していても **失敗と同じに扱う** (ADR 0009「当たったままの正常終了は失敗と数える」)

**失敗の扱い**。

- **attempt を 1 つ進め、backoff して再起動を待つ**
  - backoff の式は SPEC §8.4 のまま: `min(10s × 2^(attempt−1), 上限)`。上限の既定は 5 分
  - 再起動の前に作業対象を読み直す。終端になっていれば claim を解き、trigger から外れていれば完了として claim を解く
  - backoff が明けたら、tick を待たずに試みる。明けたときに起動できなかった claim は、次の tick か worker が終わったときに試み直し、tick の外で試み直し続けない (CL は tick の中でだけ再起動するので、続けると次の tick まで空回りする)
  - 空きが無ければ、attempt を進めずに待ち直す (ADR 0009「空きを待つ間は attempt を進めない」)
  - CL が tick の一覧で曖昧な CL (§6) に見えても claim を解かず、attempt を進めずに次の tick で試み直す。曖昧さは一覧でしか決まらず、古い一覧が close 直後の兄弟 CL を open のまま返すと曖昧に見える。そこで claim を解くと、次の tick で attempt 1 から数え直して起動しうる (attempt の上限をすり抜ける)
  - 曖昧な間も claim は再起動待ちとして残り、並列の枠を 1 つ使い続ける。曖昧な CL は `status` に出るので、人が片方を close すれば解ける
  - CL の head branch を別の claim の workspace が checkout している (branch の重なり) か、その branch を読めないときも、claim を解かず、attempt を進めずに次の tick で試み直す。同じ branch に worker を重ねないため
  - 再起動は同じ trigger で続ける。宣言順で先の trigger に当たるようになっていても、その評価は claim が解けた後の tick で行う
  - coordination board に自分の知る版より新しい版の ref がある間は、attempt を進めずに待ち直す (上の「coordination board の突き合わせ」)
  - admission control が閉じている間は、attempt を進めずに待ち直す (ADR 0009「空きを待つ間は attempt を進めない」と同じ理由)
  - 再起動を試みるときに、起動した trigger が workflow 定義から消えていれば、作業対象を読み直さずに claim を解く (続ける trigger が無いため)。trigger は名前で引き当てるので、名前を変えた trigger は消えたものと数える。試みるのは backoff が明けて空きがあるときなので、それまでは claim を持ったまま待つ
- **attempt が上限に達したら打ち切る**
  - 打ち切りは memory に持ち、log と `status` に出す。tracker には書かない
  - 打ち切りは claim を解くので、coordination board の着手宣言も消す。attempt と打ち切りは loop ごとに数え、マシンを跨いで共有しない。別のマシンの loop は、打ち切った作業対象を attempt 1 から拾い直しうる (§4)
  - 打ち切りは作業対象ごとに持つ。打ち切った作業対象は、どの trigger に当たっても起動しない
  - 打ち切ったときの trigger から作業対象が一度外れたのを tick で観測すると解ける。人が label を外して付け直せば、再び候補になる
  - 外してから付け直すまでが 1 周期に収まると、外れたのを観測できない。`status` の打ち切りの表示に、label を外して 1 周期待つよう書く
  - 打ち切ったときの trigger が workflow 定義から消えたのを tick で観測しても解ける (外れたかを確かめる述語が無いため)。解けた作業対象は、残る trigger に当たれば再び候補になる
  - loop を起動し直すと消える

**workspace**。

- SPEC §9 の安全条件に従う: 作業対象ごとに決まった path に置き、root の外へ出ない
- **作業対象が終端になったら、`before_remove` を撃ってから消す**
  - loop の起動時にも、終端になった作業対象の workspace を掃除する
  - orphan が生きている workspace は、終端でも消さない (§7 の「orphan」)
  - `after_run` と `before_remove` の失敗は error として log に残し、処理は続ける (SPEC §5.3.4)
  - workspace を消せなかったときは error として log に残し、次の tick で消し直す
- **workspace root は 1 つの scope key が専有する**。掃除は root の下をすべて自分の project のものとして読むので、別の scope key の loop と共有すると、相手の workspace を終端と読んで消しうる
  - loop は起動時に `<workspace root>/.scope-key` を読み、無ければ自分の scope key を書く。別の scope key が書いてあれば、起動せずに失敗する。試運転と `doctor` は読むだけで書かず、別の scope key なら同じく失敗する
  - `.scope-key` が無い root に、自分の worker log の無い workspace があれば、別の project のものと読み、書かずに起動を失敗させる。自分の workspace は起動の前に worker log を開くので、必ず worker log がある
  - 決定の理由と退けた案は ADR 0032
- **作り方は hooks に任せる**
  - issue なら branch を切った worktree、CL なら head を detach で checkout した worktree、など
  - 雛形は `git worktree add` の例を置く
- **`after_create` と `before_remove` は、loop が直列に撃つ** (作業対象を跨いで、この 2 つを合わせて同時に 1 本まで)
  - workspace は 1 つの clone の worktree として作るので、hook が clone を共有すること自体は解消できない。clone の ref を書き換える hook (`git fetch`・`git worktree add`・`git worktree remove`) が同時に走ると ref の lock が競合し、一時的な競合で attempt を 1 つ失う。残った共有のうち、この 2 つの hook 同士の重なりを直列化で守る
  - 守るのは、1 つの loop が撃つこの 2 つの hook 同士だけ。worker 自身が workspace の中で撃つ git の操作 (`fetch`・`push` 等)・`before_run` と `after_run`・同じ clone を使う別の loop や人の手の git の操作とは重なりうる
  - 撃つ hook が空なら待たない
  - 遅い `after_create` は、同じ loop の他の workspace の用意と削除を待たせる。workspace の削除は loop 自身が撃つので、その間は loop も待つ (停止要求・worker の終わりの処理・tick が遅れる。最長で待つ hook の数 × `hooks.timeout`)。これは受け入れる
  - `before_run` と `after_run` は直列にしない。workspace の中の処理が主で長く走りうるので、直列にすると起動が詰まる。作業対象を跨いで並列に走りうるので、clone を触るなら hook の中で排他する

**単発起動** (ADR 0022)。loop を立てずに、人が指名した 1 つの trigger と 1 つの作業対象で worker を 1 回だけ起動し、完了したかを返して終わる。workflow 定義に書いた trigger と action を、実際の作業対象 1 件で確かめるために置く。

- 起動前の検査は loop の起動時と同じ (workflow 定義の検査・事前検査・依存 CLI・置き場の確認)。加えて、指名した trigger が workflow 定義に無い・作業対象の種類が trigger の `on` と合わないときは起動しない
- 同じ scope key の lock を loop と共有する。同じ scope key の loop が立っていれば起動時に止まり、単発起動の間は loop も起動できない (project 1 ─ 0..1 loop を保つ)。共有するのは排他の lock だけで、loop の生死を `status` に見せる lock は取らない — 単発起動は loop ではないので、その間 `status` は loop なしと描く
- 指名した作業対象が指名した trigger に当たっているときだけ起動する。完了は「worker が終わった後に trigger から外れていること」なので、当たっていない作業対象では完了を判定できない。宣言順で先の trigger に当たるかは見ない (人が trigger を指名している)
- orphan (上の「orphan」) が生きている作業対象では起動しない
- coordination board を指した project では、loop と同じく起動の前に生存報告と着手宣言を置き、走っている間は生存報告を置き直し、終わったら両方を消す (§4)。他の loop の着手宣言がある・着手宣言の push に負けた・新しい版の ref があるときは起動しない。ref を 1 回しか読まないので、死んだ loop の判定 (と乗っ取り・掃除) も、乗っ取られたかの確かめもしない (経過を数える次の tick が無い)
- claim も打ち切りも持たない。attempt は 1 回だけで、retry も打ち切りもしない。終わった後に作業対象を 1 回読み直し、外れていれば完了。当たったまま・当たるかをまだ決められないときは完了しなかったと返す (次の tick が無いので確かめ直さない)
- worker の 1 回分 (workspace・hooks・上限時間・stall) と停止要求 (1 回目は worker の終わりを待ち、2 回目は止める) は loop と同じ規則にする。workspace も loop と同じく、終わった後に終端なら消す。それ以外は残し、単発起動で作った workspace を後の loop がそのまま使える

## 8. workflow 定義

実装 repo の中に置く (SPEC §5)。path は loop の引数で渡せ、省けば loop を起動した cwd の `WORKFLOW.md` を読む。項目の書式は案内 ([`internal/guide/guide.md`](../../internal/guide/guide.md)) が正本 (ADR 0012)。本節は項目の構成と検査の姿勢を持つ。

- **front matter が持つもの**
  - tracker の種類 (`github` / `gitlab` / `jira`) と adapter の設定
    - 書ける設定は、その設定が属する置き場の役割 (tracker / CL host) を担うサービスが支えると宣言したものだけ (§13)。宣言の無い設定は、検査で名指しして失敗させる (fail closed)。黙って通すと、条件が全件に当たるか、渡したつもりの設定が効かない
    - 種類ごとに何を書けるかは、案内の「置き場のサービスごとの違い」の表が正本
  - trigger の列
  - hooks
  - attempt の上限・backoff の上限・stall の上限・worker 1 回分の上限時間 (既定 1 時間。0 で無効)
  - 周期
  - `claude` の起動 command と引数
  - `coordination.remote`: マシンを跨いで分担するときに coordination board にする remote を、workflow 定義のある clone の git remote の名前で書く (§4)。書かなければ coordination board を読みも書きもせず、1 台で回す
- **loop を回すマシンごとに値が変わらざるを得ないものは、workflow 定義に置かず、loop の引数と subcommand で渡す** (今は並列上限と usage limit の閾値。ADR 0024)。workflow 定義は repo に commit され、その版を読むどの loop にも同じ値が効くので、マシンごとの値を置くと、loop を回すマシンを替える・一時的に絞るたびに commit が要り、coordination board (§4) で分担するとマシンごとに違う値を置けない。trigger・action・hooks・置き場・周期・retry と時間の上限・起動の command と引数は project の宣言なので workflow 定義に置く。path と command のようにマシンで変わりうる値でも、相対 path や PATH からの探索でどのマシンでも同じ値に書けるなら、workflow 定義に置く
  - 並列上限は、loop の起動時に引数 (`--max-concurrent`) で受け、省けば 1 にする。走っている間は `max-concurrent` subcommand で変えられ、subcommand で渡した値が引数より優先して、その loop が止まるまで効く
  - subcommand は、workflow 定義から scope key を引き、その state dir に値を書く。loop が立っていなければ書かずに失敗する (書いても次の loop には効かないため)
  - loop は tick の手順 2 (§7) でこの値を読み、次の tick から新しい値で空きを判定する。新しい値を採った tick で、ログの行に前の値と新しい値を 1 行出す。loop を起こして tick を早めることはしない
  - loop は起動時にこの値を消す。落ちた loop が残した値を、次の loop に継がない
  - 走っている worker の数より下げても、走っている worker は止めない。空きが出るまで、新しい起動と再起動を待つ (§7 の手順 1 と同じく、worker は終端でだけ止める)
  - usage limit の閾値は、loop の起動時に引数 (`--max-five-hour-usage`・`--max-weekly-usage`) で window ごとに百分率で受ける。省いた window の閾値は 100 にする。上限に達した window では起動しない。usage limit はアカウントごとに決まるので、手前で止めるかは利用者が引数で決める。走っている間は変えない (変えるなら loop を起動し直す)
- **本文は共通 prompt**
- **秘密は `$VAR` で間接参照する**。値そのものは書かない (SPEC §5.3.1)
  - loop は、起動した shell の環境変数を引き継ぐ
  - loop の環境は worker と hooks にもそのまま渡る。`$VAR` で渡した秘密は worker からも読めるので、秘密を worker に見せない手段は持たない
  - `tracker.token` は、loop が撃つ置き場の CLI・worker・hooks のすべてに、その CLI が読む環境変数 (gh は `GH_TOKEN`、glab は `GITLAB_TOKEN`) として渡す
    - glab は `GITLAB_TOKEN` を host を問わず使う。dispatcher はそれを `tracker.host` に絞らない。worker と hooks が `tracker.host` と別の GitLab の host へ glab を撃つと、token がその host にも送られうる。理由と退けた案は ADR 0020。この露出と回避は案内で告げる
- **tick ごとに読み直す** (SPEC §6.2)
  - 直せば、loop を起動し直さずに効く
  - 読めない版・文法に合わない版では、新しい起動を止める。走っている worker の突き合わせは続ける
- **未知の key は名指しで失敗させる** (ADR 0009「未知の key は失敗させる」)
- **事前検査** (SPEC §6.3)
  - loop の起動時は、どの検査が落ちても起動を失敗させる。起動時は人が画面の前にいるので、全部を直させる
  - tick の中では、落ちた検査の範囲だけを止める (§7)
  - tracker の設定が組み立てられること
    - `jira` では、loop の起動時・試運転・`doctor` で、acli の認証の site が workflow 定義の site と同じこと・trigger が書いた status 名と issue type 名が実在することも確かめる。acli は呼び出しごとに site を選べず、active な account の site を読むため。tick の中では確かめない (途中で acli の account を切り替えると、別の site を読みうる)
  - trigger の述語が文法に合うこと
  - 各 trigger の action の template の**先頭の** `/名前` が、呼べる skill か command であること。見つからなければ、その trigger だけを起動しない (§7)
    - 作業対象に依らずに検査できるよう、描画の前の template を見る。先頭を template 変数で始める action は、先頭の `/名前` を確かめられないので、事前検査で名指しして失敗させる
- **workflow 定義を LLM が書き換えるリスクは利用者が負う**
  - worker は repo を編集できるので、自分が次に起動される trigger を書き換えうる
  - dispatcher はこれを防がない (ADR 0009)

- 見直し条件: 置かない (`log.jsonl` の `tick.launched` には新規起動の作業対象だけが載り、trigger と再起動は載らない。`start` は worker が起動してから記録され、起動・再起動を決めた tick を示さないため、`tick.blocked` に載った trigger で同じ tick に起動・再起動を決めた件数を数えられない)

## 9. 駆動

- **loop が tick を周期ごとに回す**
  - 人が実装 repo の clone を cwd にして `loop` を起動し、止めるまで回り続ける
  - 候補が無い tick は LLM を起動しない。静止時の LLM コストはゼロ
- **周期は tick の終了から数える**
  - 起動直後に 1 回回し、以後は tick が終わってから周期だけ待つ
  - 取りこぼした周期とスリープ中の周期は追い掛けない
- **二重起動は scope key の lock で拒む**
  - state dir も scope key で分ける (無害化した scope key に短い hash を足した名前)
  - lock は loop の生存期間だけ持つ
  - 同じ issue 置き場の 2 本目の loop は、clone や workflow 定義が違っても起動時に止まる
  - 走っている間に workflow 定義の issue 置き場を書き換えて scope key が変わったら、その tick は何も起動しない。lock は起動時の scope key で取っているので、別の置き場を回すには loop を起動し直す
- **生存報告は loop が自分の時計で置き直す** (coordination board を指した project だけ。§4)
  - 起動時に最初の生存報告を置き、以後は生存報告の間隔 (`polling.interval` と 1 分の長いほう。loop の起動時の workflow 定義の値で、走っている間は変えない) ごとに置き直す。tick とは別の goroutine と時計で置き直し、tick が長引いても遅らせない
  - 間隔は commit message に書き、他の loop はその値の 3 倍で死を判定する
  - 置き直しが続けて落ちたら要対処に出す。他のマシンの loop に死んだとみなされ、着手宣言を乗っ取られうるため
  - 置き直しの結果は loop が受け取りきれなければ捨て (置き直し自体は止めない)、捨てた数を残す
  - 停止要求の後も、loop が止まるまで置き直す (worker の終わりを待つ間に死んだとみなされないため)。止まるときは下の例外に当たらなければ消す
  - 起動時の確認の後に起動を失敗させたときも、置いた生存報告を消す
  - 止められなかった claude の終了通知 (§7) を受けずに止まるときは、その worker の着手宣言を残す。orphan のために引き継いだ着手宣言 (§7) も、対応する orphan が最後の確認で生きていれば残す (引き継ぎの結果が分からない場合も含む。formats.md §12)。どちらかに当たれば自分の生存報告も残す。claude が作業を続けうるので、生存報告を途絶えさせ、他のマシンの loop には間隔の 3 倍を待ってから死を判定させる
  - 見直し条件 (停止時の受信状態) — §7 の停止判断と合わせて見直す
- **loop は自分では起き直さない** (ADR 0006)
  - 起動し直した loop は、外部 store と workspace から続きを拾う
- **停止は 2 段にする**
  - 1 回目の SIGINT / SIGTERM / SIGHUP
    - 新しい起動と再起動待ちをやめる
    - 走っている worker の終了を待って止まる (止められないときは §7 の終了通知に従う)
  - 2 回目: 走っている worker の process group を止め、`after_run` を撃ってから止まる (止められないときは §7 の終了通知に従う)
  - loop が死んでも claude は止まらず、orphan として残る (§7)。次に起動した loop は、orphan が終わるまでその workspace を残して起動せず、終われば、trigger に当たったままの作業対象を再び拾う
- **loop の画面が第一の観測点**
  - 見出し・`workers`・`要対処`・`ログ` のセクションに分けて描き直す
  - 見出しは loop の状態 (稼働中・停止待ち) と scope key と loop の binary の版、並列上限、次の tick の時刻、直近の tick の結果と error
  - 見出しに usage limit の使用率を出す。閉じている間は、理由と再開の時刻も出す
  - `workers` は claim の表 (作業対象・trigger・attempt・段階・経過・stream の最新の活動)。最新の活動は表の列で見るので、`ログ` には活動の行を出さない
  - `要対処` は人の手当てを待つもの (打ち切り・曖昧な CL・起動しない trigger・止められない worker (SIGKILL を送れず claude の終了通知をまだ受けていない claim。段階は unstopped)・orphan・読めない `rate_limit_event`)。無ければ出さない
  - stdout が端末のときだけ色を付ける。`status` も同じ描画を使う
- **別の端末からは `status` で見る**。loop が state dir に書き出す状態 file を読む
  - 状態 file は表示のためだけの痕跡で、loop は読み戻さない
- **permission posture は workflow 定義の起動引数が決める**
  - 雛形は `--permission-mode auto` を置き、仕事を終えた後も `-p` を終わらせない再入の tool (`ScheduleWakeup`・`CronCreate`・`CronList`・`CronDelete`・`Monitor`) を `--disallowedTools` で塞ぐ
    - background の Bash・subagent・`Workflow` も終わるまで `-p` を終わらせないが、`--disallowedTools` は名前で塞ぐので前景の呼び出しまで塞がる。列には入れず、background に残さず終えることを action で求める
  - permission 層を外すかどうかは利用者が決める
- **依存 CLI (置き場の CLI・claude・git) の path は CLI が自分でも解決する**。最小の PATH の shell (ssh 越しなど) から起動されても動くようにする
  - 解決するのは workflow 定義が撃つ CLI だけ。tracker の CLI は `tracker.kind` で決まる (`github` は gh、`gitlab` は glab、`jira` は acli)。`jira` では `cl.kind` の CLI (gh か glab) も撃つ。使わない置き場の CLI が無いことは、PATH を書き換える理由にしない
- **試運転**
  - 1 tick 分の読み直し・事前検査・trigger の評価までを通し、起動する直前で止めて、起動するはずの作業対象と trigger を示す
  - open な一覧は、起動時の確認で読んだものがあればそれを snapshot に使う (tick の「workflow 定義を読み直してから snapshot を作る」順の例外。snapshot のために一覧を読み直さないため)
  - state dir に何も書かない。coordination board を読みも書きもしない (§4)

- 見直し条件: `log.jsonl` の `error` が示す、生存報告の置き直しの結果を読まずに捨てた件数。1 件でもあれば、置き直しの結果を loop が受け取る規則を見直す

## 10. worker に渡すもの

- **user prompt は、当たった trigger の action を描画したもの**
  - 先頭に `/skill-name` を書けば、Claude Code が起動前に skill を展開する
  - 途中に書いた `/skill-name` は展開されず、呼ばれるかどうかは model 次第になる
- **共通 prompt は、workflow 定義の本文を描画し、`--append-system-prompt-file` で渡す**
  - Claude Code の既定の system prompt の後ろに足す。user prompt の先頭を skill の呼び出しのために空けておける
- **template の変数**: `issue` か `cl`・`trigger`・`attempt`・`workspace`
  - 未知の変数と未知の filter は、描画の失敗にする (SPEC §5.4)
  - 描画に失敗した attempt は、失敗として扱う
- **session id は CLI が発行して渡す**。log と状態 file の 1 行から、Claude Code の transcript へ一意に辿るため
- **dispatcher 本体は、worker の作業規約を持たない**
  - 作業規約は、各 project の workflow 定義の共通 prompt が持つ
  - 例: レビューの通し方・人への引き渡しの書き方・残タスクを起票するときの label・gh の撃ち方

- 見直し条件: 保存期間内の transcript を対象とした監査で、`log.jsonl` の `start.session_id` から対応する transcript を一意に特定できなかった件数。1 件でもあれば、session id の発行と worker への受け渡しを見直す

## 11. 配布と外部依存

- **CLI は Go の単一 binary**。`go install`・GitHub Releases・Homebrew tap `swat9013/tap` の cask の 3 経路で、macOS / Linux に配る (ADR 0003 / 0007)
  - tag の push で、GoReleaser が Releases の binary と tap の cask を同時に更新する
  - cask は `depends_on` を持たない。依存 (tracker の CLI (gh・glab・acli のどれか) / claude) の充足は README の「前提」と `doctor` が見る
  - binary は署名しないので、macOS では cask の `postflight_steps` が quarantine を外す (ADR 0007)
- **特定の plugin には依存しない**
  - action が呼ぶ skill と command は、利用者が入れた plugin・repo の `.claude/`・`~/.claude/` のどれに置いてもよい
  - 事前検査 (§8) は、この 3 か所の skill と command から先頭の `/名前` を探す。plugin は、user scope で入れたものと、この repo に project scope で入れたものを数える (local scope の plugin は commit しない settings で有効になり、worker の workspace では読まれない)
- **Claude Code の settings は CLI が書かない** (ADR 0004)。`doctor` は、worker が外部 store を操作するのに要りそうな entry を、役割 (tracker / CL host) ごとに、その役割を担う provider の CLI (gh・glab・acli) の綴りで表示する。`jira` の CL host の役割は `cl.kind` の provider が担う
- **`doctor` は、coordination board を指した project では、loop の起動時と同じく coordination board の remote を解いて読めるかを確かめる**。push は撃たない (何も書かない)
- **`doctor` は、利用者の約束に頼る宣言を警告する**
  - `cl.approved` に action を当てている (merge を worker に任せうる)
  - CL 側の trigger に、head branch の pattern・label・同じ repo の branch のどの絞り込みも無い (人の CL や fork の CL に worker を送りうる)

- 見直し条件: 同じ release tag・OS・アーキテクチャについて、GitHub Releases と Homebrew cask から導入した binary の `--version` の実行記録で、版または commit が一致しなかった件数。1 件でもあれば、release と tap 更新の結び付けを見直す

## 12. スコープ外

- **merge 後の deploy**
- **triage**: label を付けて作業対象を trigger に当てるのは人の領分
- **loop の監督** (boot 時の起動・落ちた loop の起こし直し): 人が同じコマンドで起動し直す (ADR 0006)
- **tracker 以外の起点** (定期実行・外部の webhook): SPEC §2.2 の「汎用の workflow engine にしない」に従う
- **SPEC §13.7 の HTTP API と dashboard**: 観測は loop の画面・状態 file・`status` で足りる
- **GitHub・GitLab・Jira 以外の tracker / CL host**: tracker の adapter を足す形で広げる (§13)。scope key の粒度は、issue 置き場の役割を担う provider が置き場から返す scope key の中で決める (§13・ADR 0021)
  - GitLab と GitHub は、issue 置き場と同じ場所を CL 置き場とする構成だけを扱う。issue 置き場と別の CL 置き場を宣言できるのは `tracker.kind: jira` のときだけ (`cl:`)
  - Jira は Jira Cloud の issue 置き場だけを扱う。Jira に CL 置き場は無いので、`cl:` で GitHub か GitLab の CL 置き場をかならず宣言する。project の CL 置き場はちょうど 1 つ (ADR 0015)
  - Jira Data Center / Server は扱わない (acli が Jira Cloud だけを扱う)
- **1 つの Jira project を複数の repo で分けて回す区分** (component・JQL・board): 1 つの Jira project は 1 本の loop と 1 つの実装 repo で回す。同じ project の 2 本目の loop は scope key の lock で止まる (§9)

- 見直し条件: 置かない (範囲外の機能に対する需要や取り込む効果は、現行の実行記録から測れない)

## 13. CLI の seam

CLI の中で、呼び出し側から中身を隠す部品と、差し替えの口 (seam) を置く位置。部品の中の分け方は実装に任せ、本節は部品の責務と seam の位置だけを持つ。**seam は、本番とテストで 2 つ以上の adapter を持つところにだけ置く**。

| 部品 | 呼び出し側 | 呼び出し側から隠すもの | adapter |
|---|---|---|---|
| issue 置き場の部品 | tick / 試運転 / 単発起動 (`run`) / `setup` / `doctor` | tracker の呼び方・応答の綴り・失敗の見分け方 | gh / glab / acli / テストの in-memory |
| CL 置き場の部品 | tick / 試運転 / 単発起動 (`run`) / `doctor` | CL host の呼び方・応答から CL の状態の語彙への写し方・失敗の見分け方 | gh / glab / テストの in-memory |
| 起動部 | tick / 単発起動 (`run`) | セッションの起動の形 (argv・process group・stream の読み方・停止・回収) | `claude -p` / テストの fake |
| hooks の実行 | tick / 単発起動 (`run`) | shell の撃ち方・timeout | (seam を置かない。テストは一時 dir で本物を撃つ) |
| coordination board の部品 (`coord.Board`) | tick / 単発起動 (`run`) | 着手宣言の持ち主 (自分・引き継いだもの・他の生きている loop・死んだ loop) と生死の判定 (間隔の 3 倍の規則・sha を最後に見た時刻)・自分の着手宣言の sha と乗っ取られたかの記憶・生存報告の置き直しと失敗の数え方・ref の名前と sha・push と削除の撃ち方 | `coord.Board` / 何もしない adapter (coordination board を指さない project) |
| ref の口 (`coord.Refs`) | `coord.Board` | remote の解き方・ref の綴り・git の撃ち方 (`ls-remote`・空の tree の commit の作り方・条件付きの push・削除・commit message の fetch と読み方)・負けの見分け方・commit message の形式と版 | git (`coord.Party`) / テストの in-memory (`coordtest.Memory`) |

- **issue 置き場の部品と CL 置き場の部品は、workflow 定義から組み立てて、正規化した作業対象と分類済みの失敗を返す** (ADR 0008)
  - 正規化は SPEC §4.1.1 の Issue を土台にする。CL は、CL の状態の語彙と絞り込みに要る field を持つ
  - 重い項目を読み足すか (§7 の手順 3) の判定は、部品を組み立てる provider が trigger から作って部品に渡す。部品は正規化した作業対象を判定に渡し、読み足すかの答えだけを使う (trigger の述語を部品の中で組み直さない)
  - adapter は、サービス固有の応答の形が部品の外へ漏れないよう、正規化した作業対象へ写す Anti-Corruption Layer にあたる。写すのは読むときだけで、写しを保存しない
  - issue と CL の紐づけは返さない (ADR 0009)
  - **issue 置き場の部品と CL 置き場の部品は、同時に呼ばれうる**。tick・試運転と、`cl:` の無い `doctor` が open な一覧を読むとき、種類ごとの一覧を並べて読む (§7 の手順 3) ので、issue の一覧と CL の一覧の読み出しが重なる。どちらの部品も、もう片方と並行に呼ばれても安全でなければならない。issue 置き場と CL 置き場が同じ provider (github・gitlab で `cl:` が無い) なら、両方の部品が 1 つの adapter の値と 1 つの Runner を共有するので、その adapter と Runner も並行に呼ばれる
  - 同じ置き場の部品が自分自身と同時に呼ばれることは無い。一覧は種類ごとに 1 回だけ読み、それ以外の呼び出し (作業対象 1 件の読み直し、起動時の置き場の確認、`cl:` のある `doctor` が issue の一覧と CL 置き場の確認を順に読むこと) は、loop の 1 本の流れか 1 つのコマンドの中で順に撃ち、一覧の読み出しと重ねない
  - 失敗は 認証 / 見えない / 読み切れない / rate limit に分けて返す (SPEC §11.4)
  - 一覧は読めたが、観測の結果を変えない補助の要求 (GitLab に conflict の計算し直しを求める、など) が落ちたときは、一覧とともに処理を続けられる失敗 (non-fatal) を返す。loop は一覧で tick を続け、その失敗を log.jsonl の `error` の行に残す (formats.md §3)
  - scope key は issue 置き場の役割を担う provider が、読んだ置き場 (Place) から返す。issue 置き場の部品を組まずに得られる (ADR 0021)。tracker ごとの粒度 (GitHub は owner と repo、GitLab は host と repo の path、Jira は site と project key) を provider の外に出さない
  - Jira の作業対象の番号は issue の key (`WIDGETS-123`) の数字の部分。scope key が project key を含むので、scope の中で一意になる (ADR 0010)。project key を改名したら scope key が変わるので、workflow 定義を書き換え、`<workspace root>/.scope-key` を消して loop を起動し直す
  - どの adapter で組み立てるかは、置き場の役割を担う provider が決める。issue 置き場の部品は `tracker.kind` の provider、CL 置き場の部品は CL 置き場の役割を担う provider (github・gitlab では `tracker.kind`、jira では `cl.kind`) が組み立てる
- **tracker の種類の知識は provider に閉じる**
  - provider はサービス (github / gitlab / jira) ごとに 1 つ持つ。役割 (tracker / CL host) ごとに、支えるもの (設定・述語・template 変数)・作業対象の呼び方 (`#` / `!` / key)・Claude Code の settings の entry を宣言し、置き場の読み方と部品の組み立てを持つ
  - 支えるかが同じ provider の他の宣言から決まるもの (`tracker.token` は CLI が読む環境変数の名前を持つか、`cl:` は CL 置き場の役割を持たないか) は、その宣言から導き、支えるものの一覧に重ねて書かない。支えない理由の文言は導けないので、支えない宣言に書く
  - workflow 定義の検査・`setup`・`doctor`・loop の組み立ては、種類で分岐せずに provider を引く。種類を足すときは provider を 1 つ足す
  - 宣言を書けるかは、その宣言が属する置き場の役割を担う provider の、その役割の宣言で決める。issue 側の述語と `tracker.*` は issue 置き場の provider が、CL 側の述語は CL 置き場の provider が決める。CL 置き場の provider は、github・gitlab では issue 置き場と同じ provider、jira では `cl:` の `kind` の provider。issue 置き場の provider が CL 置き場の役割を持たなければ `cl:` を必須にし、どの workflow 定義にも CL 置き場の provider がちょうど 1 つある (ADR 0015)
  - 支える宣言の無いものは支えないものとして扱い、名指しで失敗させる (§8)
  - provider の表は seam ではない。adapter を差し替える口ではなく、どの adapter を組むかを種類から引く表なので、テストの adapter を持たない
  - 部品が撃つ CLI (gh / glab / acli) の Runner は、provider に渡す `provider.Runtime.Runner` で差し替える seam にする。adapter は実物の CLI とテストの stub の 2 つ。provider の表を差し替えるのではなく、表が組む部品へ渡す Runner だけを差し替える
  - Runner は、issue 置き場の部品と CL 置き場の部品から並行に撃たれうる (上の「同時に呼ばれうる」)。テストの stub も、並行に撃たれても安全に作る (呼び出しの記録や応答の列を持つなら排他する)
- **起動部は、1 つの worker の起動・stream の読み取り・停止・回収を 1 つの部品に閉じる** (ADR 0005)
  - stream の event (起動・活動・終了) は中立の形で返す
  - 停止は process group ごと行い、上限時間か停止要求のどちらで止まったかを区別して返す
- **coordination board の部品 (`coord.Board`) は、着手宣言の持ち主と生死の判定を 1 か所に集め、push と削除まで撃って、何が起きたかを型を持つ値で返す**
  - loop から見えるのは作業対象 (`target.Ref`) と、その持ち主の判定だけにする。ref の名前と sha は部品の中に閉じる。log に載せる ref の名前 (§7 の突き合わせの error の行と、`dead_loop` の行の `refs`) だけは、起きたことの値に載せて返す
  - 持ち主は 4 つに分けて持つ: 自分の着手宣言 (置いた sha と、乗っ取られたかの印)・orphan のために引き継いだもの (結果の分からない引き継ぎを含む。§7)・他の生きている loop のもの・死んだ loop のもの。生死の判定 (§4。生存報告が「その報告に書かれた間隔の 3 倍」新しくならない、か、持ち主の生存報告が無い着手宣言が自分の間隔の 3 倍変わらない) の規則と、sha を最後に見た時刻も部品が持つ
  - 部品は時計を持たない。経過は、呼び出し側が渡す時計を、ref を読む前と読み終えた後の 2 回読んで数える。死の判定に使う時刻は読む前に取り、新しく見た sha を見た時刻は読み終えた後に取る。どちらの誤差も「生きている」側に倒れる: 判定の時刻を読み終えた後に取ると、判定する tick の読みの遅さ (知らない sha の commit message の fetch は上限時間まで掛かりうる) がそのまま経過に足され、sha を見た時刻を読む前に取ると、前の tick の読みの遅さの分だけ見た時刻が早くなり、どちらも生きている loop を早く死んだと判定する
  - 呼び順は呼び出し側 (tick の手順。§7) が決め、部品は呼ばれた順に従う。前の tick の orphan など、loop が持つ事実は method の引数で渡す
  - 部品は log を書かない。起きたこと (乗っ取られた・引き継いだ・消せなかった、など) を値で返し、行 (event 名・field・画面の文) は loop が書く。単発起動は同じ値から stderr の文を書く
  - 生存報告の置き直し (§9) と、続けて落ちた回数・捨てた結果の数も部品が持つ。loop と単発起動が同じ置き直しを使う
  - 単発起動も部品を通す。ref を 1 回しか読まないので、sha を見た時刻が 1 つしかなく、間隔の 3 倍が過ぎないため、死んだ loop を判定しない (§11)
  - coordination board を指さない project の loop には、何もしない adapter を渡す。誰も着手宣言を持たず、着手宣言の push は常に通り、掃除と生存報告は無い。loop が coordination board を指すかを見るのは Run の 1 か所 (nil の判定) だけで、その結果は、tick の外の再起動を待つか (§7) を決めるのにだけ使う
  - 単発起動と起動時の配線 (確認・最初の生存報告・Board を作ること) は、`coordination.remote` を書いたかで分岐する。書かなければ Board を作らず、何も呼ばない
- **ref の口 (`coord.Refs`) は、ref の一覧を、持ち主の loop 名・形式の版・間隔を読んだ形で返し、条件付きの push (無いときだけ作る・旧 sha を期待値に置き換える・sha を指しているときだけ消す) の結果を 勝った / 負けた / その他の失敗 に分けて返す**
  - 着手宣言を消す口と生存報告を消す口は分け、ref の名前を呼び出し側が組み立てて渡さない
  - git は workflow 定義のある clone を cwd にして撃つ。commit の作者と committer は部品が環境変数で渡し、利用者の git の設定 (`user.name` など) に頼らない
  - push はすべて `--no-verify --porcelain` で撃つ (§4)
  - git 自身の認証の prompt を出させない (`GIT_TERMINAL_PROMPT=0`)。loop は無人で回るので、prompt は答えられずに上限時間まで止まる。利用者が `core.sshCommand`・`GIT_SSH_COMMAND`・`GIT_SSH` のどれも設定していないときは、ssh の passphrase と host key の確認も出させない (`GIT_SSH_COMMAND="ssh -o BatchMode=yes"`)。どれかが設定されていれば何も足さず、利用者の設定を使う (利用者の ssh の設定を上書きしないため)。どちらの場合も、agent か鍵の設定で prompt なしに通るようにしておく
  - 本番の adapter は git、テストの adapter は ref と条件付きの更新だけを持つ in-memory。black-box テストは PATH の git の stub で、git に渡す引数を確かめる
  - 起動時の確認 (formats.md §12) と `doctor` は、remote を解いて読めるかを確かめるだけなので、この口を通さず git の `coord.Remote` を直に撃つ
- **trigger の評価は、正規化した作業対象だけを見る**。adapter の生の応答を覗かない (SPEC §11.2)

- 見直し条件: 置かない (provider を追加したときの変更範囲や、差し替えの口の適否は、コード差分で確認する判断であり、実行記録から測れない)
