# Japan pricing, procurement, and alternatives for an RTX PRO 6000 Max-Q inference workstation (as of 2026-12-21/22)

Notes on method: all prices are tax-included JPY (税込) unless marked. The date is the page's own "checked/updated" date when it shows one, otherwise the search-crawl date (2026-12-21). The research used only web search/fetch excerpts (Parallel Search). No retailer site was blocked, but some pages could only be seen through search excerpts, and stock status is whatever the excerpt showed. Exchange-rate reference: BOJ mid-rate on 2026-12-17 was ¥162.165/$ ([xenospectrum, citing BOJ](https://xenospectrum.com/ddr5-rdimm-spot-contract-premium)). HelloCloud used ¥159.48/$ on 2026-11-19 ([HelloCloud](https://hello.ai/cloud/articles/nvidia-b300-price/)).

Labels used: **[国内小売]** = domestic retail, can be ordered now · **[海外参考]** = overseas reference · **[要見積]** = quote required / reference price only.

---

## Q1. Japanese tax-included prices and stock for GPU, CPU, motherboard, memory, PSU, SSD, cooler and case

### Takeaway
On 2026-12-21 the cheapest in-stock domestic RTX PRO 6000 Max-Q was about ¥2.45–2.57M per card (e-tokka via kakaku.com, and Applied). The Workstation (600W) Edition starts around ¥3.0–3.4M, and the Server Edition is about ¥3.3M at GDEP. The real budget risk is DDR5 RDIMM. Domestic retail runs about ¥4,400–10,000/GB, and many SKUs are sold out or 取り寄せ (back-order). EPYC 9005 CPUs are ¥0.79–1.36M, all 取り寄せ.

### Cited Findings

**GPU – RTX PRO 6000 Blackwell Max-Q (300W, 96GB)**
- [国内小売] ark: ¥2,999,800, 在庫あり ("残り5点", limit 1 per customer, same-day shipping). Page last updated 2026-12-21 — [ark 20107558](https://www.ark-pc.co.jp/i/20107558/)
- [国内小売] kakaku.com lowest, 900-5G153-2500-000: ¥2,455,000 at e-tokka, 在庫あり ("在庫1台限り", bank transfer, invoice billing available to government and universities). Another crawl of the same page showed ¥2,598,000 lowest at アプライドネット, so the price moves between crawls — [kakaku K0001682016](https://kakaku.com/item/K0001682016?r=261210); [kakaku r=2](https://kakaku.com/item/K0001682016?r=2)
- [国内小売] kakaku.com, retail box NVBOX version: ¥2,550,000 lowest at e-tokka, 在庫あり — [kakaku K0001768999](https://kakaku.com/item/K0001768999)
- [国内小売] kakaku.com, ELSA ENQRP6000BQ-96GER: ¥2,499,980 at グラプラス, 在庫あり, distributor 3-year warranty — [kakaku K0001715624](https://kakaku.com/item/K0001715624)
- [国内小売] アプライドネット: ¥2,569,800, 在庫有, ships in 1–3 business days — [Applied shop](https://shop.applied-net.co.jp/view/item/000000444180)
- [国内小売] パソコン工房 (NVBOX): ¥2,754,480, 当日出荷 — [PC Koubou](https://www.pc-koubou.jp/products/detail.php?product_id=1165350)
- [国内小売] ジーデップ・アドバンス (GDEP): ¥2,431,550 on its comparison page (excl. tax ¥2,209,000, page says auto-updated). Its product list shows ¥2,639,450 — [GDEP comparison](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series); [GDEP list](https://www.gdep.co.jp/products/list)

**GPU – RTX PRO 6000 Workstation Edition (600W)**
- [国内小売] kakaku.com lowest, 900-5G144-2500-000: ¥2,995,000 on one crawl and ¥3,433,148 on another (shop and stock not shown in the excerpt) — [kakaku K0001682015](https://kakaku.com/item/K0001682015?r=2); [kakaku](https://kakaku.com/item/K0001682015)
- [国内小売] GDEP: ¥2,951,850 — [GDEP comparison](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series)
- ark lists the Workstation Edition (item 20107557), but the excerpt did not show its price or stock — [ark search](https://www.ark-pc.co.jp/search?label_code=NVIDIA&p6=w25363&series=NVIDIA%20RTX%20PRO)
- Outlier: PCSERVER1 lists ¥1,589,500 with "在庫がありません" (no stock). This looks like a stale or launch-era price and should not be used as a benchmark — [pcserver1](https://www.pcserver1.jp/category/VGA/NVRTXPRO6000WSBW.html)
- A 2026-12-13 BTO survey found 600W cards largely 欠品 (out of stock) at BTO shops (サイコム "600W欠品"). Dell Pro Max T2 was the only online-CTO system offering the 600W card — [CORE SPEC](https://corespec-pc.com/column_rtx_pro_6000_ranking.html)

**GPU – RTX PRO 6000 Server Edition (passive)**
- [国内小売/要見積] GDEP: ¥3,301,650 (excl. tax ¥3,000,000) — [GDEP comparison](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series)

**CPU – AMD EPYC 9005** (PGダイレクト, all marked 【取り寄せ】 back-order, bulk, page dated 2026-12-21)
- 9575F ¥1,333,200 · 9555P ¥1,300,200 · 9355P ¥792,000 · 9655P ¥1,226,500 · (9655 ¥1,292,500, 9565 ¥1,327,700, 9374F ¥663,300) — [PG Direct EPYC list](https://www.pg-direct.jp/view/category/ct1004)
- kakaku.com lowest prices: 9575F ¥1,356,000 at e-tokka (10営業日以内, within 10 business days); 9655P ¥1,086,500 at e-tokka (10営業日以内). 2tom.jp recorded 9575F ¥1,333,200 and 9655P ¥1,226,500 on 2026-12-18 — [kakaku 9575F](https://kakaku.com/item/K0001677866); [kakaku 9655P](https://kakaku.com/item/K0001716057); [2tom 9575F](https://2tom.jp/2/p/d?c=1896&p=801)

**CPU – Threadripper PRO 9000WX**
- [国内小売] ark 9995WX: ¥2,382,000, 取り寄せ ("要：納期確認", delivery date must be confirmed) — [ark 10240278](https://www.ark-pc.co.jp/i/10240278)
- ark 9985WX: ¥1,623,000, 在庫なし/SOLD OUT — [ark 10240279](https://www.ark-pc.co.jp/i/10240279)
- ark 9975WX: ¥805,000, SOLD OUT; kakaku.com lowest ¥771,842 (OCNオンライン, 問合せ = inquire) — [ark 10240280](https://www.ark-pc.co.jp/i/10240280); [kakaku 9975WX](https://kakaku.com/item/K0001701206)
- kakaku.com 9965WX lowest: ¥518,604 — [kakaku 9965WX](https://kakaku.com/item/K0001701207)
- 9955WX: no Japanese price found. US launch SEPs were 9995WX $11,699 / 9985WX $7,999 / 9975WX $4,099 / 9965WX $2,899 / 9955WX $1,649 — [エルミタージュ秋葉原](https://www.gdm.or.jp/pressrelease/2025/0718/596687)

**CPU – Intel Xeon 6 / Xeon 600 (workstation)**
- Xeon 698X (86C, 350W TDP): Intel RCP $8,469 — [Intel ARK JP](https://www.intel.co.jp/content/www/jp/ja/products/sku/243857/intel-xeon-698x-processor-336m-cache-2-00-ghz/specifications.html)
- No bare-CPU Japanese retail price found. Systems: TSUKUMO WX5J-A261/WB (Xeon 600, ASUS Pro WS W890-SAGE) standard config ¥1,499,800 — [TSUKUMO press](https://news.tsukumo.co.jp/20260512_xeon). TSUKUMO QX7J (Xeon 678X 48C + 64GB ECC + Max-Q×1) from ¥5,309,800 — [CORE SPEC](https://corespec-pc.com/column_rtx_pro_6000_ranking.html)

**Motherboards**
- [国内小売] Supermicro H13SSL-NT Rev2.x: ¥271,920 at PGダイレクト, 取寄せ品 (back-order; page says confirm price and delivery), dated 2026-12-09 — [PG Direct](https://www.pg-direct.jp/view/item/000000007914)
- [国内小売] ASUS Pro WS WRX90E-SAGE SE: kakaku.com lowest ¥230,000 (e-zoa-lite, ships within 5 business days); パソコン工房 ¥249,800 (お取り寄せ); 1's ¥249,800 (取り寄せ, 1-year warranty) — [kakaku](https://kakaku.com/item/K0001601258); [PC Koubou](https://www.pc-koubou.jp/products/detail.php?product_id=1047489); [1's](https://www.1-s.jp/products/detail/282567)
- [海外参考] ASRock Rack GENOAD8X-2T/BCM: £771 ex VAT (£925.20 inc VAT) at Server Factory UK; $1,295 at SHI (checked 2026-12-09) — [Server Factory](https://serverfactory.com/components/motherboards/genoad8x-2t-bcm); [deal.ai](https://deal.ai/p/asrock-rack-genoad8x-2t-bcm-6ae9f55b8f791e2acbe6cf21)
- [海外参考] Gigabyte MZ33-AR1: $819.99 at Central Computers — [Central Computers](https://www.centralcomputer.com/gigabyte-mz33-ar1-server-motherboardfor-amd-epyc-9004-9005-24x-ddr5-rdimm-slots-2x-10gb-s-lan.html)
- ASRock Rack TURIND8-2T and the Japanese prices of GENOAD8X/MZ33-AR1: not found (see Gaps)

**DDR5 ECC RDIMM – Japan retail (per-GB price computed from the listed price)**
- [国内小売, 取り寄せ "ご入金確認後発注" = ordered after payment confirmed] OLIOSPEC, Micron DDR5-6400: 32GB ¥159,500 (¥4,984/GB) · 64GB ¥279,125 (¥4,361/GB) · 96GB ¥488,125 (¥5,085/GB) · 128GB ¥721,875 (¥5,640/GB) — [OLIOSPEC DDR5-6400 RDIMM](https://www.oliospec.com/shopbrand/ct1587)
- ark, DDR5-6400 64GB: Kingston KSM64R52BD4-64MD ¥577,500 (¥9,023/GB) and Micron MTC40F2046S1RC64BD2R ¥598,000 (¥9,344/GB), both "在庫なし、次回入荷確認中" (out of stock, next arrival unknown). A different ark listing excerpt showed the same Micron SKU at ¥1,075,800, which suggests the excerpts are inconsistent or the price was changed — [ark 64GB 6400](https://www.ark-pc.co.jp/search?category=c21&p1=b21030&p3=h21850&p4=p21098); [ark RDIMM list](https://www.ark-pc.co.jp/search?category=c21&p2=c21258)
- kakaku.com KSM64R52BD4-64MD: from ¥640,850 (1 shop, ¥10,013/GB) — [kakaku search](https://search.kakaku.com/DDR5%20RDIMM%2064gb)

**DDR5 ECC RDIMM – overseas / contract references**
- [海外参考] NEMIX list prices on 2026-11-30: 64GB-6400 $2,999.99 ($46.87/GB) · 96GB-6400 $3,799.99 ($39.58/GB) · 128GB-6400 $5,899.99 ($46.09/GB) · 32GB-6400 $1,649.99 ($51.56/GB) · 64GB-5600 $2,799.99 · 96GB-5600 $3,699.99 ($38.54/GB) — [NEMIX](https://nemixram.com/blogs/news/ddr5-rdimm-price-per-gb)
- [海外参考] Amazon US street prices on 2026-12-11: 64GB $2,537 ($39.64/GB), 96GB $3,700, 128GB $4,990, median $40.89/GB — [capitalandcompute](https://capitalandcompute.net/memory-prices/server)
- Used eBay 64GB DDR5-5600 on 2026-12-20: low-end $35.92/GB, median $43.73/GB — [DIMMsum](https://dimmsum.com/ddr5/64gb-5600-rdimm)
- CFM contract "当月価" on 2026-12-08: 64GB $1,900 (Nov $1,800); 96GB $3,025; 32GB $1,100. Spot 64GB $2,100–2,300 and 96GB $2,500–2,600 (CFM weekly report, 12/9) — [CFM 64GB](https://www.chinaflashmarket.com/price/ems/100263); [xenospectrum](https://xenospectrum.com/ddr5-rdimm-spot-contract-premium)
- Trend: 32GB RDIMM spot fell 37.5% in 8 weeks ($2,185→$1,365, 10/12→12/7, TrendForce), while contract prices kept rising 10–15% in Q4 — [xenospectrum](https://xenospectrum.com/ddr5-rdimm-spot-contract-premium); [ngnext](http://ngnext.tech/knowledge/server-ddr5-rdimm-prices-nov-2026). Counterpoint: 64GB RDIMM contract +527.7% YoY in Q3 2026 — [Counterpoint](https://dir.counterpointresearch.com/memory/dram/server)

**PSU, SSD, cooler, case**
- [国内小売] SilverStone HELA 2500Rz (SST-HA2500R-PM): ¥111,740 at both Yodobashi (お取り寄せ) and BicCamera. The Japanese version ships with a 100V/15A cable only, and full 2500W output needs 200–240V input (1650W at 103–264V) — [Yodobashi](https://www.yodobashi.com/product/100000001009196148); [BicCamera](https://www.biccamera.com/bc/item/14206344)
- [国内小売] NVMe Gen5 4TB, Samsung 9100 PRO MZ-VAP4T0B-IT: ¥206,980 在庫あり at TSUKUMO, パソコン工房, ドスパラ and ark (2026-12-17). Heatsink version ¥212,980 — [kaidoki](https://kaidoki.madosyo.com/m/ssd-4tf-samsung). Rakuten/Yahoo lowest Gen5 4TB on 12/21: ¥217,874, up 29.5% since end of July — [kaidoki.dev](https://kaidoki.dev/prices/ssd/)
- [国内小売, 並行輸入 parallel import] ARCTIC Freezer 4U-SP5: ¥19,200 (Yahoo! インタートレーディング, 2026-12-16) — [2tom](https://2tom.jp/2/p/d?c=1897&p=4017925)
- Phanteks Enthoo Pro 2 (Server-class full tower): ¥67,265 at Amazon.co.jp via kakaku.com search. The excerpt did not confirm it is the "Server Edition" SKU — [kakaku search](https://search.kakaku.com/Phanteks%20Enthoo%20Pro%202)

### Inferences
- A parts-built 4× Max-Q EPYC system adds up roughly as follows: 4× Max-Q ≈ ¥9.8–10.3M, EPYC 9555P/9575F ≈ ¥1.3M, H13SSL-NT ≈ ¥0.27M, 12× 64GB RDIMM (768GB) ≈ ¥3.35M at OLIOSPEC 取り寄せ pricing or ≈ ¥6.9M at ark pricing, plus PSU/SSD/case/cooler ≈ ¥0.5M. That is about ¥15–19M. A ¥15M budget only works with 4 GPUs if RAM is cut (e.g. 8× 64GB = 512GB ≈ ¥2.2M at OLIOSPEC), or with fewer GPUs.
- Japanese DDR5 RDIMM retail at ark (~¥9,000+/GB) is about 1.2× the US NEMIX list price (~¥7,600/GB at ¥162/$). OLIOSPEC (~¥4,400–5,100/GB) is close to CFM contract levels (64GB $1,900 ≈ ¥4,800/GB), so OLIOSPEC may lag the market and may be re-quoted at order time.
- Max-Q is the only RTX PRO 6000 variant broadly in stock at retail. The 600W Workstation Edition is scarce in BTO channels.

### Gaps
- No Japanese retail price found for ASRock Rack GENOAD8X-2T/TURIND8-2T, Gigabyte MZ33-AR1, Threadripper PRO 9955WX, or Xeon 6 bare CPUs (6900P/6700P).
- No DDR5-5600 RDIMM Japan retail per-GB figures beyond the above. No TSUKUMO, ドスパラ or NTT-X RDIMM prices were captured.
- Stock shown on kakaku.com changes between crawls. Each figure is a snapshot.

---

## Q2. Lead times, export-control/end-user screening, and whether price is fixed at order or at shipment

### Takeaway
In Japan, RTX PRO 6000 purchases need end-user screening: a buyer registration plus an エンドユーザー確認書 (end-user confirmation form), taking 3–5 business days for a first transaction. System lead times reported in Nov 2026 were 8 weeks to 3.5–5 months. Several server vendors fix the price at 工場出荷時 (factory shipment), not at order.

### Cited Findings
- A buyer who got 5 quotes in Nov 2026 reported the following. RTX PRO 6000 is treated as a US/Taiwan export-controlled GPU. The end-user name, installation address, department, contact and purpose are submitted to the maker for pre-screening, and the vendor may do an on-site check. A first-time buyer at one specialist shop had to register and submit an エンドユーザー確認書, and internal review took 3–5 business days — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/); same content in [note](https://note.com/daikidomon/n/nb089f9b07039)
- Lead times in the same report: the server vendor quoted an average 16–20 weeks for GPU servers and "約3.5か月" for a Supermicro WS. For delivery before the fiscal year-end (2027-03), ordering by mid-November was "strongly recommended". The configuration actually ordered was quoted at "約8週間、部材状況によっては半年" (about 8 weeks, up to 6 months depending on parts) — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)
- Price-fixing terms: Supermicro fixes the final price at factory-shipment time, and the buyer was told many server vendors do the same. One specialist shop's in-house workstation had "注文後の価格改定なし" (no price revision after order) — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)
- Warranty caveat: GPUs or memory added after purchase fall outside onsite maintenance (Supermicro) — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)
- H200 NVL is sold to corporations only, and only for domestic Japanese use (US export control) — [GDEP Solutions](https://gdep-sol.co.jp/gpu-products/nvidia-gpu/nvidia-h200-nvl-141gb/). DGX Station/GB300 quotes require customer info to be submitted to NVIDIA — [Applied](https://www.applied.ne.jp/6manufacturer_dgx_station). MSI WS300 is 受発注品 (built to order) with screening, quoted at 3–4 months — [Uravation](https://uravation.com/media/nvidia-b300-blackwell-ultra-complete-guide-2026/)
- US resellers likewise mark the Server Edition "Compliance Approval Required / Export Agreement Required" — [Mulligan Compute](https://mulligancompute.com/answers/where-to-buy-rtx-pro-6000-blackwell-server-edition-us)
- Retail single cards, by contrast: ark, Applied and パソコン工房 show same-day or 1–3 day shipping for Max-Q, and ark limits 1 per customer — [ark](https://www.ark-pc.co.jp/i/20107558/); [Applied](https://shop.applied-net.co.jp/view/item/000000444180)
- BTO lead times on 12/13: サイコム Max-Q×1 in 7 business days and ×2 in 12; TSUKUMO 5 business days (Xeon 18); DAIV about 14 business days; Dell T2 (600W) arrives around 2027-02-12 — [CORE SPEC](https://corespec-pc.com/column_rtx_pro_6000_ranking.html)

### Inferences
- If the GPUs are bought as retail cards (in stock at ark, Applied or e-tokka), lead time is days. Whether retail channels also require end-user paperwork is not confirmed (see Gaps). ark's 1-per-customer limit means 4 cards need multiple shops or a corporate (法人) channel.
- With a ¥15M ceiling, ask every quote to state whether the price is fixed at order (受注時確定) or at shipment (出荷時確定), and how long the quote is valid. The memory market is volatile (Q1 findings).

### Gaps
- No official NVIDIA Japan or METI document stating the screening rules for RTX PRO 6000 was found. Evidence is vendor practice as reported by one buyer, plus vendor notices.
- Whether retail shops (ark, kakaku.com shops) require an end-user declaration for single-card sales was not confirmed.

---

## Q3. Japanese BTO and assembly vendors: published 2×/4× RTX PRO 6000 configurations, onsite warranty, burn-in

### Takeaway
Published Japanese 4× Max-Q systems cost about ¥15.0M (Applied, dual Xeon, 256GB, 3-year send-back warranty). 2× Max-Q systems run about ¥3.5M (パソコン工房, low-end CPU) up to about ¥10.4M (GDEP, Xeon W + 256GB). Applied's 3-year onsite option for a ≥¥5.5M machine costs 10% of the machine price.

### Cited Findings
- **アプライド (Applied)** HPC-XS6530x2AL3Q2TTSD: 4× Max-Q, 2× Xeon Gold 6530, 256GB DDR5-5600 RDIMM, 1.92TB SATA SSD, 2,000W (200V) redundant PSU, Ubuntu 24.04, 3-year send-back warranty. Standard config ¥14,999,800 (page dated 2026-12-02) — [Applied](https://www.applied.ne.jp/rtx-pro6000workstation); [Applied LP](https://www.applied.ne.jp/rs/lp/rtx-pro6000workstation)
- Applied case study: 2× Max-Q + Xeon w7-3465X + 256GB ECC delivered for about ¥8M ("導入当時", price at time of delivery) — [Applied case](https://www.applied.ne.jp/hpc-casestudy/post-11837). Applied CERVO Threadripper PRO systems (with RTX PRO 4000 or RTX 2000 Ada only): 9995WX/512GB ¥4.96M; 9985WX/256GB ¥3.66M; 9975WX/256GB ¥2.34M; 9965WX/128GB ¥1.83M — [Applied BTO](https://bto.applied.ne.jp/c19-c216.html)
- **Applied onsite maintenance** (tiered by machine price, tax-included, 1yr / 3yr): <¥550k ¥44,000/¥121,000; ¥550k–1.1M ¥66,000/¥176,000; ¥1.1–3.3M ¥110,000/¥275,000; ¥3.3–5.5M ¥220,000/¥550,000; ≥¥5.5M 5% / 10% of machine price. Weekday next-business-day-or-later visits, nationwide except remote islands — [Applied onsite](https://bto.applied.ne.jp/onsite_service.html)
- **ジーデップ・アドバンス (GDEP)** DeepLearning STATION II, standard model: Xeon w7-3565X 32C, 2× Max-Q, 256GB DDR5-5600 RDIMM, 2× 1500W (100V) PSUs, Ubuntu. ¥10,359,690 tax-included. Supports up to 4 GPUs — [GDEP DLS II](http://www.gdep.co.jp/products/list/v/65d1af77caa0b). GDEP's extended GPU warranty: onsite 12% per year of the GPU reference price plus travel costs; advance-replacement send-back 10% per year — [GDEP Solutions](https://gdep-sol.co.jp/gpu-solution/nvidia-gpu-guarantee)
- **UNITCOM / パソコン工房** SOLUTION∞ Workstation (press release 2025-08-21): Max-Q×2 with 1200W PSU at ¥3,498,000 (SOLUTION-W115-LCRT98-BQX). Threadripper 9980X + 128GB ECC + Max-Q×1 at ¥5,998,000. A 9980X + 256GB + Max-Q×2 SKU was also listed (price not in the excerpt). These are 2025 prices — [UNITCOM PDF](https://www.unitcom.co.jp/info/press/2025082102.pdf)
- **サイコム (Sycom)** on 12/13: Max-Q×1 from ¥3,339,580; Twin Max-Q×2 at ¥6,729,450 (12 business days); Threadripper 9960X + 128GB ECC with 1 GPU ¥5,130,270, with 2 GPUs ¥8,157,470 — [CORE SPEC](https://corespec-pc.com/column_rtx_pro_6000_ranking.html)
- **TSUKUMO** QX9A Max-Q×1 from ¥3,609,800. **DAIV** FW-P9N60 (9995WX + Max-Q×1) from ¥10,299,800. **Dell** Pro Max T2 600W from ¥3,784,202, or ¥5,552,697 with 128GB ECC and 3-year ProSupport. **ドスパラ** PRO 6000 machines ¥6,457,220+ via corporate inquiry — [CORE SPEC](https://corespec-pc.com/column_rtx_pro_6000_ranking.html)
- **テガラ (Tegara)** case study, Apr 2026: 4× Max-Q + Xeon 6731P 32C + 512GB DDR5-6400 (64GB×8) + 2800W Titanium + 3-year send-back warranty, proposed for a "予算1000万円以下" (budget under ¥10M) request. The exact quote amount was not published — [TEGAKARI](https://www.tegakari.net/2026/04/pc-taaa254413/)
- **HPCシステムズ (HPC Systems)** HPC3000-XGRGPU4TS (Xeon 600, up to 4 GPUs, up to 1TB DDR5-6400, Titanium redundant PSU). Spec sheet dated 2026-12-10 states a 4-GPU maximum, but only 2 for the 600W Workstation Edition. Price not published — [HPC Systems](https://www.hpc.co.jp/product/hardware/hpc3000-xgrgpu4ts/)
- Buyer experience: a 9965WX + Max-Q×2 + 256GB ECC + 1200W 100V system was bought for about ¥8.5M excluding tax (about ¥9.35M with tax). A BTO shop's non-GPU base alone (9965WX/WRX90/256GB/1200W) was about ¥2.96M — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)

### Inferences
- Applied's ¥14,999,800 for 4× Max-Q is effectively the entire ¥15M budget before onsite maintenance (10% ≈ ¥1.5M) and with only 256GB RAM. A 4-GPU vendor-built system plus 3-year onsite does not fit under ¥15M with published pricing.
- A self-assembled build saves about the vendor margin (~¥1–2M at 4 GPUs) but loses vendor warranty and burn-in.

### Gaps
- HPCテック: no published 2×/4× RTX PRO 6000 configuration or price found.
- Burn-in/aging test specifics (e.g., 72-hour testing) by vendor: not found in this search pass.
- 3-year onsite pricing for GDEP, HPC Systems, Tegara and Sycom systems: not found (only GDEP's per-GPU percentage and Applied's tiers).

---

## Q4. Alternatives to Max-Q (same criteria)

### Takeaway
Per 96GB card, Max-Q (¥2.45–2.6M) is cheaper than the Workstation Edition (¥2.95–3.4M) and the Server Edition (~¥3.3M). The memory-per-yen alternatives are H200 NVL (141GB, ~¥6.1–6.6M per card, corporate only) and DGX Station GB300 class (748GB coherent memory, ¥19.8M–31.8M tax-included). The GB300 systems alone exceed the ¥15M budget. RTX 5090 32GB now costs ¥0.77–1.3M, so it is poor value per GB of VRAM compared with Max-Q.

### Cited Findings
- **RTX PRO 6000 Workstation (600W)**: domestic ¥2,951,850 (GDEP) to ¥2,995,000–3,433,148 (kakaku.com lowest, two crawls). HPC Systems' 4-GPU chassis supports only 2 of these cards — [GDEP](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series); [kakaku](https://kakaku.com/item/K0001682015?r=2); [HPC Systems](https://www.hpc.co.jp/product/hardware/hpc3000-xgrgpu4ts/)
- **RTX PRO 6000 Server Edition**: ¥3,301,650 (GDEP) — [GDEP](https://www.gdep.co.jp/rtx_pro_blackwell_gpu_series)
- **Overseas references for RTX PRO 6000** [海外参考]:
  - Max-Q: Newegg $16,999.99 (PNY VCNRTXPRO6000BQ-PB); Newegg OEM 900-5G153-2200-000 $16,299.99; CDW $17,354.99 — [Newegg](https://www.newegg.com/p/N82E16814985082); [Newegg search](https://www.newegg.com/p/pl?d=rtx+6000+pro); [CDW](https://www.cdw.com/product/p/8326706)
  - Earlier snapshot: Central Computer $14,999.99 in stock (2026-11-12) — [quantacloud](https://quantacloud.net/guides/rtx-pro-6000-blackwell-workstation-vs-server-edition)
  - Server Edition: $15,499.99 (Central Computer, in stock) to $19,600 (SHI, backorder), checked 2026-12-14 — [Mulligan](https://mulligancompute.com/prices/rtx-pro-6000-blackwell-price)
  - Workstation Edition: NVIDIA marketplace raised to $16,000 (Aug 2026, unavailable) — [gpuwerk](https://gpuwerk.com/blog/rtx-pro-6000-blackwell-specs-price); [FAIRUFY](https://business.fairufy.com/2026/12/rtx-pro-6000-price-history.html)
  - Gatewell tier prices (qty 4–7): WS $18,250, Max-Q $18,000 — [Gatewell](https://gatewellusa.com/ai-compute/datacenter-gpu-prices)
- **RTX 5090 32GB**:
  - Rakuten lowest ¥770,880 (パソコン工房楽天, 2026-12-21) — [imaikura](https://gpu.imaikura.jp/item/rtx-5090/)
  - Mainstream in-stock lowest ¥1,298,000 (MSI VENTUS 3X OC at TSUKUMO, Joshin and Sofmap on 12/13; about 2.8× its launch price) — [CORE SPEC](https://corespec-pc.com/column_gpu_price_trend.html)
- **H200 NVL 141GB**:
  - kakaku.com lowest ¥6,105,000 (e-tokka, 問合せ) — [kakaku](https://kakaku.com/item/K0001671335)
  - PGダイレクト ¥6,116,000 (with NVAIE), SOLD OUT on 2026-12-21 — [PG Direct](https://www.pg-direct.jp/view/item/000000007849?category_page_id=ct294)
  - GDEP Solutions reference ¥6,600,000 tax-included; rental ¥481,800/month on a 1-year term. Corporate only, passive cooling, NVIDIA-certified systems only — [GDEP Solutions](https://gdep-sol.co.jp/gpu-products/nvidia-gpu/nvidia-h200-nvl-141gb/)
- **B200 / B300** (per-GPU quote estimates, excl. tax):
  - NTTPC simulator: B300 ¥8.63M, B200 ¥6.95M, H200 ¥5.05M per GPU — [HelloCloud](https://hello.ai/cloud/articles/nvidia-b300-price/)
  - 8× B300 servers (excl. tax): Supermicro ¥108,363,000, Dell XE9780 ¥158,000,000 — [Uravation](https://uravation.com/media/nvidia-b300-blackwell-ultra-complete-guide-2026/)
  - DGX B300 $696,800 (Gatewell, 2026-12-13) — [Uravation](https://uravation.com/media/nvidia-b300-blackwell-ultra-complete-guide-2026/)
- **DGX Station GB300 class** (748GB = 252GB HBM3e + 496GB LPDDR5X; tax-included reference prices from Applied):
  - MSI XpertStation WS300 ¥19,800,000 (3-year send-back; onsite option +¥1,980,000)
  - Supermicro ARS-511GD ¥22,800,000 (maintenance option +¥2,380,000)
  - Gigabyte W775 ¥24,178,000
  - ASUS ET900N G3 ¥24,728,000 (3-year onsite)
  - HP ZGX Fury ¥28,490,000
  - Dell Pro Max GB300 ¥31,768,000
  - Formal quotes require submitting customer info to NVIDIA — [Applied 6-maker](https://www.applied.ne.jp/6manufacturer_dgx_station); [Applied LP](https://www.applied.ne.jp/rs/lp/gb300-ai-station); [Applied WS300](https://shop.applied-net.co.jp/html/page578.html)
  - US reported range $85k–125k — [HelloCloud](https://hello.ai/cloud/articles/nvidia-b300-price/)
  - WS300 lead time quoted at 3–4 months — [Uravation](https://uravation.com/media/nvidia-b300-blackwell-ultra-complete-guide-2026/)
- **AMD Instinct**:
  - The only PCIe option is the MI350P (144GB HBM3e, 4.0 TB/s, 450–600W, passive, Linux only). No official price — [hmts](https://hmts.jp/pc/amd-instinct); [HPC Systems](https://www.hpc.co.jp/product/hardware/amd-instinct-gpu)
  - AMD's own estimate for an 8× MI350P server (Dell XE7745) is $327,238.40, vs $265,928.24 for 8× RTX PRO 6000 Server Edition (Jul 2026) — [hmts](https://hmts.jp/pc/amd-instinct)
  - MI350X/MI355X/MI300X are 8-OAM server platforms only; GDEP's 8× MI300X server costs ¥71,932,410 — [GDEP](https://www.gdep.co.jp/products/list/v/67468aa526c57)
  - MI355X 8-OAM board $328,500 (qty 2–4) — [Gatewell](https://gatewellusa.com/ai-compute/datacenter-gpu-prices)
  - No AMD Instinct workstation (deskside, air-cooled, active) product was found.

### Inferences
- Approximate yen per GB of GPU memory: Max-Q about ¥25.6–27k/GB; Workstation Edition about ¥30.7–35.8k/GB; Server Edition about ¥34.4k/GB; H200 NVL about ¥43–47k/GB; RTX 5090 about ¥24–40.6k/GB (32GB cards need 3× the count and PCIe lanes); GB300 WS300 about ¥26.5k/GB of coherent memory, but only 252GB is HBM.
- Under ¥15M, the plausible configurations are 4× Max-Q (cards about ¥10M), or 2× Max-Q plus an upgrade path. H200 NVL ×2 (282GB) costs about ¥12.2–13.2M in cards alone, needs passive-cooled server chassis, and is sold to corporations only. GB300 systems start at ¥19.8M.
- Power-limiting the 600W Workstation Edition to 300W gets Max-Q-like behaviour, but each card costs about ¥0.4–0.9M more and the blower-vs-axial cooling difference matters in 4-card density (the Workstation card is 137mm tall vs 112mm). This is from published specs; no power-limit benchmarks were researched here.

### Gaps
- No Japanese price was found for an AMD MI350P card or system.
- No B200/B300 single-node "workstation" offering exists in Japan beyond GB300 deskside units.
- RTX 5090 prices are consumer retail. Its suitability (no ECC, 32GB, 575W) was not evaluated.

---

## Q5. Electricity rates, 200V circuit construction, UPS prices

### Takeaway
In late 2026, the marginal residential rate in the TEPCO area (従量電灯B, 3rd tier) is about ¥40.4/kWh all-in (40.54 energy charge + 4.18 renewable levy − 4.32 fuel adjustment before subsidy). Using ¥35–41/kWh for 2027 planning is reasonable. A dedicated outlet or circuit costs about ¥15k–100k. A 3kVA sine-wave UPS costs about ¥0.24–0.73M.

### Cited Findings
- TEPCO 従量電灯B (regulated tariff) from 2026-11-01, tax-included: base charge ¥392.06 per 10A (30A ¥1,176.18, 60A ¥2,352.36). Energy charge ¥29.85 (first 120kWh) / ¥36.45 (120–300kWh) / ¥40.54 (above 300kWh) — [TEPCO tariff](https://www.tepco.co.jp/ep/private/plan/chargelist01.html); [TEPCO PDF](https://www.tepco.co.jp/ep/private/plan/pdf/20261101_teiatsu_minaoshi_kisei.pdf)
- 再エネ賦課金 (renewable levy) ¥4.18/kWh for May 2026–Apr 2027 bills — [TEPCO levy](https://www.tepco.co.jp/ep/renewable_energy/institution/impost.html)
- TEPCO low-voltage fuel adjustment (燃料費調整単価): Dec 2026 bill −¥4.65/kWh. Jan 2027 bill −¥5.32/kWh, which includes the government subsidy of −¥1.00 (so −¥4.32 before subsidy). Subsidy for Feb–Mar 2027 bills is −¥4.50 (low voltage) and −¥2.30 (high voltage) — [TEPCO 2026-11-27](https://www.tepco.co.jp/ep/notice/pressrelease/2026/pdf/261127j0201.pdf); [TEPCO list](https://www.tepco.co.jp/ep/private/fuelcost2/newlist/index-j.html); [TEPCO subsidy](https://www.tepco.co.jp/ep/private/fuelcost2/gekihenkanwa.html)
- Other utilities, Jan 2027 fuel adjustment (after subsidy): Chubu +¥4.36, Kansai +¥1.24, Kyushu +¥0.94, Hokkaido −¥5.59, Tohoku −¥6.64 — [TERA WHAT](https://terawhat.jp/power-data.html)
- 200V and dedicated circuits: comparison sites list a dedicated outlet from about ¥15k, a new breaker from about ¥20k, and a distribution-board replacement at ¥40–100k. A single 100V outlet is limited to 1,500W (about 1,200W continuous). Max-Q×2 + Threadripper PRO draws about 1,120W AC (11.2A) and fits on a dedicated 100V 15A circuit. Max-Q×3, or 600W×2, does not work on 100V — [TodoONada power article](https://todoonada.co.jp/blog/gpu-workstation-office-power-200v)
- Many "2000W" server PSUs give only 1000W at 100–127V (Supermicro SYS-542AW-TR) — [TodoONada](https://todoonada.co.jp/blog/rtx-pro-6000-x2-workstation-purchase/)
- **UPS prices** (tax-included unless noted):
  - OMRON MSRP: BU150SW 1500VA/1050W ¥295,240; BU3002SW 200V 3000VA/2100W ¥570,130; BU3002RH 200V 3kVA/2700W rack ¥728,640; BU300RW 3kVA/2400W rack ¥675,070 — [OMRON price list](https://socialsolution.omron.com/jp/ja/products_service/ups/product/price.html)
  - Street prices at 愛三電機: BU3002SW ¥427,900; BN300T (3kVA line-interactive) ¥240,570; BN150T ¥104,940 — [Aisan](https://www.aisan.co.jp/products/ups-omron.html)
  - NTT-X Store: APC SMT1500J ¥95,800; SRT1500XLJ (online UPS) ¥152,000; SRT2400XLJ ¥302,541; FE GX100 3kVA online ¥609,840 — [NTT-X](https://sp.nttxstore.jp/_NGXYMN_01_13_99_31_06?JCD4=99)
  - Dell APC Smart-UPS 3000VA RM 100V (L5-30P input, NMC card, 3-year warranty) ¥481,343 — [Dell](https://www.dell.com/ja-jp/shop/dell-apc-smart-ups-3000va-lcd-rm-2u-100v-%E3%82%BB%E3%83%B3%E3%83%89%E3%83%90%E3%83%83%E3%82%AF3%E5%B9%B4%E4%BF%9D%E8%A8%BC-network-management-card3-%E6%A8%99%E6%BA%96%E5%90%8C%E6%A2%B1-dlt3000rmj2unc/apd/aa056949/%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E5%91%A8%E8%BE%BA%E6%A9%9F%E5%99%A8)
  - ニューテック list price: SMT3000J ¥403,000 — [Newtech](https://www.newtech.co.jp/products/detail/smartups.html)
  - APC prices were revised (mostly up) on 2026-04-01 — [Ampere notice](https://www.ampere.co.jp/wp-content/uploads/2026/06/KA00964_APC%E4%BE%A1%E6%A0%BC%E6%94%B9%E5%AE%9A.pdf)

### Inferences
- Example electricity cost: a 4× Max-Q EPYC system averaging 1.5 kW at 24/7 uses about 13,140 kWh/year. At ¥36–40/kWh that is about ¥0.47–0.53M per year, or about ¥1.4–1.6M over 3 years. At 50% duty it is about ¥0.7–0.8M over 3 years. This is computed from the cited tariffs; the actual draw was not measured.
- A 4-GPU system around 1.6–2.0 kW needs 200V input (the HELA 2500Rz delivers full output only at 200–240V), and a 200V UPS (OMRON BU3002SW at about ¥0.43–0.57M) is the matching class. Budget roughly ¥0.5–0.7M for UPS plus wiring.

### Gaps
- No business low-voltage (低圧電力) or high-voltage (高圧) per-kWh all-in rates were collected. TEPCO high-voltage fuel adjustment for Jan 2027 was "後日公表" (to be announced later).
- No itemized quote for a 200V single-phase outlet (as opposed to a 100V dedicated outlet) was found. The ¥15k–100k range comes from a secondary source.

---

## Q6. Kimi K3.1 Pro and DeepSeek API pricing (for TCO comparison)

### Takeaway
Kimi K3.1 Pro costs $2.00 input / $0.20 cached / $10.00 output per 1M tokens, with batch at 60%. DeepSeek V4 Pro costs $1.32 / $0.044 / $3.96 at peak and half that off-peak. DeepSeek V4.1 Flash costs $0.30 / $0.006 / $1.20 at peak.

### Cited Findings
- Kimi K3.1 Pro (`kimi-k3.1-pro`): input $2.00, cached $0.20, cache write $2.00 (1-hour TTL $4.00), output $10.00 per 1M tokens, 1,048,576-token context, batch at 60% ($1.20 / $0.12 / $6.00). Prices exclude tax. `kimi-k3.1-pro-highspeed` is $4 / $20; `kimi-k3` is $3 / $15 — [Kimi official pricing](https://platform.kimi.ai/docs/pricing/chat); [experientiallabs, read 2026-12-07](https://www.experientiallabs.ai/blog/kimi-api-pricing); [apicostcheck, verified 2026-12-21](https://apicostcheck.com/models/kimi-k3.1-pro/)
- DeepSeek, official page checked 2026-12-14/15:
  - `deepseek-v4-pro` (V4-Pro-0813): peak $1.32 input (cache miss) / $0.044 cache hit / $3.96 output; off-peak $0.66 / $0.022 / $1.98
  - `deepseek-flash` (V4.1-Flash-1214 since 12-14, unchanged price): peak $0.30 / $0.006 / $1.20; off-peak $0.15 / $0.003 / $0.60
  - Peak hours are 01:00–04:00 and 06:00–10:00 UTC on weekdays, which is 10:00–13:00 and 15:00–19:00 JST. 1M context, 384K max output
  - Sources: [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/); [chinaai.chat](https://chinaai.chat/deepseek/pricing/); [Bearly](https://bearly.ai/guides/deepseek-api-pricing); [dseek.app](https://dseek.app/api-pricing)
- Conflict: LLMtrack lists "deepseek-v4.1-flash-1214 $0.06 / $0.24", which contradicts DeepSeek's official changelog stating the Flash price was unchanged on 12-14. Treat LLMtrack's figure as unreliable — [LLMtrack](https://llm-track.com/model-prices/deepseek); [Bearly changelog](https://bearly.ai/guides/deepseek-api-pricing)

### Inferences
- At ¥162/$, Kimi K3.1 Pro costs about ¥324 per 1M input and ¥1,620 per 1M output tokens. DeepSeek V4 Pro at peak costs about ¥214 / ¥642. For example, 10M output plus 50M uncached input tokens per day for 3 years costs about ¥35.5M on Kimi K3.1 Pro (non-batch) and about ¥18.7M on DeepSeek V4 Pro (peak). That is the break-even scale against a ¥15M + electricity on-prem build. Cache hits and batch pricing would cut the API cost sharply.

### Gaps
- No Japan-specific (JPY or consumption-tax) billing details were found for either API. Moonshot says taxes are calculated by jurisdiction at checkout.
