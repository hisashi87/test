# Offload performance physics: single-request decode of Kimi K3.1 Pro E8 1.15bpw on 2 or 4 RTX PRO 6000 Max-Q (PCIe Gen5, no NVLink), as of 2026-12-22

Labels used on every number: **[measured: hardware]**, **[spec]**, **[theoretical]** (arithmetic from spec or config), **[estimate]** (my model, with stated assumptions). GB = 10^9 B, GiB = 2^30 B. "Per GPU" and "aggregate" are kept separate. "Step" = one target-model verify forward pass. `a` = accepted (committed) tokens per verify step, including the bonus token. Target: 50 tok/s ⇔ **T_step ≤ 20 ms × a**.

Sources I could not open or did not find: no Kimi K3.1 E8 *TP2* package or measurement exists on the distributor page (only TP5 pure-VRAM and TP4 offload); no published nvbandwidth `host_to_all` result for 4 GPUs on a Threadripper PRO 9965WX/WRX90E-SAGE SE; no CPU kernel for the E8 lattice format was found (the CPU path would need a different quant); NVIDIA RTX PRO 6000 Max-Q datasheet (VRAM bandwidth) was not fetched in this session; the Fiddler, HybriMoE, MoE-Lightning, Pre-gated MoE and AdapMoE papers were not opened directly (only referenced via SP-MoE / MoESD related-work sections).

## Q1. Two offload strategies and published decode tok/s on large MoE

### Takeaway
CPU-computes-experts systems (KTransformers, llama.cpp/ik_llama `-ot exps=CPU`, SGLang+kt-kernel) land at roughly 8–22 tok/s single-stream on 671B–1T models with one GPU, because decode is bounded by host-DRAM bandwidth; GPU-streaming/caching systems on Kimi K3.1 range from ~2–11 tok/s (1 GPU + NVMe/RAM) to 40–48 tok/s (the E8 TP4 package on 4 RTX PRO 6000) and ~56–69 tok/s (8× RTX PRO 6000 + dual-Genoa CPU tier). No published single-stream result for Kimi K3.1 on 2 or 4 Max-Q-only GPUs reaches 50 tok/s.

### Cited Findings
**(a) CPU computes RAM-resident experts**
- KTransformers DeepSeek-V3/R1 Q4_K_M, 14 GB VRAM + 382 GB DRAM: decode 8.73 tok/s (32 cores) → 11.26 (dual socket 2×32 cores) → 13.69 (6 experts instead of 8); llama.cpp 4.51 tok/s on same box [measured: 2× Xeon Gold 6454S, 8× DDR5-4800 per socket, 1× RTX 4090D] — [KTransformers DeepSeek tutorial](https://github.com/kvcache-ai/ktransformers/blob/main/doc/en/DeepseekR1_V3_tutorial.md)
- KTransformers Kimi K2 Q4_K_M: ~10 tok/s single socket + one consumer GPU, ~14 tok/s dual socket with NUMA optimizations, ~600 GB DRAM [measured, vendor doc; exact CPU not stated] — [KTransformers Kimi-K2 doc](https://github.com/kvcache-ai/ktransformers/blob/main/doc/en/Kimi-K2.md)
- KTransformers SOSP'25 paper: 1.25–4.09× decode speedup vs existing systems; without Expert Deferral, DeepSeek-V3 decode "remains limited to 5.87 tokens per second"; testbed GPUs on PCIe 4.0 (32 GB/s theoretical) [measured] — [KTransformers paper (ACM)](https://dl.acm.org/doi/pdf/10.1145/3731569.3764843)
- SGLang+KTransformers: Expert Deferral yields up to 1.45× decode throughput; NUMA-aware TP up to 63% decode gain on dual socket; 8× L20 vs 1× L20 at concurrency 1 only +26% [measured: dual Xeon 6454S, 8× L20] — [LMSYS blog](https://www.lmsys.org/blog/2025-10-22-KTransformers)
- DeepSeek-R1-671B: KTransformers 0.2.4 + RTX 5090 17.4 tok/s decode; ik_llama.cpp IQ4_XS + RTX 4090 15.8 tok/s; mainline llama.cpp Q4_K_M 9.4 tok/s [measured: EPYC 9374F 32C, 12× DDR5-4800, "~460 GB/s"] — [Tinker AI Lab](https://tinker-ai.com/guides/epyc-ddr5-hybrid-cpu-gpu-ktransformers-ik-llama-cpp-deepseek-r1-671b-qwen3-235b-benchmark/) (secondary blog; not independently reproduced)
- Kimi K2.5 via kvcache-ai SGLang + kt-kernel, TP2, `--kt-num-gpu-experts 64`, dynamic expert update: 22.14 tok/s single user (ITL 45.19 ms); ~13 tok/s for ik_llama.cpp per another user [measured: Xeon w7-3465X 28C AMX, 768 GB DDR5-5600, RTX PRO 6000] — [ktransformers issue #1816](https://github.com/kvcache-ai/ktransformers/issues/1816)
- Kimi K2.5 Q4_K_S, ik_llama.cpp `-ot exps=CPU`: ~10 tok/s at 16K ctx, 2.4 tok/s at 32K (Q4_K_M) [measured: EPYC 9175F 16C, 12× DDR5-6400 768 GB, 1× RTX PRO 6000 Max-Q] — [loFT LLC](https://loftllc.dev/en/docs/tech/llm-research/kimi-k2-5-1t-cpu-inference-and-long-context)
- Kimi K3 full precision via llama.cpp `--n-cpu-moe 93`: 0.23 tok/s decode (mmap from NVMe RAID; does not fit 512 GB) [measured: TR PRO 9965WX, 512 GB DDR5-6400, 2× RTX PRO 6000] — [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1v9cwfz/i_got_kimik3_running)

**(b) Weights streamed to GPU / GPU expert cache (Kimi K3/K3.1)**
- Kimi K3.1 Pro E8 1.15bpw TP4 offload (Flare, 64 GiB VRAM expert pool/GPU = 68.8% of experts hot, 372.27 GiB pinned RAM, DFlash2 5 drafts, widths 1/6, learned prefetch predictor): sustained decode C=1 **40.4 tok/s at ctx 0, 47.9 tok/s at ctx 32k**; cold prefill peak "95.4 GB/s PCIe Gen5 DMA" [measured: 4× RTX PRO 6000 = 2× Max-Q 300 W + 2× Workstation 450 W, +6000 MHz memory OC] — [E8 TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- Same weights TP5 pure-VRAM (no offload): C=1 decode 102.7 tok/s; **verify step 20.44 ms mean at C=1 (W=8), "97.8 tok/s at 2.0 accept"** [measured: 5× RTX PRO 6000, 3× Max-Q 300 W + 2× WS 450 W] — [E8 main README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/main/README.md)
- vLLM-Moet r18 Kimi K3.1 hybrid (EXL3 + MXFP4 hot experts, AVX-512 CPU tier for cold misses, PCIe Gen5 UVA split, DSpark k≤7): C=1 60.63 (code, MAL 3.05) / 61.39 (math, MAL 3.51) / 56.04 / 69.25 tok/s (verbatim, MAL 7.69); "RO=0 mandatory on Genoa xGMI" [measured: 8× RTX PRO 6000, dual-socket Zen4] — [vLLM-Moet doc](https://github.com/kacper-daftcode/vLLM-Moet/blob/main/docs/k31-hybrid-sm120.md)
- DGX Station Kimi K3.1 (vLLM, experts tiered GB300 HBM / RTX PRO 6000 / Grace LPDDR): median 29.9 tok/s C=1; DSpark: 1st draft accepted 64%, 2nd 37% → **2.07 tokens per step**; 5 draft tokens *slower* (18.3 tok/s); non-expert work alone 17.5 ms/token; an HBM recency (LRU) cache that a trace replay predicted would halve traffic was slower when served (26.9 vs 29.9) because "a copy has to finish before the arithmetic starts, while a direct read overlaps" [measured: GB300 + RTX PRO 6000 + 72-core Grace] — [dgx-station-recipes RESULTS](https://github.com/tomascupr/dgx-station-recipes/blob/main/kimi-k3.1-pro/RESULTS.md)
- Strata 3-tier (VRAM/pinned RAM/NVMe, ~1.92 bpw avg) Kimi K3.1 Coder: 10.8 tok/s, router-lookahead prefetch 97.9% hit rate [user report: 1× RTX PRO 6000, 176 GB RAM, Colab] — [llamaperf](https://llamaperf.com/model/kimi-k3-1)
- xtier Kimi K3.1 (78% experts NVMe-only): 3.73–4.35 tok/s plain; DFlash2 block width 5 on code accepts **4.2–4.7 tokens/step** but cold experts read per step rise from ~360–440 to ~1,960–2,160; 10.31 tok/s with lossy tail-skipping — [xtier report](https://github.com/a775828b-dot/xtier/blob/kimi-k31/docs/reports/2026-11-05-kimi-k31.md)
- Argodrive DS4 (NVMe streaming): ~2 tok/s chat, 3.79 tok/s with drafter (1 GPU), 5.55 tok/s (2 GPUs) [measured: RTX PRO 6000] — [Argonaut Labs](https://argonautlabs.ai/research/kimi-k31-single-gpu.html)

### Inferences
- [estimate] Effective DRAM utilisation of CPU-expert decode: DeepSeek-R1 Q4_K_M routed bytes/token ≈ 8 × 58 × 3×7168×2048 × ~4.85 bit/8 ≈ 12.4 GB; at 17.4 tok/s that is ≈ 216 GB/s, ~47% of the ~460 GB/s quoted for the EPYC 9374F box. So CPU paths reach roughly half of STREAM-class bandwidth in practice.
- [estimate] The publisher's 40.4 / 47.9 tok/s is on a *mixed* rig (two 450 W WS cards, memory OC). A Max-Q-only TP4 system cannot be assumed to match it; the slowest rank (Max-Q) gates each TP step anyway, so the gap is likely modest but unmeasured.
- [estimate] The only K3.1 results ≥ 50 tok/s C=1 use ≥ 5 GPUs with experts mostly resident (TP5 pure VRAM 102.7) or 8 GPUs + CPU tier (56–69). Nothing published shows ≥ 50 tok/s on 2 GPUs.

### Gaps
- No ktransformers/llama.cpp CPU-expert benchmark for Kimi K3/K3.1 on a 12-channel host with RTX PRO 6000 at a usable quant was found (only the 0.23 tok/s full-precision NVMe case).
- No CPU kernel for the E8 lattice codes exists in public engines → strategy (a) would need a different (larger) quant of the same model, e.g. native MXFP4 (17.55 MB/expert vs 4.74 MB).
- TP4 package's actual DFlash2 acceptance (a) and hit rate during the 40.4 tok/s run are not published.

## Q2. PCIe Gen5 x16 host→device bandwidth, 2 vs 4 GPUs, root complex, IOMMU / Relaxed Ordering

### Takeaway
Per GPU, pinned H2D on Gen5 x16 measures ~52–57 GB/s (≈83–90% of the 63 GB/s theoretical); two GPUs at once on a Threadripper PRO 9975WX each still get 57 GB/s (114 GB/s aggregate). The 4-GPU concurrent aggregate on WRX90 is **not** measured publicly; one WRX90 data point shows aggregate host-RAM DMA can be capped far below N×57 (114 GB/s for 8 GPUs; 73 GB/s when all hang off one root), so 4-GPU H2D aggregate must be measured on the target board before trusting 228 GB/s.

### Cited Findings
- Gen5 x16 theoretical ≈ 63.0 GB/s per direction (32 GT/s × 16 × 128b/130b) [theoretical]; RTX 5090 measured 52.5 GB/s H2D at ≥256 MB, only 18.3 GB/s at 1 MB transfers [measured] — [AI-fundamentals PCIe note](https://github.com/ForceInjection/AI-fundamentals/blob/main/02_gpu_programming/04_profiling/02_pcie_bandwidth_measurement.md)
- RTX PRO 6000 Blackwell pinned `bandwidthTest`: H2D 56 GB/s, D2H 57 GB/s [measured: Xeon Platinum 8468V host, VM] — [RiftStack](https://riftstack.ai/research/benchmarking-vcpu-numa-libvirt-settings)
- 2× RTX PRO 6000 Max-Q (250 W cap) on TR PRO 9975WX, 8× DDR5-4800: H2D pinned 57.02/57.03 GB/s; **both GPUs at once 57.03 each** (≈114 GB/s aggregate); pageable H2D 44.8 GB/s; peer copy 52.1 GB/s; 4 KiB peer latency 7.2 µs; eager 8 KiB NCCL all-reduce 8.9 µs; crude 16-thread host memcpy 205.7 GB/s [measured] — [PureTensor](https://www.puretensor.ai/blog/decode-does-not-see-the-platform-gen5-gen4-same-gpus)
- 2× RTX 5090: each card 57 GB/s to host, both together 112–113 GB/s [measured] — [lingbot 2×5090 notes](https://github.com/kaarelkaarelson/lingbot-world-v2-realtime/blob/main/docs/2X_RTX5090_LEARNINGS.md)
- WRX90 (TR PRO 7955WX, 8× RTX PRO 6000 behind c-payne switches): **aggregate 8-GPU host-RAM DMA H2D 114.1 GB/s with GPUs split over separate roots vs 73.1 GB/s on a shared root**; author attributes ~120 GB/s practical ceiling per IO-die quadrant link [measured; ceiling is the author's interpretation] — [rtx6kpro root topology](https://github.com/local-inference-lab/rtx6kpro/blob/master/hardware/wrx90-cpayne-8gpu-root-topology-comparison.md)
- When all GPUs copy from host at once, total is limited by the memory controllers in the NUMA node; per-GPU H2D dropped to ~25 GB/s (NPS0) and as low as 7 GB/s (NPS4) on a dual-socket EPYC Gen4 system [measured] — [ScienceDirect NUMA study](https://www.sciencedirect.com/science/article/pii/S0167819125000584)
- Counter-example: host_to_all across 8 accelerators summed 331.97 GB/s (41.5 GB/s each) on an Alibaba PPU server — [Aliyun sailbandwidth](https://help.aliyun.com/zh/document_detail/3031984.html); 8× Gen4 GPU sum 198.7 GB/s — [nvbandwidth issue #53](https://github.com/NVIDIA/nvbandwidth/issues/53). Aggregates can scale on server platforms, so the WRX90 ceiling is platform-specific.
- TR PRO 9000 CPU-side DRAM bandwidth is CCD-limited: 9965WX (24C, 4 CCD) ~272 GB/s, 9975WX ~272 GB/s, 9985WX (8 CCD) ~367 GB/s (PassMark memory-threaded) [measured, community compilation] — [r/LocalLLaMA PSA](https://www.reddit.com/r/LocalLLaMA/comments/1mcrx23/psa_the_new_threadripper_pros_9000_wx_are_still/); 9995WX MLC all-reads 322 GB/s at DDR5-6400 — [Level1Techs](https://forum.level1techs.com/t/when-is-8-memory-channels-not-8-memory-channels/239685); 8-channel DDR5-6400 = 409.6 GB/s [spec, 51.2 GB/s/module per Kingston](https://www.kingston.com/en/memory/server-memory/memory-population-rules-wrx90-trx50)
- IOMMU: NVIDIA's stack does not support PCIe P2P with IOMMU in translated mode; fixes are `iommu=pt`/off and ACS off — [ete.ua](https://ete.ua/en/p2p-iommu-acs-nccl-rtx-pro-6000-max-q) (summarising NCCL 2.32.3 troubleshooting)
- Relaxed Ordering / write collapse: TP4 Max-Q on TR 9970X, "peer writes collapse when every GPU writes to all peers: 1.9 GB/s per GPU all-to-all vs 52.7 GB/s for one pair"; pull (read) transports are fastest there [measured: 4× RTX PRO 6000 Max-Q, IOMMU passthrough, P2P override driver 615.78.08] — [Local Inference Lab collectives](https://docker.local-inference-lab.ai/bench/collectives/dqjTi9pl9s65). The E8 TP4 package requires `NVreg_EnablePCIERelaxedOrderingMode=1` — [E8 TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); vLLM-Moet says RO=0 is mandatory on dual-socket Genoa xGMI — [vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet/blob/main/docs/k31-hybrid-sm120.md).
- `RMPcieP2PType=1` raised P2P from 52.5 to 56.4 GB/s on 4× RTX PRO 6000 Server/EPYC 9335 — [vLLM RFC #56128](https://github.com/vllm-project/vllm/issues/56128)

### Inferences
- [estimate] Usable per-GPU H2D for planning: **52–57 GB/s sustained for large (≥16 MB) pinned chunks**; expert-sized DMA (4.74 MB per whole expert; ~1.2 MB per TP4 shard) will run lower unless batched — the 1 MB point above was only 18 GB/s. Per-expert-shard transfers must be coalesced or issued on many streams.
- [estimate] 2 GPUs: ~114 GB/s aggregate is measured on the same platform family (9975WX) → treat as reliable. 4 GPUs: plan with a range of ~95 (the publisher's observed prefill DMA peak — which was workload-, not link-limited) to ~228 GB/s (4×57); the WRX90 evidence (73–114 GB/s for 8 GPUs) means the upper end is unproven. Measure `nvbandwidth -t host_to_all_memcpy_ce` with 4 GPUs and hugepage-backed pinned buffers.
- [estimate] RAM→GPU DMA is serviced by the IO die from DRAM, not through CCD/GMI links, so the 272 GB/s CCD-limited CPU figure for 9965WX bounds strategy (a) (CPU compute) but does not directly bound strategy (b) — no source located confirms the DMA path ceiling on 9965WX; this is a gap.
- [estimate] RO matters for GPU↔GPU writes (all-reduce), not for host→GPU reads; do not reuse the 2.0→28.3 GB/s P2P figure as a RAM→GPU figure.

### Gaps
- No published 4-GPU concurrent H2D measurement on 9965WX + WRX90E-SAGE SE.
- No source on whether simultaneous P2P all-reduce traffic and H2D expert streaming contend on the same root ports / IO-die links on WRX90.

## Q3. Per-token bytes for Kimi K3.1 Pro E8 1.15bpw; re-check 3.20 GB (TP4) and 6.76 GB (TP2)

### Takeaway
Each routed expert is 33.03 M params → **4.74 MB (4.52 MiB) at 1.148 bpw**; a single token touches 16 × 92 = 1,472 routed experts = **6.98 GB**, and a 6-token verify touches up to ~40 GB (if routes of the 6 tokens were independent). The prior 3.20 GB (TP4) and 6.76 GB (TP2) per verify therefore imply byte-miss ratios of only ~8% and ~17% (hit ≈ 92% / 83%), and the required-bandwidth formula reproduces 80 / 169 GB/s at a = 2.

### Cited Findings
- Kimi K3 / K3.1: 2.8T total / 104B activated; 93 layers (69 KDA + 24 MLA/DSA), layer 1 dense; 896 routed experts, **16 active**, 2 shared; latent MoE width 3,584, expert hidden 3,072; hidden 7,168 — [Kimi K3 tech report](https://arxiv.org/html/2607.24653); [AMD K3.1 article](https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-k3-1-pro-on-amd-instinct-gpus.html)
- One expert = 3 × 3,584 × 3,072 = 33,030,144 params; 16 routed × 92 layers ≈ 48.6B active routed params (< half of 104B) — [iotdigitaltwinplm](https://iotdigitaltwinplm.com/kimi-k3-1-pro-open-weights-explained-mxfp4-architecture-benchmarks-2026/); native MXFP4 expert = 17,547,264 B; full checkpoint 1,561 GB — [working-set notes](https://github.com/T0mSIlver/working-set/blob/main/research/model_kimi_k31pro.md)
- E8: 82,432 routed experts, 2.7227T params, **1.1480 bpw effective, 363.88 GiB**; rates 80.42% @1.00 bpw, 5.31% @1.25, 14.27% @1.50; retained non-routed 106.88 GiB on disk (BF16/FP32), served as mixed NVFP4/MXFP8 — [E8 main README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/main/README.md)
- TP4 package: experts repacked to 372.27 GiB with 752/752/752/848 rank splits (89.93 ×3 + 102.48 GiB); fixed non-routed VRAM 15.67–15.68 GiB/GPU (62.7 GiB total); pool-vram 64G/GPU = 256 GiB = 68.8% of experts hot — [E8 TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)

### Inferences (worked)
- [theoretical] Bytes/expert = 363.88 GiB / 82,432 = 4.740 MB (= 33.03 M × 1.148 / 8). Per token routed: 1,472 × 4.740 MB = **6.98 GB (6.50 GiB)**. Native MXFP4 for comparison: 1,472 × 17.55 MB = **25.8 GB/token**.
- [theoretical] Unique experts per layer for W verified tokens under independent uniform routing: U(W) = 896·(1 − (1 − 16/896)^W) → U(6) = 91.8 (vs 96 max), U(8) = 120. Touched bytes per verify ≈ U(W) × 92 × 4.74 MB: W=1 6.98 GB, W=2 13.8, W=4 27.2, **W=6 40.0 GB**, W=8 52.5 GB. Real routing is correlated, so this is an upper-ish bound; xtier's measured cold reads grew ~4.5–5.5× from W=1 to W=5 — close to linear ([xtier](https://github.com/a775828b-dot/xtier/blob/kimi-k31/docs/reports/2026-11-05-kimi-k31.md)).
- [estimate] Re-check of prior numbers: 3.20 GB / 40.0 GB = **8.0% byte-miss (≈92% hit) for TP4** with 68.8% of experts resident; 6.76 GB / 40.0 GB = **16.9% miss (≈83% hit) for virtual TP2** with 48 GiB/GPU = 96 GiB = 25.8% of the 372.27 GiB pool (26.4% of 363.88 GiB). The TP2 hit rate at only ~26% residency requires strong popularity skew plus prediction; it is plausible but is the least certain input (old K3 proxy traces: 5 prompts, 962 positions, W=6).
- [theoretical] Formula check: B_req = M_verify × 50 / a. TP4: 3.20 × 50/2 = **80 GB/s aggregate** (20 GB/s per GPU at even split; rank 3 carries 848/3104 = 27.3% → 21.9 GB/s). TP2: 6.76 × 50/2 = **169 GB/s aggregate = 84.5 GB/s per GPU > 57 GB/s measured link** → infeasible at a=2 regardless of overlap. Table: a = 1.5/2/2.5/3/4 → TP4 107/80/64/53/40 GB/s; TP2 225/169/135/113/85 GB/s.
- [estimate] Without speculation, the TP4 miss traffic would be ≈ 6.98 GB × ~8% ≈ 0.56 GB/token → 28 GB/s at 50 tok/s; with W=6 verify at a=2 it is 1.6 GB per output token (~2.9× more), consistent with AcceptMoE's 2.7× (Q4).
- [estimate] TP sharding of experts means every rank fetches its shard of every missed expert (~1.1–1.3 MB per shard at TP4): transfers are many small DMAs, which is exactly the size regime where PCIe efficiency drops (Q2).

### Gaps
- Real Kimi K3.1 routing traces (popularity skew, cross-token correlation, learned predictor accuracy) are not public; the hit rates above are back-solved, not measured.
- Bytes for non-routed weights actually read per step under the mixed NVFP4/MXFP8 serving map were not published; 62.7 GiB fixed VRAM (TP4 total) is an upper bound that includes buffers.

## Q4. Speculative decoding / MTP / EAGLE for MoE: accepted tokens and expert-union growth

### Takeaway
For Kimi K3.1, measured acceptance is ~2.0–2.1 tokens/step on chat-like text (DSpark, DFlash2) and ~3–4.7 on code/math/verbatim; but in the low-batch offload regime the verify batch's expert union grows almost linearly with draft width, so speculation multiplies host→GPU bytes per output token by ~2.7–3× unless verification is expert-budgeted (MoE-Spec, AcceptMoE, EVICT).

### Cited Findings
- K3.1 DSpark on DGX Station: 64% / 37% acceptance of 1st/2nd draft → 2.07 tokens/step; best at 2 drafts, 5 drafts slower (18.3 vs 30 tok/s) — [dgx-station-recipes](https://github.com/tomascupr/dgx-station-recipes/blob/main/kimi-k3.1-pro/RESULTS.md)
- K3.1 E8 TP5 publisher quotes step tok/s "at 2.0 accept" — [E8 main README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/main/README.md); vLLM-Moet MAL 3.05 (code), 3.51 (math), 7.69 (verbatim) with k≤7 — [vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet/blob/main/docs/k31-hybrid-sm120.md); xtier DFlash2 block 5 code: 4.2–4.7/step — [xtier](https://github.com/a775828b-dot/xtier/blob/kimi-k31/docs/reports/2026-11-05-kimi-k31.md)
- MoESD (NeurIPS'25): SD benefit "diminish[es] in MoEs" at small batch because draft tokens in verification activate more experts; at moderate batch where all experts are already active, SD is favourable; expert prefetch/caching lose efficiency when nearly all experts are activated — [MoESD](https://proceedings.neurips.cc/paper_files/paper/2025/file/b637af7745d3ad4cb0b9cdaa056ab41e-Paper-Conference.pdf)
- MoE-Spec: a 127-token tree activates 54 of 64 experts/layer on OLMoE; top 32 of 64 experts capture 93% of routing mass; enforcing an expert budget at verify time keeps acceptance with fewer loaded experts — [MoE-Spec arXiv 2602.16052](https://arxiv.org/html/2602.16052)
- AcceptMoE under offloading: H2D per output token Vanilla AR 888 / 721 / 439 MiB vs Standard SD 2,394 / 2,025 / 1,243 MiB (≈2.7–2.8×), hit rate 81–83.5% → 73–74%; AcceptMoE cuts H2D 73.6–77.1% vs standard SD and gives 2.06× throughput under offloading — [AcceptMoE arXiv 2608.02989](https://arxiv.org/html/2608.02989)
- EVICT (EMNLP'26 Findings): verification cost regimes — expert-unsaturated (N_uniq ≈ K·t, cost ~linear in candidates), expert-saturated, compute-bound; truncating the draft tree cut active experts 32.5% and verify latency 26.6% vs EAGLE-3 — [EVICT](https://aclanthology.org/2026.findings-emnlp.380.pdf)
- SP-MoE: share of activated experts grows with draft tokens, aggravating CPU–GPU bandwidth contention; prefetch during drafting; MoE-Infinity-style over-prefetch hurts — [SP-MoE arXiv 2510.10302](https://arxiv.org/html/2510.10302)
- MoE-SpeQ: SD requires union of experts across k tokens; DeepSeek-V2-Lite cache hit: LRU 29–77%, speculative prefetch 96–99.9% per-step coverage — [MoE-SpeQ](https://arxiv.org/html/2511.14102v1)
- Cache/prefetch hit-rate references: ExpertFlow 91.96% vs LRU up to 61% lower — [ExpertFlow](https://arxiv.org/html/2410.17954v2); MoE-Infinity buffer hit rates 17–52% (Mixtral 17%) — [MoE-Infinity](https://arxiv.org/html/2401.14361v2); ProMoE 2.07× avg decode speedup via proactive prefetch — [ProMoE](https://arxiv.org/html/2410.22134)

### Inferences
- [estimate] For Kimi K3.1 (16 of 896 active, sparsity 56) at W=6 the union is far from saturation (≈92 of 896 per layer), i.e. EVICT's "expert-unsaturated, memory-bound" regime: verify bytes scale ~linearly with W, while acceptance saturates (≈2 for chat). Expected bytes per output token ≈ (U(W)/16)/a × single-token bytes → at W=6, a=2: 2.9× AR bytes.
- [estimate] Therefore W should be chosen per workload: for chat (a≈2) W=6 mostly buys transfer cost; for code (a≈3–4.7) it pays. Expert-budgeted verification (load only experts resident or top-mass) is the main lever to cut the 3.20/6.76 GB per verify without changing hardware — but it changes outputs slightly (AcceptMoE −0.27 pt accuracy).

### Gaps
- No published acceptance statistics for the E8 TP4 package's DFlash2 W=6 configuration.
- No measurement of Kimi K3.1 cross-token expert overlap (U(W) actual vs independent model).

## Q5. Tensor-parallel all-reduce latency over PCIe (2 vs 4 GPUs) and stragglers

### Takeaway
Small-message all-reduce on RTX PRO 6000 PCIe is ~6–12 µs (TP4, CUDA-graph, custom pull kernels) and 13–19 µs with NCCL; with ~2 all-reduces per layer × 93 layers this is ≈1–3 ms per step — material but not dominant versus a 20–50 ms step. The bigger TP risk is the slowest rank: the TP4 package's rank 3 carries 13% more expert work and transfer than the others, and mixed power limits set step time by the slowest card.

### Cited Findings
- TP4 all-reduce on 4× Max-Q (TR 9970X, IOMMU passthrough, P2P override): 1 row (10 KiB) 5.67–5.91 µs; 4 rows (40 KiB) 8.26 µs; 8 rows (80 KiB) 11.80 µs; 16 rows 14.37 µs; NCCL 12.8 / 14.7 / 17.1 / 26.0 µs [measured; rows × 5120 BF16] — [Local Inference Lab TP4 Max-Q](https://docker.local-inference-lab.ai/bench/collectives/dqjTi9pl9s65)
- vLLM RFC, 4× RTX PRO 6000 Server, EPYC 9335: CUDA-graph all-reduce p50 10 KB NCCL 18.9 µs vs pcie_p2p 7.2 µs; NCCL was 26.8% of GPU-busy time at batch 1 for a 27B dense model at TP4; batch-1 decode +14.3% with P2P all-reduce — [vLLM #56128](https://github.com/vllm-project/vllm/issues/56128)
- 2-GPU: eager 8 KiB NCCL all-reduce 8.9 µs on Gen5 TR 9975WX; graph-captured on Gen4 host 12.6 µs; "serving runs decode inside CUDA graphs" so eager overhead is not paid [measured, 2× Max-Q] — [PureTensor](https://www.puretensor.ai/blog/decode-does-not-see-the-platform-gen5-gen4-same-gpus)
- 2-GPU one-shot IPC beats NCCL; at 4 GPUs NCCL P2P ring wins for large messages (one-shot reads 3 peers' buffers) — [Helix GLM TP4 post](http://helix.ml/blog/glm53-flash-tp4-nccl-p2p)
- TP4 E8 rank splits 752/752/752/848 and 102.48 vs 89.93 GiB rank-3 extents — [E8 TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)

### Inferences
- [estimate] Collective count per verify ≈ 2 per layer (post-attention, post-MoE) × 93 = 186 (plus DCP LSE reductions on 24 DSA layers, not counted). Payload at W=6: 6 × 7,168 × 2 B = 86 KB ≈ the 80 KiB row → 186 × 11.8 µs = **2.2 ms (custom) to 3.2 ms (NCCL) per step for TP4**; at W=1 ≈ 1.1 ms. TP2 [estimate]: ~5–9 µs each → ~1.0–1.7 ms per step.
- [estimate] Straggler: each step waits for the slowest rank at every all-reduce (186 sync points). Rank 3 at 27.3% of expert bytes: its transfer time per verify = 3.20 GB × 0.273 / 57 GB/s = **15.3 ms (16.8 ms at 52 GB/s)** vs 13.6 ms for the others. Any per-rank miss imbalance (different hot sets per rank) adds directly to the step.
- [estimate] TP2 vs TP4 comms difference (~1 ms) is small compared with the TP2 compute/transfer deficit (Q6); TP choice should be decided on per-GPU bytes, not on all-reduce cost.

### Gaps
- No measured TP2 graph-captured all-reduce at 86 KB on RTX PRO 6000 Gen5.
- Whether Flare overlaps collectives with expert DMA (and whether they contend on the same root port) is undocumented.

## Q6. Timeline model for 20 ms/token and boundary conditions (2 vs 4 GPUs)

### Takeaway
At a ≈ 2 accepted tokens per verify, **4 GPUs (TP4) can plausibly reach 50 tok/s only if PCIe expert transfers are largely overlapped with compute or cut by ~20–35%** (the measured 40.4 tok/s fits a mostly *serial* compute+transfer step of ~47–50 ms); **2 GPUs (TP2) cannot reach 50 tok/s at a ≈ 2 even with infinite PCIe**, because per-GPU HBM-read/compute alone is ~45–60 ms per verify; TP2 needs a ≥ ~3 *and* near-perfect overlap, or a CPU path that reads misses from DRAM instead of PCIe.

### Cited Findings (inputs)
- TP5 pure-VRAM verify step 20.44 ms at C=1, W=8 (mixed Max-Q/WS rig) — [E8 main README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/main/README.md)
- TP4 offload C=1: 40.4 tok/s (0k), 47.9 tok/s (32k) — [E8 TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- Per-GPU pinned H2D 57 GB/s, both GPUs at once 57 each — [PureTensor](https://www.puretensor.ai/blog/decode-does-not-see-the-platform-gen5-gen4-same-gpus)
- Copy-before-compute caches can lose to overlapped direct reads in practice (26.9 vs 29.9 tok/s) — [dgx-station-recipes](https://github.com/tomascupr/dgx-station-recipes/blob/main/kimi-k3.1-pro/RESULTS.md)
- TR PRO 9965WX CPU DRAM ~272 GB/s measured (CCD-limited) — [r/LocalLLaMA PSA](https://www.reddit.com/r/LocalLLaMA/comments/1mcrx23/psa_the_new_threadripper_pros_9000_wx_are_still/)

### Inferences (model — all [estimate])
**Model.** Per verify step:
T_step = T_draft + T_gpu(W) + T_ar + T_sync + T_xfer,exposed, with T_xfer = (M_verify × s_max) / B_link and T_xfer,exposed between 0 (perfect overlap: T_step ≥ max(T_gpu+T_ar, T_xfer)) and T_xfer (serial). Aggregate constraint: M_verify / T_step ≤ B_host,agg. Output rate = 1000·a / T_step(ms); 50 tok/s ⇔ T_step ≤ 20·a ms.

**Parameters.**
- T_gpu(TP4) ≈ 20.44 ms × 5/4 ≈ **25.6 ms** (scaling the measured TP5 step by per-GPU bytes; TP5 was W=8 and includes its all-reduces; range 22–30 ms, Max-Q-only could be at the top). T_gpu(TP2) ≈ 20.44 × 5/2 ≈ **51 ms** (range 45–60).
- Cross-check of T_gpu with bytes: per step ≈ ~60–64 GB non-routed + ~40 GB touched experts (W=6) ≈ 100–105 GB of VRAM reads; at a Max-Q VRAM bandwidth of ~1.8 TB/s per GPU (spec value not fetched — treat as unverified) and ~70% efficiency → TP4 ≈ 21 ms, TP2 ≈ 42 ms. Consistent with the scaling above.
- T_ar: TP4 2.2–3.2 ms; TP2 1.0–1.7 ms (Q5). T_draft + T_sync: ~2–4 ms (unknown; DFlash2 MXFP8 draft body).
- T_xfer: TP4 slowest rank 3.20 GB × 0.273 / 57 = **15.3 ms**; TP2 6.76 GB / 2 / 57 = **59.3 ms**.

**4 GPUs (TP4).**
- Serial bound: 25.6 + 2.5 + 3 + 15.3 ≈ **46–50 ms** → at a=2: 40–43 tok/s. The measured 40.4 tok/s implies T_step = 49.5 ms at a=2 (37.1 ms at a=1.5; 61.9 ms at a=2.5) — i.e. the measurement is consistent with little effective overlap if a ≈ 2 (a is unpublished, so this is a consistency check, not a diagnosis). The 32k result (47.9 tok/s ⇒ 41.8 ms at a=2) suggests workload-dependent acceptance/hit rate.
- Perfect-overlap bound: max(25.6+2.5, 15.3) + 3 ≈ 31 ms → 64 tok/s at a=2.
- **Boundary for 50 tok/s at a=2 (T_step ≤ 40 ms):** exposed transfer ≤ 40 − (25.6+2.5+3) ≈ 9 ms ⇒ slowest-rank bytes ≤ ~0.5 GB ⇒ M_verify ≤ ~1.9 GB (≈ 4.7% byte-miss on a 40 GB touched set, vs ~8% now) if serial; or keep 3.20 GB and hide ≥ ~6–7 ms of the 15.3 ms transfer behind compute (≥ ~45% overlap). Alternatively keep today's ~49.5 ms step and raise **a ≥ 2.5**.
- Aggregate host bandwidth needed at that point: 3.20 GB / 40 ms = 80 GB/s — within the ~95–228 GB/s plausible 4-GPU range (Q2), so host DRAM/root complex is not expected to be the first limit for TP4 — but must be verified with a 4-GPU `host_to_all` test.

**2 GPUs (TP2).**
- Even with M_verify = 0: T_step ≈ 51 + 1.3 + 3 ≈ 55 ms → 36 tok/s at a=2; needs **a ≥ 2.8** for 50 tok/s with zero transfer.
- With 6.76 GB per verify: perfect overlap → T_step ≈ max(52, 59) + 3 ≈ 62 ms → needs **a ≥ 3.1**; serial → ≈ 115 ms → needs a ≥ 5.7 (≈ the W=6 maximum). PCIe-only ceiling at a=2 = 2 / 59.3 ms ≈ 34 tok/s.
- Boundary for TP2 at a=3 (T_step ≤ 60 ms), serial: exposed transfer ≤ ~5 ms ⇒ M_verify ≤ ~0.6 GB (≈ 98.5% byte hit on 40 GB touched), i.e. ~11× less traffic than the 6.76 GB estimate. Not reachable with 48 GiB slots (26% residency) by caching alone.
- CPU-assisted TP2 (strategy a): if the CPU computes the missed experts, the bottleneck moves from 2 × 57 = 114 GB/s PCIe to host DRAM. With E8-equivalent bytes (no CPU E8 kernel exists) 6.76 GB / 272 GB/s ≈ 25 ms per verify on a 9965WX — better than 59 ms PCIe — but with native MXFP4 (3.7× bytes) ≈ 25 GB / 272 GB/s ≈ 92 ms, worse. Real CPU paths reach ~50% of STREAM (Q1), so double these. A 12-channel DDR5-6400 host (≈614 GB/s spec; ~460 GB/s measured on a 12×DDR5-4800 EPYC 9374F per Tinker) would halve the CPU time. The CPU path only helps TP2 if a low-bit CPU kernel exists and the CPU's miss computation runs in parallel with GPU layers (Expert Deferral-style).

**Summary of boundary conditions (all [estimate]).**
| Config | a needed with today's estimated bytes, serial | a needed, perfect overlap | Bytes/verify for 50 tok/s at a=2, serial | Main limiter |
|---|---|---|---|---|
| TP4 (4 GPUs, 64 GiB slot/GPU) | ≈ 2.4–2.5 | ≈ 1.6 | ≤ ~1.9 GB (vs 3.20) | exposed PCIe transfer on slowest rank + GPU compute |
| TP2 (2 GPUs, 48 GiB slot/GPU) | ≈ 5.7 | ≈ 3.1 | impossible at a=2 (compute alone ≈ 55 ms) | per-GPU VRAM-read/compute, then PCIe (59 ms/verify) |

### Gaps
- Actual a, hit rate and overlap fraction of the Flare TP4 run are unpublished; the model's T_gpu is scaled from a mixed-power TP5 run, not measured on Max-Q-only TP4/TP2.
- No public TP2 E8 package exists; TP2 numbers are purely modelled.
- Whether 32k context being faster than 0k reflects acceptance, hit-rate or benchmark-prompt differences is unexplained by the publisher.
- Reproduction data needed: per-step Nsight timeline (compute, DMA, all-reduce per rank), per-step accepted count, per-rank miss bytes, and 4-GPU `nvbandwidth host_to_all_memcpy_ce` on the target board.
