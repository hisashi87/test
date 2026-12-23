# 5. CUDA専用・CUDA優先のソフトは、どの機材で足りるか

調査日：2026-12-23。ウェブ検索による調査。業者への連絡、見積依頼、発注はしていない。既存ファイルは変更していない。

## 読み方の注意

- **確認方法**：「取得」はページ本文の抜粋を取得ツールで取れたもの。「検索抜粋」は検索結果の抜粋だけで確認したもの。「検索要約」は検索ツールが返した要約文で確認したもので、原文は読んでいない（信頼度は一段低い）。全文を通読したページはない。
- **区分**：「確認済み」＝出典に記載がある。「換算」＝出典の数字から私が計算した。「推測」＝私の見立て。「未確認」＝調べたが裏が取れなかった、または調べていない。
- **測定者**：「開発元」＝エンジンや量子化版を作って配っている当人（利害あり）。「第三者」＝それ以外の個人や企業。「販売店」＝機材やクラウドを売っている会社（利害あり）。
- **為替**：1ドル＝161.6円で換算した（2026-12-20の参照レート 161.63円、検索要約。12-22と12-23の値は確認できなかった）。
- **利用者の前提**：使いたいCUDAソフトの具体名は未回答。1号機（Windows）のGPUの種類は不明。LLMは「討論は入れない。今の開発の代替」との回答。したがって同時処理の必要量は小さい前提で読んだが、これは利用者の回答からの推測である。
- 価格は断りがない限り税込。

---

## 0. 結論に代わる要約（証拠が示すこと）

結論は利用者が決める。証拠から言えるのは次のとおり。

| 問い | 証拠が示すこと | 区分 |
|---|---|---|
| 「CUDAソフトを動かす」ために4枚が要るか | 調べた範囲のCUDA専用・優先ソフトで、**動かすだけのために4枚が必須のものは、大きなLLMの公式精度での推論だけ**だった。UE、Blenderの画面表示、ComfyUI、Gaussian Splatting、Omniverse、音声は1枚で動き、多くは2枚目以降を使えない | 確認済み（個別の出典は1章・2章） |
| 4枚でないとできないこと | DeepSeek V4.1 Flash 1214 を公式精度で、長い入力の保持（KV 2,238万トークン）と64件同時（合計4,253〜4,380 tok/s）まで動かすこと。Mistral 5 Flash を無改変の公式ファイルで動かすこと。Inkling 2 Small。動画生成や学習を4本並行で流すこと。Cyclesの最終レンダリングを約3.3倍にすること | 確認済み（7章） |
| 2枚でできること | DeepSeek 1214 の2.35bpw圧縮版が同時1件 192〜248 tok/s（第三者2件）。Mistral 5 Flash は専門家部を公式のMXFP4のまま2枚で 135〜237 tok/s（開発元測定） | 確認済み（4章） |
| 1枚でできること | DeepSeek 1214 の2.35bpw圧縮版が同時1件 86.7 tok/s（第三者、Max-Q）。ただしメモリ160〜195GBが要る。Mistral 5 Nano（Index 33）は1枚で 118〜154 tok/s | 確認済み（4章） |
| 1号機で足りる可能性 | 1号機にRTXのGPUが入っていれば、CUDAソフトの多くは追加の機材なしで動く。**1号機のGPUの型番とVRAMが、最初に確かめるべき未確定事項** | 推測 |
| 借りる場合 | 4枚構成は1時間 1,222〜2,036円。3年で割ると月205〜432時間を超えて使う場合に購入が安くなる（電気代、保管料、売却額は計算に入れていない） | 換算（5章） |
| Mac＋小型CUDA機 | Mac 512GB＋Max-Q 1枚機で約731万〜756万円。4枚機の38〜50%の価格。DeepSeek公式精度の同時1件の速度は4枚機の約1/6〜1/8、同時8件の合計は約1/12〜1/23（Mac側は第三者の実測、4枚側は配布者の測定で、条件はそろっていない） | 換算（6章） |

**既知の値の確かめ直し**：

- 「2枚で2.35bpw圧縮版が243〜248 tok/s」→ **確認できた**（第三者 stondo、Max-Q 2枚、325W設定と記載、出力256トークン、思考あり、2回測定）。ただし別の第三者（Anvil Serving）は同じ圧縮版で 191.9〜220.3 tok/s。243〜248は高いほうの値。
- 「3枚で公式精度のパッケージがある」→ **確認できた**（local-inference-lab の gb202-tp3、MXFP4を全部VRAMに置く。同時1件 407.7〜418.6 tok/s、16件合計 1,926 tok/s。配布者の測定、600W版のカード）。
- 「Max-Q 1枚 約257万円」→ **確認できた**（アプライド 2,569,800円、在庫有。価格.comの最安は 2,499,980円、在庫あり）。
- 「DGX Spark／PGX 約120万〜140万円」→ **確認できた**。在庫のある128GB機は 1,397,990〜1,398,000円。Lenovo直販の 1,299,980円は5月下旬以降の納品。

---

## 1. CUDA専用・CUDA優先のソフトの洗い出しと、Apple Siliconでの代わり

「CUDA必須」＝NVIDIAのGPUがないと動かない。「CUDA優先」＝ほかでも動くがNVIDIAが主な対象。

### 1-1. LLMの推論

| ソフト | NVIDIA以外での動作 | Macでの代わり | 区分・出典 |
|---|---|---|---|
| Flare（Hyperflare、NVIDIA製） | **NVIDIA必須**。対象は SM103（GB300）／SM120（RTX 50、RTX PRO Blackwell）／SM121（GB10）だけ。Linuxのほか Windows 11 ネイティブ版もある。「研究用の試作」と明記 | なし。Macでは mlx-serve、oMLX、TensorFold などを使う（既存メモ `6_Mac_M5_Ultra_512GB.md`） | 確認済み。https://github.com/nvidia/hyperflare-inference 、同 docs/core-design.md、docs/windows.md（検索抜粋） |
| TensorRT-LLM | **NVIDIA必須**。Linux x86_64 か aarch64 | なし | 確認済み。https://nvidia.github.io/TensorRT-LLM/reference/support-matrix.html （検索抜粋） |
| vLLM | 本体は CUDA／ROCm／Intel。Macは別プラグイン vllm-metal（MLXで実行） | vllm-metal。成熟度には異論がある（「本番水準でない」という2026年5月の評） | 確認済み（検索要約）。https://vllm.ai/blog/2026-09-22-vllm-metal-v0-28-0 、https://docs.vllm.ai/projects/vllm-metal |
| SGLang | NVIDIA、AMD、Intel、TPU、**Apple Silicon（Metal／MLX）**に対応と公式に記載 | SGLang自身のMLXバックエンド | 確認済み。https://docs.sglang.io/docs/hardware-platforms/apple_metal 、https://github.com/sgl-project/sglang （検索抜粋） |
| llama.cpp | CUDA版、Metal版の両方がある | llama.cppのMetal版 | 確認済み（DGX SparkのCUDA版の公式ベンチ https://github.com/ggml-org/llama.cpp/blob/master/benches/dgx-spark/dgx-spark.md ） |
| EXL3（ExLlamaV3、vLLM-Moet の量子化） | CUDA。Mac版は探した範囲では見つからなかった（検索語：vLLM Apple Silicon、SGLang macOS。EXL3単独では検索していない） | MLXの量子化版 | 未確認 |

**要点**：LLMで「CUDAでしか得られないもの」は、エンジンそのものよりも**速度と同時処理**である。同じDeepSeek 1214がMacでも公式精度で動く（同時1件 61.6〜86.1 tok/s、既存メモ6）。CUDA側は2枚で192〜248、4枚で479〜482 tok/s。

### 1-2. 学習・微調整

| 作業 | 必要なVRAM | 枚数 | Macでの代わり | 区分・出典 |
|---|---|---|---|---|
| QLoRA（4bit）27B | 22GB | 1枚（RTX 5090で可） | MLXのLoRA（速度の比較は未検索） | 確認済み（検索要約）。https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements 。Unsloth自身が「最低値」と注記 |
| LoRA（16bit）27B／32B／40B | 64GB／76GB／96GB | 1枚（96GB） | 同上 | 同上 |
| QLoRA 32B／40B | 26GB／30GB | 1枚（5090で可） | 同上 | 同上 |
| 70B級の16bit LoRA | 「2枚192GBが実用上の最低」という販売店の記述 | 2枚 | ― | 販売店の主張。裏は取れていない（未確認） |
| MoEモデルの微調整 | 全パラメータ数で決まる（使用時のパラメータ数ではない） | モデルによる | ― | 検索要約 |
| 数千億パラメータのモデルの全体学習 | 4枚でも足りない規模。4枚（384GB）での全体学習の実例は、探した範囲（検索語：4x RTX PRO 6000 full fine-tuning 384GB）では見つからなかった | ― | ― | 未確認 |

### 1-3. 画像・動画・3D生成

| ソフト・モデル | NVIDIA以外 | 必要なVRAM | 複数GPU | Macでの代わり | 区分・出典 |
|---|---|---|---|---|---|
| ComfyUI＋動画モデル（Wan 2.2 A14B、LTX-2.5、MiniMax H3、HunyuanVideo 1.5） | Macでも動く（専用の高速化版あり）。DGX SparkはNVIDIAが手順を公開 | Wan 2.2 A14B：公式手順は80GB以上、ComfyUIのFP8で約60GB。LTX-2.5：最低32GB VRAM＋32GB RAM、16bitのファイルは約68GB。TI2V-5B：24GB | **1つのモデルを複数枚に分けない**のが標準。標準のMultiGPUノードはCFGの分担で、同じ型のGPUが条件。蒸留版（CFG=1）では効果なし。重みを分ける Raylight という拡張はある（LTX対応は未確認） | ComfyUIのMPS／Metal版。速度は下の2-3 | 確認済み。https://kalarislabs.com/blog/local-video-generation-vram （12-14読み）、https://docs.comfy.org/built-in-nodes/MultiGPU_WorkUnits 、https://github.com/komikndr/raylight （検索要約） |
| TRELLIS.2（画像→3D） | 公式はCUDA必須（flash_attn、nvdiffrast など）。有志のMac移植あり | Mac移植は24GB以上を推奨 | 1枚 | trellis-mac、trellis2mlx（有志。更新で壊れる恐れ） | 検索要約。https://github.com/lyonsno/trellis2mlx ほか。CUDA側の必要VRAMは確認できなかった |
| Hunyuan3D 2.1 | 公式はCUDA。有志のMac移植あり（M4 Pro 24GBで動作） | 同上 | 1枚 | hunyuan3d-2.1-mac（有志） | 検索要約 |
| Gaussian Splatting：gsplat、Nerfstudio、LichtFeld Studio、Inriaの原版 | **CUDA必須** | gsplat 4〜6GB、Splatfacto 6GB（大きい版12GB）、原版は論文品質で24GB。広い屋内は24〜32GBが目安 | gsplatだけが複数GPUの分散学習に対応。Postshot、LichtFeld、Brushは1枚 | Brush（WebGPU、Macで学習可）、OpenSplat、MetalSplat、msplat | 確認済み。https://radarrender.com/gaussian-splatting-software （12-17）、https://vfxrendering.com/gaussian-splatting-software/ （12-18）、https://github.com/nerfstudio-project/gsplat |
| Postshot | WindowsはNVIDIA必須（RTX 2060以上、ドライバ580以上）。**2026-12-04の1.1.1596でApple Siliconに対応**という記事が2件。10-20時点の別記事は「Windowsのみ」 | VRAMに合わせて点の数を自動で絞る | 1枚（複数GPUの記載なし） | Postshot自身（12月から） | 出典が割れる。新しいほうを採った。https://vfxrendering.com/postshot-gpu-requirements （12-17）、https://otoy.studio/answers/gaussian-splatting-on-a-mac （10-20） |

### 1-4. Unreal Engine

| 機能 | Windows＋NVIDIA | Mac（Apple Silicon） | 複数GPU | 区分・出典 |
|---|---|---|---|---|
| エディタの画面表示、Lumen、Nanite | 対応 | Lumen（ソフトウェア方式）はM1以降。Lumen（ハードウェア方式）とMegaLightsはM2以降で「実験的」。NaniteはM2以降で「ベータ」 | **1枚しか使わない** | 確認済み。https://dev.epicgames.com/documentation/unreal-engine/macos-development-requirements-for-unreal-engine （UE 5.9、検索抜粋）、https://irendering.net/unreal-engine-multi-gpu （12-17、販売店） |
| Path Tracer | 対応（DXR、SM6） | UE 5.8のリリースノートに「MacでPath Tracingに対応（macOS 26.4以上）」。一方、Path Tracerのページの要件はWindowsのまま | 複数GPUは**NVLink／SLIが要る**とEpicが記載。RTX PRO 6000 BlackwellにNVLinkはない。「NVLinkなしでPCIe 5.0で動かした会社が1社あると聞いたが、社内で確かめていない。動いても2倍にはならない」というEpic社員の投稿（2025-07） | 確認済み。https://dev.epicgames.com/documentation/en-us/unreal-engine/path-tracer-in-unreal-engine 、https://forums.unrealengine.com/t/…/2650245 、https://gpuprix.com/ja/japan/gpus/rtx-pro-6000-blackwell （NVLink ✗） |
| Movie Render Queue | 対応 | ― | 1つのショットを複数GPUに分けられない。ショットごとに別プロセスを立てれば並行できる | 販売店の解説（irendering、Epicの文書に基づくと記載） |
| nDisplay | 対応 | ― | 画面ごとにGPUを割り当てられる（Multi-Process方式はNVLink不要） | 確認済み。Epic文書 |
| DLSS | NVIDIA専用 | 使えない。MacではTSRなど | ― | **未検索の知識**。今回の検索ではDLSSのMac対応についての記述は得られなかった |
| NVIDIA Omniverse／Isaac Sim | RTXのGPUが必須（RTコアのないA100、H100は対象外）。Isaac Sim 6.0.1の表：最低 RTX 4080（16GB）、良 RTX 5080（16GB）、理想 RTX PRO 6000 Blackwell（48GBと記載） | macOS対応の記載は探した範囲では見つからなかった（検索語：Isaac Sim requirements macOS） | Omniverse Kitは複数GPUに対応するが、Blackwellを含む複数GPUで落ちる既知の不具合があった（ドライバ576.80／573.42で修正） | 検索要約。https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html |

### 1-5. Blender

| 機能 | NVIDIA | Mac | 複数GPU | 区分・出典 |
|---|---|---|---|---|
| Cycles（最終レンダリング） | OptiX | Metal。下の2-2のとおり、M5 Ultra 80コアはRTX 5090・Max-Qとほぼ同じ点数 | 使える。ただし**VRAMは足し算にならない**（場面は1枚に収まる必要がある）。RTX 5090で2枚 1.96倍、4枚 3.34倍（1場面、販売店の測定、4枚機だけCPUが違う）。別の販売店の測定では2枚で1.31〜1.59倍 | https://irendering.net/blender-cycles-multi-gpu-rendering （11-18）、https://irendering.net/blender-5-3-cycles-gpu-rendering （12-11）、https://sourceit.com.sg/blogs/news/rtx-5090-blender-rendering （11-08） |
| EEVEE、画面表示 | 対応 | 対応 | **1枚しか使わない** | 同上（irendering 12-11）。Blender開発者の2023年の発言とも一致（検索要約） |

### 1-6. 音声

| ソフト | NVIDIA以外 | 必要なVRAM | 区分・出典 |
|---|---|---|---|
| Whisper、Parakeet、Kokoro、Qwen3-TTS、ZONOS3-Mini、Higgs Audio v3 など | MLX版がある（mlx-audio、mlx-whisper） | Whisper large-v3 約10GB、turbo 約6GB。TTSの多くは1GB未満〜8GB | 確認済み。https://blaizzy.github.io/mlx-audio/models/tts 、https://www.thundercompute.com/blog/best-open-source-speech-to-text-models （12-08）、https://vdf.ai/blog/best-local-tts-models （11-14） |
| Breeze TTS 2、VoxCPM2 | NVIDIAが主（Breeze TTS 2はMLX版もmlx-audioの表にある） | 約8GB、推奨12GB | 同上 |
| Fish Audio Drama 3（35B） | サーバー用GPU（SGLang-Omni、vLLM-Omni） | 記載なし | 同上 |

音声は、調べた範囲では1枚（多くは16GB以下）で足りる。

### 1-7. 間取りからの3D化、ルームツアー

- 間取り図→3Dの道具として検索で出てきたのは Hyper3D、Planner 5D、Coohom、Tripo など。**多くはクラウドで処理する**サービスで、手元のGPU要件を示す資料は見つからなかった（検索語：間取り図 3D化 AI ソフト ルームツアー 動画 GPU 要件 2026）。［検索要約］
- D5 Render は8GB以上のVRAM（RTX 3060以上）を目安にしている（2025年の同社記事）。［検索要約、販売元］
- Twinmotion の複数GPUは Path tracer だけで、SLIでつないだNVIDIAのカードが条件。リアルタイム表示（StandardとLumen）は速くならない。出典：https://dev.epicgames.com/documentation/en-us/twinmotion/path-tracer-requirements-for-twinmotion ［確認済み］
- 実写からのルームツアー（Gaussian Splatting）は1-3のとおり1枚。
- **複数GPUが必須の間取り3D化ソフトは、探した範囲では見つからなかった。**

---

## 2. 必要なVRAMと枚数のまとめ

### 2-1. 枚数別の早見表

| 枚数・機材 | 足りるもの | 足りないもの |
|---|---|---|
| **RTX 5090 1枚（32GB）** | UEの全機能（画面、Lumen、Nanite、Path Tracer、DLSS）、Blender全般、Omniverse／Isaac Sim（表の「良」以上）、Gaussian Splatting、TRELLIS.2／Hunyuan3D、音声、QLoRA（40Bまで）、ComfyUIの動画（LTX-2.5 4K 5秒、Wan 2.2 720pはCPU退避つき）、LLMは27B〜35B級（Qwen4-35B-A3B、Index 24） | Wan 2.2 A14Bの公式手順（80GB）、LTX-2.5の16bit（約68GB）、Mistral 5 Nano（約58GB、Index 33）、DeepSeek級 |
| **RTX PRO 6000 1枚（96GB）** | 上の全部に加えて、動画モデルの16bit、Mistral 5 Nano（118〜154 tok/s）、16bit LoRA（40Bまで）、DeepSeek 1214の2.35bpw圧縮版（86.7 tok/s、メモリ160〜195GBが条件） | Mistral 5 Flash、DeepSeekの高速動作、Qwen3.8-Flash-Next（102GB、Spark向けの版） |
| **RTX PRO 6000 2枚（192GB）** | DeepSeek 1214の2.35bpw（192〜248 tok/s）、Mistral 5 Flash（専門家部はMXFP4のまま、135〜237 tok/s、メモリ256GiB以上）、ERNIE 5.5 Flash（179〜201 tok/s）、動画2本並行 | DeepSeekの公式精度、Inkling 2 Small |
| **3枚（288GB）** | DeepSeek 1214の公式精度（408〜419 tok/s、16件まで、KV 202万〜278万トークン） | 64件同時、長い入力を多数保持 |
| **4枚（384GB）** | DeepSeek 1214の公式精度（479〜482 tok/s、64件で4,253〜4,380、KV 2,238万トークン）、Mistral 5 Flashの無改変の公式ファイル（355 tok/s）、Inkling 2 Small、Kimi K3.1 Proの1.15bpw（メモリ退避、40 tok/s） | Kimi K3.1 Proの公式精度（8枚のB300級が要る） |

出典は4章と7章。

### 2-2. 複数GPUを活かせないソフト（明記）

| ソフト・機能 | 4枚のうち使う枚数 | 出典 |
|---|---|---|
| UEのエディタ画面、Lumen、Nanite | 1枚 | Epic文書、irendering（12-17） |
| UEのPath Tracer | 1枚（複数はNVLinkが条件。RTX PRO 6000 BlackwellにNVLinkなし） | Epic文書 |
| UEのMovie Render Queue | 1ショット1枚（別プロセスで並行は可） | irendering |
| BlenderのEEVEE、画面表示 | 1枚 | irendering（12-11） |
| Twinmotionのリアルタイム表示 | 1枚 | Epic文書 |
| ComfyUI（標準） | 1モデル1枚（並行して別の仕事を流すことはできる） | ComfyUI文書 |
| Postshot、LichtFeld Studio、Brush | 1枚 | radarrender（12-17） |
| Isaac Sim | 表の「理想」が RTX PRO 6000 1枚 | NVIDIA文書 |

Blender Open Data（Cyclesの点数、中央値。https://opendata.blender.org/benchmarks/query?group_by=device_name 、検索抜粋、取得日は不明）：

| GPU | 全バージョン通算 | Blender 5.2.0 |
|---|---|---|
| RTX PRO 6000 Blackwell Workstation（600W） | 16,784（296件） | 17,306（19件） |
| RTX PRO 6000 Blackwell Max-Q | 15,100（83件） | ― |
| RTX 5090 | 15,097（3,404件） | 16,080〜16,099 |
| Apple M5 Ultra（80コアGPU） | 14,798（23件） | 15,326〜15,350 |
| Apple M5 Ultra（64コアGPU） | 13,213（22件） | 13,514 |
| RTX 5080 | ― | 9,148〜9,155 |

5.2.0の値の出典：https://sourceit.com.sg/blogs/news/rtx-5090-blender-rendering 、https://www.ithinkdiff.com/m5-ultra-benchmarks-vs-rtx-5090 、https://gazlog.jp/entry/m5-ultra-mac-blender-score/ 。**Cyclesの1枚の速さは、Max-Q 1枚、RTX 5090、M5 Ultra 80コアがほぼ同じ**（差は5%以内）。［確認済み］

### 2-3. 動画生成の速度（1本ずつ、モデルの読み込みを含む）

出典：https://github.com/roangws/local-ai-video-gpu-benchmark 、https://roanweigert.com/2026/11/local-ai-video-gpu-benchmark-rtx-pro-4500-vs-rtx-5090 （第三者1名、2026-11-28、52本。RTX PRO 6000は600W版）

| モデルと設定 | RTX PRO 6000 96GB | RTX 5090 32GB |
|---|---|---|
| LTX-2.5、4K、5秒、音あり | 8.3分 | 16.6分 |
| MiniMax H3、768p、8秒 | 7.75分 | 14.45分 |
| MiniMax H3、2K、8秒 | 19.25分 | 35.35分 |
| Wan 2.2 A14B、720p、5秒 | 24.45分 | 45.85分 |
| HunyuanVideo 1.5、1080p、5秒 | 42.4分 | 84.6分 |

- 96GBは32GBの約2倍速い。VRAMに全部載り、CPU退避が要らないため。**Max-Q（300W）での値ではない**。Max-Qでの動画生成の測定は、探した範囲では見つからなかった。［確認済み／未確認］
- 同じ設定でのMacとの比較は見つからなかった。参考：M5 Ultra で LTX-2.5 5秒 576p が75秒、10秒 720p が2分30秒（Phosphene というMac用アプリの利用者データ、https://phosphene.video/benchmarks ）。RTX 5090 で LTX-2.5 5秒 1280×704 音ありが23.62秒（https://localaimoa.com/en/guides/ltx-2-5-rtx5090-32gb-comfyui-benchmark 、12-18、借りたRunPod機）。**解像度と設定が違うので直接は比べられない**が、5090のほうが速い向きである。［推測］
- 「RTX 4090 対 Mac Studio」で、Wan 2.2 5秒が54秒対121秒、LTX-2.5 8秒が58秒対116秒という測定がある（https://adellion.com/ai-video-rtx-4090-vs-mac-studio 、12-17。Macのチップは抜粋からは分からなかった）。［検索抜粋］

---

## 3. 小型・安価なCUDA機の選択肢と、2026年12月の日本での価格・在庫

### 3-1. DGX Spark と同じGB10の機械（128GB、ARM、DGX OS）

出典：https://uravation.com/media/dgx-spark-price-2026 （2026-12-23確認と記載、検索抜粋）。ほかは個別に記載。

| 機種 | 価格（税込） | 在庫・納期 | 確認日 |
|---|---|---|---|
| MSI EdgeXpert 64GB・2TB（アーク、アプライド） | 998,000円 | 在庫あり | 12-23 |
| Lenovo ThinkStation PGX 128GB・2TB（Lenovo直販 30KLS0G900） | 1,299,980円 | 注文可。**5月下旬〜6月上旬に届く** | 12-23（価格.com経由の 2tom.jp でも12-20に同額） |
| Dell Pro Max with GB10 128GB・4TB（アプライド、法人限定） | 1,397,990円 | 在庫あり | 12-23 |
| MSI EdgeXpert 128GB・4TB（アプライド） | 1,398,000円 | 在庫あり、1〜3営業日で出荷 | 12-23 |
| HP ZGX Nano G1n 128GB・4TB（HP直販） | 1,398,100円（1月14日まで） | 受注後に納品日が決まる | 12-23 |
| Lenovo ThinkStation PGX 128GB・4TB（Lenovo直販 30KLS0GB00） | 1,499,960円 | 5月13日〜19日ごろ届く | ページ日付 12-10 |
| Dell Pro Precision with GB10 128GB・2TB（Dell直販） | 1,638,340円 | **品切れ** | 12-23 |
| NVIDIA DGX Spark Founders Edition（PGダイレクト） | 1,250,000円 | **売り切れ**（見積もりに使えない） | 12-21 |
| Lenovo PGX 4TB（アーク） | 1,553,200円 | **在庫なし** | ページ日付 12-18 |
| Lenovo PGX 4TB 3年保証（ELSA） | 715,000円 | 「即納可能」と表示 | **取得日 2026-06-29。古い。今の価格として使えない** |

- 既知の「約120万〜140万円」は今も合う。すぐ届く128GB機は約140万円。［確認済み］
- 米国の128GB機は発売時3,999ドルから6,950ドルに上がった（uravation）。［検索抜粋］

**GB10で動くLLMと速度（確認済み）**

| モデル | 構成 | 同時1件 | 同時多数 | 測定者・出典 |
|---|---|---|---|---|
| Qwen3.6-35B-A3B NVFP4、MTP 3 | 1台、vLLM | 120.0 tok/s | 16件合計 460 | 第三者 gpuwerk、12-03。https://gpuwerk.com/blog/llama-cpp-vs-vllm-dgx-spark |
| Qwen4-35B-A3B Q4_K_M、MTP 3 | 1台、llama.cpp | 64.4 | 16件合計 199 | 同、12-22。https://gpuwerk.com/blog/qwen4-35b-a3b-dgx-spark |
| gpt-oss-120b MXFP4 | 1台、llama.cpp | 52〜58.7 | 16件合計 111〜125 | llama.cpp公式ベンチ、curatorbits（12-19） |
| Qwen3.8-27B NVFP4（密なモデル） | 1台、vLLM | 12.4（MTPありで25.6） | ― | gpuwerk、12-03 |
| Nemotron 3 Super 120B NVFP4 | 1台 | 15.7 | 16件合計 80 | pi3g、11-06。https://pi3g.com/dgx-spark-benchmarking-on-inference-performance-of-14-open-weight-models |
| Mistral 5 Nano MXFP4（58.9GB） | 1台 | 「容量上は載る」。速度は見つからなかった | ― | https://docs.tokios.com/guides/dgx-spark-model-compatibility |
| DeepSeek V4.1 Flash 1214、EXL3 2.8bpw | **2台**をRoCEで接続 | 69.3（入力の読み取り 1,872 tok/s） | 4件 102.8 | 利用者の報告、12-16。https://llamaperf.com/gpu/dgx-spark |
| DeepSeek V4.1 Flash 1214、公式精度（MXFP4） | **3台**／**4台**を200Gb RoCEで接続 | 87.5／115.9 | 16件 307.9／32件 638.2（コード） | 配布者。https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE |

- 1台では、DeepSeek級は載らない。1台で実用になるのは35B級のMoE（Index 24）まで。［確認済み］
- 4台（約520万〜560万円＋スイッチ、換算）で公式精度のDeepSeekが115.9 tok/s。Mac 512GB（61.6〜86.1）より速く、Max-Q 2枚の圧縮版（192〜248）より遅い。［換算］

**GB10で動かないもの、動きにくいもの（ARM64のLinuxであることによる）**

| ソフト | 状況 | 出典 |
|---|---|---|
| Unreal Engine のエディタ | Epicは Linux ARM64 のエディタを配っていない。有志がソースから組んで動かした例が2件（UE 5.4、UE 5.8.4）。FBX、Steam、OpenXRなどは動かない。公式対応を求める要望が11-27に出ている | https://github.com/JimmyToluene/ue5-dgx-spark 、https://github.com/Grant-Wishes/ue5-dgx-spark-arm64 、https://forums.unrealengine.com/t/…/2731250 |
| Windows専用のCUDAソフト | 動かない（DGX OSはUbuntu系）。Postshotなど | 推測（OSの違いによる） |
| Isaac Sim | 公式に対応（aarch64はSparkだけ）。ただしPhysXのGPU加速は不可、JAXのGPU版はソースから組む必要 | https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html 、https://github.com/alfarooqui/gb10-isaac-sim-guide |
| ComfyUIの動画生成 | 動くが遅い。RTX 5090の2.4〜5.5分の1の速さ（LTX-2.5 4K 5秒が573.8秒対170.3秒、NVIDIA Labsの測定） | https://gpuwerk.com/dgx-spark/guides/video-generation-on-dgx-spark （11-07） |

**GB10は「CUDAが動く」が、「WindowsのCUDAソフトが動く」わけではない。UE、Postshot、DLSSを使う用途には向かない。**［確認済み／推測］

### 3-2. RTX 5090（32GB）

| 品目 | 価格（税込） | 在庫 | 確認日・出典 |
|---|---|---|---|
| RTX 5090 単体（MSI VENTUS 3X OC） | 1,298,000円 | 在庫あり（TSUKUMO、Joshin、ソフマップ） | 12-13、https://corespec-pc.com/column_gpu_price_trend.html 。12-23も楽天で同額（https://gpu.imaikura.jp/item/rtx-5090 ） |
| BTO最安：パソコン工房 LEVEL-R785-R97X-XKX-MSI（Ryzen 7 9700X、再生メモリ16GB、1TB） | 1,498,000円 | 25台限定、12-25 16:59まで | 12-23、https://ai.watch.impress.co.jp/docs/news/2167463.html |
| 同 Ryzen 9 9950X3D、32GB | 1,648,000円 | 同上 | 同上 |
| ドスパラ GALLERIA XPR7A（16GB／1TB） | 1,729,980円（送料込 1,733,280円） | 翌日出荷 | 12-13、https://corespec-pc.com/column_rtx5090_bto_ranking.html |
| 同 64GB＋2TBに増設 | 1,985,280円（送料込） | 同上 | 同上 |
| FRONTIER FRGBLMB650/SG3（9950X3D、64GB、2TB） | 2,063,100円（送料込） | 受注生産 | 12-13、同上 |

- RTX 5090単体は発売時の約2.8〜3.3倍。［確認済み］
- 1号機がデスクトップで電源と場所に余裕があれば、単体（約130万円）を挿す手もある。1号機の構成が不明なので可否は判断できない。［未確認］
- LLMの速度：Qwen3.6 35B MoE（Q4）が204 tok/s（思考なし、個人ブログ1件、検索要約）。Qwen4-35B-A3B の5090での測定は、探した範囲では見つからなかった。**Mistral 5 Nano（約58GB）は32GBに載らない**。［検索要約］

### 3-3. RTX PRO 6000 Blackwell（96GB）

**単体**

| 品目 | 価格（税込） | 在庫 | 確認日・出典 |
|---|---|---|---|
| Max-Q（価格.com最安、グラプラス） | 2,499,980円 | 在庫あり、3年保証 | ページの日付なし。2tom.jp は12-17に最安 2,499,800円 と記録 |
| Max-Q（e-tokka、Retail箱） | 2,550,000円 | 在庫あり | ページの日付なし、https://kakaku.com/item/K0001768999 |
| Max-Q（アプライド） | 2,569,800円 | 在庫有、1〜3営業日 | ページの日付なし |
| Max-Q（PGダイレクト） | 2,667,500円 | 短納期 | 12-21 |
| Max-Q（パソコン工房） | 2,754,480円 | ― | 12-06、gpuprix |
| Workstation Edition（600W） | 約275.4万〜295.2万円 | ― | 12月／2月、https://j138i.com/2026_gpu_price_info （12-20） |

**完成品（すべて12-13確認、CORE SPEC https://corespec-pc.com/column_rtx_pro_6000_ranking.html 、検索抜粋。個人もWebから注文可と記載）**

| 機種 | 構成 | 価格（税込） | 納期 |
|---|---|---|---|
| サイコム Lepton WS3600Z890 | Max-Q 1枚、最小構成 | 3,339,580円〜 | 7営業日 |
| 同 | Max-Q 1枚、64GB＋2TB＋1000W | 3,585,600円 | 7営業日 |
| 同 Twin | **Max-Q 2枚（192GB）** | 6,729,450円 | 12営業日 |
| サイコム WS4100TRX50A | Threadripper 9960X、128GB ECC、Max-Q 1枚／2枚 | 5,130,270円／8,157,470円 | ― |
| ツクモ QX9A-U265/XBH | Max-Q 1枚 | 3,609,800円〜（64GB＋2TBで 3,782,500円） | 5営業日 |
| Dell Pro Max タワー T2 | **600W版** 1枚、最小 | 3,784,202円〜（128GB ECCで 5,552,697円） | 2027-02-12ごろ届く |
| パソコン工房 SOLUTION-W189-LC270K-BQX | Max-Q 1枚、128GB、4TB | 4,188,100円 | 12-15、https://btoptim.com/gpu/rtx-pro-6000-blackwell-max-q |
| マウス DAIV FW-P9N60 | Threadripper PRO 9995WX、128GB ECC、Max-Q 1枚 | 10,299,800円 | 約14営業日 |

- **注意**：DeepSeekを1枚で動かすにはメモリ160〜195GBが要る（4章）。上の最小構成（16〜64GB）では足りない。メモリを256GBにしたときの価格は調べていない。メモリは値上がりしている（既存メモ `2_メモリ価格.md`）。［未確認］
- Max-Q 2枚機（約673万円）は、4枚機（1,500万〜1,900万円）の35〜45%の価格。［換算］

### 3-4. DGX Station（GB300、ARM）

- 米国の販売店 Exxact の掲載が94,930ドル。pi3g の目安は約10万ドル（税・送料別）、構成により約90,201〜185,000ユーロ。メモリ価格で上がる恐れがあると同社が注記（2026-11）。出典：Tom's Hardware、https://pi3g.com/?p=31780 ［検索要約］
- 円に直すと約1,534万〜1,616万円（税・送料・国内の利ざやを含まない換算）。**日本での価格と販売店は、探した範囲では見つからなかった**（検索語：DGX Station GB300 price availability 2026 Japan 価格）。NVIDIAは「販売パートナーに連絡」としている。
- DGX Station for Windows は、NVIDIA日本語ページがまだ「発売のお知らせ登録」の表示。発売時期は出典で割れる（2026年Q4、2027年）。［検索要約］
- GB300 1基でのDeepSeek 1214：同時1件 486〜548.6 tok/s、32件 1,642〜3,620 tok/s、入力の読み取り 4.6万〜9.4万 tok/s（配布者と利用者の測定）。出典：https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE 、https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-15.md ［確認済み］
- **4枚機とほぼ同じ価格帯で、公式精度のDeepSeekが1件あたりでは同等以上に動く**。ただしARMのLinuxで、3-1と同じ制約（UEやWindowsソフト）がある見込み。国内で買えるかは未確認。［推測］

---

## 4. Max-Q 1枚・2枚で、開発の代替に使えるモデルがどこまで動くか

### 4-1. DeepSeek V4.1 Flash 1214（Index 38、MITライセンス）

| 枚数 | 重み | エンジン・条件 | 同時1件 | 同時多数（合計） | 入力の読み取り | 測定者 | 出典 |
|---|---|---|---|---|---|---|---|
| **1枚** | TrellisMX 2.35bpw、Pool（VRAM 64G＋メモリ、Engramはメモリ） | Flare 0.7.5、**Max-Q 300W**、思考なし、入力512、出力16,384 | **86.71** | 12件 202.11（1件あたり中央値 20.57。最初の1文字まで中央値 6.49秒） | 104.8万トークンを79.0秒（約13,300 tok/s、換算） | 第三者（loFT、12-16） | https://loftllc.dev/en/docs/tech/llm-research/deepseek-v4-1-flash-1214-hyperflare （取得） |
| 1枚 | 同、VRAM 64G＋メモリ（Engramはメモリ） | Flare 0.7.5-lil-dcp、32K／128K入力 | 95.7／97.9 | 16件 212.2／163.0 | 10.0K tok/s（128K） | 配布者 | https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.35bpw-FLARE （検索抜粋） |
| 1枚 | 同、VRAM 69G、Engramはディスク | 同 | 82.1／86.9 | 16件 178.6／236.5 | 9.3K | 配布者 | 同上 |
| 1枚 | TrellisMX 2.65bpw、VRAM 64G＋メモリ180G | 同 | 62.5 | 16件 170.6 | 9.6K | 配布者 | https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.65bpw-FLARE |
| **2枚** | 2.35bpw、全部VRAM | Flare 0.7.5-lil-dcp、**Max-Q 2枚、「325W」と記載**、出力256、思考あり、2回 | **243〜248** | 2件 346〜361、4件 458〜480、8件 653〜654 | ― | 第三者（stondo、12-19） | https://stondo.github.io/posts/deepseek-v4.1-flash-1214-two-rtx-pro-6000-flare/ （取得） |
| 2枚 | 2.35bpw（QAD） | Flare 0.7.5〜0.7.7、RTX PRO 6000（版の記載は抜粋になし） | 191.9〜197.7（128K入力でも 193.7〜197.0） | 8件 548〜566、16件 779〜801 | 22,191〜22,605（128K） | 第三者（Anvil Serving、12-17、12-20） | https://anvilserving.com/findings/2026-12-17-deepseek-v41-flash-1214-qad 、https://github.com/fakoli/anvil-serving/…/2026-12-20-… |
| 2枚 | BVT3（別の圧縮版） | Flare 0.7.10 | 213.9〜220.3 | 8件 764〜768、16件 1,073〜1,142、32件 1,500〜1,525 | 22,040〜22,828 | 第三者（Anvil Serving、12-23） | https://github.com/fakoli/anvil-serving/…/2026-12-23-… |
| 2枚 | 2.35bpw | Flare 0.7.5-lil-dcp、32K／128K | 325.0／280.3 | 16件 1,160／1,144 | 32.5K | 配布者 | 上記HF |
| 2枚 | 2.65bpw、92%がVRAM、残りメモリ | 同、Max-Q | 204〜222 | 8件 552〜553 | ― | 第三者（stondo） | 上記 |
| 2枚 | EXL3 3bpw（1017版か初版。版の記載なし） | CPU併用 | 277〜289（エージェント作業）、214.8〜223.2（46K入力） | 4本 470〜505 | 14,333〜15,244（40K） | 配布者（diffbot） | https://huggingface.co/diffbot/DeepSeek-V4.1-Flash-EXL3-3bpw-2x-RTX-PRO-6000 |
| 2枚 | 1214用のパック、512K入力、6件まで | ― | 283〜285（温度0のコード編集） | 4本 588〜629、6本 638〜682 | 19.6万トークンで最初の1文字まで 14.0〜14.2秒 | 配布者（theogravity） | https://github.com/theogravity/deepseek-flash-v4.1-dual-rtx-6000 |
| **3枚** | **公式精度（MXFP4）、全部VRAM** | Flare 0.7.4、**600W版**、Engramはメモリ | 407.7〜418.6 | 16件 1,926（上限16件） | 68.0K（128K） | 配布者 | https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE/blob/gb202/README.md 、https://www.reddit.com/r/LocalLLaMA/comments/1ykxdjd/ |
| **4枚** | 公式精度 | Flare 0.7.4、**600W版** | 478.6〜482 | 8件 1,568、16件 2,245、64件 4,253〜4,380 | 87.0K〜90.8K | 配布者 | 同上 |

4枚のMax-Qでの第三者測定（1017版、同時1件 733〜817 tok/s）は既存メモ `5_384GBに載るモデル.md` にある。1214版のMax-Q 4枚での第三者測定は、今回も見つからなかった。

**2.35bpw圧縮版の品質**

| 指標 | 値 | 測定者 |
|---|---|---|
| 公式精度とのKL（OOD15） | 0.0387（2.65bpwは0.0321） | 配布者 |
| 最上位候補の一致率 | 91.98%（2.65bpwは92.81%） | 配布者 |
| SWE-bench Verified 100題（2.65bpw） | 71（無圧縮は72） | 配布者 |
| 隠しテストつきのコード課題8題×3回 | 2.35bpw：24/24、450/450。2.65bpw：23/24。ERNIE 5.5 Flash：22/24 | 第三者（stondo）。本人が「課題が易しすぎて品質の順位はつかない」と明記 |
| GSM8K-200／HumanEval-164（別のパック） | 98.5%／98.2% | 配布者（theogravity） |

- 2.35bpwが難しい仕事で公式精度とどれだけ違うかを、第三者が測った資料は見つからなかった。**公式精度でも、難しい実装と自己点検は上位モデルに大きく劣る**（既存メモ `4_DeepSeekの実力.md`）ので、圧縮による差がその上に乗る。［推測］

**2枚・1枚で動かすときの落とし穴（反対側の証拠）**

- loFT：Max-Q 2枚（TP2）で、サーバーは起動するが返答が止まった。ドライバ更新、ReBAR、P2P、IOMMU、ACSの設定を変えても止まり、prefixキャッシュとKV圧縮を切ってようやく短い質問に答えた。**2枚での長時間の安定性と速度は未測定**と本人が書いている。［確認済み］
- stondo：メモリロックの上限（8 MiB）を上げるまで起動しなかった。PCIeの理由で `--bypass-performance-check` を付けている（AM5の一般向けマザーボード）。［確認済み］
- Flareは「研究用の試作」。パッケージは第三者（local-inference-lab）の配布で、DeepSeekやNVIDIAの公式ではない。［確認済み］
- 1枚構成はメモリ160〜195GBを使う。メモリが少ないとEngramをディスクに置くことになり、82〜87 tok/sに下がる（配布者）。［確認済み］

### 4-2. ほかのモデル

| モデル | Index（AA v5.1） | 枚数 | 重み | 同時1件 | 同時多数 | 測定者・出典 |
|---|---|---|---|---|---|---|
| Mistral 5 Flash（422B） | 37 | **2枚**＋メモリ256GiB以上 | 専門家部は公式のMXFP4のまま、幹だけEXL3。KL 0.00336 | 135.2〜237.3（課題による。400W上限） | 4件 224.5〜314.5、8件 323.5〜378.9。入力の読み取りは 1.4K〜2.1K tok/sと遅い | 開発元（vLLM-Moet、12-19）。https://github.com/kacper-daftcode/vLLM-Moet/blob/main/docs/benchmarks/nemochonk-flash-422b-pro6000-2026-12-19.md |
| 同 | 37 | 4枚 | 無改変の公式ファイル（幹はBF16） | 241.9〜355.4 | 4件 571.2、8件 772.0。入力 7.4K〜8.6K | 同上 |
| Mistral 5 Nano（95B） | 33（発売日の旧版指数では36） | **1枚** | 公式（MXFP4、約59GiB）、文脈262K | 118（普通の文章、MTP 2）〜154 | ― | 利用者（yannicklevederpvtl、12-18まで）。https://www.contextstudios.ai/local-ai/yannicklevederpvtl--nemochonk-nano-humming-vllm-mtp2-1x-rtx-pro-6000.md （取得） |
| ERNIE 5.5 Flash Preview | 見つからなかった | 2枚 | FP4 | 179〜201 | 8件 701〜725 | 第三者（stondo） |
| Qwen4-35B-A3B | 24 | 1枚（5090でも可） | ― | 5090での測定は見つからなかった | ― | ― |
| Qwen3.8-27B | 見つからなかった | 1枚 | Q4_K_M 17.9GB | 約67 tok/s（RTX PRO 6000、推定値と書くサイトあり） | ― | 検索要約。裏は取れていない |

- 比較：同じMistral 5 NanoがMac M5 Ultra 256GBで102 tok/s（3.0bit圧縮版、開発元 botdevhq）。Max-Q 1枚の118〜154と大差はない。出典：https://www.contextstudios.ai/local-ai/botdevhq--nemochonk-nano-bg4v3-mlx-serve-1x-m5-ultra-256gb.md ［確認済み］
- Mistral公式の必要機材は「8×H100、4×H200、2×B200、2×B300」。RTX PRO 6000は公式の一覧にない。［確認済み、https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview ］

**1枚で「開発の代替」になるかの見立て（推測）**：Index 33のMistral 5 Nanoが1枚の上限。DeepSeek（38）の圧縮版も1枚で87 tok/s出るが、メモリが要り、Mac 512GBの公式精度（61.6〜86.1）と同じ速度帯になる。2枚ならIndex 37〜38の2モデルが190〜250 tok/sで動く。上位モデル（Claude Fable 5.2はIndex 62）との差は、枚数では縮まらない。

---

## 5. クラウドのGPUを時間借りする場合

### 5-1. 1時間あたりの料金（オンデマンド、1枚あたり）

| GPU | 安い側 | 中ほど | 高い側 | 確認日・出典 |
|---|---|---|---|---|
| RTX PRO 6000 Blackwell 96GB | 1.20ドル（Vast.ai）、1.69ドル（RunPod Community）、1.89ドル（EcoHash） | 2.16〜2.69ドル（QuantaCloud、RunPod Secure）、中央値 2.40〜2.41ドル | 3.00ドル（Akamai）、3.15ドル（Verda）、4.50〜4.90ドル（Google、Oracle、CoreWeave）、4.88〜5.80ドル（AWS東京 g7e） | 12-18〜12-21。https://www.runpod.io/pricing 、https://gpuledger.dev/providers/verda/rtx-pro-6000 、https://perunitprice.com/gpu-cloud 、https://www.amcompute.com/gpu-cloud-prices 、https://taipeiledger.com/gpu |
| 同（国内、円建て） | 292円〜（PowerPod）、358円〜（ONIE） | 380円（HelloCloud、税込、**参考価格**） | ― | 11-30〜12-13。https://hello.ai/cloud/articles/rtx-6000-rental-price （販売店自身の比較記事） |
| RTX 5090 32GB | 0.45ドル（Vast.ai） | 0.69〜0.72ドル（RunPod Community） | 1.39ドル（RunPod Secure） | perunitprice、computescreener |
| H100 SXM 80GB | 1.79〜2.33ドル（Vast.ai） | 3.99〜4.59ドル（Together、Runpod、Nebius、Crusoe、Lambda） | 6.88〜12.29ドル（AWS、CoreWeave、Google、Azure） | 12-22。https://gomining.com/blog/gpu-rental-prices |
| H100（国内） | **990円**（さくら 高火力 VRT、税込、月額385,000円） | 1,398円（ConoHa、税込） | ― | 12-19。https://ai-lifeline.org/jp/gpu 、https://ai-bench-lab.jp/local-llm-cloud-gpu-comparison |
| H200 141GB | 2.68〜3.31ドル | 4.47〜5.40ドル | 7.91〜10.60ドル | gomining、amcompute |
| B200 180GB | 3.69ドル（CivoCloud） | 7.69〜8.99ドル（Lambda、Nebius、Crusoe、Runpod） | 14.24〜14.38ドル（AWS、CoreWeave） | 同上 |
| B300 288GB | 5.34ドル | 9.29〜9.95ドル | 15.00〜18.80ドル | 同上。国内はHelloCloudが1,480円（参考価格） |

**4枚をまとめて借りる場合（RTX PRO 6000 ×4、1台）**

| 提供元 | 4枚の1時間料金 | 円換算 | 付くもの | 出典 |
|---|---|---|---|---|
| Verda（スポット） | 6.30ドル | 1,018円 | 120 vCPU、360GB | gpuledger、12-21 |
| EcoHash | 7.56ドル | 1,222円 | 64 vCPU、384GB、「今使える」 | https://ecohash.com/gpu/rtx-pro-6000 |
| QuantaCloud | 8.66ドル | 1,399円 | 60 vCPU、576GB | https://gpuperhour.com/providers/quantacloud/rtx-pro-6000-blackwell |
| Akamai | 12.00ドル | 1,939円 | 64 vCPU、704GB、4TB | https://cloudpack.jp/service/cloud-service/akamai-gpu.html |
| Verda（オンデマンド） | 12.60ドル | 2,036円 | 120 vCPU、360GB | gpuledger |

- 値動き：RunPodのRTX PRO 6000は1か月で+8.3%、B200は+9.0%（https://computescreener.com/providers/runpod ）。Nebiusは12-17に固定料金をやめ変動料金に移ると発表。**クラウド料金は上がる向き**。［確認済み］
- クラウドのRTX PRO 6000は多くがServer Editionか600W版で、Max-Qではない。［確認済み（Verda、AWS）］

### 5-2. 何時間なら買うより安いか（試算）

**式**：損益分岐の時間 ＝ 購入価格 ÷ 1時間あたりの借り賃。月あたり ＝ それ ÷ 使う月数。

**前提**：為替161.6円。購入側には電気代、設置場所、故障、売却額を入れていない。クラウド側にはストレージ代（止めている間もかかる）、データ転送、起動の待ち時間、モデルの入れ直し（DeepSeekは約480GiB）を入れていない。高速化（キャッシュなど）は計算に関係しない。税の扱い：購入は税込、ドル建てのクラウドは税の表記なし。

| 比べるもの | 購入価格 | 借り賃（1時間） | 損益分岐（総時間） | 3年で割ると（月） | 5年で割ると（月） |
|---|---|---|---|---|---|
| Max-Q 4枚機 対 4枚のクラウド | 1,500万〜1,900万円 | 1,222〜2,036円（7.56〜12.60ドル） | 7,367〜15,552時間 | **205〜432時間** | 123〜259時間 |
| Max-Q 1枚機（サイコム）対 1枚のクラウド | 3,339,580〜3,585,600円 | 273〜509円（1.69〜3.15ドル） | 6,561〜13,129時間 | **182〜365時間** | 109〜219時間 |
| 同 対 国内HelloCloud | 同上 | 380円 | 8,788〜9,436時間 | 244〜262時間 | 146〜157時間 |
| Max-Q 2枚機（サイコム Twin）対 2枚のクラウド | 6,729,450円 | 546〜1,018円（3.38〜6.30ドル） | 6,610〜12,320時間 | **184〜342時間** | 110〜205時間 |
| RTX 5090 PC 対 5090のクラウド | 1,498,000〜2,063,100円 | 112〜225円（0.69〜1.39ドル） | 6,669〜18,502時間 | **185〜514時間** | 111〜308時間 |

- 月に182〜205時間は、平日1日あたり約8〜9時間（月22日として計算）。**CUDAの作業が「平日の日中ずっと」より少ないなら、3年では借りるほうが安い**。それを超えて常時動かす（開発の代替として1日中待機させる）なら、購入が安くなる。［換算］
- 開発の代替として使うLLMは、仕事中は常に待機させる使い方になる。月200時間を超える見込みが高い。一方、UE、Blender、動画生成、Splattingは、使う時間が月200時間に届かない人が多い。**ただしUEとBlenderの画面操作は、クラウドでは遠隔画面になり使い勝手が落ちる**。［推測］
- データを外に出せない仕事は、国内の事業者（HelloCloud、さくら）か購入に限られる。［推測］

---

## 6. 「Mac Studio M5 Ultra 512GB＋小型のCUDA機」対「Max-Q 4枚の1台」

Mac 512GB（1TB SSD）は 3,973,800円（税込、Apple直販、11-30時点で注文可、納期10〜15週間。既存メモ `6_Mac_M5_Ultra_512GB.md`。**12-23当日の表示は今回も確かめていない**）。

### 6-1. 価格（換算）

| 組み合わせ | 合計（税込） | 4枚機（1,500万〜1,900万円）に対する比率 |
|---|---|---|
| Mac 512GB ＋ 1号機（RTXが入っている場合） | 3,973,800円 | 21〜26% |
| Mac 512GB ＋ GB10 128GB機（在庫あり） | 5,371,790〜5,371,800円 | 28〜36% |
| Mac 512GB ＋ RTX 5090 PC | 5,471,800〜6,036,900円 | 29〜40% |
| Mac 512GB ＋ Max-Q 1枚機（サイコム） | 7,313,380〜7,559,400円 | 38〜50% |
| Mac 512GB ＋ Max-Q 2枚機（サイコム Twin） | 10,703,250円 | 56〜71% |
| （参考）Max-Q 2枚機だけ | 6,729,450円 | 35〜45% |
| （参考）Max-Q 1枚機だけ | 3,339,580〜3,585,600円 | 18〜24% |

### 6-2. できること、できないこと

| 用途 | Mac 512GB＋Max-Q 1枚機 | Mac 512GB＋RTX 5090 PC | Mac 512GB＋GB10機 | Max-Q 4枚の1台 |
|---|---|---|---|---|
| DeepSeek 1214、公式精度、同時1件 | Macで 61.6〜86.1 tok/s（第三者、ファン最大固定、思考なし） | 同左 | 同左 | 479〜482（配布者、600W版）。1017版のMax-Q第三者測定は733〜817 |
| 同、同時8件の合計 | Macで 69.5〜134.2 | 同左 | 同左 | 1,568（配布者）。1017版は1,968〜2,069 |
| 同、13万トークンの入力を読む | Macで 28〜86秒 | 同左 | 同左 | 約1.5秒（配布者） |
| DeepSeek 圧縮版をCUDA側で | 1枚で 86.7 tok/s（メモリ160GB以上が条件） | 載らない | 載らない（2台以上が要る） | ― |
| Mistral 5 Nano | CUDAで118〜154、Macで約102 | Macで約102 | 速度は見つからなかった | 動く（4枚での測定は見つからなかった） |
| UE（画面、Lumen、Nanite、Path Tracer、DLSS） | CUDA機で全部可。Macは一部が実験的・ベータ | 可 | **公式のエディタなし** | 可。ただし使うのは1枚 |
| Blender Cycles | Max-Q 1枚とM5 Ultraがほぼ同点。2台に仕事を分けられる | 同左（5090とほぼ同点） | 未確認 | 4枚で約3.3倍（5090での販売店測定） |
| 動画生成（16bit、80GB級） | 可（1本ずつ） | FP8とCPU退避で可、約2倍遅い | 可だが5090の2.4〜5.5分の1 | 可、4本並行 |
| Gaussian Splatting、3D生成 | 可 | 可（32GBまで） | Linux版のみ。Postshot不可 | 可（使うのは1枚。gsplatだけ複数可） |
| Omniverse／Isaac Sim | 可（「理想」の構成） | 可（「良」以上） | Isaac Simは可、制約あり | 可 |
| 16bit LoRA（40Bまで） | 可 | QLoRAのみ | 未確認 | 可、4本並行 |
| DeepSeek 公式精度で64件同時、KV 2,238万トークン | **不可** | 不可 | 不可 | **可** |
| Mistral 5 Flash の無改変の公式ファイル | 不可（Macでは別形式で動く。既存メモ6の4章） | 不可 | 不可 | 可 |
| 2モデルを同時に常駐（例：Macで大きなLLM、CUDAで動画やUE） | **可（2台なので干渉しない）** | 可 | 可 | LLMが4枚を使うと、UEや動画と取り合いになる |
| 納期 | Mac 10〜15週間、CUDA機 7営業日 | Mac 10〜15週間、PC 翌日〜 | Mac 10〜15週間、GB10 1〜3営業日 | 既存メモ `3_国内販売店.md` 参照 |
| 消費電力（最大） | Mac 385W（Apple公表）＋CUDA機（Max-Q 300W＋本体） | Mac 385W＋5090機（カード575W＋本体） | Mac 385W＋GB10（ACアダプタ240W） | カードだけで1,200W |

- **偏りの明記**：Macの値は第三者の実測（1214版）。4枚機の1214版の値は配布者の測定で、カードは600W版。Max-Q 4枚の第三者測定は1017版しかない。同じ条件での比較になっていない。
- 2台構成の弱点：機械が2台になる（OSが2つ、置き場所、モデルの二重管理）。Macの512GBは受注生産で、前の世代では512GB構成が途中で販売終了になった前例がある（既存メモ6）。
- **MacにNVIDIAのGPUを外付けする道**：2026年4月にAppleが tiny corp の TinyGPU ドライバを承認し、Thunderbolt／USB4経由でNVIDIAのGPUを計算に使えるようになった。ただし tinygrad 用の計算専用で、画面出力なし。**CUDAのソフトがそのまま動くわけではない**。出典：https://pc.watch.impress.co.jp/docs/news/2099980.html 、Tom's Hardware（検索要約）。［検索要約］

---

## 7. 反対側の証拠：4枚でなければできない作業の実例

| 作業 | 4枚での実測 | 3枚以下ではどうなるか | 出典・区分 |
|---|---|---|---|
| DeepSeek 1214 を公式精度で、多数同時に | 64件で 4,253〜4,380 tok/s。KV 2,238万トークン（75.0GiB）。2周の耐久試験で装置エラー0 | 3枚は公式精度で16件まで、KV 202万トークン（5.2GiB）。128K×16件を載せるには preview 版のエンジンが要る。2枚は圧縮版になる | 配布者。確認済み |
| DeepSeek 1214 の長い入力を速く読む | 128Kを1.50秒（87.3K tok/s） | 3枚 1.94秒、2枚（圧縮版）約4〜6秒（22〜32K tok/s）、1枚 約13秒（10K tok/s） | 配布者、Anvil Serving。換算 |
| Mistral 5 Flash を無改変の公式ファイルで | 355.4 tok/s、8件 772、1M文脈、KV 175万 | 2枚は幹をEXL3にした版（135〜237 tok/s、文脈393K、メモリ256GiB以上）。3枚はGGUFなら載るが「vLLMは通常2枚か4枚」 | 開発元（vLLM-Moet）、https://dreamrig.pl/en/blog/mistral-5-nemochonk-local-gpu-requirements 。確認済み |
| Inkling 2 Small（Index 28） | 1枚あたり86.5GiBで載る（余裕7.8GiB） | 載らない | 既存メモ5。確認済み |
| Kimi K3.1 Pro（Index 43）の1.15bpw版 | VRAM 256GiB＋メモリ372GiBで同時1件 40.4 tok/s（品質の劣化は小さくない） | 見つからなかった | 既存メモ5。確認済み |
| GLM-5.3（7,530億）EXL3 3.08bit | 同時1件 100〜118、32件 646 tok/s | 見つからなかった | 既存メモ5 |
| 動画生成を4本並行 | 「2〜4枚は2〜4本の仕事を同時に」 | 枚数ぶんだけ | 販売店2社の解説（ete.ua、eurokommerz.at）。実測ではない |
| Cyclesの最終レンダリング | 1枚の約3.3倍（RTX 5090、1場面） | 2枚で1.31〜1.96倍 | 販売店の測定 |
| 複数GPU推論の高速化の研究 | Flare、vLLM-Moet、TrellisMXなどの開発者は2〜4枚のRTX PRO 6000を使っている。4枚がないと4枚構成の最適化は試せない | 2枚、3枚の構成の研究はできる | 確認済み（各リポジトリ） |

**4枚の必要性を弱める証拠**

- 利用者の回答は「討論は入れない。今の開発の代替」。同時64件の合計速度は、1人の開発では使い切れない。同時1件で比べると、2枚の圧縮版（192〜248）と4枚の公式精度（479〜482）の差は約2〜2.5倍。［換算。必要な同時数は利用者の回答からの推測］
- CUDAソフトのうちUE、Blenderの画面、ComfyUI、Splattingは1枚しか使わない（2-2）。
- 2027年の大きなモデル（Kimi K3.2 Flash など）が4枚に載るかは未確定。Kimi K3.2 Flash は12-19時点で未発表、大きさは不明（https://kimi-k2.org/kimi-k3-2-flash 、非公式の追跡サイト）。既存メモ5の「判断を分ける未確定事項」は、今も未確定のまま。［確認済み（未発表であること）］

**4枚の必要性を強める証拠**

- 2枚・1枚の構成は、第三者の報告に不具合がある（4-1の落とし穴）。4枚のMax-Q機には、ワークステーション級の基板での第三者の成功例（puretensor）がある。
- 圧縮版の品質を難しい仕事で確かめた第三者の資料がない。公式精度にこだわるなら3枚以上。
- クラウド料金は上がっている（5-1）。長く常時使うなら購入が安い（5-2）。
- エージェントを何本も並行で走らせる開発（サブエージェント、並行の作業）をするなら、同時8〜16件の合計速度が効く。「討論は入れない」と「並行のエージェントも使わない」は別の話で、後者は未回答。［推測］

---

## 8. 見つからなかったもの、確かめていないもの

| 項目 | 探した範囲 |
|---|---|
| 1号機のGPUの型番とVRAM | 利用者に聞かないと分からない。**これが分かれば、CUDAソフトのために買い足すものの有無が決まる** |
| 利用者が使いたいCUDAソフトの具体名 | 未回答。1章は候補の洗い出しで、該当するかは不明 |
| Max-Q 4枚での1214版の第三者測定 | 既存メモの範囲と今回の検索（DeepSeek V4.1 Flash 1214 three／four RTX PRO 6000） |
| 2.35bpw圧縮版の、難しい仕事での第三者による品質評価 | 検索語：DeepSeek V4.1 Flash two RTX PRO 6000 Flare 2.35bpw |
| Max-Q（300W）での動画生成・Cyclesの複数枚の測定 | 動画の測定は600W版。Cyclesの複数枚はRTX 5090 |
| RTX 5090でのQwen4-35B-A3Bの速度 | 検索語：RTX 5090 32GB local LLM benchmark December 2026 Qwen4-35B-A3B |
| DGX Station（GB300）の日本での価格と販売店 | 検索語：DGX Station GB300 price availability 2026 Japan 価格 |
| メモリ256GBにしたMax-Q 1枚機の価格 | 調べていない |
| 間取り→3Dの個別ソフトのGPU要件 | 検索1回。多くがクラウド処理 |
| DLSSのMac対応 | 検索で記述が得られなかった。「NVIDIA専用」は未検索の知識 |
| MLXでのLoRAの速度とCUDAとの比較 | 調べていない |
| Mac 512GBの12-23当日の価格と納期 | 今回は調べ直していない（既存メモ6の値を使った） |
| クラウドでの4枚機の実際の空き状況 | 掲載の「今使える」表示のみ。借りて確かめてはいない |

## 9. 直接開けなかった資料

- 販売店、Epic、NVIDIA、Hugging Face、GitHubのページは、すべて検索サービス（Parallel Search）の取得機能か検索抜粋を通して読んだ。この環境から各サイトへ直接はつないでいない。
- 「検索要約」と書いた行（vLLM、TRELLIS、Hunyuan3D、Isaac Sim、Unsloth、DGX Station、TinyGPU、為替、Blenderの複数GPUの一部）は、検索ツールの要約文だけで確認した。原文の数字と食い違う恐れがある。
- ELSAのPGX（715,000円）は取得日が2026-06-29の古いページで、現在の価格としては扱っていない。
