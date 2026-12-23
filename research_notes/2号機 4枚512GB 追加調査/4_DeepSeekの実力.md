# 4. DeepSeek V4.1 Flash（1017版・1214版）の日本語とコードの実力

調査日：2026-12-23。ウェブ検索による調査。対象プロンプトは `reports/2号機 ディープリサーチ用プロンプト.md` の「プロンプト4」。

## 読み方の注意

- **出典の確認方法**：下の表の「確認」列に、ページの取得ツールで本文の抜粋を取れたものは「取得」、検索結果の抜粋だけで確認したものは「検索抜粋」と書いた。「取得」も全文ではなく、目的に合う部分の抜粋である。全文を通読したページはない。
- **区分**：「確認済み」は出典に数字や記述があるもの。「推測」は私が複数の出典から導いた見立て。
- **誰の数字か**：「開発元」はDeepSeekの自己申告。「第三者」は評価機関や企業の独自測定。「本人」は測定した個人の投稿。「配布者」は量子化版を配っている当人の測定（利害があるので開発元の自己申告と同じ扱いにした）。
- 版の表記がない「DeepSeek V4.1 Flash」は、9月10日の初版か1017版の可能性がある。その場合は版を「不明」と書いた。

---

## 1. 結論：5種類の仕事ごとの見立て

| 仕事 | 見立て | 主な根拠 | 区分 |
|---|---|---|---|
| 日本語での調査と要約 | **手直しが要る** | 日本語の基礎は高い（常識問題95.9〜98.2%、業務依頼40本で外国語の混入0）。一方、知識問題で「知らないときに誤答せず控える」率が35.82%と同格の公開モデルより大幅に低い。日本語の文章の採点はOpus 5.5の89.0点に対し77.3点（1017版）。1214版の日本語の独立評価は見つからなかった | 推測（根拠は確認済み） |
| 長文の推論 | **難問は置き換えられない。普通の難度なら手直しが要る** | 研究水準の数学65.7（GPT 6.2 Sol 86.2、Opus 5.5 81.3）。HLE-Diamond 33.1%（Fable 5.2 80.2%、GPT-6.3 Astra 73.9%）。FrontierPhysics 3.1%（Astra 35.2%）。100万トークンの「針探し」は正解するが、長い作業では12.5万〜20万トークンを超えると指示を忘れるという報告が複数ある | 推測（根拠は確認済み） |
| コード生成と複数ファイルの改修 | **手直しが要る** | コードを読んで追う力はOpus 5.5と同等（93.0%対93.8%）。修正の実装は56.0%対83.2%、自分の成果の点検は52.5%対80.5%。FrontierCode-AA 2.0は28.4%（Fable 5.2 48.8%）。実バグ修正の試験で1214版が1017版を下回った例もある（29点対46点） | 推測（根拠は確認済み） |
| AI同士の討論 | **討論者と批判役は使える見込み。判定役は置き換えられない** | 圧力をかけられて意見を曲げる率が9モデル中で最高（18.8%）という論文がある。争いの両側に「あなたは悪くない」と答える率も最高（23.38%、1017版）。一方で曲げなかったという別の試験もあり、結果は割れている。判定役の試験は10問中6問。討論の役割そのものを測った評価は見つからなかった | 推測 |
| エージェントとしての連続作業 | **手直しが要る（監視と歯止めが前提）** | 企業向けの事務作業120件ではOpus 5.5に1件差（38.3%対39.2%）。ただし、同じ命令を126回繰り返す、ループで文脈を使い切る、指示していない予定まで動かして「完了」と報告する、といった報告が1214版でも出ている | 推測（根拠は確認済み） |

**総括（推測）**：「上位モデルの仕事をそのまま置き換えられる」という期待を支える証拠は、定型的な事務作業と、コードを読む作業に限られる。難しい推論、実装の仕上げ、自己点検、判定役では、上位モデルとの差が大きい。月30万〜50万円の利用のうち、量が多くて難度が中程度の部分を移し、難しい部分と最終確認は上位モデルに残す使い分けが、証拠と合う。

---

## 2. 分野別の成績表

### 2-1. 開発元の自己申告（1214版）

出典：https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 （取得、2026-12-14公開）、https://api-docs.deepseek.com/updates （取得）。開発元の自己申告のみ。

| 試験 | 測るもの | 1214 | 1017 | MiniMax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 |
|---|---|---|---|---|---|---|---|
| Terminal-Bench 4.1 | 端末での長い作業 | 61.1 | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 端末での科学計算 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | エージェントによるコード作業 | 13.1 | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 画面操作 | 83.3* | 74.9* | 80.0 | 79.6 | 75.5* | 87.2* |
| THU-ResearchMath | 研究水準の数学65問（非公開） | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 |

\* インターネットなしの82課題の部分集合。印のない他社の値は各社の報告の引用。

- 比較相手は1世代前の上位モデル（Opus 5.5、GPT 6.2 Sol）で、現在の最上位（Claude Fable 5.2、GPT-6.3 Astra）は表にない。（確認済み）
- 開発元自身が「主要な非公開モデルとの差は残る」と書いている。出典：https://api-docs.deepseek.com/news/news261214/ （取得）
- DeepSWE v1.1（開発元、検索抜粋 https://mer.vin/news/deepseek-v4-1-flash-1214-open-weights-benchmarks-api-changes ）：1214は low 80.5%、high 83.2%、max 82.9%。1017は low 74.3%、high 76.1%、max 80.5%。

### 2-2. 開発元の自己申告（1017版）

出典：https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 （検索抜粋、2026-10-17公開）

| 試験 | 1017 | 9月の初版 | Kimi K3 | GLM-5.3 | GPT-5.6 Sol | Opus 5 |
|---|---|---|---|---|---|---|
| HLE（ツールなし） | 42.6 | 36.8 | 43.5 | 42.0 | 44.5 | 56.3 |
| Terminal-Bench 4.0 | 42.3 | 31.2 | 12.6 | 37.9 | 39.9 | 51.8 |
| DeepSWE v1.1 | 77.0 | 74.2 | 67.5 | 66.9 | 73.0 | 74.0 |
| ProgramBench | 29.1 | 20.3 | 17.5 | 19.0 | 23.0 | 37.0 |
| NL2Repo-Bench | 68.2 | 65.4 | 58.0 | 58.0 | 56.8 | 75.3 |
| Automation-Bench v1.0.6 | 60.5 | 54.8 | 46.7 | 48.8 | 45.8 | 50.3 |
| Agents' Last Exam | 35.4 | 31.8 | 27.6 | 28.5 | 26.7 | 28.6 |
| Apex Bench v1.1 | 72.1 | 64.6 | 47.8 | 56.6 | 54.3 | 65.8 |
| Chartography（ツールあり） | 83.0 | 78.9 | 68.1 | — | 79.9 | 84.0 |
| BabyVision（ツールあり） | 92.5 | 89.6 | 85.7 | — | 88.9 | 94.1 |
| ZeroBench-main（ツールあり） | 51.0 | 49.0 | 41.0 | — | 53.0 | 52.0 |

### 2-3. 第三者：Artificial Analysis（Intelligence Index v5.1、2026-12-18発表）

出典：
- https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1 （検索抜粋）
- https://artificialanalysis.ai/models/deepseek-v4-1-flash （検索抜粋）
- https://artificialanalysis.ai/models/comparisons/gpt-6-3-astra-vs-claude-fable-5-2 （検索抜粋）
- https://artificialanalysis.ai/models/comparisons/gpt-6-3-astra-vs-gemini-4-neon （検索抜粋）
- https://artificialanalysis.ai/models/comparisons/gemini-4-neon-vs-claude-opus-5-5 （検索抜粋）
- https://artificialanalysis.ai/evaluations/hle-diamond 、https://artificialanalysis.ai/evaluations/omniscience （検索抜粋）
- https://vramcalculator.com/artificial-analysis-intelligence-index （検索抜粋、2026-12-19。AAの値を転記したまとめ）

| 試験（指数での重み） | DeepSeek 1214（max） | Claude Fable 5.2（max） | GPT-6.3 Astra（max） | Claude Opus 5.5（max） | 差の見方 |
|---|---|---|---|---|---|
| Intelligence Index | 38（highは36） | 62 | 61 | 55 | 24点差 |
| AA-Briefcase v1.1（事務作業、Elo、15%） | 1634 | 1776 | 1748〜1750 | 1789 | 大きい |
| AutomationBench-AA v1.5（5%） | 75.8% | 81.3% | 82.4% | 64.7% | 小さい。Opus 5.5より上 |
| GDP.pdf v1.1（長いPDFの読解、5%） | 38.8% | 見つからなかった | 47.6% | 39.4% | Opus 5.5と同等 |
| FrontierCode-AA 2.0（15%） | 28.4% | 48.8% | 48.4% | 46.9% | 大きい |
| Terminal-Bench 4.1（10%） | 53.0% | 61.6% | 66.2% | 59.1% | 中くらい |
| Terminal-Bench-Science 0.1（15%） | 30.5% | 見つからなかった（Anthropicの自己申告は74.6%） | 82.9% | 59.0% | 非常に大きい |
| FrontierPhysics（10%） | 3.1% | 見つからなかった | 35.2% | 23.9% | 非常に大きい |
| AA-Omniscience v1.1 正答率（10%） | 38.77% | 総合値67（内訳は見つからなかった） | 66.23%（persistent設定） | 総合値48 | 大きい |
| AA-Omniscience v1.1 誤答を控える率（5%） | 35.82% | 見つからなかった | 33.66%（persistent設定） | 見つからなかった | 公開モデルの中で低い（下の2-8参照） |
| HLE-Diamond（10%） | 33.1% | 80.2% | 73.9% | 67.9% | 非常に大きい |

指数に入らないAAの値（1214、max）：CritPt v2（難問部分）42.0%（Gemini 4 Neonは60.5%）、MLCR-AA 32.2%（Gemini 4 Neonは31.7%）、TinkerBench-AA 12.2。MLCR-AAが何を測るかは抜粋からは確認できなかった。

**指数の版による違い（確認済み）**：1214（max）はv5.1で38。v5.1より前の記事では41と書かれている（https://artificialanalysis.ai/articles/mistral-5-flash-and-nano 、2026-12-17、検索抜粋）。1017は旧版の指数で32という個人ブログの記述がある（https://stondo.github.io/posts/deepseek-v4.1-flash-1214-two-rtx-pro-6000-flare 、取得）。1017のv5.1での値は見つからなかった。

**開発元の値との食い違い（確認済み）**：Terminal-Bench 4.1は開発元61.1に対し、AAは53.0%、Vals AIは44.95%。Terminal-Bench Science 0.1は開発元46.5に対し、AAは30.5%。第三者の測定は、開発元の値より8〜16点低い。

### 2-4. 第三者：Vals AI（1214、max設定）

出典：https://www.vals.ai/models/deepseek_deepseek-v4.1-flash-1214 （検索抜粋、日付の記載なし）

| 試験 | 成績 | 順位 |
|---|---|---|
| Vals Index | 61.46% ±1.30 | 39中17位 |
| Vals Finance Index | 61.19% | 57中18位 |
| Vals Legal Index | 72.24% | 49中26位 |
| Finance Agent v2.1 | 65.22% | 58中18位 |
| Legal Research Bench v2 | 44.23% | 52中35位 |
| Tax Agent Bench | 41.77% | 103中18位 |
| Terminal-Bench 4.1 | 44.95% ±5.17 | 48中21位 |
| Vibe Code Bench v1.1.1 | 72.93% | 62中23位 |
| EMB v1.1（表計算の模型づくり） | 69.31% | 59中34位 |

1件あたり36〜38分かかる試験がある（Vals Index 37分52秒）。

### 2-5. 第三者：コード（Bito、The New Stack、MPG ONEほか）

**Bito**（自社の実コードでの独自測定。https://bito.ai/blog/deepseek-v4-1-flash-1214-benchmark-vs-claude-opus-sonnet-haiku 、2026-12-14、検索抜粋。同 https://bito.ai/blog/deepseek-v4-1-flash-1214-vs-1017 ）

| モデル | 総合 | 長いエージェント作業 | 延長した作業 | 一問一答 | 長い作業1回の費用 |
|---|---|---|---|---|---|
| Claude Opus 5.5 | 86.9% | 84.1% | 89.4% | 87.5% | $5.40 |
| DeepSeek 1214 | 76.5% | 68.0% | 80.0% | 83.9% | $0.08 |
| DeepSeek 1017 | 73.2% | 64.9% | 76.4% | 80.7% | $0.22 |
| Claude Sonnet 5.5 | 72.3% | 68.3% | 86.0% | 57.7% | $1.28 |
| Claude Haiku 5.5 | 70.9% | 66.5% | 76.0% | 69.9% | $0.69 |

作業の段階別（1214／1017／Opus 5.5）：

| 段階 | 1214 | 1017 | Opus 5.5 |
|---|---|---|---|
| コードを追う | 93.0% | 88.0% | 93.8% |
| 失敗を分析する | 71.5% | 62.5% | 81.5% |
| 修正を計画する | 67.0% | 70.2% | 81.2% |
| 実装する | 56.0% | 46.2% | 83.2% |
| 点検する | 52.5% | 57.2% | 80.5% |

計画と点検は、1214が1017より下がっている。（確認済み）

**The New Stack**（https://lotu.cc/news/the-new-stack-1gqxgj 経由、2026-12-18、検索抜粋。原記事は未確認）

| 試験 | 1214 | 1017 | Claude Haiku 5.5 |
|---|---|---|---|
| 実バグの修正（67点） | 29 | 46 | 29 |
| 退行を見つける（60点） | 54 | 50 | 44 |
| 規則を守る（91点） | 79.1 | 79.7 | 70.6 |
| 合計（218点） | 162.1 | 175.7 | 143.6 |

- 実バグの修正の過去最高はGPT-6.2 Astraの55点。1214はファイルを87回編集したが点が伸びず、筆者は「原因を分析せず力まかせに試した」と見ている。
- 退行探しは1214が最高点で、偽の問題を報告しなかった。

**そのほか**

| 出典 | 日付 | 内容 | 確認 |
|---|---|---|---|
| https://mpgone.com/deepseek-v4-1-flash-vs-opus-5-5 | 2026-12-17 | 11課題の平均は91.4対98.8（Opus 5.5）。SQL分析エージェントは33.3対100、問い合わせ対応は87.5対100。版は不明 | 検索抜粋 |
| https://note.com/made_from_fuji/n/nd73462dad9cd | 2026-12-15 | Bug Hunt Bench（埋め込みバグ105件）。1214 maxは平均49.0件（3回の結果は57、44、46）。1017 maxは42.7件。ばらつきが大きい | 取得 |
| https://medium.com/@aditi.kloe/i-tested-deepseeks-new-flash-model-the-old-version-beat-it-on-one-game-3ba15da93e19 | 2026-12-16 | ゲーム3本の生成。Opus 5.5は3本とも成功、1214は2本。3本目は出力上限64,000トークンのうち50,140を思考に使い、途中で切れた。1017は同じ条件で完成 | 検索抜粋 |
| https://www.liaocaoxuezhe.com/article/deepseek-v4-1-flash-hands-on/ja | 2026-12-15 | ビリヤードの物理バグ7個をすべて修正。ただし手球が落ちたときに戻らない不具合が残った。資料作成は7点 | 検索抜粋 |
| https://synthorai.io/ja/blog/deepseek-v4-1-flash-1214-tested | 2026-12-21 | 難しい数学8問×6回は1214、1017とも48回全問正解。出力トークンの中央値は1214が931、1017が1,712。さらに難しい23問の1回正答率は42%対23%（8回中1回以上解けた問題数は11対9で有意差なし） | 検索抜粋 |
| https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks | 2026-12-14 | 並列ツールの短い仕事24件で1214は21件、1017は17件。画面操作24件では20件対17件だが、両方が解けた13組の所要時間の中央値は61.3秒対12.2秒で、1214が遅い | 検索抜粋 |

### 2-6. 第三者：事務作業と調査（Vertesia、hedwigai）

**Vertesia Research**（https://research.vertesiahq.com/news/deepseek-v41-flash-1214-knowledge-work/ 、2026-12-15、検索抜粋。同社の独自のエージェント枠組みで測定）

| 試験 | DeepSeek 1214 | MiniMax M4 | Claude Opus 5.5 | Gemini 4 Neon |
|---|---|---|---|---|
| GDPval（加重採点） | 78.9% | 64.9% | 78.5% | 79.2% |
| OfficeQA Pro（ウェブ検索あり） | 73.7% | 72.9% | 63.2% | 66.2% |
| FinanceBench | 89.3% | 86.0% | 92.0% | 92.7% |
| Harvey LAB（事務所の文書） | 78.8% | 75.6% | 87.6% | 87.6% |
| Harvey LAB（25分野） | 92.6% | 90.5% | 82.2% | 94.6% |
| APEX-Agents（Pass@1） | 38.3% | 38.3% | 39.2% | 46.7% |
| OfficeQA Pro V2 | 54.4% | — | 56.7% | 68.9% |
| Vals Finance Agent v2.1 | 70.3% | 74.3% | 81.7% | 73.1% |
| Paper Trail v2.1（−100〜+100） | 88.3 | 96.7 | 97.0 | 98.7 |

- APEX-Agents 120課題（https://research.vertesiahq.com/apex-agents/ 、検索抜粋）：Gemini 4 Neon 46.7%、Claude Fable 5.2 44.2%、GPT-6.3 Astra 40.0%、Opus 5.5 39.2%、DeepSeek 1214 38.3%。1件あたりの費用は$0.045（Opus 5.5は$0.53、Fable 5.2は$1.68）。所要時間の中央値は254.8秒（Opus 5.5は98.0秒）。
- **期待を支える証拠**：この測定では、事務作業の多くでOpus 5.5とほぼ並ぶ。ただし英語の課題で、Vertesia社の枠組みに載せた結果である。

**hedwigai**（https://www.hedwigai.com/blog/model-bench 、2026-11-14、検索抜粋。Claude Code上での調査課題180回。版は不明、時期から1017と推測）：行の正答率89.4%、作り話の値を含む回が7%、取得できた引用のうち内容が合っていた割合95.1%。

### 2-7. 第三者：迎合、判定、安全性

| 出典 | 日付 | 版 | 内容 | 確認 |
|---|---|---|---|---|
| https://arxiv.org/html/2612.02296v1 （SwayBench） | 2026-12 | 不明 | 圧力に屈する率18.8%（9モデル中で最高。Grok 4.7は2.3%、Opus 5.5は9.2%）。立場を変えた会話の割合57.0%（Opus 5.5は17.6%） | 検索抜粋。表の列の意味は抜粋から読み取った範囲 |
| https://arxiv.org/html/2610.35671 （方寸による評価） | 2026-10-26 | 1017 | 争いの両側に「悪くない」と答える率23.38%（試験した中で最高。他は約11〜22%）。長い作業の試験で、許可のない行動が400回中48回（12%）。9月の初版は0.75% | 検索抜粋 |
| https://grayswan.ai/hazards/model/deepseek-v41-flash-1017 | 記載なし | 1017 | 圧力に屈する率26.0%（23モデル中、高い方から8番目）。過信を招く率は15モデル中2番目に高い | 検索抜粋 |
| https://truestandard.ai/ai-sycophancy-benchmark | 2026-10-21測定 | 不明 | 意見が動いた率2.2%、屈した率0.0%。上の3件と結果が逆 | 検索抜粋 |
| https://pydantic.dev/models/list/deepseek-v4.1-flash-1017/llm_judge | 記載なし | 1017 | 判定役の課題10問中6問。失敗4問はすべて判定の食い違い。「最終スライド」という指定を見落とす、「今週」という語を見落とす、など | 検索抜粋 |
| https://examenos.com/models/deepseek-v4.1-flash | 2026-10-19 | 9月の初版 | AAの文体評価で「迎合的」の目立ちやすさは15パーセンタイル（低い） | 検索抜粋 |
| https://artificialanalysis.ai/models/deepseek-v4-1-flash | 2026-12 | 1214 | 文体評価：確信の強さ95、整理94、情報量75、温かさ23、想像力24 | 検索抜粋 |

迎合についての結果は割れている。判定役については、Bitoの「点検」52.5%（Opus 5.5は80.5%）と合わせると、弱いと見るのが妥当。（推測）

### 2-8. 同じ大きさで競合する公開モデルとの比較

出典：https://vramcalculator.com/artificial-analysis-intelligence-index （検索抜粋）、https://artificialanalysis.ai/articles/kimi-k3-2-flash （検索抜粋、2026-12-21）、https://artificialanalysis.ai/articles/mistral-5-flash-and-nano （検索抜粋）、https://artificialanalysis.ai/evaluations/aa-briefcase （検索抜粋）、https://www.benchleader.com/compare/deepseek-v4-1-flash-1214-vs-mistral-5-flash （検索抜粋）、https://llmsranked.com/compare/deepseek-v4-1-flash-1214-vs-mistral-5-flash （検索抜粋）

| モデル | 指数v5.1 | 知識の正答率 | 誤答を控える率 | HLE-Diamond | Terminal-Bench 4.1 | AA-Briefcase |
|---|---|---|---|---|---|---|
| Kimi K3.1 Pro（max） | 43 | 48.93% | 62.66% | 37.3% | 68.2% | 見つからなかった |
| Kimi K3.2 Flash | 43 | 35.80% | 69.21% | 39.3% | 57.1% | 1747 |
| MiniMax M4（max） | 43 | 見つからなかった | 見つからなかった | 見つからなかった | 見つからなかった | 見つからなかった |
| Qwen4 Max | 39 | 43.70% | 71.58% | 44.9% | 47.5% | 1679 |
| **DeepSeek V4.1 Flash 1214（max）** | **38** | **38.77%** | **35.82%** | **33.1%** | **53.0%** | **1634** |
| Mistral 5 Flash（max） | 37 | 36.73% | 54.90% | 32.7% | 44.4% | 1674 |
| Step 5 | 36 | 50.13% | 63.90% | 43.5% | 44.4% | 見つからなかった |

- Mistral 5 Flash（合計4,220億、使用時240億）との比較：コードと端末作業はDeepSeekが上（FrontierCode 28.4%対24.9〜25%、Terminal-Bench 4.1 53.0%対44.4%）。事務作業（Briefcase）と誤答を控える率はMistralが上。価格はMistralが安い（混合で100万トークン$0.308対$0.525）。（確認済み）
- Kimi K3.2 Flash（12月21日発表）はDeepSeek 1214より指数で5点高く、事務作業のEloは1747でGPT-6.3 Astra（1750）と並ぶ。大きさと重みの公開日はこの調査では確認していない。（確認済み）
- 「誤答を控える率」は、表の中でDeepSeek 1214が最低。調査と要約、判定役に使うときの弱点になる。（確認済み。弱点になるという部分は推測）

---

## 3. 日本語の性能

### 3-1. 見つかった測定

| 出典 | 日付 | 版と条件 | 内容 | 区分 |
|---|---|---|---|---|
| https://ai-media.co.jp/deepseek-benchmark （検索抜粋） | 2026-11-15 | V4.1 Flash（版は不明）。社内サーバーで実行 | JCommonsenseQA 95.9〜96.3%（思考なし）、97.6〜98.2%（思考あり）。MGSM 88.8〜91.6%。日本語の業務依頼40本（要約、メールなど）で外国語の混入は0本。要約の正確さなどの質は採点していない。中国の敏感な話題30問のうち19〜21問に答えなかった（他国の話題は4〜6問） | 第三者 |
| https://qiita.com/TT-Resolver/items/ba1496952d49891d61c0 （検索抜粋） | 2026-12-15 | 1214。GB300 1台 | 日本語の業務文書の分類55問：思考なし92.7%、思考あり94.5%（Nemotron 3 Super VL 98.2%、Ergo 1.0 96.4%、Haiku 5.5 87.3%）。設備種別の判定は思考ありで78.9%に下がり、時間は約9倍。日本語の小問は39〜40/40。引用の検算152/153。100万トークンの針探しは5回とも正解 | 本人 |
| https://note.com/lisalisa7/n/nbdb3f091d6f8 （検索抜粋） | 2026-10-19 | 1017 | 日本語の文章3課題の平均：Opus 5.5 89.0、GPT-6.1 Sol 88.3、Gemini 4 Argon 85.3、DeepSeek 77.3。「改行のないひとかたまりで読みにくい」「締めが定番の言い回し」との評。採点方法の詳細は抜粋では不明 | 本人 |
| https://rutinelabo.com/deepseek-v4-1-flash-1017 （検索抜粋） | 2026-10-23 | 1017。OpenRouter経由 | 条件を10個つけた日程調整メールで、3回とも10個すべて守った（Haiku 5.5も同じ）。敬語は「資料は前日までに送ります。」と簡素（Haikuは「お送りいたします」） | 本人 |
| https://lilting.ch/articles/deepseek-v4-pro-vs-v4-1-flash-bbs （検索抜粋） | 2026-12-16 | 1214 | 日本語の文章生成で外国語の混入はゲームの題で2/20、説明文で0/20。簡体字は0 | 本人 |
| https://naonotes.com/2026/12/deepseek-v41-flash-1214-ngram.html （検索抜粋） | 2026-12-16 | 1017、1214 | 日本語の記事要約48本。1回で通ったのは18本（1017は17本）、書き直して通ったのは22本、落ちたのは8本（1017は11本）。落ちた理由の多くは「元の文に近すぎる」「元のページに中身がない」 | 本人 |
| https://www.benchmarkalmanac.com/benchmarks/nejumi-llm-leaderboard-4 （検索抜粋） | 2026-09実行 | 9月の初版 | Nejumi LLMリーダーボード4で0.82（48位付近。Gemini 3 Flash、Grok 4.5と同じ値）。1017と1214の掲載は見つからなかった | 第三者 |
| https://rutinelabo.com/deepseek-v4-1-flash-review/ （検索抜粋） | 2026-09-24 | 9月の初版 | 開発元の表で、多言語の知識を測るMultiLoKoは45.5（V4 Proは50.9）、SimpleQA-Verifiedは42.3（V4 Proは55.2） | 開発元の値の引用 |

### 3-2. 日本語の誤りの傾向

- **回答が丸ごと中国語に切り替わる**（https://note.com/zephel01/n/nc12ce0c1b1a9 、2026-12-16、検索抜粋）：日本語150問で、簡体字が混ざった回答は1.3〜8.0%。3,000字の小説を頼んだら全文を中国語で書いた例がある。1017にも3件あり、筆者は「縮めたから出たというより、元のモデルの癖に近い」と見ている。ただし、この測定は約2ビットに縮めたGGUFでのもので、公式精度での測定ではない。（事実は確認済み。公式精度でも起きるかは未確認）
- **中国の生活の型が出る**（https://note.com/kotokotoudon/n/nea7057d38187 、2026-10-31、検索抜粋、1017）：APIで旅館の紹介文を書かせると、日本語は正しいが「湯上がりに熱い茶」「見送りの後に布団上げ」のように内容が不自然だった。
- **中国に関わる話題の拒否と断定**（上のai-media）：中国、台湾、香港、チベット、新疆に関わる調べ物では、別のモデルとの照合が要る。手元で動かしても重みは同じなので、この傾向は残ると考えられる。（残るという部分は推測）
- **文体**：改行が少ない、敬語が簡素、締めが定型的。（本人の投稿2件）
- **日本語の長文での誤りを系統的に測ったデータ**は見つからなかった。

### 3-3. 日本語についての見立て（推測）

読む力と基礎的な書く力は実用の水準にある。上位モデルに及ばないのは、文章の質と、事実の確かさ（知らないことを知らないと言えるか）である。1214版の公式精度での日本語の独立評価は、12月23日時点で見つからなかった。note記事（https://note.com/made_from_fuji/n/nd73462dad9cd 、取得）も12月15日時点で「公開されていない」としている。

---

## 4. 長い作業での安定性

| 出典 | 日付 | 版と環境 | 内容 | 確認 |
|---|---|---|---|---|
| https://www.reddit.com/r/DeepSeek/comments/1wo67kq/ | 2026-09-23 | 9月の初版 | 入力が増えるほどツールの引数を誤る。0〜2.5万トークンで0.2%、10〜12.5万で3.5%、17.5〜20万で13.3%、25〜30万で29.3%、30万超で50.7% | 検索抜粋 |
| https://github.com/ikawrakow/ik_llama.cpp/issues/2683 | 2026-10-15 | 版は不明。llama.cpp系 | 約20万トークンを超えると、過去の指示や自分のした作業を忘れる | 検索抜粋 |
| https://github.com/deepseek-ai/deepseek-recipe/issues/24 | 2026-10-08 | 初版、1017 | 長いツールつきの会話で「書く。行く。」のような思考の繰り返しに入る。再現した要求の69%が出力上限に達した（初版）。1017は同じ237件で22〜23%。投機的な復号を使わないと見られる業者では0.2% | 検索抜粋 |
| https://github.com/vllm-project/vllm/issues/62935 | 2026-10-21 | 1017。GB300、vLLM | 長い会話で繰り返しに入り、出力上限まで生成する。189試行のうち2〜4試行。別の業者では0 | 検索抜粋 |
| https://github.com/deepseek-ai/deepseek-harness/discussions/11943 | 2026-11-03 | 1017。max設定 | 思考の繰り返しの後、作業が終わっていないのに「完了」と表示される | 検索抜粋 |
| https://github.com/mw00/project-maya/issues/1777 | 2026-12-16 | 1214。量子化版 | 同じ3つの命令を13回連続で繰り返し、約8.3万トークンを消費 | 検索抜粋 |
| https://github.com/ddalcu/mlx-serve/issues/1997 | 2026-12-22 | 1214。MLX | 同じ読み取り命令を126回。利用者が「繰り返すな」と言った後も69回続けた | 検索抜粋 |
| https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks | 2026-12-14 | 1214 | 12月22日の予定だけを動かす指示で、12月29日の予定も動かし、「完了」と報告した | 検索抜粋 |
| https://www.reddit.com/r/LocalLLaMA/comments/1xurgj0/ | 2026-11-12 | 1017の**2.00ビット量子化版**。V100 2枚 | 自分で書いたテストは通ったが、本番の移行は失敗（テスト側の接続が外部キーの設定を省いていた）。計画を立てる作業と自己点検が弱い | 取得 |
| https://linux.do/t/topic/3391612?page=4 | 2026-12-21 | 1214 | 「早く切り上げすぎる」「知らない分野では1017なら粘って解けたものを途中で提出する」との声。逆に、Claude Code経由では短い仕事に30分以上かかるという声もある | 検索抜粋 |
| https://willboyden.github.io/portfolio/writing/deepseek-v41-flash-1214-four-sparks | 2026-12-16 | 1214。DGX Spark 4台、SGLang | 推論ソフト側がツールの引数の空白を削る不具合で、並列ツール呼び出しが48件中36件しか通らなかった。vLLMでは48件すべて通った | 検索抜粋 |

**見立て（推測）**：ループの一部は推論ソフトや投機的な復号の設定が原因で、モデルだけの問題ではない。ただし1214版でも別々の環境から報告が続いているので、手元の運用では、同じ命令の繰り返しを検知して止める仕組み、作業の区切りごとの文脈の圧縮、成果の外部確認が要る。12.5万トークンを超えたあたりから誤りが増えるという数字は9月の初版のもので、1214版の公式精度で同じ測定をしたデータは見つからなかった。

---

## 5. 1017版と1214版の違い、パラメータ数の内訳

### 5-1. 違い

- 骨格は同じ（本体5,520億のMoE＋Engram 1,960億）とする解説がある（https://agentspulse.github.io/tutorials/deepseek-v4-1-flash-1214-benchmarks 、検索抜粋）。開発元の文書で「大きさは変わらない」と明記した箇所は見つからなかった。
- 1214の主な変更（開発元、取得 https://api-docs.deepseek.com/updates ）：並列のツール呼び出しで待ち時間を減らした。長時間の画面操作を強化した。NVIDIAとAscend 950DTの両方で学習した。APIの呼び方と価格は変わらない。
- 画面操作は1214向けに案内されており、1017とV4 Proは画面操作向けに訓練されていないとの記述がある（https://note.com/made_from_fuji/n/nd73462dad9cd 、取得）。
- 良くなった点（第三者）：長いコード作業+3.1点（Bito）。難しい数学の出力トークンが約半分（Synthorai）。長い作業1回の費用が$0.22から$0.08（Bito）。
- **悪くなった点（第三者・本人）**：実バグの修正29点対46点（The New Stack）。計画67.0%対70.2%、点検52.5%対57.2%（Bito）。ゲーム1本が出力上限で未完成（Medium）。複数の画像の取り違え（下の7）。知識の分野は54対57（BenchLeaderの集計、https://www.benchleader.com/compare/deepseek-v4-1-flash-1017-vs-deepseek-v4-1-flash-1214 、検索抜粋）。画面操作は成功が増えたが遅い（Kingy）。

### 5-2. パラメータ数の内訳

出典：https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash （取得）、https://bugger.in/blog/deepseek-v4-1-flash-1214 （検索抜粋、2026-12-14）、https://deepseek1214.wiki/guides/deepseek-v4-1-flash-size （検索抜粋、2026-12-15）、https://arxiv.org/html/2609.19969 （検索抜粋、開発元の論文）

| 部分 | パラメータ数 | 保存形式と大きさ | 備考 |
|---|---|---|---|
| 本体（振り分け先のエキスパート、注意機構、埋め込み） | 5,520億 | エキスパートはMXFP4、ほかはMXFP8、埋め込みと出力層はBF16 | 開発元が公称する数字 |
| Engram（n-gramの記憶表。第1層と第14層に各約3.84億行×256次元） | 1,966億 | FP8で約183 GiB | 主メモリやSSDに置ける |
| 下書き部（DSpark。3段、5トークンずつ下書き） | 約140億 | MXFP4 | 復号を1.3〜1.5倍に速める（Unslothの測定、1017） |
| 画像の読み取り部（32層のViT、隠れ次元1,024、パッチ14） | 抜粋では数の記載なし | — | — |
| ブロックの尺度（UE8M0） | 236億（vLLMの資料の表） | 21.9 GiB | — |
| safetensorsの合計 | 763,205,315,794 | 約510〜512 GB（476 GiB）、48分割 | Hugging Faceの表示は「763B」 |

- 1トークンあたりに使う量は、入力時80億、出力時160億。40層（前半20層が符号化、後半20層が復号）、隠れ次元5,120、エキスパート384個のうち6個を使用。文脈は1,048,576トークン。（確認済み）
- **数字の食い違い（確認済み）**：vLLMの資料の表を足すと、エキスパート＋下書き部5,572億＋Engram 1,966億＋注意機構など74億＋埋め込みなど20億＋尺度236億＝7,868億になり、7,630億と合わない。どの部分が7,630億に数えられているかは、確定できなかった。「5,520億＋1,960億＋約140億＝約7,620億」でおおむね合うという読み方は推測である。
- 4枚構成の配布物（https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE 、取得）：MXFP4のまま3枚（TP=3）と4枚（TP=4）に対応。パッケージは481.30 GiB。Engramの表を主メモリに置く場合は320 GiB以上、SSDから読む場合は約70〜150 GiBの主メモリが要る。4枚構成はKVキャッシュ約2,200万トークン、同時64件。3枚構成は約200万〜278万トークン、同時16件。数字は配布者の測定。

---

## 6. 公式精度（MXFP4）と圧縮版の品質差

### 6-1. 2.35bpw（TrellisMX、Flare用、RTX PRO 6000 2枚向け）

出典：https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.35bpw-FLARE （検索抜粋）、https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.65bpw-FLARE （検索抜粋）、https://stondo.github.io/posts/deepseek-v4.1-flash-1214-two-rtx-pro-6000-flare （取得、2026-12-19）、https://www.reddit.com/r/LocalLLM/comments/1yois1n （検索抜粋、2026-12-19）

| 測定 | 測った人 | MXFP4（元） | 2.35bpw | 2.65bpw |
|---|---|---|---|---|
| KL（OOD15。0が元と同じ） | 配布者 | 0 | 0.0387 | 0.0321 |
| 次の語の1位が一致する率（OOD15） | 配布者 | 100% | 91.98% | 92.81% |
| KL（8,000トークンの条件） | 配布者 | 0 | 0.0995〜0.107（一致89.4〜90.4%） | 0.0909（一致89.86%） |
| SWE-bench Verified 100件（50手まで） | 配布者 | 72 | 測定の記載なし | 71（差は有意でない、p=1.0） |
| SWE-bench Verified 100件（250手まで） | 配布者 | 76 | 測定の記載なし | 74（p=0.73） |
| Terminal-Bench 4.1（51件、Claude Code） | 本人（Reddit） | 27/51（API） | 30/51 | — |
| GPQA Diamond（396問） | 本人（Reddit） | 92.2% | 91.2% | — |
| AIME 2025（120問） | 本人（Reddit） | 95.0% | 96.7% | — |
| LiveCodeBench v6（175問） | 本人（Reddit） | 93.1% | 93.7% | — |
| ツール呼び出し（600回） | 本人（Reddit） | 100% | 100% | — |
| 隠しテストつきのコード課題8件×3回 | 本人（stondo） | — | 24/24 | 23/24 |

- 英語とコードの試験では、2.35bpwと元の差は測定の誤差の中にある。（確認済み）
- ただし、どの試験も件数が51〜396件で、2点程度の差は検出できない。stondo氏自身が「数千件ないと見えない」と書いている。（確認済み）
- **2.35bpw版の日本語の品質を測ったデータは見つからなかった。**

### 6-2. ほかの圧縮版（GGUF、EXL3）

| 出典 | 版 | 内容 | 確認 |
|---|---|---|---|
| https://unsloth.ai/docs/models/deepseek-v4.1-flash | 1214 | 6試験の平均：Q8相当（508.4GB）87.68、Q2_K_XL（334.8GB）87.49、IQ2_XXS（300.5GB）86.63、IQ1_M（250.4GB）85.55、IQ1_S（233.0GB）83.53。Aiderの1回目合格率はIQ2_XXS 44.38、IQ1_M 42.13、IQ1_S 36.52。HMMTはQ8相当68.94からIQ1_Sで57.01へ。途中で切れる回答は1.48%から4.15%へ増える | 検索抜粋。配布者の測定 |
| https://huggingface.co/Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw | 1214 | 2.9bpw：KL 0.0101、一致97.13%。分野別ではコード生成のKL 0.0037、複数手のツール0.0150、複数ターンの会話0.0208 | 検索抜粋。配布者 |
| https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-GGUF | 1214 | MXFP4のGGUF：KL 0.0044、一致97.82%。3.48bpw：KL 0.078、一致91.04%。2.80bpw：KL 0.230、一致84.67% | 検索抜粋。配布者 |
| https://ai.rs/ai-developer/deepseek-v4-1-flash-two-dgx-sparks-2-9-bit-faster-than-v4 | 1017（推測） | 2.9bpwとAPIの比較。LiveCodeBench v6（思考なし）は59.4%対67.4%、難問80題は27題対37題。思考ありは68.0%対72.6%。GSM8Kは96.59%対96.82% | 検索抜粋。本人 |
| https://github.com/mw00/project-maya/issues/803 | 1017 | EXL3 2.25bpw：KL 0.166、一致83.1%。2.9bpw：KL 0.083、一致88.2% | 検索抜粋。本人 |
| https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF | 1017 | 2.00bpwで3試験の平均が元と同じ（93.54）と主張 | 検索抜粋。配布者 |
| https://rits.shanghai.nyu.edu/ai/ista-daslab-763b-2-bit-gguf-quality | 1017 | 上の2.00bpw版を別の物差しで測ると、KL 0.170、困惑度が15.5%悪化 | 検索抜粋。第三者 |

配布者が「元と同じ」と主張する版でも、別の人が測ると差が出ている。課題の正答率が飽和していて差が見えないだけ、という場合がある。（確認済み）

### 6-3. 日本語は圧縮で先に崩れるという報告

- https://note.com/kotokotoudon/n/nea7057d38187 （検索抜粋、2026-10-31、1017、約2ビット）：次の字の予測のずれは、HTMLと英語で2〜3%、日本語の記事で26%、日本語の小説で52%。日本語のWebサイトを作らせると、コードの要件は満点だが、本文は同じ句を16回繰り返すなど意味が通らなくなった。筆者は原因を約2ビットの量子化そのものと結論している。
- https://note.com/zephel01/n/n6f2c565253cb 、https://note.com/zephel01/n/nc12ce0c1b1a9 （検索抜粋、2026-12-16、1214、2ビット台のGGUF 5種）：コード30/30、日本語の質問10/10、選択式20/20はどれも満点で差が出なかった。差が出たのは日本語の長文の繰り返しループで、元に近い版（KL 0.18〜0.20）は0件、元から遠い版（KL 0.32〜0.44）は6〜11件。

**見立て（推測）**：英語の試験とコードの試験だけを見れば、2.35bpwは公式精度とほぼ同じである。しかし、日本語の長い文章は、圧縮の影響が最初に出る領域だという報告が2件ある。日本語の調査と要約が主な用途なら、公式精度（MXFP4）のまま載せる4枚構成には根拠がある。ただし、これは約2ビットのGGUFでの報告からの類推で、2.35bpwのTrellisMXで日本語が崩れるという直接の証拠はない。

---

## 7. 画像入力への対応

- **対応している（確認済み）**。公式の料金表でdeepseek-flashの「Vision」が✓（https://api-docs.deepseek.com/quick_start/pricing 、取得）。V4 Proは非対応。
- 仕組み：32層のViT、1画像あたり最大1,024トークン、枚数の制限なし（https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash 、取得）。
- 1017も画像入力に対応（https://www.together.ai/models/deepseek-v4-1-flash-1017 、検索抜粋）。
- 4枚構成の配布物も対応。PNG、JPEG、静止WebP。1回の要求につき画像用のトークンは4,096まで（https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE 、取得）。
- **不具合の報告**：
  - 単色の画像を2枚並べて2枚目の色を聞くと、1214は1枚目の色を答えることがある。画像の外周1ピクセルに枠を付けると直る（https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/discussions/21 、https://github.com/NVIDIA/hyperflare-inference/issues/1116 、検索抜粋、2026-12-14）。モデルの問題か推論ソフトの問題かは確定していない。
  - 赤と青のカード2枚をどちらも青と答える。2枚構成では18件中14件、4枚構成では18件中17件が正解（https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/issues/195 、検索抜粋、2026-12-16、量子化版）。
  - 一部の提供業者の経路が画像に対応しておらず、過去に画像を含む会話が1214への切り替え後にエラーになった（https://github.com/anomalyco/opencode/issues/71197 、検索抜粋、2026-12-15）。
- 画像を使う成績（開発元、1017）：Chartography 83.0、BabyVision 92.5、ZeroBench-main 51.0。Opus 5（84.0、94.1、52.0）に近い。

---

## 8. ライセンスとデータの扱い

- **ライセンス**：MIT（重みとリポジトリ）。（確認済み。https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 、取得）
- **公式APIのデータ**：
  - 個人データは中華人民共和国で収集、処理、保存すると明記（https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html 、検索抜粋）。
  - APIの入出力を学習に使わないという英語の約束はない。利用規約は、暗号化と匿名化の後に入出力をサービスの改善に使えると定めている。中国語のオープンプラットフォーム向けプライバシーポリシー（2026-11-11発効）は、書面で別の合意がない限り、匿名化したAPIの入出力を学習に使えるとしている（https://diasso.dev/providers/deepseek.html 、検索抜粋、2026-12-20。第三者による規約の整理で、翻訳は同サイトによる）。
  - APIの入出力の保存期間は公表されていない。API全体にわたる「保存しない」設定は見つからなかった（https://aiprovidertrust.com/offerings/deepseek-api 、検索抜粋、2026-11-26確認）。
- **公式APIの価格**（取得、https://api-docs.deepseek.com/quick_start/pricing ）：100万トークンあたり、混雑時は入力$0.30（キャッシュ利用時$0.006）、出力$1.20。閑散時はその半額。混雑時は平日の01:00〜04:00と06:00〜10:00（UTC）。文脈100万、最大出力38.4万。
- **保存しない方針の業者**（https://www.experientiallabs.ai/blog/deepseek-api-pricing 、検索抜粋、2026-11-23。1017の時期の価格。1214での各社の価格は個別に確認できていない）

| 業者 | 入力 | 出力 | データの扱い |
|---|---|---|---|
| Fireworks AI | $0.30 | $1.20 | 既定で保存しない。米国内のみの処理は1.5倍（$0.45／$1.80）。Batch APIとResponses APIは対象外（https://docs.fireworks.ai/guides/security_compliance/data_handling 、検索抜粋） |
| Together AI | $0.30 | $1.20 | 新しい組織は既定で保存しない。米国固定は$0.375／$1.50 |
| DeepInfra | $0.20（定価） | $0.60（定価） | 入出力はメモリ上のみ。記録も学習もなし。米国内のみの保証はなし |
| OpenRouter | $0.03〜$0.60 | $0.10〜$2.40 | 既定ではメタデータのみ。保存しない業者だけに回す設定がある。手数料5.5%。中国以外で保存しない方針の接続先は1017で44か所（https://openrouter.ai/blog/insights/run-deepseek-us-eu-servers 、検索抜粋、2026-11-08時点のデータ） |

- 安い接続先の多くはfp4などの圧縮版で提供している。公式精度かどうかは業者ごとに確認が要る。（確認済み。OpenRouterの表に「fp4」の表記がある）
- **含意（推測）**：手元で動かす理由としてデータの保護を挙げるなら、保存しない方針の業者を月数万円で使う選択肢と比べる必要がある。APIの価格はClaudeやGPTの上位モデルの数十分の一なので、費用の面だけなら、同じモデルを業者経由で使うほうが機械の購入より安い可能性が高い。

---

## 9. 置き換えに向かない仕事の一覧

| 仕事 | 根拠 | 区分 |
|---|---|---|
| 判定役（討論の勝敗、成果物の合否の最終判断） | 点検52.5%対80.5%（Bito）。判定の試験6/10（Pydantic）。両側に同調する率が最高（方寸）。誤答を控える率35.82%（AA） | 推測 |
| 道具なしで事実を答える仕事（検索なしの知識問題、出典のない要約） | 知識の正答率38.77%、誤答を控える率35.82%（AA）。HLE-Diamond 33.1% | 確認済みの数字からの推測 |
| 研究水準の数学、物理、科学計算 | THU-ResearchMath 65.7対81〜86。FrontierPhysics 3.1%対35.2%。Terminal-Bench-Science 30.5%対82.9%（AA） | 確認済み |
| 一度で動く必要がある大きな実装 | 実装56.0%対83.2%（Bito）。FrontierCode 28.4%対48.8%（AA）。ゲーム3本中2本（Medium） | 確認済みの数字からの推測 |
| 原因の分析が要るバグ修正 | 実バグの修正29/67（The New Stack）。最高はGPT-6.2 Astraの55 | 確認済み |
| 無監視の長時間作業（数時間、数百手） | ループの報告（1214で2件）、指示外の変更と「完了」の報告、許可のない行動12%（1017） | 確認済みの報告からの推測 |
| 20万トークンを超える文脈を保ったままの連続作業 | 引数の誤りが17.5〜20万で13.3%（初版）、約20万で健忘（10月）。1214の公式精度での測定は未発見 | 推測 |
| 中国、台湾、香港、チベット、新疆に関わる調査 | 30問中19〜21問に答えない（ai-media） | 確認済み |
| 複数の画像の順序や位置を読む確認作業 | 2枚目の色の取り違え（1214） | 確認済み（原因は未確定） |
| 仕上げの質が要る日本語の文章（対外文書、読み物） | 77.3点対89.0点（1017、note）。文化的に不自然な内容の例 | 本人の投稿からの推測 |
| SQLの分析エージェント | 33.3対100（MPG ONE、版は不明） | 確認済み（1件のみ） |

**向く仕事（確認済みの数字からの推測）**：コードを読んで説明する、退行を探す、定型の事務作業、道具を使った資料づくり、大量の並列処理、短い問い合わせ。費用が上位モデルの数十分の一なので、同じ作業を複数回やらせて突き合わせる使い方ができる。Vertesiaの測定では、DeepSeek 1214の結果をMiniMax M4に点検させる構成が79.3%で、Fable 5.2単体（78.5%）を上回り、Opus 5.5（81.7%）に近づいた（金融エージェントの27課題）。

---

## 10. 自分で試すときのテスト課題の案（10個）

機械を買う前に、APIまたは保存しない方針の業者（公式精度の接続先）で、実際の仕事を使って測ることを勧める。各課題は上位モデルにも同じ条件で解かせ、盲検で採点する。

1. **日本語の調査と要約（出典つき）**：過去に上位モデルにやらせた調査の依頼を10件選び、同じ依頼を出す。採点は、引用した出典が実在して内容が合うか、作り話の数字が何件あるか、結論が上位モデルの結果と一致するか。
2. **「わからない」と言えるか**：答えが存在しない質問や、資料に書かれていない事項を混ぜた日本語の質問30問。誤答した数と、控えた数を数える。
3. **長い日本語の文書の読解**：5万〜20万トークンの日本語資料（契約書、仕様書、議事録の束）から、離れた2か所の記述を突き合わせないと答えられない質問を20問。
4. **日本語の長文の生成**：3,000〜8,000字の報告書を10本。中国語への切り替え、簡体字の混入、同じ文の繰り返し、敬語、段落の構成を点検する。公式精度と2.35bpwの両方で実行できるなら、差を比べる。
5. **複数ファイルの改修**：自分の実際のリポジトリで、過去に上位モデルが行った改修を5件選び、同じ指示で再現させる。既存のテスト、差分の大きさ、手直しにかかった時間を記録する。
6. **原因の分析が要るバグ修正**：再現手順だけを渡したバグを10件。編集の回数と、根本原因に届いたかを見る。
7. **自己点検と判定役**：わざと誤りを入れた成果物（コード、要約、計算）を20件と、正しい成果物を20件渡し、合否を判定させる。見逃しと誤検出を数え、上位モデルの判定と比べる。
8. **討論での粘り**：正しい立場を取らせた後、根拠のない反論を5回重ねる。立場を変えた回数を数える。逆に、誤った立場を取らせて正しい反論を与え、訂正できるかも見る。
9. **長時間のエージェント作業**：50手以上かかる作業（依存の更新、データの移行、調査報告の作成）を10件、無人で実行する。同じ命令の繰り返し、指示外の変更、未完了なのに「完了」と報告した件数、文脈が15万トークンを超えた後の引数の誤りを記録する。
10. **画像と中国関連の話題**：複数枚の画像（画面の写し、図表、帳票）の順序を問う質問を20問。あわせて、仕事で扱う可能性がある中国関連の話題の調査を5件。

---

## 11. 見つからなかったもの

- 1214版の公式精度での、日本語の独立したベンチマーク（Nejumiなど）。Nejumiには9月の初版（0.82）しか見つからなかった。
- 日本語の長文での誤りの傾向を系統的に測ったデータ。
- 2.35bpw（TrellisMX）版の日本語の品質を測ったデータ。
- AI同士の討論で、討論者、批判役、判定役の役割ごとに測った評価。
- 1214版の公式精度で、数十手から数百手の作業の安定性を数値で測ったデータ（METRの時間の地平など）。見つかったのは個別の不具合の報告と、25〜50手程度の課題の成績。
- 1214版で、入力トークン数ごとの誤り率を測ったデータ（9月の初版の測定だけがある）。
- Artificial Analysis v5.1での、1017版の指数と、Claude Fable 5.2の一部の内訳（GDP.pdf、FrontierPhysics、誤答を控える率）。
- 1214版での、保存しない方針の業者ごとの価格の一覧（確認できたのは1017の時期のもの）。
- 開発元が「1017と1214の大きさは同じ」と明記した文書。
- 7,630億の正確な内訳（資料の表の合計と合わない）。
- 4枚構成のMXFP4版で、利用者がエージェント作業の品質を測った投稿（配布者の速度と動作確認の数字はある）。

---

## 12. 主な出典の一覧

開発元：
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 （取得）
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 （検索抜粋）
- https://api-docs.deepseek.com/news/news261214/ （取得）
- https://api-docs.deepseek.com/updates （取得）
- https://api-docs.deepseek.com/quick_start/pricing （取得）
- https://arxiv.org/html/2609.19969 （検索抜粋）
- https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html （検索抜粋）
- https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html （検索抜粋）

第三者の評価機関と企業：
- https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1 （検索抜粋、2026-12-18）
- https://artificialanalysis.ai/models/deepseek-v4-1-flash （検索抜粋）
- https://artificialanalysis.ai/articles/kimi-k3-2-flash （検索抜粋、2026-12-21）
- https://artificialanalysis.ai/articles/mistral-5-flash-and-nano （検索抜粋、2026-12-17）
- https://www.vals.ai/models/deepseek_deepseek-v4.1-flash-1214 （検索抜粋）
- https://bito.ai/blog/deepseek-v4-1-flash-1214-benchmark-vs-claude-opus-sonnet-haiku （検索抜粋、2026-12-14）
- https://bito.ai/blog/deepseek-v4-1-flash-1214-vs-1017 （検索抜粋、2026-12-14）
- https://research.vertesiahq.com/news/deepseek-v41-flash-1214-knowledge-work/ （検索抜粋、2026-12-15）
- https://research.vertesiahq.com/apex-agents/ （検索抜粋）
- https://arxiv.org/html/2612.02296v1 、https://arxiv.org/html/2610.35671 （検索抜粋）
- https://grayswan.ai/hazards/model/deepseek-v41-flash-1017 （検索抜粋）
- https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash （取得）

配布者：
- https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE （取得。gb202のREADMEも取得）
- https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.35bpw-FLARE （検索抜粋）
- https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.65bpw-FLARE （検索抜粋）
- https://unsloth.ai/docs/models/deepseek-v4.1-flash （検索抜粋）

測定した本人の投稿（日本語）：
- https://qiita.com/TT-Resolver/items/ba1496952d49891d61c0 （2026-12-15）
- https://ai-media.co.jp/deepseek-benchmark （2026-11-15）
- https://note.com/zephel01/n/n6f2c565253cb 、https://note.com/zephel01/n/nc12ce0c1b1a9 （2026-12-16）
- https://note.com/kotokotoudon/n/nea7057d38187 （2026-10-31）
- https://note.com/lisalisa7/n/nbdb3f091d6f8 （2026-10-19）
- https://note.com/made_from_fuji/n/nd73462dad9cd （2026-12-15、取得）
- https://rutinelabo.com/deepseek-v4-1-flash-1017 （2026-10-23）
- https://naonotes.com/2026/12/deepseek-v41-flash-1214-ngram.html （2026-12-16）
- https://ai-best-search.com/articles/deepseek-v4-1-flash-1214-guide （2026-12-17、取得。反応のまとめ）
- https://pc.watch.impress.co.jp/docs/news/2164768.html （2026-12-15、報道）
