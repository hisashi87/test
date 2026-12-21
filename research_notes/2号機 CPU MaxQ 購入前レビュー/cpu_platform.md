# CPU / Memory Platform for a 1-user hybrid MoE inference workstation (2–4× RTX PRO 6000 Max-Q), as of 2026-12-21

Labels used on every number: **[MFR]** manufacturer spec · **[3P]** third-party measurement (config stated; usually differs from the target build) · **[THEO]** theoretical arithmetic · **[EST]** my estimate · **[UNCONF]** unconfirmed / single weak source.
Units: GB/s = 10^9 B/s (MLC and STREAM report decimal MB/s). Theoretical DDR5 per channel = MT/s × 8 B, so 6400 → 51.2 GB/s/ch, 6000 → 48.0, 5600 → 44.8 [THEO]. "Peak" means MLC peak-injection all-reads unless stated otherwise. "Sustained" means STREAM Triad.

Source-quality note: amd.com, intel.com, supermicro.com, Fujitsu white papers, Chips and Cheese, Phoronix, Boston, Level1Techs, arXiv and LMSYS are primary or high quality. The following are aggregators, vendor blogs or unknown hobby sites and are flagged where used: tinker-ai.com, bestllmfor.com, matrixgrid.ai, vectree.io, dartpanel.com, serverfactory.com, marketpulsescope.com, ecorpit.com, sharpest.ai, datacenterdisk.com, eurokommerz.at, 2tom.jp, and individual GitHub READMEs.

---

## Q1. Memory channels, DDR5 speed per DPC, capacity, and theoretical vs measured bandwidth (8 vs 12 ch; 5600/6000/6400; gain from 5600→6400)

### Takeaway
EPYC 9005 (SP5) has 12 channels. It is rated DDR5-6400 at 1DPC, but 6400 works only on validated platforms; many boards run at 6000. Threadripper PRO 9000 WX has 8 channels at DDR5-6400. Xeon 6900P has 12 channels (DDR5-6400 or MRDIMM-8800, 1DPC only). Xeon 6700P has 8 channels (6400 at 1DPC, 5200 at 2DPC, MRDIMM-8000). In practice 12ch DDR5-6400 measures about 560 GB/s MLC peak read and about 500 GB/s Triad-like. 8ch DDR5-6400 measures about 322–384 GB/s peak read. Bandwidth scales about linearly with MT/s on these platforms, so 5600→6400 should give about +14% [THEO], with roughly the same ratio when measured [EST].

### Cited Findings
**Platform specs**
- EPYC 9005 [MFR]: 12 DDR5 channels, "up to max DDR5 6400 MT/s (1DPC)", 6 TB max (2DPC), 128 PCIe Gen5 lanes per socket in 1P. AMD product pages state "Per Socket Mem BW 614 GB/s". — [AMD 9005 datasheet](https://www.amd.com/content/dam/amd/en/documents/epyc-business-docs/datasheets/amd-epyc-9005-series-processor-datasheet.pdf); [AMD EPYC 9355P page](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9355p.html)
  - Conflict: an older AMD partner page lists "Max DDR5 Freq (1DPC) 6000" for every 9005 SKU (and 9655P at 320 W). That looks like launch-era data. — [AMD partner article](https://www.amd.com/en/partner/articles/epyc-9005-series-processors.html)
  - At launch AMD briefed DDR5-6000. DDR5-6400 is supported only "in validated customer platforms". STH's AMD Volcano reference system ran DDR5-6400 RDIMMs at 6000. — [ServeTheHome, Oct 2024](https://www.servethehome.com/amd-epyc-9005-turin-turns-transcendent-performance-solidigm-broadcom/5/); [Phoronix EPYC 9755 DDR5 review](https://www.phoronix.com/review/amd-epyc-9755-ddr5)
  - Fujitsu PRIMERGY runs DDR5-6400 RDIMMs at **6000 MT/s** on 9005 and lists 3DS DDR5-5600 for its maximum-capacity configuration (6,144 GB). — [Fujitsu/Fsas WP v1.3, 2026-01-06](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf)
- Threadripper PRO 9000 WX (WRX90) [MFR]: 8 channels, DDR5-6400 RDIMM, up to 2 TB, 128 PCIe 5.0 lanes. TRX50 has 4 channels. — [AMD blog 2025-07](https://www.amd.com/en/blogs/2025/amd-introduces-new-zen-5-based-ryzen-threadripper-pro.html); [AMD 9995WX page](https://www.amd.com/en/products/processors/workstations/ryzen-threadripper/9000-wx-series/amd-ryzen-threadripper-pro-9995wx.html)
- Xeon 6 [MFR]: 6900P has 12 channels, DDR5-6400 (1DPC) or MRDIMM-8800 (1DPC), 1DPC only, 96 PCIe lanes. 6700P/6500P has 8 channels, RDIMM 6400 (1DPC) / 5200 (2DPC), MRDIMM 8000. — [Kingston Birch Stream](https://www.kingston.com/en/memory/server-memory/birch-stream); [Intel 6980P ARK](https://www.intel.com/content/www/us/en/products/sku/240777/intel-xeon-6980p-processor-504m-cache-2-00-ghz/specifications.html)
  - The Intel Xeon 6/6+ deck (Oct 2026) lists the 6700/6500 series as "8000 (1 DPC) DDR5 | 6000 (2 DPC)". This may refer to a refresh ("6+") SKU and conflicts with the Kingston and Fujitsu figures (6400/5200) [UNCONF]. — [Intel Xeon 6 product deck](https://cdrdv2-public.intel.com/834093/Intel%20Xeon%206%20Product%20Deck_final_101226.pdf)

**Theoretical peaks [THEO]**
- 12ch DDR5-6400 = 614.4 GB/s. 8ch DDR5-6400 = 409.6 GB/s. 12ch DDR5-6000 = 576.0 GB/s. 12ch DDR5-5600 = 537.6 GB/s. 8ch DDR5-6000 = 384 GB/s. 12ch MRDIMM-8800 = 844.8 GB/s. — arithmetic; also given in [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)

**Measured [3P]**
- EPYC 9575F, 8×32 GB DDR5-6400 (8 of 12 ch), Supermicro AS-2126HS-TN, Ubuntu 24.04: STREAM Triad 332.3 GB/s. MLC peak read 383.7 GB/s (93.7% of 409.6). — [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)
- EPYC 9575F, 12×32 GB DDR5-6400: MLC peak read **560.0 GB/s** (91% of 614.4), 1:1 R:W 472.5, MLC Triad-like 500.1. Idle latency 113.4 ns. — [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)
- Xeon 6761P (8ch), 8×32 GB DDR5-6400: STREAM Triad 326.7 GB/s. — [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)
- EPYC 9655 (96c), 12×64 GB DDR5-6000 Micron, H13SSL-N, BIOS defaults: STREAM Add 355.9 GB/s, Triad 348.3 GB/s (about 60% of 576). The author notes this uses AMD's optimized STREAM fork. A forum poster argues that write-allocate traffic makes real DRAM traffic about 464 GB/s. HPCG went +50% from 8→12 ch. — [Phoronix forum](https://www.phoronix.com/forums/forum/hardware/processors-memory/1507066-8-vs-12-channel-ddr5-6000-memory-performance-with-amd-5th-gen-epyc); [Phoronix review p2](https://www.phoronix.com/review/8-12-channel-epyc-9005/2)
- EPYC 9355P, 12×64 GB DDR5-5200 (499 GB/s theoretical), Dell R6715: linear-read bandwidth test **479 GB/s in NPS1** (about 96% of theoretical). — [Chips and Cheese UMA article](https://chipsandcheese.com/p/evaluating-uniform-memory-access?open=false); [C&C 9355P](https://chipsandcheese.com/p/amds-epyc-9355p-inside-a-32-core)
- EPYC 9R45 (AWS r8a, 96c, 12ch DDR5-6400): STREAM Triad 351 GB/s. The vendor's own INT4 LLM kernel reached an effective 412–484 GB/s. This is a vendor field note with a proprietary kernel [UNCONF]. — [matrixgrid.ai](https://matrixgrid.ai/research.html)
- Threadripper PRO 9995WX, 8ch DDR5-6400 (Level1Techs): MLC ALL Reads **322.2 GB/s** (79% of 409.6), Triad-like 301.8, idle latency 117 ns. — [Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685)
- Xeon 6980P, 12× RDIMM-6400 vs 12× MRDIMM-8800 (per socket): sustained bandwidth about 500 GB/s → more than 700 GB/s (+41.3%). Bandwidth-bound workloads gained 27–41%. — [arXiv 2605.02371](https://arxiv.org/html/2605.02371v1)
- Lenovo (Turin, 64 GB 2R RDIMM at 6400): relative STREAM Triad by DIMM count is 8 DIMMs = 69% and 12 DIMMs = 100%, so 8→12 gives +45%. — [Lenovo Press LP2283](https://lenovopress.lenovo.com/lp2283-balanced-memory-configurations-with-5th-generation-amd-epyc-processors)

**Speed scaling and DIMM organisation [3P]**
- Fujitsu Turin (all at 6000 MT/s), STREAM relative to 32 GB 2Rx8 = 1.00: 16 GB 1Rx8 = 0.95*, 32 GB 1Rx4 = 0.91*, 64 GB 2Rx4 = 0.96* (*estimated by Fujitsu). DDR5-5600 3DS 256 GB = 0.93. 1-rank DIMMs lose about 5–9%. — [Fujitsu Turin WP](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf)
- Fujitsu Xeon 6700P (8ch), relative to 64 GB 2Rx4 1DPC 6400 = 1.00:
  - 96 GB 2Rx4 6400 = 0.98; 128 GB 2Rx4 = 0.97
  - 2DPC at 5200 = 0.78–0.81 (theoretical ratio 0.8125)
  - MRDIMM-8800 running at 8000 = 1.18–1.20 (theoretical ratio 1.25)
  
  Measured bandwidth tracks MT/s nearly linearly, and 96 GB 2R DIMMs are within 2% of 64 GB 2R. — [Fujitsu GNR-SP WP 2026-02-24](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-graniterapids-memory-performance-ww-en.pdf)

### Inferences
- [EST] 12ch DDR5-6400 on Turin: about 560 GB/s MLC peak read, about 500 GB/s Triad-like, and about 330–350 GB/s with the upstream STREAM binary. 12ch DDR5-6000: about 525 GB/s MLC peak if the 91% efficiency carries over (560 × 6000/6400). That value is not measured.
- [EST] 5600 → 6400 gives +14.3% [THEO]. Based on the Fujitsu GNR-SP 5200-vs-6400 ratio (measured 0.79–0.81 vs theoretical 0.8125), expect about +12–14% measured. 6000 → 6400 gives +6.7% [THEO], about +5–7% measured [EST]. Decode tok/s should gain less, because GPU time, PCIe sync and attention do not scale with DRAM speed (see Q5).
- Turin sustains a higher fraction of theoretical bandwidth (91% MLC) than Threadripper PRO 9995WX (79% MLC) in these two different tests. Some of the gap may come from the tests themselves (different BIOS, NPS and DIMM settings).

### Gaps
- I found no direct measurement on the same Turin box comparing DDR5-5600, 6000 and 6400. Phoronix's 4800-vs-6000 (EPYC 9755) numbers were not extracted.
- I found no measured 12ch Turin bandwidth with 96 GB DIMMs specifically.

---

## Q2. CCD count per SKU, per-CCD GMI bandwidth, and whether low-CCD parts can saturate 12 (EPYC) or 8 (TR) channels

### Takeaway
On Turin, 8-CCD parts with GMI-Wide (9355P, 9575F) measure about 100 GB/s read per CCD. That is enough to saturate 12 channels: Chips and Cheese measured 479 GB/s on a 9355P at DDR5-5200. Threadripper PRO 4-CCD (9975WX, 9965WX) and 2-CCD (9955WX) parts cannot saturate 8 channels of DDR5-6400. 8-CCD (9985WX) and 12-CCD (9995WX) parts get close.

### Cited Findings
- EPYC 9355P: 32 cores = **8 CCDs × 4 cores** with full 32 MB L3 per CCD and **GMI-Wide** (two IOD links per CCD, 64 B/cycle read and write). One CCD measured **99.8 GB/s read**, against 62.5 GB/s for a GMI-Narrow Ryzen 9900X CCD. Read-modify-write reached 134 GB/s per CCD in NPS1. — [Chips and Cheese 9355P](https://chipsandcheese.com/p/amds-epyc-9355p-inside-a-32-core)
- Both the 9355P and 9575F use GMI-Wide. Per-CCD bandwidth is barely affected by NPS mode. GMI-Narrow at 2 GHz FCLK is limited to about 64 GB/s read and 32 GB/s write per CCD. — [Chips and Cheese UMA](https://chipsandcheese.com/p/evaluating-uniform-memory-access?open=false)
- The Turin IOD has 16 GMI ports. 16-CCD parts (9755, 128c) are GMI-Narrow. AMD's per-SKU link-mode documentation is incomplete [UNCONF aggregator]. — [vectree.io](https://vectree.io/c/epyc-turin-gmi-wide-skus)
- CCD counts by SKU:
  - EPYC: 9355P = 8 CCDs [3P, C&C]. 9575F = GMI-Wide [3P]; its CCD count is not stated in fetched sources.
  - EPYC 9555P/9655P/9755: CCD counts are not confirmed by any fetched source [UNCONF]. Zen 5 CCDs have 8 cores, so the minimum is 64c → ≥8, 96c → ≥12, 128c → 16.
  - Threadripper PRO: 9995WX 12+1, 9985WX 8+1, 9975WX 4+1, 9965WX 4+1, 9955WX 2+1, 9945WX 2+1 (CCDs + IOD). — [ServeTheHome](https://www.servethehome.com/amd-reveals-ryzen-threadripper-9000-family-big-zen-5-chips-for-hedt-and-workstations/)
- Threadripper PRO measured bandwidth:
  - 9995WX, 12 CCD, DDR5-6400 8ch: MLC 322 GB/s all-reads. — [Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685)
  - 7975WX (Zen 4, 4 CCD) at 6400: MLC all-reads only 216.6 GB/s, but 2:1 R:W 313 GB/s. Writes travel a separate path, so pure reads are CCD-link-limited. Wendell's conclusion is that "probably 48 or more cores are needed". — [Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685)
  - PassMark "Memory Threaded" (a different metric, single baselines) [3P/UNCONF]: 9955WX about 115 GB/s, 9965WX about 272, 9975WX about 272, 9985WX about 367 GB/s. — [r/LocalLLaMA PSA](https://www.reddit.com/r/LocalLLaMA/comments/1mcrx23/psa_the_new_threadripper_pros_9000_wx_are_still/)

### Inferences
- [EST] For pure-read decode traffic, a 32-core 9355P (8 GMI-Wide CCDs × about 100 GB/s ≈ 800 GB/s of fabric capacity) is not CCD-limited against 614 GB/s of DRAM. The 479 GB/s measurement at 5200 shows this directly. Whether 32 cores can **compute** fast enough is a separate question (Q5).
- [EST] The 9975WX/9965WX (4 CCDs) read about 200–270 GB/s. That is about 35–55% below a 12ch Turin, not 30%. Avoid them for RAM-resident experts. The 9985WX or 9995WX is the minimum Threadripper choice.

### Gaps
- No primary AMD table of CCD count and GMI mode for the 9555P, 9655P and 9755. Not verified whether the 9555P is 8 CCD Wide or another layout.
- No public MLC result found for 9985WX or 9975WX at DDR5-6400 with full methodology. PassMark is not equivalent to MLC.

---

## Q3. Verify Boston 9575F 383.7 → 560.0 GB/s; is extrapolation to 96 GB DIMMs, other CPUs, and decode speed valid?

### Takeaway
**Verified exactly.** The figures are Intel MLC "Peak Read Bandwidth" on an EPYC 9575F with DDR5-6400 32 GB RDIMMs: 383.7 GB/s with 8 DIMMs and 560.0 GB/s with 12 DIMMs (+45.9%), in a Supermicro AS-2126HS-TN. The numbers carry over to 96 GB 2R DIMMs within a few percent, and to other ≥8-CCD GMI-Wide or ≥12-CCD Turin parts. They do **not** carry over to low-CCD Threadripper or GMI-Narrow parts, to boards running 6000, or one-to-one to LLM decode tok/s.

### Cited Findings
- Boston table (9575F, 8×32 GB vs 12×32 GB DDR5-6400) [3P]:

  | Metric | 8 DIMMs | 12 DIMMs | Change |
  |---|---|---|---|
  | Idle latency | 112.8 ns | 113.4 ns | |
  | Peak read | 383.7 GB/s | 560.0 GB/s | +45.9% |
  | 1:1 R:W | 316.5 GB/s | 472.5 GB/s | +49.3% |
  | Triad-like | 331.7 GB/s | 500.1 GB/s | +50.8% |

  The test used one CPU in a 2-socket-capable 2U server with Ubuntu 24.04. The DIMM part number and rank were not stated. — [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)
- In the same article, CPU-bound benchmarks changed by less than 1% (kernel compile, C-Ray, OpenSSL), and 7-Zip decompression went −9.6%. Boston: "fully populating all twelve memory channels... does not automatically improve application performance." It also ran OpenFOAM (a bandwidth-bound workload). — [Boston](https://boston.co.uk/content-hub/amd-epyc-and-intel-xeon-memory-bandwidth/)
- DIMM-type effects: 2-rank DIMMs ≥ 1-rank DIMMs by 5–9% on Turin (Fujitsu). 96 GB 2Rx4 = 0.98 of 64 GB 2Rx4 on Xeon 6700P. Kingston's 96 GB DDR5-6400 RDIMMs for the H13SSL-NT are **2Rx4, 24 Gbit**. — [Fujitsu Turin](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf); [Fujitsu GNR-SP](https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-graniterapids-memory-performance-ww-en.pdf); [Kingston H13SSL-NT](https://www.kingston.com/en/memory/search/model/106648/supermicro-h13ssl-nt-motherboard)

### Inferences
- [EST] **96 GB DIMMs:** expect 0.97–1.02× of Boston's numbers, about 545–570 GB/s MLC peak, provided the board actually trains at 6400. If the 32 GB modules Boston used were 1R, 2R 96 GB modules could even measure slightly higher.
- [EST] **Other CPUs:** carry over to the 9355P, 9555P, 9655P and 9755 if they run at 6400 (the 9355P result at 5200 shows the fabric is sufficient). Do not carry over to Threadripper PRO (8ch, 322 GB/s measured on 9995WX) or to H13SSL Rev 2.00 (6000 MT/s cap → about 525 GB/s [EST]).
- [EST] **LLM decode:** the +46% in bandwidth is an upper bound for the CPU-expert part of each token. In hybrid inference the per-token time is T = T_gpu (attention, dense and shared layers, GPU-resident experts) + T_cpu_experts + sync. Only T_cpu_experts scales with DRAM bandwidth. With 2–4 Max-Q GPUs holding a significant share of experts, a +46% bandwidth gain might yield roughly +20–40% decode tok/s. This is an assumption, not measured.

### Gaps
- Boston did not run an LLM benchmark, and the DIMM model and rank were not disclosed.

---

## Q4. Verify "DDR5-6000 × 12ch ≈ 576 GB/s" and "8-channel 9985WX is ~30% slower for RAM-resident models"

### Takeaway
"576 GB/s" is correct as a **theoretical peak** only. Measured values are about 348 GB/s (STREAM Triad) to about 525 GB/s (MLC read, extrapolated). "~30% slower" is right in theory against 12ch-6000 (−28.9%) and understated against 12ch-6400 (−33.3% theory, −42% measured MLC 322 vs 560). How much of that shows up in tok/s depends on the GPU share.

### Cited Findings
- 12 × 6000 × 8 B = 576.0 GB/s [THEO]. The vectree aggregator states the same. — [vectree.io](https://vectree.io/c/epyc-turin-gmi-wide-skus)
- Counterexample to "≈576": H13SSL-N + EPYC 9655 at 12ch DDR5-6000 measured STREAM Triad 348.3 GB/s (60%) [3P]. — [Phoronix forum](https://www.phoronix.com/forums/forum/hardware/processors-memory/1507066-8-vs-12-channel-ddr5-6000-memory-performance-with-amd-5th-gen-epyc)
- 9985WX: 8ch DDR5-6400 gives 409.6 GB/s [THEO, TechPowerUp lists 409.6 for TR PRO 9975WX]. Measured PassMark about 367 GB/s [3P/UNCONF]. 9995WX MLC 322 GB/s [3P]. — [TechPowerUp](https://www.techpowerup.com/cpu-specs/ryzen-threadripper-pro-9975wx.c4165); [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1mcrx23/psa_the_new_threadripper_pros_9000_wx_are_still/); [Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685)
- Ratios [THEO]: 409.6 / 576 = 0.711 (−28.9%); 409.6 / 614.4 = 0.667 (−33.3%). Ratio [3P, different systems]: 322 / 560 = 0.575 (−42.5%).
- The 9985WX advantage is high clocks (5.4 GHz boost, 3.2 GHz base, 64 cores). TR also overclocks memory, which is supported on retail WRX90 but not OEM. — [AMD blog](https://www.amd.com/en/blogs/2025/amd-introduces-new-zen-5-based-ryzen-threadripper-pro.html)

### Inferences
- [EST] The claim holds as "≥30% lower DRAM bandwidth" when comparing against an EPYC at 6000. Against a validated 12ch-6400 EPYC the gap is 33% (theory) to about 40% (measured, cross-system). For RAM-resident decode the tok/s penalty is smaller than the bandwidth gap whenever GPUs carry part of the per-token time (Q3 model).
- Counter-conditions where the TR gap shrinks: H13SSL Rev 2.00 limited to 6000 (gap −29% theory); TR with overclocked DDR5-7200+ (r/LocalLLaMA notes the 64c/96c TR "lose to EPYCs since those have 12 channels (unless you use 7200 MT/s memory)") [UNCONF]; and workloads where prefill and compute dominate.

### Gaps
- No measured LLM tok/s on 9985WX vs 12ch EPYC with the same GPU and model.

---

## Q5. CPU-side MoE expert compute: published tok/s and what limits it (bandwidth, cores, clock, AMX); does the 9575F's clock help?

### Takeaway
Decode with experts in RAM is predominantly **memory-bandwidth-bound**. Thread scaling flattens at about 13–16 threads per 12ch socket in llama.cpp. Prefill is **compute-bound**, which is where Intel AMX (KTransformers) and many fast AVX-512 cores matter. No published 9575F-vs-9555P LLM comparison exists. Expect a small decode difference and a modest prefill gain from the 9575F's +7% all-core clock (4.5 vs 4.2 GHz).

### Cited Findings
**Published throughput (all different configs) [3P]**
- DeepSeek-V4.1-Flash (763B MoE), 1× RTX PRO 6000 (Server Edition) + **EPYC 9575F**, custom engine with about 9/10 expert picks served from GPU: **63.11 tok/s** single user; 4 users 127.6 tok/s aggregate (2026-10-20). The same engine also ran on EPYC 9655 and 9355P. This is a project README, not independent [UNCONF]. — [inferencekey/deepseek-one-gpu](https://github.com/inferencekey/deepseek-one-gpu)
- DeepSeek-V4.1-Flash, upstream llama.cpp, **1× RTX PRO 6000 Max-Q** + Xeon w5-3525 (16c, 8ch) + 256 GB DDR5:
  - All experts on CPU: 18.5 tok/s (IQ2_XXS, 16 threads); 24 or 32 threads gave only 15.3.
  - Experts of layers 0–27 on GPU: 39–40 tok/s.
  - Q4_K_XL, all experts in RAM: 30 threads 23.4 vs 16 threads 19.6 tok/s.
  - `-ub 2048` gives 2.5–3.2× prefill.
  — [HumanjavaEnterprises RECIPE](https://raw.githubusercontent.com/HumanjavaEnterprises/deepseek-v41-upstream/main/RECIPE.md)
- 2× EPYC **9355** with 24×48 GB DDR5-6400 (1,228 GB/s theoretical), hybrid design: DeepSeek-R1 FP8 **21.5 tok/s**, Kimi-K2 FP8 **22.4 tok/s** single stream, about 20 tok/s at 32K. KTransformers dropped from 22.7 to 13.6 tok/s per request at batch 2. — [arXiv 2606.10493](https://arxiv.org/html/2606.10493v1)
- Kimi-K2.5 CPU-only on EPYC **9175F** (16c, 16 CCDs, 12ch): Q4_K_S decode 12.94 tok/s at 16 threads and 11.67 at 13 threads ("bandwidth saturation onset" at 14). Q4_K_M at 32K ctx: 2.44 tok/s. — [loFT LLC](https://loftllc.dev/en/docs/tech/llm-research/epyc-9175f-l3-cache-moe-hypothesis); [loFT LLC long ctx](https://loftllc.dev/en/docs/tech/llm-research/kimi-k2-5-1t-cpu-inference-and-long-context)
- DeepSeek-R1-671B on EPYC 9374F (Zen 4, 32c, 12ch DDR5-4800) [UNCONF, aggregator]:
  - mainline llama.cpp + 4090: 9.4 tok/s
  - ik_llama.cpp IQ4_XS + 4090: 15.8 tok/s
  - KTransformers 0.2.4 + 5090: 17.4 tok/s
  — [tinker-ai](https://tinker-ai.com/guides/epyc-ddr5-hybrid-cpu-gpu-ktransformers-ik-llama-cpp-deepseek-r1-671b-qwen3-235b-benchmark/)
- Xeon 6 (2 sockets), SGLang CPU-only, DeepSeek-R1 INT8: TPOT 67.99 ms (about 14.7 tok/s) vs llama.cpp 172 ms. Intel reports "85% memory bandwidth efficiency for INT8 MoE, or 1.45 TB/s effective" on MRDIMM (2S). — [LMSYS 2025-07](https://www.lmsys.org/blog/2025-07-14-intel-xeon-optimization)
- KTransformers paper: AMX reaches 5.4 TFLOPS vs 1.8 TFLOPS for AVX-512 in high-arithmetic-intensity (prefill) MoE kernels. Decode for DeepSeek-V3 was "limited to 5.87 tokens per second" before Expert Deferral. — [KTransformers SOSP'25](https://dl.acm.org/doi/pdf/10.1145/3731569.3764843)
- AMD positions the EPYC 9005 plus KTransformers for 671B+ CPU expert offload. KT claims day-0 support for DeepSeek-V4-Flash, Kimi-K2.5 and others (AMD vendor doc, 2026-07). — [AMD heterogeneous inference PDF](https://docs.amd.com/api/khub/documents/Yj_89l4QRPN9Oq91d2a5tQ/content)
- KTransformers wheel CUDA support listed compute capability 8.0–9.0 as of Nov 2026. The RTX PRO 6000 (sm_120) is not named, so a custom build and test is needed [UNCONF, blog]. — [eurokommerz](http://eurokommerz.at/blog/moe-expert-offload-ktransformers-kimi)
- For reference, the fully GPU-resident case: Kimi-K2.5 INT4 on 8× RTX PRO 6000 (2× EPYC 9575F host) reaches 90 tok/s single batch. "4 GPUs will OOM." — [local-inference-lab rtx6kpro](https://github.com/local-inference-lab/rtx6kpro/blob/master/models/kimi-k25.md)
- Clock specs [MFR]:
  - 9575F: 3.3 base / 4.5 all-core / 5.0 max, 400 W
  - 9555P: 3.2 / 4.2 / 4.4, 360 W
  - 9355P: 3.55 / 4.2 / 4.4, 280 W
  — [AMD 9575F](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9575f.html); [AMD 9555P](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9555p.html); [AMD 9355P](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9355p.html)

### Inferences
- [EST] Decode in llama.cpp-family engines saturates 12ch DDR5 with about 16–32 threads. A 32-core 9355P is therefore probably sufficient for decode. The 64-core parts help prefill (CPU-side expert GEMMs at larger batch) and concurrent requests.
- [EST] 9575F vs 9555P: +7% all-core and +14% max boost. Expect about 0–5% on decode (bandwidth-bound) and up to about 5–10% on CPU-side prefill. In US 1kU pricing the 9575F costs +$3,108. **In Japan the PG Direct price gap is only ¥33,000** (¥1,333,200 vs ¥1,300,200), so the 9575F is cheap insurance there. Its 400 W TDP (vs 360 W) adds cooling load.
- Zen 5 has no AMX. Intel Xeon 6 is better for AMX-based KTransformers prefill, but the 6700P has only 8 channels (409.6 GB/s theoretical). A 6900P (12ch, MRDIMM) needs a much costlier board, and the 6980P RCP is $13,955.

### Gaps
- No public benchmark directly compares the 9575F, 9555P and 9355P on the same LLM.
- No published Kimi K3.x or "2.8T" hybrid results found. DeepSeek V4 (non-Flash) hybrid data is sparse.

---

## Q6. Supermicro H13SSL-NT: Rev 2.00 vs 2.01+, 96 GB 6400 parts, slot layout

### Takeaway
Rev 2.00 runs EPYC 9005 at **DDR5-6000**. **Rev 2.01 or later + BIOS ≥ v3.4 + a DIMM on the Supermicro tested list + a manual BIOS "Memory Target Speed = 6400"** are all required for 6400. Slots: PCIe 5.0 x16 at positions 1/3/5 and x8 at positions 2/4, plus 2× M.2 Gen5 x4. Only 12 DIMM slots at 1DPC (max 3 TB per the product page; 4.5 TB with 384 GB DIMMs per the manual).

### Cited Findings
- FAQ 43110: DDR5-6400 is supported on H13SSL-N/NT "with BIOS v3.4 or later", "motherboard revision is 2.01 or above", the DIMM "MUST be on the tested list", and the target speed must be set to 6400 in BIOS (otherwise it stays at 6000). — [Supermicro FAQ 43110](https://www.supermicro.com/en/support/faqs/faq.php?faq=43110)
- Manual MNL-2545 (2025-08):
  - 9005 support needs Rev ≥ 2.00.
  - Speed limits: 6000 MT/s on Rev 2.00, 6400 MT/s on Rev 2.01 or later (both 1DPC).
  - Its frequency table shows 6400-grade DIMMs run 6400 on Rev 2.01 and 6000 on Rev 2.00, for 1R/2R RDIMM and 2S2R/2S4R 3DS.
  - Supermicro's note: "performance may vary depending on the memory DIMM model. Please use Supermicro validated memory."
  
  — [MNL-2545](https://www.supermicro.com/manuals/motherboard/H13/MNL-2545.pdf)
- Expansion: J1 Slot1 PCIe 5.0 x16, J2 Slot2 x8, J3 Slot3 x16, J4 Slot4 x8, J5 Slot5 x16. Two M.2 PCIe 5.0 x4. 2× 10GBase-T (Broadcom BCM57416) on the -NT. — [MNL-2545](https://www.supermicro.com/manuals/motherboard/H13/MNL-2545.pdf); [Supermicro H13SSL-NT](https://www.supermicro.com/en/products/motherboard/H13SSL-NT)
- Product page DIMM sizes: RDIMM 16–256 GB including 96 GB; "Up to 3TB 6400MT/s ... MB R2.01". The latest BIOS bundle is 4.0 (BMC 01.09.08). — [Supermicro H13SSL-NT](https://www.supermicro.com/en/products/motherboard/H13SSL-NT); [BIOS download](https://www.supermicro.com/en/support/resources/downloadcenter/firmware/MBD-H13SSL-NT/BIOS)
- 96 GB DDR5-6400 candidates (Kingston's own compatibility configurator, **not** Supermicro's tested list): **KSM64R52BD4-96HM** (Hynix M-die, 2Rx4, 24 Gbit) and **KSM64R52BD4-96MC** (Micron C-die, 2Rx4, 24 Gbit). Kingston notes that "only AMD EPYC 9005 series processors can use memory modules built with 32Gb density DRAM". — [Kingston H13SSL-NT](https://www.kingston.com/en/memory/search/model/106648/supermicro-h13ssl-nt-motherboard)
- A Japanese retailer listing "H13SSL-NT Rev2.x" shows the spec "DDR5-4800～6000", so the revision (2.00 vs 2.01) is not guaranteed at ¥271,920. — [PG Direct](https://www.pg-direct.jp/view/item/000000007914)

### Inferences
- [EST] With 2-slot Max-Q cards, the x16 slots 1/3/5 can take **up to 3 GPUs** at full x16. A 4th GPU would need an x8 slot (slot 2 or 4, likely physically blocked by the adjacent dual-slot card) or a riser/MCIO solution. A 4-GPU build at x16 each needs a different board: an EEB/SP5 board with 4+ x16 slots or MCIO, or a WRX90 board.
- [EST] Before ordering, confirm with the seller that the board is **Rev 2.01+**, flash BIOS ≥ 3.4 (current 4.0), and pick DIMMs from Supermicro's tested list for 9005 at 6400.

### Gaps
- I could not open Supermicro's "Tested Memory List" (dynamic page), so no Supermicro-validated 96 GB DDR5-6400 part numbers are confirmed here. Supermicro FAQ 41217 (how to identify the board revision) was not opened.

---

## Q7. Newer platforms by Dec 2026 (Venice / Diamond Rapids)

### Takeaway
**AMD EPYC 9006 "Venice" SP7 began shipping on 2026-11-10.** It has 16 channels of DDR5-8000 RDIMM at 1DPC (1,024 GB/s [MFR/THEO]), MRDIMM-12800 (1,638 GB/s), and PCIe 6.0 x96 in 1P. Retail single-socket boards exist (ASRock Rack VENICED16-2L+) but were backordered, and Japanese retail availability is unconfirmed. Intel Diamond Rapids is not launched (expected 2027). Venice SP8 (8ch, 2DPC) is due 1H 2027.

### Cited Findings
- AMD: "EPYC 9006 SP7-based platforms are now shipping from leading OEM/ODM partners" (2026-11-10). AMD markets 1.6 TB/s with MRDIMM-12800 and up to 5.3 GHz on 96 cores. — [AMD blog](https://www.amd.com/en/blogs/2026/amd-epyc-9006-sp7-based-platforms-are-now-shipping.html)
- SP7 architecture [MFR]:
  - Up to 8 CCDs (Zen 6 12c/CCD, Zen 6c 32c/CCD), 2 IODs
  - 16 channels, 1DPC only, DDR5-8000 ("certain 12800 MT/s DIMM configurations to be supported")
  - Max 8 TB; PCIe Gen6 x96
  
  The memory guide says RDIMM 16–256 GB, default NPS2, recommends 16 symmetric channels, and allows 1/2/4/8/12/16 channels populated. — [AMD 9006 Architecture Overview](https://docs.amd.com/api/khub/documents/erxSLln6OQx26yZNNjGVzw/content); [AMD 9006 Memory Population](https://docs.amd.com/api/khub/documents/UzlNKbfeYT45emOok~0Mkw/content)
- PC Watch: SP7 max capacity is 2 TB per socket with 128 GB RDIMMs (1DPC). SP8 shipping is 1H/2027; Venice-X is 2H/2027. — [PC Watch 2026-11-11](https://pc.watch.impress.co.jp/docs/news/2155092.html)
- SP7 SKUs relevant here [MFR via StorageReview, 1kU]:
  - 9586F: 64c, 3.75/5.0 GHz, 384 MB, 500 W, $9,701
  - 9556: 64c, 2.75/4.3, 300 W, $8,008
  - 9656: 96c, 400 W, $9,713
  - 9686F: 96c, $11,434. AMD's page shows a 5.3 GHz boost and 600 W default; StorageReview listed 5.0 GHz and 500 W. This conflicts, and AMD says HF clocks were raised to 5.3 GHz at launch.
  - 9G76: 96c, $11,622. AMD's page says socket count "1P"; StorageReview says 1P/2P (conflict).
  
  — [StorageReview](https://www.storagereview.com/news/amd-posts-the-full-epyc-9006-sku-list-31-venice-parts-from-700-to-14904-across-sp7-and-sp8); [AMD 9686F](https://www.amd.com/en/products/processors/server/epyc/9006-series/amd-epyc-9686f.html); [AMD 9G76](https://www.amd.com/en/products/processors/server/epyc/9006-series/amd-epyc-9g76.html)
- Boards: ASRock Rack VENICED16-2L+ is EEB, 1× SP7, 16 DIMM (1DPC), 12× MCIO PCIe 6.0 x8 (no standard x16 slots, so risers or cables are needed for GPUs). Listed at $1,414 CAD, backordered. Supermicro H15 is shipping, largely as complete systems. — [ASRock Rack](https://www.asrockrack.com/general/productdetail.asp?Model=VENICED16-2L%2B); [DirectDial](https://www.directdial.com/ca/item/asrock-mb-veniced16-2l-soc-epyc9006-socket-sp7-max512gb-ddr5-eeb-brown-box/veniced16-2l-); [Supermicro H15 brochure](https://www.supermicro.com/manuals/brochure/Brochure_H15_Servers.pdf)
- Intel Diamond Rapids was shown only at partner booths at SC26 and is "set to launch next year". — [Tom's Hardware 2026-11-19](https://www.tomshardware.com/pc-components/cpus/intel-diamond-rapids-shows-signs-of-life-in-sc26-demo-running-live-server-next-gen-xeon-7-cpu-breaks-cover-at-partner-booths-no-showcase-from-intel)

### Inferences
- [EST] Venice SP7 at 16 × DDR5-8000 has 1,024 GB/s theoretical, 1.67× a 12ch-6400 Turin. If measured efficiency is similar (about 90% MLC), that is about 900+ GB/s [EST, unmeasured]. Capacity, however, is 16 × 96 GB = 1.5 TB or 16 × 128 GB = 2 TB.
- [EST] For a **~2.8T-param model at about 4.5 bits/weight ≈ 1.6 TB** (rough estimate; real quant sizes vary), SP5 1DPC with 12 × 96 GB = 1,152 GB is **insufficient** even with 2–4 × 96 GB of VRAM. 12 × 128 GB = 1,536 GB is borderline. That leaves three routes: 2DPC (which drops speed, and the H13SSL is 1DPC only), 3DS 256 GB DIMMs (5600, very expensive), or Venice 16 × 128 GB. Capacity, not bandwidth, may decide the platform. This needs confirming against the real model file size.
- Venice is a very new platform in a 1-user workstation: drivers and BIOS are immature, boards are cable/MCIO-only, and pricing is high. Treat it as an option to price-check in Japan, not a default.

### Gaps
- No measured Venice memory bandwidth or LLM numbers found. No Japanese retail price for Venice CPUs or boards found. Availability of DDR5-8000 RDIMMs (a 96 GB DDR5-8000 Samsung module appears used on eBay via sharpest.ai) is unclear.

---

## Q8. TDP, power, prices (US list and Japanese retail)

### Takeaway
In Japan (PG Direct, 2026-12-21, tax-included): 9355P ¥792,000; 9555P ¥1,300,200; 9575F ¥1,333,200; 9655P ¥1,226,500. Threadripper PRO 9985WX costs about ¥1.64 M (Rakuten). DRAM is now the dominant cost: a 96 GB DDR5-6400 RDIMM is about $3,800 retail in the US, so 12 modules come to about $45k.

### Cited Findings
**AMD current 1kU [MFR, amd.com product pages]**

| CPU | 1kU price | TDP |
|---|---|---|
| 9355P | $2,598 | 280 W (cTDP 240–300) |
| 9455P | $4,366 | 300 W |
| 9555P | $6,130 | 360 W (320–400) |
| 9575F | $9,238 | 400 W (320–400) |
| 9655P | $7,958 | 400 W |
| 9755 | $10,931 | 500 W |

Launch prices (Oct 2024) were higher, e.g. 9575F $11,791, 9355P $2,998. — [AMD 9575F](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9575f.html); [AMD 9555P](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9555p.html); [AMD 9655P](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9655p.html); [AMD 9755](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9755.html); [AMD 9455P](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9455p.html); [AMD launch PR](https://ir.amd.com/news-events/press-releases/detail/1219/amd-launches-5th-gen-amd-epyc-cpus-maintaining-leadership-performance-and-features-for-the-modern-data-center)

**Threadripper PRO SEP [MFR]** (all 350 W TDP): 9995WX $11,699; 9985WX $7,999; 9975WX $4,099; 9965WX $2,899; 9955WX $1,649. — [AMD blog](https://www.amd.com/en/blogs/2025/amd-introduces-new-zen-5-based-ryzen-threadripper-pro.html)

**Intel Xeon 6980P [MFR]**: RCP $13,955 per ARK; the Intel deck lists $12,460 (conflict, possibly a price change). — [Intel ARK](https://www.intel.com/content/www/us/en/products/sku/240777/intel-xeon-6980p-processor-504m-cache-2-00-ghz/specifications.html); [Intel deck](https://cdrdv2-public.intel.com/834093/Intel%20Xeon%206%20Product%20Deck_final_101226.pdf)

**Japan retail (tax-included)**
- PG Direct, 2026-12-21 (order-in): 9655P ¥1,226,500; 9655 ¥1,292,500; 9575F ¥1,333,200; 9555P ¥1,300,200; 9555 ¥1,233,100; 9365 ¥843,700; 9355P ¥792,000. — [PG Direct EPYC list](https://www.pg-direct.jp/view/category/ct232)
- Kakaku.com 9575F minimum: ¥1,356,000 (e-tokka). — [kakaku.com](https://kakaku.com/item/K0001677866)
- Threadripper PRO 9985WX: ¥1,641,045 (Rakuten ECJOY, 2026-12-18). — [2tom.jp aggregator](https://2tom.jp/2/p/d?c=1896&p=3221911)
- Threadripper PRO 9995WX: ¥2,382,000 (ARK page dated 2025-07, may be stale). — [ARK](https://www.ark-pc.co.jp/i/10240278)
- Dell JP 9655P option: ¥2,698,773 (OEM part, not comparable). — [Dell JP](https://www.dell.com/ja-jp/shop/amd-epyc-9655p-260ghz-96-%E3%82%B3%E3%82%A2%E3%83%97%E3%83%AD%E3%82%BB%E3%83%83%E3%82%B5%E3%83%BC-96c-192t-384m-%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5-400w-ddr5-6400/apd/338-cthp/%E3%83%97%E3%83%AD%E3%82%BB%E3%83%83%E3%82%B5%E3%83%BC)
- H13SSL-NT Rev2.x: ¥271,920 (PG Direct). — [PG Direct](https://www.pg-direct.jp/view/item/000000007914)

**DRAM (US)**
- 96 GB DDR5-6400 RDIMM: NEMIX list $3,799.99 ($39.58/GB) on 2026-11-30. Same price on Amazon on 2026-12-21 (MTC40F204WS1RC64BC1R). — [NEMIX](https://nemixram.com/blogs/news/ddr5-rdimm-price-per-gb); [datacenterdisk](https://datacenterdisk.com/drives/nemix-96gb-ddr5-6400-llv4)
- Contract quote 96 GB DDR5 RDIMM $3,025 (CFM, Nov 2026, up 14% in Q4) [aggregator]. — [marketpulsescope](https://marketpulsescope.com/news/ddr5-rdimm-96gb-contract-price-climbs-14-2026-11-29)
- eBay new from $2,905, used from $2,099 (2026-12-16) [aggregator]. — [sharpest.ai](https://sharpest.ai/ram/ddr5-96gb-rdimm)
- Micron 64 GB DDR5-6400 was about $350 in early 2025 (Phoronix). Prices have risen roughly 8× since then. — [Phoronix](https://www.phoronix.com/review/ddr5-6400-mrdimm-8800)

**Power [3P]**
- 9575F: average 313 W, peak 403 W across about 140 benchmarks (Phoronix, 2P platform, CPU power). — [Phoronix](https://www.phoronix.com/review/amd-epyc-9965-9755-benchmarks/14)
- Threadripper PRO 9995WX: average 297 W, peak 374 W (Phoronix, TRX50). — [Phoronix](https://www.phoronix.com/review/amd-threadripper-9995wx-trx50/6)
- Lenovo SR665 V3, 2× 9575F, whole server: idle 131 W, max 919–1,146 W (SPEC power fields; not comparable to a 1P workstation). — [SPEC CPU2017](https://spec.org/cpu2017/results/res2024q4/cpu2017-20240924-44930.html); [SPEC CPU2026](https://www.spec.org/cpu2026/results/res2026q2/cpu2026-20260210-00177.html)

### Inferences
- [EST] For a Japanese buyer the 9575F costs only about 2.5% more than the 9555P (¥33,000). The 9355P saves about ¥540,000 vs either, with similar decode bandwidth (Q2) but half the cores for prefill.
- [EST] The memory bill dominates: 12 × 96 GB at about $3,800 ≈ $45.6k (US list), versus a $2.6k–9.2k CPU. In yen this likely exceeds ¥6 M (unverified Japanese DRAM pricing). This makes the DIMM-count decision (8 vs 12) and capacity sizing more important than the CPU SKU choice.

### Gaps
- No Japanese retail price for 96 GB DDR5-6400 RDIMM was found. Supermicro tested-list parts may cost more.
- No idle-power measurement for a 1P H13SSL + 9005 workstation was found.
- Threadripper 9975WX and 9995WX current Japanese prices are not verified for December 2026.
