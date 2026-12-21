# 2号機はMax-Q 4枚が前提、それでも50 tok/sは未保証

> **訂正（2026-12-22、GPTによる独立評価2本と照合した後）**
>
> 1. **予算判定を訂正します。今の価格では、推奨構成は予算を約100〜150万円超えます。**
>    - 初版の約1,411万円は、64GB RDIMMを1枚¥279,125（OLIOSPEC）で計算した値でした。この価格は品切れの表示で、購入の根拠になりません。
>    - 掲載価格¥577,500（こちらも在庫なし）で計算すると、③は¥16,494,007になります。下の新候補I（Xeon 6521P構成）でも約¥16,057,565です。いずれも200V工事を含まず、9975WX案はクーラー代も含みません。
>    - 1,500万円に収めるには、64GB 1枚の単価が9975WX案で約¥390,000以下、6521P案で約¥445,000以下である必要があります[推定、GPU¥2,569,800×4で計算]。RAMは見積もり待ちの扱いとし、単価か値引きを発注の条件に加えます。
> 2. **合格ラインを2段に分けます。**
>    - **動作確認の合格**：0kで36 tok/s以上、32kで43 tok/s以上です。配布者の値の90%で、配布どおりに動いているかを見る線です。
>    - **目標達成**：0kと32kの両方で中央値50 tok/s以上です。依頼の目標はこちらで、初版の書き方は購入合格と目標を混同させるものでした。
> 3. **CPU・基板の対抗候補として「I：Xeon 6521P＋ASRock Rack GNRD8-2L2T」を追加します。**
>    - CPU・クーラー・基板の合計は約¥565,400で、9975WX＋WRX90E（約¥1,001,842＋クーラー）より約44万円安くなります。
>    - Flare経路ではCPUがExpertを演算しないため、速度差は出ない見込みです[推定]。
>    - ただし、Flareを同じ構成で動かした公開例はありません。WRX90側には、DeepSeek V4.1 Flashで4枚を動かした実例があります。
>    - 結論：両案の相見積もりを取り、検収試験に応じる販売店の構成を選びます。
> 4. **12チャネルと4枚の両立について訂正します。** 一般的な基板では見つかりませんでしたが、サーバー機なら両立できます（GIGABYTE G293-Z23-AAM1 Rev.3.x、ASUS ESC4000A-E12）。ただしE8の速度にRAM帯域は効かないため、推奨は変わりません。
> 5. **5枚構成（G）について補足します。**
>    - PGダイレクトに、4枚を載せたSupermicro AS-4125GS-TNRT（EPYC 9374F×2、512GB DDR5-4800）が税込¥12,078,000で掲載されています。これに5枚目を足すと約¥14,627,800＋諸費用です。ただし、今も購入できるか、5枚目を取り付けられるかは未確認です[要見積]。
>    - 4Uのラックサーバーで、ファンは毎分約11,500回転です。2ソケットのため、GPU間通信がCPUをまたぎます。壁側の電力は約2.0〜2.6kW[推定]です。居室への設置には向きません。
> 6. **4枚目（ランク3）が重い理由を補足します。** 配布コードは3,072列に32列のパディングを加えて3,104列とし、128列単位のタイルで752／752／752／848列に分けています。物理的な4枚目が遅くなるかは、ランクとスロットの対応を入れ替えて測ります。
>
> 以下の本文は初版のままです。金額と合格条件は、この訂正を優先してください。

**結論として、元案A（EPYC 9575F＋H13SSL-NT＋96GB×12＋Max-Q 2枚）は見送りです。代わりに、Threadripper PRO 9975WX＋ASUS Pro WS WRX90E-SAGE SE＋DDR5-6400 64GB×8（512GB）＋RTX PRO 6000 Max-Q 4枚（案③、先行案Eとほぼ同じ構成）を、販売店の検収試験に合格することを条件に発注するよう勧めます。** 部品代は税込で約1,411万円です（国内実売、2026-12-21時点、クーラーは価格未確認のため除外）。**（訂正：この金額のRAM単価は品切れ表示の価格でした。在庫のある価格に近い単価では約1,606万〜1,649万円となり、予算を約100〜150万円超えます。冒頭の訂正を参照してください。）**

判断の決め手は、CPUではなくソフトウェアの配布形態でした。Kimi K3.1 Pro E8 1.15bpwが公開しているFlare用パッケージは、5枚用（TP5、全重みをVRAMに置く）と4枚用（TP4、RAMからExpertを補給）の2種類だけです。2枚用（TP2）のパッケージは存在しません。Flareはコア（実行用パッケージ）をGPU枚数に固定しており、`--gpus`を指定しても重みは再分割されません（[HF](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)、[Flare QUICKSTART](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/QUICKSTART.md)）。つまり**2枚の構成では、RAMをいくら積んでもKimi E8は起動しません。**

**50 tok/sについては、4枚でも0kでは届かない見込みです。** 配布者が4枚用パッケージで実測した値は、0kで40.4 tok/s、32kで47.9 tok/sです。ただしこれはMax-Q 2枚とWorkstation 450W 2枚の混成で、メモリクロックも上げた環境の数字です。Max-Qだけの構成では、0kで約34〜40 tok/s、32kで約41〜48 tok/sと推定します。

50 tok/sを実測で上回っている構成は、5枚用パッケージ（全重みをVRAMに置く）の102.7 tok/sしか見つかりませんでした。5枚構成は部品代が約1,547万円で予算を超えます。さらに、5枚目を物理的に挿す方法を確認できていません。したがって、50 tok/sを必須条件とする場合、今の予算と実績のある構成では購入を確定できません。

**調査日**：2026-12-21〜22

**数値の区分**：

| 表記 | 意味 |
|---|---|
| [同実測] | 同一構成の実測（購入候補の実機による直接測定。今回は存在しない） |
| [別実測] | 別構成の参考実測 |
| [仕様] | メーカーまたは配布者が示した仕様・設定値 |
| [理論] | 理論値 |
| [推定] | 推定 |
| [未確認] | 未確認 |

**価格の区分**：[国内実売]、[海外参考]、[要見積]

**単位**：GB＝10⁹バイト、GiB＝2³⁰バイト。

---

## 1. 購入判断：元案は見送り、WRX90＋Max-Q 4枚＋512GBを検収条件付きで

### 推奨構成（案③）

| 項目 | 推奨 | 根拠の要点 |
|---|---|---|
| CPU | AMD Threadripper PRO 9975WX（32コア、CCD 4基） | Flareは重みをGPUへ転送して演算するため、CPUにはExpert演算をさせない設計です（[未確認]、後述）。CPUに求めるのは、PCIe Gen5のレーン数とRAMからのDMA供給です。9975WX＋512GB＋Max-Q 4枚の構成では、DeepSeek V4.1 FlashをFlareで動かした実績があります（[Level1Techs](https://forum.level1techs.com/t/deepseek-v4-1-flash-1017-at-5-037-tok-s-c64-and-817-tok-s-c1-on-4x-rtx-pro-6000-blackwell-max-q-with-nvidia-flare-v0-7-4/262032)） |
| マザーボード | ASUS Pro WS WRX90E-SAGE SE | 7本のスロットはすべてCPU直結で、PCIeスイッチはありません。ASUSは4枚時にスロット1/3/5/7を推奨しており、4本ともGen5 x16です（[ASUSマニュアル](https://dlcdnets.asus.com/pub/ASUS/mb/SocketsTR5/Pro_WS_WRX90E-SAGE_SE/E27563_Pro_WS_WRX90E-SAGE_SE_EM_V4_WEB.pdf)）。同じ基板に9965WXとMax-Q 4枚を載せ、4枚ともGen5 x16で認識した公開記録があります（[bench](https://docker.local-inference-lab.ai/bench/collectives/mY37E7CJd6IK)） |
| RAM | DDR5-6400 ECC RDIMM 64GB×8（512GB＝476.8GiB）。8チャネルすべてに1枚ずつ挿します | 4枚用パッケージは、ホスト側に`--pool-ram 412G`を確保し、Expert 372.27GiBの全量をRAMに常駐させます[仕様]（[TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)）。512GBは成立する最小の容量です |
| GPU | RTX PRO 6000 Blackwell Max-Q 96GB（300W）×4（VRAM公称384GB） | Kimi E8を起動できる最小の枚数です |
| 部品代合計 | 初版では約1,411万円としましたが、RAMを品切れ価格で計算していました。**訂正後は約1,649万円（64GB¥577,500の場合）で、RAM単価は要見積です。** 200V工事と、価格未確認のクーラーは別に加算します | 内訳は第5章の部品表 |
| 50 tok/sの見込み | 0k：**約34〜40 tok/s**[推定]で未達の見込み。32k：**約41〜48 tok/s**[推定]で境界付近 | 配布者の実測40.4／47.9 tok/s[別実測]に、Max-Qだけの構成による低下として0.85〜1.0倍を掛けた値です。この係数は私の仮定です |

この推定幅の根拠は第4章で示します。配布者の数値はGPUが混成で、メモリクロックも上げてあるため（[TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)）、そのまま当てはめることはできません。購入候補の実機でKimi E8を測った値は存在しません。

### 元案（A）の判定：見送り

決定的な理由は次の3点です。

| # | 理由 | 根拠 |
|---|---|---|
| 1 | **2枚ではKimi E8が起動しない** | TP2用のパッケージがなく、公開されているツールでも作れません。計算上、仮にTP2用パッケージができても、転送待ちをゼロとした場合でも、1回の検証で平均2トークンが確定する条件（以下a≈2）では約36 tok/sが上限です[推定] |
| 2 | **1,152GBのRAM（約586万円）が、Kimi E8の速度にほとんど寄与しない** | Flare経路のRAMは、PCIe経由でGPUへ送るための元データ置き場にすぎません。12チャネルの帯域は、GPU 1枚あたり約57GB/sのPCIeリンクに隠れます[推定] |
| 3 | **H13SSL-NTは4枚化の道を塞ぐ** | x16スロットは3本しかありません。4枚目を挿すには、MCIOをx16に束ねる未検証の経路か、基板交換が必要です（[MNL-2545](https://www.supermicro.com/manuals/motherboard/H13/MNL-2545.pdf)） |

---

## 2. 比較表：4枚にしないとKimi E8は起動せず、RAMを増やしても速度は変わらない

### 2-1. ①〜⑤の各最適構成

各案のプラットフォームは、第1章の結論に合わせて最適なものを選んでいます。2枚固定の案だけはEPYCの12チャネル版も併記しました。

**表の前提**：

| 項目 | 前提 |
|---|---|
| 費用 | 国内実売の部品代合計です。RAMはOLIOSPECの取り寄せ単価（64GB ¥279,125、96GB ¥488,125、128GB ¥721,875）を使いました（[OLIOSPEC](https://www.oliospec.com/shopbrand/ct1587)）。GPUはアプライドの在庫品¥2,569,800を使いました（[Applied](https://shop.applied-net.co.jp/view/item/000000444180)） |
| 共通部品 | 電源・SSD 2枚・ケースの計¥592,965を含みます |
| 3年総保有コスト（TCO） | 初期費用＋200V工事10万円（上限で計上）＋電気代です。電気代は¥40/kWh、24時間連続稼働、平均消費電力を4枚で1.5kW、2枚で1.0kWと仮定しました（[TEPCO](https://www.tepco.co.jp/ep/private/plan/chargelist01.html)）。電力は実測値ではなく推定です |

| 案 | 最適構成 | Kimi E8の起動 | 0k／32kの生成速度 | 主な律速要因 | ピーク電力（AC） | 騒音 | 初期費用 | 増設後の累計 | 3年TCO |
|---|---|---|---|---|---|---|---|---|---|
| ① 2枚＋512GB | 9975WX＋WRX90E＋64GB×8 | **不可**（TP2用パッケージなし） | —（DeepSeek V4.1 FlashはTP2で243〜248 tok/s[別実測]） | GPU枚数 | 約1.35〜1.45kW[推定] | 2枚分 | ¥8,967,407 | — | ¥10,118,607 |
| ② 2枚＋1TB以上 | (a) 9355P＋H13SSL-NT＋96GB×12（1,152GB）<br>(b) 9975WX＋WRX90E＋128GB×8（1,024GB） | **不可** | 同上。RAMの効果はCPUでExpertを演算するエンジン（別の量子化版が必要）に限られます | GPU枚数 | 約1.35〜1.45kW[推定] | 2枚分 | (a) ¥12,673,185<br>(b) ¥12,509,407 | — | (a) ¥13,824,385<br>(b) ¥13,660,607 |
| **③ 4枚＋512GB（推奨）** | 9975WX＋WRX90E＋64GB×8 | **可**（`--pool-ram 412G`でExpert全量をRAMに常駐） | 約34〜40／約41〜48 tok/s[推定] | 最も遅いランクの転送待ち、GPUの演算 | 約1.9〜2.1kW[推定]。**200Vが必須** | 腕を伸ばした距離で約52dB[別実測] | ¥14,107,007 | — | ¥15,783,807 |
| ④ 4枚＋1TB以上 | 9975WX＋WRX90E＋128GB×8 | 可 | ③と同じ[推定]。Expertはすでに100%がRAMにあります | 同上 | 同上 | 同上 | ¥17,649,007（**予算超過 約265万円**） | — | ¥19,325,807 |
| ⑤ 2枚→4枚 | ①と同じ構成で始めます。GPUはスロット1・5に挿し、4枚化のときに3・7を追加します。電源と200Vは最初から用意します | 2枚の間は**不可**、4枚化した後は可 | 4枚化した後は③と同じ | 同上 | 同上 | 同上 | ¥8,967,407 | ¥14,107,007（GPUの価格が変わらない場合） | ¥15,608,607（12か月目に増設した場合） |

**容量の補足**：

- **①の512GB**：12チャネルでは均等に配置できません。12チャネルで実装できる近い容量は、32GB×12＝384GB（約191万円）と64GB×12＝768GBです。
- **②の1,024GB**：12チャネルではやはり均等になりません。12チャネルなら1,152GB、8チャネルなら128GB×8＝1,024GBが実装できる近い容量です。
- **騒音**：Max-Q 4枚を密着させた事例では、内側のカードが92°Cでスロットリングしました。カードの間に1スロット分の空きを作ると、85〜88°C、腕を伸ばした距離で約52dB（スマホアプリでの測定）になりました（[Level1Techs](https://forum.level1techs.com/t/wip-blackwell-rtx-6000-pro-max-q-quickie-setup-guide-on-ubuntu-24-04-lts-25-04/230521/320)）。

### 2-2. 同一条件での2枚対4枚：Kimi E8では比較できない

Kimi E8では、2枚と4枚を同じ条件で比べることはできません。理由は3つあります。

- **パッケージが違う**：比べるには並列化方式（TP2とTP4）が必ず変わり、Expertのランク分割も変わります。しかもTP2用のパッケージは存在しません。
- **TP4の前提**：4枚用パッケージは、`--gpus 0,1,2,3`と「4枚のSM120 GPUのピアアクセス」を前提にしています（[TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)）。
- **TP2版は自作できない**：Kimi E8の量子化形式（`kimi31_e8_contract_c.v1`）に対応したレシピとパッキング用のツールが公開されていません（[recipes kimi.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md)）。

参考になるのは、モデル化による次の推定だけです[推定]。

- **TP2**：GPUごとの重み読み出しと演算だけで、1回の検証に約51ms（45〜60ms）かかります。転送をゼロにしても、a=2では約36 tok/sが上限です。
- **TP4**：同じ時間は約25.6msです。

DeepSeek V4.1 Flashなら両方の実測がありますが、どれも別構成の参考実測で、量子化もホストも違います。

| 枚数 | 量子化・ホスト | 生成速度（同時リクエスト1件） | 出典 |
|---|---|---|---|
| 2枚 | TrellisMX 2.35bpw、AM5ホスト | 243〜248 tok/s | [stondo](https://stondo.github.io/posts/deepseek-v4.1-flash-1214-two-rtx-pro-6000-flare/) |
| 4枚 | ネイティブMXFP4、9975WX、512GB | 817 tok/s | [Level1Techs](https://forum.level1techs.com/t/deepseek-v4-1-flash-1017-at-5-037-tok-s-c64-and-817-tok-s-c1-on-4x-rtx-pro-6000-blackwell-max-q-with-nvidia-flare-v0-7-4/262032) |

量子化、ホスト、パッケージが同時に変わっているため、この差をGPU枚数の効果とは断定できません。

### 2-3. CPU・RAMの効果：Flare経路では帯域差がほぼ消える

**チャネル数とメモリ速度の理論値**は次のとおりです[理論]。

| 構成 | 理論帯域 |
|---|---|
| 12ch DDR5-6400 | 614.4GB/s |
| 12ch DDR5-6000 | 576GB/s |
| 12ch DDR5-5600 | 537.6GB/s |
| 8ch DDR5-6400 | 409.6GB/s |
| 8ch DDR5-5600 | 358.4GB/s |

5600から6400に上げると理論値は+14.3%です。富士通の測定では実効帯域がMT/sにほぼ比例するため、実効値でも約+12〜14%と見込めます[推定]（[Fujitsu GNR-SP](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-graniterapids-memory-performance-ww-en.pdf)）。

**実測値**は次のとおりです。

| CPU・メモリ構成 | 実測帯域 | 区分・出典 |
|---|---|---|
| 9575F、12ch DDR5-6400 | MLCピーク読み出し560.0GB/s | [別実測]（[Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)） |
| 9995WX、8ch DDR5-6400 | MLC 322GB/s | [別実測]（[Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685)） |
| 9975WX／9965WX（CCD 4基） | 約272GB/s | PassMark、[別実測・未確認]（[r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1mcrx23/psa_the_new_threadripper_pros_9000_wx_are_still/)） |

**Kimi E8の生成速度への効果**は、ほぼ0%と推定します。理由は次のとおりです。

- 4枚用パッケージが必要とするホスト側の合計帯域は、a=2で約80GB/sです[理論]。
- 8ch DDR5-5600でも、この4倍以上の帯域があります。
- 律速するのはGPUごとのPCIeリンク（約52〜57GB/s）です[別実測]（[PureTensor](https://www.puretensor.ai/blog/decode-does-not-see-the-platform-gen5-gen4-same-gpus)）。

ただし、RAMからGPUへのDMAがIOダイから直接供給されるのか、CCDの帯域上限を受けるのかは、9965WX／9975WXで確認した資料がありません[未確認]。

**CPUでExpertを演算するエンジン**（KTransformersやllama.cpp）では、帯域差がそのまま効きます。生成速度は帯域の向上率（+14%）を上限に、それより小さく伸びる見込みです[推定]。同じ構成で5600、6000、6400を比べた実測は見つかりませんでした。

### 2-4. EPYC 9575F・9555P・9355Pの比較

3製品を同じLLMで比べた公開データはありません。

| 処理 | 9575Fの差 | 根拠 |
|---|---|---|
| 生成（デコード） | 0〜5%程度[推定] | 帯域律速のため。全コアクロックは4.5GHzで、9555P・9355Pは4.2GHzです[仕様] |
| CPU側のプリフィル | 5〜10%程度[推定] | 同上 |
| Flare経路 | ほぼ差なし[推定] | CPUにExpert演算をさせないため |

**国内価格**[国内実売、PGダイレクト、2026-12-21、取り寄せ]（[PGダイレクト](https://www.pg-direct.jp/view/category/ct1004)）：

| CPU | 税込価格 |
|---|---|
| 9575F | ¥1,333,200 |
| 9555P | ¥1,300,200 |
| 9355P | ¥792,000 |

9575Fと9555Pの差は¥33,000しかありません。9355PはCCD 8基でGMI-Wide接続のため、32コアでも12チャネルを飽和させられます。DDR5-5200で479GB/sを測った例があります（[Chips and Cheese](https://chipsandcheese.com/p/amds-epyc-9355p-inside-a-32-core)）。

**EPYCを選ぶ場合は9355Pで十分です。** 9575Fは、400Wの冷却負荷に見合う持続的な差を示す根拠がありません。

### 2-5. 「2枚＋1,152GB」と「4枚＋512GB」の直接比較

| 項目 | A（9575F＋H13SSL-NT＋96GB×12＋2枚） | ③（9975WX＋WRX90E＋64GB×8＋4枚） |
|---|---|---|
| 初期費用 | ¥13,214,385 | ¥14,107,007（**＋¥892,622**） |
| Kimi E8 | 起動不可 | 0kで約34〜40、32kで約41〜48 tok/s[推定] |
| RAMに常駐できるモデル | Kimi E8のプール（412G）なら2つ分。ただしGPUが足りず推論できません | Kimi E8 1つ |
| 同時に推論できるモデル | DeepSeek級を1つ（2枚すべてを使用） | Kimi E8 1つ、またはDeepSeek級1つ |
| 追加1 tok/sあたりの費用 | — | 0 tok/sから約40 tok/sへの改善になるため、約2.2万円／tok/s[推定] |

③と④の比較では、④に約354万円を追加してもKimi E8の速度は上がりません[推定]。そのため、④の追加1 tok/sあたりの費用は「無限大」です。

**RAM価格には大きな変動リスクがあります。** arkの64GB品の単価¥577,500で計算し直すと、③は¥16,494,007になり予算を超えます（[ark](https://www.ark-pc.co.jp/search?category=c21&p1=b21030&p3=h21850&p4=p21098)）。Aも1GBあたり¥9,000で計算すると約1,772万円になります。

### 2-6. A〜Fと独自候補の採否

| 案 | 構成 | 判定 | 理由 |
|---|---|---|---|
| A | 9575F・2枚・96GB×12 | 見送り | 第1章の3点 |
| B | 9555P・2枚・96GB×12 | 見送り | Aとの差は¥33,000だけで、同じ欠点を抱えます |
| C | 9355P・2枚・96GB×12 | 不採用（2枚固定でEPYCを使う場合の最良案としてのみ残す） | CPUでExpertを演算するエンジン向けの12チャネル土台としては合理的です。ただしKimi E8は起動しません |
| D | 9985WX＋WRX90・2枚・128GB×8 | 見送り | ¥13,378,610です。9985WXは在庫切れ（ark）で、楽天では¥1,641,045です（[2tom](https://2tom.jp/2/p/d?c=1896&p=3221911)）。2枚のままです |
| **E** | **9965WX＋WRX90E-SAGE SE・4枚・64GB×8** | **採用（推奨案③の原型）** | ¥13,853,769です。CPUは9975WX（+¥253,238）を推奨し、9965WXも許容します。どちらもCCDは4基です。Flare経路では差は出ない見込みです。開発やビルドではコア数の多い9975WXが有利です |
| F | EPYC 9005＋12ch・2→4枚 | 不採用 | 「12チャネル全部と、Gen5 x16に直挿しの2スロット幅カード4枚」を両立する一般的なSP5基板が見つかりません（下表）。（訂正：サーバー機のGIGABYTE G293-Z23-AAM1 Rev.3.xとASUS ESC4000A-E12なら両立します。ただしMax-Qへの対応と国内見積は未確認です。Kimi E8ではRAM帯域が効かないため、判定は変わりません） |
| G（独自） | Max-Q 5枚・TP5パッケージ（全重みをVRAMに置く）・256GB | 保留（要見積） | 50 tok/sを実測で上回る唯一の経路です。0kで102.7 tok/s[別実測、Max-Q 3枚＋WS 2枚の混成]（[HF](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)）。自作すると約¥15,466,569で予算を超えます。WRX90E-SAGE SEに5枚目を直挿しできず、ライザーはASUSが非推奨です。ピーク電力は約2.3kW[推定]です。5枚のGPU（300W）に対応する完成機として、Dell Pro Precision 9 T6が挙がっていますが[未確認]、価格は要見積です。（追記：PGダイレクトの4枚機AS-4125GS-TNRT〈税込¥12,078,000の掲載〉に5枚目を足す案は約¥14,627,800＋諸費用です。購入できるか、5枚目を取り付けられるかは未確認です。4Uラック機で騒音が大きく、居室には向きません） |
| H（独自） | Xeon 6731P（8ch DDR5-6400）＋512GB＋4枚のBTO（テガラ） | 対抗候補（要見積） | 2026年4月時点の参考価格は¥9,878,000で、2800W Titaniumの電源と3年保証が付きます。前提は200V・室温25°C以下です（[Tegsys](https://www.tegsys.net/case/example/78144)）。その後RAMが高騰しているため、再見積が必須です |
| **I（追加）** | **Xeon 6521P（24コア、225W、8ch DDR5-6400）＋ASRock Rack GNRD8-2L2T＋64GB×8＋4枚** | **対抗候補（③と相見積）** | CPU・クーラー¥345,950と基板¥219,450で、9975WX＋WRX90Eより約44万円安くなります（GPT独立評価の国内価格）。4枚は1・3・5・7番スロットに挿します。7番スロットは対応CPUでのみ使え、6521Pは対象です。Flare経路での速度差はない見込みです[推定]。この構成でFlareを動かした公開例はありません |
| Threadripper 9955WX | — | 不採用 | CCDが2基で、帯域は約115GB/sです[別実測・未確認] |
| Threadripper 9985WX／9995WX | — | 不採用（予算） | ¥1.64M／¥2.38Mです。効くのはCPUでExpertを演算する経路だけです |
| Xeon 6900P | 12ch、MRDIMM対応 | 不採用 | CPUの推奨価格が$13,955（[Intel ARK](https://www.intel.com/content/www/us/en/products/sku/240777/intel-xeon-6980p-processor-504m-cache-2-00-ghz/specifications.html)）で、基板も高価です |
| EPYC 9006「Venice」SP7 | 16ch DDR5-8000（理論1,024GB/s）、2026-11-10出荷開始 | 不採用（今回） | 単体基板はMCIO専用で、入荷待ちです。国内の小売価格は見つかりません（[AMD](https://www.amd.com/en/blogs/2026/amd-epyc-9006-sp7-based-platforms-are-now-shipping.html)、[ASRock Rack](https://www.asrockrack.com/general/productdetail.asp?Model=VENICED16-2L%2B)） |
| アプライド HPC-XS6530x2 | 2×Xeon、256GB、4枚 | 不採用 | ¥14,999,800です。RAM 256GBでは`--pool-ram 412G`を満たせません（[Applied](https://www.applied.ne.jp/rs/lp/rtx-pro6000workstation)） |

EPYC 9005で12チャネルと4枚を両立できない理由は、基板ごとに次のとおりです（[Gigabyte](https://www.gigabyte.com/Enterprise/Server-Motherboard/MZ33-AR1-rev-3x)、[ASRock Rack](https://www.asrockrack.com/general/productdetail-print.asp?model=GENOAD8X-2T%2FBCM)）。

| 基板 | 問題 |
|---|---|
| H13SSL-NT／H14SSL | x16スロットが3本しかありません |
| Gigabyte MZ33-AR1 | 12チャネルですが、9005ではDDR5-5200（1DPC）です。x16スロットのうち2本が隣接しています |
| ASRock Rack GENOAD8X／TURIND8X | 4枚は直挿しできますが、メモリが8チャネルで、ケースに9ブラケット分の高さが必要です |

### 2-7. Max-Qへの反証

同じ96GBで比べると、Max-Qが最も安く、在庫も最も豊富です。

| GPU | 国内価格（税込）・条件 | 判定 |
|---|---|---|
| RTX PRO 6000 Max-Q（96GB、300W、ブロワー） | ¥2,455,000〜2,569,800、在庫あり[国内実売]（[kakaku](https://kakaku.com/item/K0001682016?r=261210)） | 採用 |
| 同 Workstation Edition（600W） | ¥2,951,850〜3,433,148。BTOでは欠品が多い（[GDEP](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series)） | 不採用。1枚あたり+40〜90万円です。配布者の混成リグに近づけられますが、4枚では電力と排熱が成り立ちません |
| 同 Server Edition（パッシブ冷却） | ¥3,301,650 | 不採用。サーバー筐体が必要です |
| H200 NVL（141GB） | ¥6.1〜6.6M／枚。法人限定（[GDEP Sol.](https://gdep-sol.co.jp/gpu-products/nvidia-gpu/nvidia-h200-nvl-141gb/)） | 不採用 |
| DGX Station GB300級（748GB） | ¥19.8M〜（[Applied](https://www.applied.ne.jp/6manufacturer_dgx_station)） | 不採用。予算を超えます |
| RTX 5090（32GB） | ¥0.77〜1.3M | 不採用。VRAMあたりの価格もPCIeレーン数も不利です |

### 2-8. 公式版、DeepSeek、3号機をどう考えるか

公式のKimi K3.1 Pro（MXFP4、1,454.0GiB）を動かす構成例は次の2つです（[recipes](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md)、[vLLM](https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro?hardware=b300&preset=b300_agentx_ep&strategy=single_node_tep)）。

- RTX PRO 6000×16枚。同時リクエスト1件で158.5 tok/s[別実測]
- B300／GB300級のTP8

Max-Q 16枚はカード代だけで約4,112万円です[理論]。**公式版は2号機の予算帯では実行できません。**

CPUでExpertを演算する方式も、2号機では成り立ちません。

- **容量**：1,454GiBは、SP5の1DPCで積める最大の12×96GB（1,072.9GiB）に収まりません。
- **速度**：1トークンあたり25.8GBのExpertを読みます。12ch DDR5-6400の実測560GB/sでも約46msかかり、上限は約21.7 tok/sです[理論]。CPU演算の実効帯域はSTREAMの半分程度になるため、実際には10 tok/s前後と見込みます[推定]。

3号機を用意して公式版を目指す場合も、Venice（16×128GB）のRAMだけで約1,155万円かかります[理論、OLIOSPEC単価で計算]。したがって**2号機を公式版のために大容量RAMで作るべきではありません。2号機はE8とDeepSeekの実用に絞り、3号機は別予算・別時期（Veniceが成熟し、Diamond Rapidsが出る2027年以降）に判断するのが合理的です。**

量子化版E8の品質は、配布者が自分で測った値しかありません（[HF](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)）。

| 指標 | 値 |
|---|---|
| 全トークンKLD | 0.394 nats |
| アシスタント部分のKLD | 0.0495 nats |
| GSM8K | 97.0%（200問） |
| MMLU-Pro | 85.5%（200問） |

公式版と直接比較したデータはありません[未確認]。

---

## 3. 批判的検討：最大の誤りは「TP2で動く」という前提

### 3-1. 元案・先行調査の誤り、情報不足、過大評価（重大な順）

| 順位 | 問題 | 根拠 | 影響 | 修正 |
|---|---|---|---|---|
| 1 | 「仮想TP2」で速度を試算した。TP2用パッケージは存在せず、公開ツールでは作れない | Flareのコアは枚数に固定されます（[QUICKSTART](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/QUICKSTART.md)） | 2枚案はKimi目的では成立しません | 2枚案はDeepSeekと開発用途に限定します |
| 2 | TP2の1検証あたり6.76GBという転送量 | VRAMにExpertの約26%しか置けないのに、命中率83%を前提にしています。仮に命中しても、a=2では必要帯域が169GB/s（GPU 1枚あたり84.5GB/s）となり、リンクの57GB/sを超えます[理論] | TP2の50 tok/sは原理的に不可です | 第4章の境界条件で判断します |
| 3 | RAM 1,152GBが速度に効くという想定 | Flareは設計上、CPUへのフォールバックを否定しています（[core-principles](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/core-principles.md)）。利用者も「キャッシュミス時にCPU推論をしない」と報告しています[未確認] | 約586万円がKimi E8の速度に寄与しません | 512GBに減らし、浮いた分をGPUに回します |
| 4 | 配布者の40.4／47.9 tok/sを、Max-Qだけの構成の期待値として扱った | 測定はMax-Q 2枚＋WS 450W 2枚の混成で、メモリクロックも上げています。GPU番号の記載も起動コマンドと食い違っています（[TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)） | 4枚構成でも0kでは未達の公算が高くなります | 検収試験で実測します |
| 5 | H13SSL-NTで2枚から4枚に増設する想定 | x16はスロット1/3/5の3本だけです。4枚目はMCIOのP1（x8×2）を束ねる未文書の経路しかありません（[Level1Techs](https://forum.level1techs.com/t/amd-sp5-genoa-motherboards-from-the-usa-now-available-on-newegg/193980?page=2)） | 基板の買い直しリスクがあります | WRX90E-SAGE SEを使います |
| 6 | 「DDR5-6000×12chで約576GB/s」 | 理論値です。H13SSL-Nと9655の組み合わせで、STREAM Triadが348.3GB/s（理論値の60%）でした（[Phoronix forum](https://www.phoronix.com/forums/forum/hardware/processors-memory/1507066-8-vs-12-channel-ddr5-6000-memory-performance-with-amd-5th-gen-epyc)）。MLCでは約525GB/sと推定します。6400はRev 2.01以降、BIOS 3.4以降、検証表に載ったDIMM、手動設定という条件付きです（[FAQ 43110](https://www.supermicro.com/en/support/faqs/faq.php?faq=43110)）。国内で売られている品は「DDR5-4800〜6000」表記で、リビジョンが保証されていません（[PGダイレクト](https://www.pg-direct.jp/view/item/000000007914)） | 帯域の過大評価 | 理論値と実効値を分けて扱います |
| 7 | 「9985WXはRAM上のモデルで約3割遅い」 | 12ch-6000と比べた理論値では−28.9%です。12ch-6400と比べると−33.3%、別システムどうしの実測（322対560）では−42%です。一方、Flare経路ではほぼ無関係です | CPU選定の論点がずれていました | 用途別に評価します |
| 8 | 「大型MoEを2〜3体同時に置ける」 | 1,152GB（1,072.9GiB）は、Kimi E8のプール（412G）2つ分を「RAMに常駐」させられるだけです。2枚では「同時推論」できるのはDeepSeek級1体です。公式版2.8Tは1体も入りません | 保存・常駐・推論を混同していました | 3つを分けて表記します（第4章） |
| 9 | 95.4GB/sを生成時の転送帯域とみなした | 冷えた状態から入力を処理したときの、4枚合計のピーク値です。生成中の持続値は公開されていません | 転送余裕の過大評価 | 4枚同時のnvbandwidthで実測します |
| 10 | Relaxed Orderingで2.0→28.3GB/sに改善したという数値 | GPU間の書き込みの値で、しかもNVIDIAが非対応とするtranslated IOMMUでの測定です（[CUDA Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/multi-gpu-systems.html)、[YrXewlhzb9jr](https://docker.local-inference-lab.ai/bench/collectives/YrXewlhzb9jr)）。数表本体は確認できていません[未確認] | RAM→GPUの速度に流用できません | IOMMUをpassthroughまたは無効にして再試験します |
| 11 | ARCTIC 4U-SP5の「360W」 | 公称値です。ARCTICはSP5版を400Wまで試験したと回答しています。Phoronixは400Wの9655で8時間試験し、AIOに近い結果でした（[STH](https://www.servethehome.com/arctic-freezer-4u-sp5-mini-review-a-great-amd-sp5-cooler)、[Phoronix](https://www.phoronix.com/review/arctic-freezer-4u-sp5/2)） | 余裕が最も小さい組み合わせです | EPYCを使うならcTDPを320〜360Wに下げるか、AIOにします |
| 12 | HELA 2500Rzの「100V時1,350W／200V時2,500W」 | ほぼ正しいです。正確には、2500Wは200〜240V、1650Wは103〜264V、1350Wは90〜264Vの入力で出せます。テックウインドの「100Vで2500Wを出すには19A以上」という記述は、同社の入力表とも計算とも矛盾します（[Tekwind](https://www.tekwind.co.jp/SilverStone/products/entry_19358.php)） | 100Vで使えるのは2枚まで | 4枚では200V専用回路が必須です |

**「4枚目だけ負荷が高い」という仮説**は、配布設定の上では正しいです。ただし、どのスロットに当たるかは未確認です。

- **配布設定**：ランク3が担当するチャネルは848で、他のランクは752です。担当するExpertは102.48GiBと89.93GiBです（[TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)）。VRAM枠は全ランク64GiBで同じなので、ランク3がVRAMに置ける割合は62.5%、他は71.2%になります[理論]。
- **転送時間**：ランク3の1検証あたりの転送時間は15.3ms、他は13.6msです[推定]。
- **未確認の点**：
  - 論理ランク3がどの物理スロットに当たるか
  - 選択頻度、GPU稼働率、同期待ちの実測
  - 分割処理をしたレシピとスクリプト（非公開。エンジン本体はApache-2.0で公開）

### 3-2. 推奨案の最大の弱点

**最大の弱点は、第三者がひとりで配布している4枚用パッケージに全面的に依存していることです。** 作者自身が「TP4 not vouched」（4枚用は保証しない）と述べています（[rtx6kpro](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-14.md)）。レシピも予測器の重みも非公開なので、問題が起きても自分では直せません。

2番目の弱点は熱です。Max-Qのブロワー4枚を隙間なく並べると、内側のカードがスロットリングします。さらに、RAMの取り寄せ価格が再見積で上がると、予算を超えます。

### 3-3. 結論が逆転する条件

| 条件 | 変わる結論 |
|---|---|
| TP2用パッケージが公開され、Max-Q 2枚の実測が出る | ⑤（2枚から始める）が有利になります。ただし、第4章の計算では50 tok/sには届きません |
| 検収で0kの中央値が36 tok/s未満 | 4枚にする価値が下がります。DeepSeek中心の運用なら①または⑤に戻します |
| 50 tok/sを必須条件にする | 5枚・TP5（G）を見積もります。予算超過と、5枚目の実装を検証することが前提です |
| FlareがCPUでのExpert演算に対応する、またはE8形式のCPUカーネルが現れる | 12チャネルEPYCの価値が復活します |
| BTOの再見積（Hなど）が自作＋約100万円以内に収まる | 保証と熱設計の検証が付く完成機を優先します |

---

## 4. 実装と性能：4枚の律速は最も遅いランクのPCIe転送

### 4-1. CPUからGPUまでの経路とスロット配置

WRX90E-SAGE SEでは、各スロットがCPUの別々のルートポートに直結しています（[ASUSマニュアル](https://dlcdnets.asus.com/pub/ASUS/mb/SocketsTR5/Pro_WS_WRX90E-SAGE_SE/E27563_Pro_WS_WRX90E-SAGE_SE_EM_V4_WEB.pdf)、[Level1Techs](https://forum.level1techs.com/t/need-help-root-complex-on-asus-pro-ws-wrx90e-sage-se/235983)）。

| スロット | 接続元 | 備考 |
|---|---|---|
| 1 | P0 | M.2とルートを共有するとの報告あり |
| 3 | P2 | 同上 |
| 5 | G1 | リドライバ経由 |
| 7 | G2 | リドライバ経由。10GbEとルートを共有するとの報告あり |
| 6 | G0の半分 | M.2_3／4と配線を分けているため、x8に固定 |

- **配置**：4枚ならスロット1/3/5/7、2枚ならスロット1と5を推奨します。⑤なら後から3と7を追加します。
- **GPU間の通信**：スイッチがないため、GPU間の通信はCPU内部のファブリックを経由します（NCCLのトポロジー表示でNODE）。
- **NUMA**：同じ構成の公開記録では、NUMAノードは1つでした（[bench](https://docker.local-inference-lab.ai/bench/collectives/mY37E7CJd6IK)）。この基板のNPS設定の項目名は一次資料で確認できていません[未確認]。

推奨する設定は次のとおりです。

| 項目 | 推奨 |
|---|---|
| NUMA | NPS1相当（NUMAノード1つ） |
| DIMM | 8枚を全チャネルに1枚ずつ、同じ型番で挿す |
| BIOS | Above 4G Decoding・Resizable BARを有効 |
| IOMMU | `iommu=pt`または無効 |
| ACS | 無効 |
| P2P関連 | `ForceP2P=0x11`、`RMForceP2PType=1`、`RMPcieP2PType=1`。`flare doctor`がこれらを点検します（[cli-design](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)） |

想定される効果と確認方法は次のとおりです。

- **IOMMUとACS**：IOMMUをtranslatedモードにしたままのP2Pは、NVIDIAが非対応としています。この基板では、IOMMUとACSを無効にしてNCCLのハングが解消した事例があります（[NVIDIA forum](https://forums.developer.nvidia.com/t/nccl-p2p-hang-on-dual-rtx-pro-6000-blackwell-workstation-edition-wrx90e-sage-se/365048)）。
- **Relaxed Ordering（RO）**：パッケージはRO=1を要求していますが、`flare doctor`は未設定でも失敗扱いにしません。この基板の4枚構成では、RO=1でp2pmarkが停止した報告があります。ただしtranslated IOMMUとの交絡があります。RO=0とRO=1の両方で8時間試験し、停止しなかった方を採用します。
- **確認方法**：`nvidia-smi topo -p2p p`、`flare doctor`、`nvbandwidth`（`host_to_all_memcpy_ce`）で確認します。

### 4-2. RAM、VRAM、NVMeの容量配分（4枚・512GB）

| 置き場所 | 内容 | 容量 | 区分 |
|---|---|---|---|
| VRAM（GPU 1枚あたり） | 固定重み15.67GiB＋Expert枠64GiB＋KV約11.1GiB＋予備1.5GiB | 約92.3GiB。使える容量は約95.6GiBで、余裕は約3GiB | [仕様]＋[推定] |
| VRAM（4枚合計） | Expert 256GiB（全Expertの68.8%）、KV 44.3GiB（233万トークン分を事前確保） | — | [仕様] |
| RAM | ピン留めされたExpertの全量372.27GiB（プールは412G）＋プレフィックスキャッシュ用14GiB＋入力ステージング用2GiB | 512GB＝476.8GiB。`G`をGiBと解釈すると、OSと開発作業に残るのは約49GiB | [仕様]＋[推定] |
| NVMe | パッケージ424.64GiB＋ダウンロード時の余裕 | 4TB×2で、パッケージ十数個を保存できます | [仕様] |

- **VRAMとRAMの重複**：VRAMのExpertはRAMの全量コピーのキャッシュです。256GiB分が重複しています[理論]。
- **0kと32kの差**：KVは事前確保されているため、0kと32kで必要なVRAMは同じです。32kで使うKVは約0.62GiBで、余裕は十分です[推定]。
- **数え方**：保存できるのは十数モデル、RAMに常駐できるのはKimi E8が1つ、同時に推論できるのは1つです。

### 4-3. 転送待ちの計算と50 tok/sの境界

**計算の前提**（[offloadモデル](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/main/README.md)）：

| 項目 | 値 | 区分 |
|---|---|---|
| Expert 1個の大きさ | 4.74MB | [理論] |
| 1トークンで使うExpert | 1,472個、6.98GB | [理論] |
| 6トークンを同時に検証するときに触れる量 | 最大約40GB | [理論] |
| 先行調査の1検証あたり転送量 | TP4で3.20GB、TP2で6.76GB | 命中率に換算するとそれぞれ約92%と約83%[推定] |

**1検証の所要時間**（Tstep）の式です。

Tstep = Tgpu + 全GPU間集約（all-reduce）の時間 + 下書きと同期の時間 + 隠せずに残る転送時間

50 tok/sに必要な条件は Tstep ≤ 20ms × a です。aは1回の検証で確定するトークン数の平均です。

**必要帯域**の式です。

必要帯域 = 1検証あたり転送量 × 50 ÷ a

| a | TP4の必要帯域（合計） | TP2の必要帯域（合計） |
|---|---|---|
| 1.5 | 107GB/s | 225GB/s |
| 2 | 80GB/s | 169GB/s |
| 2.5 | 64GB/s | 135GB/s |
| 3 | 53GB/s | 113GB/s |
| 4 | 40GB/s | 85GB/s |

すべて[理論]です。TP2はaが4以下のすべての行で、GPU 1枚あたり57GB/sのリンクを超えます。

**TP4（4枚）の内訳**[推定]：

| 項目 | 時間 |
|---|---|
| Tgpu | 約25.6ms（TP5の実測20.44msをGPUあたりのデータ量で換算。幅は22〜30ms） |
| 全GPU間集約 | 2.2〜3.2ms |
| 下書きと同期 | 約3ms |
| ランク3の転送 | 15.3ms |

転送が演算とまったく重ならない場合、Tstepは46〜50msで、a=2なら40〜43 tok/sです。配布者の40.4 tok/sはTstep 49.5msに相当し、この「重ならない」場合とほぼ一致します。ただしaが公開されていないため、これは整合性の確認にとどまります。

**TP4で50 tok/sに届く境界**（a=2、Tstep 40ms以下）は、次のどれか1つを満たすことです。

1. 1検証あたりの転送量を約1.9GB以下に減らす（現在は3.2GB）
2. 転送の約45%以上を演算の裏に隠す
3. aを2.5以上に上げる

完全に重なれば約64 tok/sです。

**キャッシュの命中率と先読みの失敗**は、1検証あたり転送量に直接効きます。命中率が92%から95.3%に上がると条件1を満たします。逆に先読みの失敗が増えれば、ランク3の転送時間が延び、1検証の時間に直接加わります。

**TP2（2枚）の内訳**[推定]：Tgpuは約51ms、全GPU間集約は1.0〜1.7msです。

- 転送ゼロでも、50 tok/sにはa≥2.8が必要です。
- 転送と演算が完全に重なる場合はa≥3.1、まったく重ならない場合はa≥5.7が必要です。

**Kimi K3.1の実際のa**は、DSparkでの実測が2.07でした（[dgx-station-recipes](https://github.com/tomascupr/dgx-station-recipes/blob/main/kimi-k3.1-pro/RESULTS.md)）。コードの生成では3〜4.7という報告があります（[xtier](https://github.com/a775828b-dot/xtier/blob/kimi-k31/docs/reports/2026-11-05-kimi-k31.md)）。

**最も遅いGPUが全体を止める条件**：1検証あたり約186回の全GPU間集約のたびに、全ランクが最も遅いランクを待ちます。ランク3の命中率不足、温度によるスロットリング、電力上限の差は、そのまま1検証の時間に加算されます。

### 4-4. 改善策の優先順位

改善率は足し算できないため、それぞれ単独で評価してください。

| 順位 | 対策 | 区分 | 期待できること |
|---|---|---|---|
| 1 | IOMMU、ACS、P2P、RO、ReBARを整え、ピン留めバッファにHugePagesを使う | 既存の設定 | 環境が原因の損失をなくします。別の16枚構成のKimiでは、RO=0からRO=1で+30.3%という例があります[別実測]（[HF dspark](https://huggingface.co/local-inference-lab/kimi-k3.1-pro-dspark-flare)） |
| 2 | Nsight Systemsとnvidia-smi dmonで、a、ランク別のミス量、重なり率を測る | 既存の機能 | 次の手を決めるのに必須です |
| 3 | `--mtp-verification-token-budget`で検証幅を用途別に絞る | 既存の機能 | 対話（a≈2）では、W=6の検証が転送量を約2.9倍に増やします[推定] |
| 4 | ランク3を、温度に最も余裕があるGPUに割り当てる | 既存の機能 | 最も遅いランクの足を引っ張る要因を減らします |
| 5 | 5枚目を追加してTP5に移行する | ハードウェア | 全重みをVRAMに置き、102.7 tok/sの実績があります[別実測]。5枚目の実装は未検証です |
| 6 | 検証に使うExpertに上限を設ける（AcceptMoE型）、ランク分割を均等にし直す、ミスをCPUで処理する | 追加開発（レシピは非公開） | AcceptMoEは、標準の投機生成に比べてホスト→GPUの転送を73.6〜77.1%減らしました[別実測]（[AcceptMoE](https://arxiv.org/html/2608.02989)） |

**動的キャッシュには注意が必要です。** 別のKimi構成で、HBMにLRUキャッシュを入れたら遅くなった実例があります。29.9 tok/sが26.9 tok/sに下がりました（[dgx-station-recipes](https://github.com/tomascupr/dgx-station-recipes/blob/main/kimi-k3.1-pro/RESULTS.md)）。コピーが終わるまで演算を始められないためです。

---

## 5. 発注前の確認：RAMの再見積と200V回路が最初の関門

### 5-1. 推奨案③の部品表

| 部品 | 型番 | 数量 | 税込単価 | 区分・在庫（2026-12-21） |
|---|---|---|---|---|
| CPU | AMD Ryzen Threadripper PRO 9975WX | 1 | ¥771,842 | [国内実売] kakaku最安、要問合せ。arkは¥805,000で売り切れ（[kakaku](https://kakaku.com/item/K0001701206)） |
| マザーボード | ASUS Pro WS WRX90E-SAGE SE | 1 | ¥230,000 | [国内実売] 5営業日以内に出荷（[kakaku](https://kakaku.com/item/K0001601258)） |
| RAM | DDR5-6400 64GB RDIMM（例：Kingston KSM64R52BD4-64MD） | 8 | **要見積（参考¥577,500）** | 訂正：初版の¥279,125（Micron、OLIOSPEC）は品切れの表示でした。¥577,500の掲載品も在庫はありません。9975WX案で1枚約¥390,000以下、6521P案で約¥445,000以下なら予算に収まります |
| GPU | NVIDIA RTX PRO 6000 Blackwell Max-Q（900-5G153-2500-000） | 4 | ¥2,569,800 | [国内実売] 在庫あり（[Applied](https://shop.applied-net.co.jp/view/item/000000444180)）。ELSA版は¥2,499,980で、代理店の3年保証付き |
| 電源 | SilverStone HELA 2500Rz（SST-HA2500R-PM） | 1 | ¥111,740 | [国内実売] 取り寄せ（[ヨドバシ](https://www.yodobashi.com/product/100000001009196148)） |
| SSD | Samsung 9100 PRO 4TB（MZ-VAP4T0B-IT） | 2 | ¥206,980 | [国内実売] 在庫あり（[kaidoki](https://kaidoki.madosyo.com/m/ssd-4tf-samsung)） |
| ケース | Phanteks Enthoo Pro II Server Edition（11スロット） | 1 | ¥67,265 | [国内実売] Server Editionの型番かどうかは未確認です（[kakaku](https://search.kakaku.com/Phanteks%20Enthoo%20Pro%202)） |
| CPUクーラー | Noctua NH-U14S TR5-SP6（sTR5対応） | 1 | 価格未確認 | Noctuaの仕様では対応ソケットはsTR5／SP6で、SP5は非対応です |
| 200V専用回路 | 単相200V 20A（エルバーまたはNEMA L6-20） | 1式 | 約¥15,000〜100,000 | [要見積]（[TodoONada](https://todoonada.co.jp/blog/gpu-workstation-office-power-200v/)） |
| **合計** | | | **¥16,494,007＋クーラー＋工事**（RAMが¥577,500の場合。初版は¥14,107,007） | 予算超過 約149万円＋α |
| （任意）UPS | OMRON BU3002RH（3kVA／2,700W） | 1 | ¥728,640（メーカー希望小売価格） | 加えると予算の上限に達します。BU3002SW（2,100W）は最大負荷に対して容量不足です |

### 5-2. 販売店・施工業者への確認事項

| 相手 | 確認事項 |
|---|---|
| GPU販売店 | 同じ型番を4枚、同じ時期に確保できるか（arkは1人1点の制限あり） |
| GPU販売店 | エンドユーザー確認書の要否（初回の審査に3〜5営業日。[TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)） |
| GPU販売店 | 価格は受注時に確定するのか、出荷時に確定するのか |
| GPU販売店 | 保証期間と、初期不良時の先出し交換の可否 |
| RAM販売店 | WRX90E-SAGE SEの検証済みメモリ一覧に載っている64GB DDR5-6400の型番 |
| RAM販売店 | 8枚で6400動作することの保証 |
| RAM販売店 | 発注時点で再見積になるかどうか |
| CPU販売店 | 9975WXの納期（売り切れ・要問合せの状態のため） |
| BTO業者（テガラ、HPCテック、HPCシステムズ、アプライド） | 「TR PRO 9975WXまたはXeon 6700P＋512GB＋Max-Q 4枚＋3年保証」の税込見積 |
| BTO業者 | 室温25°Cで4枚が300Wを持続できることを確認しているか |
| BTO業者 | 出荷前に第5-3節の検収試験（客先指定）を実施できるか |
| BTO業者 | 貸出機の有無 |
| BTO業者 | エージング試験の内容と時間 |
| BTO業者 | 後から追加したGPUの保証の扱い |
| 電源・施工 | HELA 2500RzのAC入力端子の形状（C20かC14か）。200V用のケーブルは同梱されません |
| 電源・施工 | 分電盤の空き容量と専用回路の工事費 |
| 電源・施工 | 設置する部屋の冷房能力。約2.0kWは約6,800 BTU/hに相当します |

### 5-3. 検収試験と合否条件

試験条件は次のとおりです。

| 項目 | 条件 |
|---|---|
| ソフトウェア | Flare v0.7.5、パッケージ`gb202-tp4-offload`のコミット9f2fc8c |
| 起動オプション | 配布者と同じ`--pool-vram 64G --pool-ram 412G --prefix-cache-memory 16G` |
| 測定ツール | llm-inference-bench v0.9.2、同時リクエスト1件 |
| 室温 | 25°C以下 |
| 記録 | ドライバの版とGPUの電力上限 |

| 試験 | 方法 | 合格条件 |
|---|---|---|
| 起動 | `flare doctor`と`flare run` | failがないこと。容量エラーが出ないこと。起動時間を記録します（配布者は113秒） |
| PCIe | `nvbandwidth`：GPU単体のホスト→GPU転送と、4枚同時の`host_to_all` | 各GPUが52GB/s以上。4枚合計が95GB/s以上で、目標は160GB/s以上 |
| 生成速度（0k） | ウォームアップを1回捨て、30秒以上の測定を5回行い中央値を取る | **動作確認の合格は36 tok/s以上**（配布者値40.4の90%）。**目標達成は中央値50 tok/s以上** |
| 生成速度（32k） | 同上 | **動作確認の合格は43 tok/s以上**（47.9の90%）。**目標達成は中央値50 tok/s以上** |
| ばらつき | 5回の結果 | (最大−最小)÷中央値が10%以下 |
| 最初のトークンまでの時間 | 冷えた状態から32kの入力を処理 | 33秒以下（配布者は29.52秒）。生成速度とは別に報告します |
| 長時間負荷 | 0kと32kを交互に8時間連続 | 最後の1時間の中央値が、最初の1時間の95%以上 |
| 温度 | 長時間負荷の間ずっと記録 | GPUのピークが85°C以下（Exxactの検証値。[Exxact](https://www.exxactcorp.com/blog/news/exxact-validates-4x-nvidia-rtx-pro-6000-blackwell-max-q-in-a-workstation)）。スロットリングの理由が常態化しないこと |
| エラー | dmesgとnvidia-smiで監視 | Xidエラー0件、AERの訂正不能エラー0件、ECCの訂正不能エラー0件、停止0件。RO=1を採用する場合はp2pmarkも停止しないこと |
| 電力・騒音 | 200V入力側で測定 | 最大2,000W以下（電源容量の80%）。騒音は1m地点のdB(A)を記録します |

---

## 6. 最終提案：③を検収条件付きで発注する

### 6-1. 方針別の最有力構成

| 方針 | 最有力構成 | 初期費用 | 評価 |
|---|---|---|---|
| 2枚固定 | 9355P＋H13SSL-NT（Rev 2.01以降）＋64GB×12（768GB）＋Max-Q×2 | ¥10,165,185 | Kimi E8は起動しません。DeepSeekとCPUでExpertを演算するエンジン向けです |
| 最初から4枚 | **9975WX＋WRX90E-SAGE SE＋64GB×8（512GB）＋Max-Q×4**。対抗はI（6521P＋GNRD8-2L2T） | ¥16,494,007（RAMが¥577,500の場合、I案は約¥16,057,565。初版は¥14,107,007） | Kimi E8を起動できます。50 tok/sは未保証で、今の価格では予算を超えます |
| 将来4枚化 | 同じ基板とRAMで2枚から開始し、電源と200Vは最初から用意 | ¥8,967,407（4枚化後の累計は¥14,107,007） | 2枚の期間はKimi E8を動かせません |

### 6-2. 今選ぶべき方針

**今選ぶべき方針は「最初から4枚」（③）を、検収条件付きで発注することです。**

理由は次の3点です。

1. Kimi E8を動かせる最小の構成が4枚だからです。
2. ⑤（2枚から始める）は増設後の累計が同額です。そのうえ、2枚の期間は主目的のKimi E8を動かせず、GPUの価格と在庫のリスクだけを抱えます。
3. RAM 1TB以上（②・④）と12チャネルEPYC（A〜C、F）は、Flare経路の速度に寄与しません。

発注の手順は次のとおりです。

1. 第5-2節の見積をBTO業者と自作の両方で取ります。
2. どちらかで第5-3節の最小試験を、支払いまたは受け入れの条件にします。最小試験は、4枚構成での0k／32k×5回の中央値、4枚同時の`nvbandwidth`、2時間以上の負荷試験です。
3. **（訂正）見積総額が税込1,500万円以内であることを確認します。** RAM単価か値引きで調整し、③とIのうち検収に応じる方を選びます。
4. **0kで36 tok/s以上、かつ32kで43 tok/s以上なら、動作確認として合格です。** 50 tok/sの目標に届いたかは別に判定します。
5. 50 tok/sを必須とする場合、または0kが36 tok/sに届かない場合は、GPUを2枚だけ確定して⑤の初期構成に切り替えます。そのうえで、5枚・TP5（G）の見積と、TP2用パッケージや改良版の公開を待ちます。

**未確定のまま残る事項**は次のとおりです。

- Max-Qだけの構成での実際の生成速度
- RAMの最終価格
- 9975WXの納期
- 4枚を密着させたときの熱

---

## 結論

今回わかった最も重要な点は、**巨大MoEをオフロードで動かす2号機の性能を決めるのは、CPUでもRAMでもなく、GPU枚数ごとに固定された推論パッケージだ**ということです。元案と先行調査は、CPUがExpertを演算する方式の常識（12チャネル、大容量RAM、高クロックCPU）で組み立てられていました。しかしKimi E8が前提とするFlareは、GPUが演算するストリーミング方式です。そのため投資の重心は、RAMからGPU枚数と、PCIeまわりの安定性（IOMMU、ACS、RO）に移ります。

**50 tok/sの壁は、ハードウェアを買い足すことではなく、検証幅の調整、Expertの上限付き検証、5枚・TP5への移行といったソフトウェア側の選択で越えることになります。** 2号機は「4枚で約40 tok/s級を確実に検収する機械」として買い、50 tok/sは5枚構成か、配布物が改良されたときに測り直して判断するのが、予算と根拠の両面で最も損の少ない道です。
