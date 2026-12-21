# Kimi K3.1 Pro E8 1.15bpw (brandonmusic) + NVIDIA HyperFlare/Flare v0.7.5: research notes (as of 2026-12-21/22)

Labels used on every number: **[same-config]** = measured on the TP4 offload package / setup in question; **[diff-config]** = measured on another package, GPU count, or model; **[spec]** = a stated design or packaging value from a README or config; **[theoretical]** = arithmetic from specs; **[estimate]** = my extrapolation; **[unconfirmed]** = a Discord-summary or author claim with no primary artifact.
Units: GiB/GB are kept exactly as each source writes them. HF's web UI shows branch sizes in decimal GB. Peak and sustained values are kept separate.

Access notes: direct `huggingface.co` was blocked by the sandbox proxy (HTTP 403). The HF pages below were read through the Parallel web_fetch tool: the main model card in full, the `gb202-tp4-offload` README in full, the `gb202` README as excerpts, and file trees as excerpts. GitHub was read through `raw.githubusercontent.com` (NVIDIA/hyperflare-inference tag `v0.7.5`, local-inference-lab/hyperflare-recipes `main`, local-inference-lab/rtx6kpro daily Discord summaries). `api.github.com` was refused, so I could not list repo trees, search code, or list issues.

---

## Q1. What the distribution contains: files, quantization, size, engines/GPUs, branches/packages, conversion, launch (TP2 vs TP4)

### Takeaway
The repo is a mixed-rate E8-lattice quant of the official Kimi K3.1 Pro. Routed experts average 1.1480 bpw and decode to FP4 operands. Everything else is BF16/FP32 on disk. The source checkpoint is 470.76 GiB. Only two prepared Flare packages are published: `gb202` (TP=5, all weights in VRAM, 420 GiB) and `gb202-tp4-offload` (TP=4 with VRAM+RAM expert tiering, 424.64 GiB). **I found no TP2 package.** Flare documentation says a core is tied to its GPU count, and `--gpus`/`--tensor-parallel` do not repartition weights. The public recipe tooling does not cover this E8 format or TP2/4/5 for Kimi K3.1. So the TP4 package will not run on 2 GPUs, and no documented path produces a TP2 build.

### Cited Findings
- **Base and scheme [spec]:** quant of `moonshotai/Kimi-K3.1-Pro` at revision `80aff651…`. All 82,432 routed experts (92 MoE layers × 896, 2.7227T routed params, zero pruning) use mixed-rate 8-dim E8 lattice codes averaging **1.1480 bpw** (1.0846 bpw lattice codes + 0.0634 bpw `float8_e4m3fn` group-128 and coupled scales). Codes "decode natively to FP4 (E2M1) operands" in registers via `nvfp4_mma_m16n8k64_f32_e2m1` on SM120 — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Per-expert rate split [spec]:**
  - 66,289 experts (80.42%) at 8 bits/vector = 1.00 bpw
  - 4,381 experts (5.31%) at 10 bits/vector = 1.25 bpw
  - 11,762 experts (14.27%) at 12 bits/vector = 1.50 bpw
  - Recipe ID `kimi31_e8_contract_c.v1`; `latent_norm_absorbed: true`
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Source-checkpoint files on `main` [spec]:**
  - Routed experts: `e8_layers/layer-001..092.safetensors`, **363.88 GiB**
  - Retained dense, attention, router, latent, embedding, `lm_head` and vision weights: `retained-model-00001..00096-of-000096.safetensors`, **106.88 GiB** in BF16/FP32
  - Total: **470.76 GiB** in 188 safetensors files, plus `config.json` with the `e8_fp4` declaration, custom code (`configuration_kimi_k3.py`, `kimi_k3_processor.py`, `kimi_k3_vision_processing.py`, `encoding_k3.py`) and `publisher.json`
  - HF UI shows `main` at "505 GB" (decimal)
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw); [main tree](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/tree/main)
- **Non-routed serving map `mixed_nvfp4_mxfp8` [spec]:**
  - BF16 kept for: KDA decay/forget, routers, DSA indexers, embeddings, `lm_head`
  - MXFP8 for: KDA gate, MLA/DSA projections, routed latents, MoonViT
  - NVFP4-4/6 for: KDA QKV/output, layer-0 MLP, shared experts
  - `config.json` declares this map "for 5-GPU (TP=5) deployment"
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Branch `gb202` [spec]:**
  - Package `gb202-tp5-202612131435`, **420 GiB**, 491 files, for **5× RTX PRO 6000 Blackwell (SM120, 96 GB)**, TP=5/DCP=5, all weights in VRAM
  - Per-rank fixed VRAM 86.56/87.09/85.32/84.03/87.09 GiB (430.1 GiB total)
  - 8 concurrent requests, DFlash2 speculation with 7 drafts
  - — [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)
- **Branch `gb202-tp4-offload` [spec]:**
  - Package `gb202-tp4-202612132237`, **424.64 GiB**, 501 files (HF UI shows "456 GB"), for **four SM120 96 GB GPUs + host RAM**
  - TP=4/DCP=4, "tiered VRAM + pinned DDR5 RAM async expert offload"
  - Contains `model.safetensors`, `weights/`, `deployments/`, `publisher.json`, `LICENSE`, `CREDITS.md`
  - 64 graphs/rank, 14,944 kernels, 13,907 autotune candidates; prefill chunk 4,096; 16 concurrent requests; context limit 1,048,576
  - Commit `9f2fc8c` ("verified 8 days ago" on 2026-12-21)
  - — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); [TP4 tree](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/tree/gb202-tp4-offload)
- **TP4 requirements [spec]:** Linux x86-64; `flare` v0.7.5+ (or v0.7.1–v0.7.4 with `CUDA_DEVICE_MAX_CONNECTIONS=32`); "four SM120 GPUs with working CUDA peer access"; `NVreg_EnablePCIERelaxedOrderingMode=1`; **425 GiB local NVMe** plus download headroom; host RAM sized for `--pool-ram` — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **TP4 launch command [spec]:**
  ```sh
  hf download brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw --revision gb202-tp4-offload --local-dir ./kimi31-e8-1.15bpw-flare-tp4
  ulimit -l unlimited
  CUDA_DEVICE_MAX_CONNECTIONS=32 flare run ./kimi31-e8-1.15bpw-flare-tp4/model.safetensors \
    --publisher-keys ./kimi31-e8-1.15bpw-flare-tp4/publisher.json \
    --trust-store ./flare-state/trust.toml --gpus 0,1,2,3 --host 127.0.0.1 --port 8000 \
    --served-model-name Kimi-K3.1-Pro --memory-limit -1536M \
    --pool-vram 64G --pool-ram 412G --prefix-cache-memory 16G --lossless-kv-compression cpu
  ```
  On first start Flare verifies signatures and asks to trust the `brandonmusic` publisher. — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **TP5 launch [spec]:** same pattern with `--revision gb202 --gpus 0,1,2,3,4 --memory-limit -1536M --prefix-cache-memory 128G --lossless-kv-compression cpu`; no pool flags — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Cores are tied to GPU count [spec]:**
  - QUICKSTART: "The core must match your GPU architecture, GPU count, topology, and available memory."
  - `--gpus`/`--tensor-parallel` "do not repartition weights or create a deployment."
  - A "source Transformers checkpoint cannot be served directly."
  - — [Flare v0.7.5 QUICKSTART](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/QUICKSTART.md); [README main](https://github.com/NVIDIA/hyperflare-inference/blob/main/QUICKSTART.md)
- **How the TP4 package was made [spec]:** "repacked losslessly from the base TP=5 checkpoint without modifying quantized weights." The routed slabs are "exact block permutations of the TP=5 E8 checkpoint weights." — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **Public tooling does not cover this layout [spec]:**
  - The official `kimi31` recipe (`kimi-k3.1-pro`) targets `moonshotai/Kimi-K3.1-Pro@d9e99b07` MXFP4, "TP8 or TP16 on one host".
  - Its speculative methods "all require 16 ranks".
  - The recipe catalog lists `kimi31` TP as "8, 16".
  - I found no E8/lattice support in recipe docs. EXL3 and TrellisMX are the only sub-4-bit formats mentioned.
  - — [hyperflare-recipes docs/models/kimi.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md); [recipes model-preparation.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/model-preparation.md)
- **Offload export flag [spec]:** `--enable-offload` exists for `kimi31` and exports "a fixed-residency deployment and a 3-tier (VRAM / Host RAM / NVMe) offload deployment sharing 4 KiB-aligned routed-expert slabs". It defaults the offload deployment to concurrency 4, unless `--offload-max-concurrency` is set. — [recipes model-preparation.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/model-preparation.md)
- **Author context [unconfirmed]:**
  - The TP4 offload build "was tested at about 1,000 tok/s prefill and about 40 tok/s at C=1"; the author says "TP4 not vouched"; no vLLM kernels are provided or planned — [rtx6kpro summary 2026-12-14](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-14.md)
  - The author says 763B-class models are "acceptable on TP2 or TP1 offload". This is about other models, not this Kimi package — [rtx6kpro 2026-12-21](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-21.md)
- **Same author, other TP2 packages [diff-config]:** GLM-5.3-Flash EXL3 2.375 bpw for TP2 — [rtx6kpro 2026-12-12](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-12.md)

### Inferences
- **No TP2 path today.** A 2-GPU run needs a new export: Ignition plus a recipe that understands the E8 contract and its packing tool. Neither is published as far as I could see, so it cannot be built with public tools. [inference]
- **2-GPU memory picture [estimate].**
  - 2×96 GB holds only about 2× (89 GiB usable − ~16 to 31 GiB non-routed per rank).
  - At TP2, non-routed weights split 2 ways would be roughly 31 GiB/rank if they scale like TP4's 15.67 GiB × 2.
  - That leaves roughly 100–110 GiB in total for the VRAM expert pool and KV, i.e. under ~30% of the 372 GiB of experts hot in VRAM, versus 68.8% at TP4.
  - Decode would therefore depend much more on the host→GPU PCIe link, with only 2 links instead of 4.
  - Unmeasured; treat as directional only.
- **Size sanity [theoretical].** 424.64 GiB ≈ 456 GB, which matches the HF UI. `main`'s 470.76 GiB ≈ 505 GB, also consistent.

### Gaps
- I could not list all repo refs/branches (HF API blocked). Only `main`, `gb202` and `gb202-tp4-offload` are referenced anywhere. No `tp2` branch is mentioned on any page I read.
- I did not find the private packing/repacking script, or the recipe that handles `kimi31_e8_contract_c.v1`.

---

## Q2. Memory layout: 64 GiB slot per GPU, 372.27 GiB of experts in RAM, 412G host slot, per-rank 89.93/89.93/89.93/102.48 GiB; duplication; KV and workspace

### Takeaway
All four memory claims match the TP4 README. RAM holds **100%** of the expert slabs (372.27 GiB), and the 4×64 GiB VRAM pools hold 68.8% of them. **So the VRAM tier is a cache over a full RAM copy: VRAM-resident experts are duplicated in RAM.** This is arithmetic from the README; the README does not say it in words. The non-routed fixed VRAM is about 15.7 GiB/GPU, and the KV pool is about 44.3 GiB in total. Both are preallocated, so the VRAM budget does not grow with the context you actually use.

### Cited Findings
- **Expert extent pool [spec]:** 372.27 GiB = 89.93 GiB × 3 ranks + 102.48 GiB on rank 3, stored as 4 KiB-aligned slabs with a 1.9 MiB directory per rank. Rank splits are 752/752/752/848 (padded, "neutralised Rank 3 tail padding"). — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **Verified pool config [spec / same-config]:** `--pool-vram 64G` per GPU = "256.00 GiB VRAM pool, 68.8% hot in VRAM". `--pool-ram 412G` per host = "372.27 GiB pinned RAM, 100% RAM-resident … zero NVMe reads". "Hosts with less RAM can reduce `--pool-ram` to spill cold experts seamlessly to NVMe." — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **How Flare splits the RAM budget [spec]:** `--pool-vram` caps `Capacity::DEVICE_POOL` per GPU. `--pool-ram` caps pinned `Execution.async_transfers` per host, "split evenly across local discrete ranks". Both accept a size, a reserve (`-8G`) or a fraction. — [Flare v0.7.5 docs/cli-design.md](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **Per-rank fixed VRAM [spec]:** 15.68/15.67/15.67/15.67 GiB (62.7 GiB total) for non-routed weights. The README calls this "non-routed fixed GPU VRAM". — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **KV [spec]:**
  - At `--pool-vram 64G` with `--memory-limit -1536M`: active GPU KV is **44.3 GiB** total = 2,330,112 FP8 KV tokens, 4,551 pages, 65 snapshot slots.
  - Host prefix cache: 14.0 GiB host slab (1,662 slots, ZKV1 CPU compression) plus **2.0 GiB CPU input staging**, from `--prefix-cache-memory 16G`.
  - — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **Automatic sizing [spec]:** Flare first budgets 131,072 shared KV tokens (128K). "Mandatory pool staging and execution storage take precedence when VRAM is tight." Extra VRAM grows the device pools. — [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **`--plan-memory` can't help here [spec]:** the offline planner "refuses … cores declaring `Capacity::DEVICE_POOL` allocations (`--pool-vram`) or `Execution.async_transfers` channels (`--pool-ram`)". You cannot dry-run this package's memory plan offline. — [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **Capacity errors [spec]:** infeasible plans fail before loading. The required memory counted includes weights + graphs + live state + "8,192 tokens/request minimum pages". — [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **TP5 comparison [diff-config]:** 22.0 GiB GPU KV (1,128,320 tokens). The 128G prefix cache gives a 112.0 GiB host slab + 16.0 GiB CPU input staging. — [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)

### Inferences
- **Duplication [theoretical].** VRAM holds 256 GiB (68.8% of 372.27 GiB), and RAM holds 372.27 GiB = 100%. VRAM + RAM = 628 GiB > 372 GiB, so the hot experts exist in both tiers: RAM is the backing store and VRAM is a cache. 256/372.27 = 68.77%, which matches the stated 68.8%.
- **Why 412G [theoretical].** 412G/4 = 103 G per rank, which covers rank 3's 102.48 GiB. Because the RAM budget is split evenly, the total must be ≥ 4 × 102.48 = 409.9 GiB to keep rank 3 fully RAM-resident. A host total below ~410 GiB pinned should make rank 3 spill to NVMe first.
  - This assumes Flare's "G" means GiB; the docs I read do not define it.
  - Plan for **≥ ~412 GiB of pinned host RAM on top of OS and prefix cache**: in practice a 512 GB DDR5 host.
- **Per-GPU VRAM budget [estimate].** 15.67 (fixed) + 64 (expert pool) + ~11.1 (KV, 44.3/4) ≈ 90.8 GiB per GPU, plus the 1.5 GiB `--memory-limit` reserve and graph/workspace. This is close to a 96 GB card's ~95.6 GiB usable.
  - Lowering `--pool-vram` frees VRAM for KV but lowers the hot fraction.
- **0k vs 32k context [theoretical / estimate].** The KV pool is preallocated at 2.33M tokens, so 0k and 32k use the same VRAM.
  - Per-token FP8 KV ≈ 44.3 GiB / 2,330,112 ≈ 19.9 KiB across all ranks. A 32k request therefore uses about 0.62 GiB of the pool. KDA recurrent state is separate and not quantified in the README.
  - The README gives no separate "workspace" number. Workspace is part of the 15.67 GiB fixed figure and/or the graph allocations.

### Gaps
- The README never states in words whether RAM and VRAM are inclusive or exclusive. The duplication conclusion rests only on the percentages.
- No per-context VRAM breakdown was published (e.g. a `flare inspect --memory-map` output).
- KDA recurrent-state size was not published.

---

## Q3. Published speed measurements (and other users')

### Takeaway
The only Kimi-E8 TP4 numbers come from the author, on a **mixed Max-Q + Workstation rig with memory overclocks**:
- 40.4 tok/s at C=1, 0k context
- 47.9 tok/s at C=1, 32k context
- about 1.1k tok/s cold prefill (TTFT 7.5 s at 8k, 29.5 s at 32k)
- **peak** 95.4 GB/s "PCIe Gen5 DMA" during prefill; no sustained decode-time transfer figure

The README's description of the measurement hardware is internally inconsistent. I found no independent measurements of this package, and none on Max-Q-only, 2-GPU, or EPYC vs Threadripper setups.

### Cited Findings
- **TP4 measurements [same-config, author-reported]:** `llm-inference-bench v0.9.2`, default sampling (temp 1.0, top_p 0.95), `--pool-vram 64G --pool-ram 412G --prefix-cache-memory 16G --lossless-kv-compression cpu`, 113.0 s startup.

  | Workload | C=1 | C=2 | C=4 | C=8 | C=16 | Notes |
  |---|---|---|---|---|---|---|
  | Cold prefill, client tok/s at 8k / 32k / 64k / 128k | 1,090 / 1,110 / 1,101 / 1,087 | | | | | TTFT 7.52 / 29.52 / 59.51 / 120.59 s; **peak 95.4 GB/s PCIe Gen5 DMA** |
  | Sustained decode, ctx=0, DFlash2 W=6, 30 s/cell, aggregate tok/s | 40.4 | 87.6 | 100.9 | 139.2 | 194.4 | per user 40.4/43.8/25.2/17.4/12.1; avg 973 W GPU |
  | Sustained decode, ctx=32k, aggregate tok/s | 47.9 | — | 117.9 | 127.7 | — | per user 47.9/29.5/16.0; avg 988 W GPU |

  — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); the same numbers appear in the [main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Hardware stated for the TP4 run [spec, inconsistent]:** "4x NVIDIA RTX PRO 6000 Blackwell (GPUs 0, 2 Max-Q at 300 W, +6000 MHz mem; GPUs 1, 4 Workstation at 450 W, +6000 MHz mem)". Note the GPU indices 0, 1, 2, **4**, while the launch line uses `--gpus 0,1,2,3`. The author's 5-GPU box is GPUs 0, 2, 3 Max-Q at 300 W (+6000 mem, +250 GPC) and GPUs 1, 4 Workstation at 450 W (+6000 mem, +150 GPC). — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)
- **Earlier author claim [unconfirmed]:** "about 1,000 tok/s prefill and about 40 tok/s at C=1", "TP4 not vouched" — [rtx6kpro 2026-12-14](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-14.md)
- **TP5 all-in-VRAM, same weights [diff-config]:**
  - Cold prefill 2,813/3,016/2,910 tok/s at 8k/64k/128k (TTFT 2.91/21.73/45.03 s)
  - Decode at ctx 0, DFlash2 W=8: 102.7/154.3/248.7/325.7 tok/s at C=1/2/4/8
  - Verify step 20.44 ms at C=1
  - Tetris test with no reasoning: 217.6 tok/s median
  - 1M-token needle: 2,098 tok/s prefill, 125.9 tok/s decode
  - Tier-2 host ZKV1 restore: 13.12 GB/s
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw); [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)
- **Other Kimi K3.1 Pro rigs [diff-config]:**
  - 8× RTX PRO 6000 **Max-Q** (no NVLink, two PEX890xx Gen5 switch islands), EXL3 2-bit TP8: about 108 tok/s single-stream; 32K prefill 2,320 tok/s at 300 W, core +250 MHz; one 250 W card cost ~8% — [rtx6kpro 2026-11-11](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-11/2026-11-11.md)
  - 8× EXL3 TP8: 112.13 tok/s mean C1, 2,235 tok/s 32K prefill — [llamaperf](https://llamaperf.com/model/kimi-k3-1?sort=fastest-pp); [Reddit](https://www.reddit.com/r/LocalLLaMA/comments/1y4b2i6/local_inference_lab_3tclass_kimi_k31_pro_locally/)
  - 16× RTX PRO 6000 Workstation, native MXFP4: 158.5 tok/s C1, 3,416.8 tok/s 32K prefill — [HF local-inference-lab/kimi-k3.1-pro-dspark-flare](https://huggingface.co/local-inference-lab/kimi-k3.1-pro-dspark-flare); [NVIDIA issue #398](https://github.com/NVIDIA/hyperflare-inference/issues/398)
- **Offload engine comparison, other models [diff-config, unconfirmed]:**
  - 1× RTX PRO 6000 + 128 GB RAM, C1 decode: Basalt 141.1 vs Hyperflare 63.6 tok/s (different bpw: 2.06 vs 2.35) — [rtx6kpro 2026-12-15](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-15.md)
  - A 2× 5060 Ti + EPYC 7K62 DDR4 user reports Flare at 1/3–1/4 of Basalt's speed and "thinks Flare skips CPU inference on a cache miss" — [rtx6kpro 2026-12-21](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-21.md)

### Inferences
- **32k faster than 0k (47.9 vs 40.4) at C=1.** This is unexplained in the README. Plausible causes are different DFlash2 acceptance per prompt set, or warmer expert residency [estimate]. Treat ±20% as noise-level for a buy decision.
- **Max-Q-only setup [estimate].** The rig had two 450 W Workstation cards and +6000 MHz memory overclocks. With 4× Max-Q at stock 300–325 W and stock memory, expect somewhat lower decode. How much lower is unmeasured.
- **The 95.4 GB/s figure [theoretical].** It is labelled "peak" during cold prefill. A single PCIe Gen5 x16 link is ~63 GB/s per direction in theory, so 95.4 GB/s is most likely an aggregate across the 4 GPUs. It is not a per-link or sustained decode bandwidth.
- **Data moved per decode token [theoretical].** All routed experts take 372.27 GiB; per token 16 of 896 per layer are active, i.e. about 372.27 × 16/896 ≈ **6.65 GiB** of routed weights per token across all layers and ranks. Only VRAM misses cross PCIe. 40 tok/s with speculation therefore needs high hit rates; no hit-rate number was published.

### Gaps
- No sustained decode-time PCIe or host-memory bandwidth figure was published.
- No VRAM hit-rate or predictor accuracy was published.
- No third-party run of this package was found: no Max-Q-only, no TP2, no EPYC vs Threadripper comparison. The HF Discussions tab was empty ("Welcome to the community").
- The host CPU/platform used for the TP4 measurement (EPYC/TR/WRX90) is not stated.

---

## Q4. Does "the 4th GPU (rank 3) carry more load"? Sharding code, expert placement, source, closed vs open

### Takeaway
**Yes, for expert weights. No, for fixed VRAM.** Rank 3 holds 848 of the routed intermediate channels versus 752 on each other rank: about 12.8% more channels and 14% more expert bytes (102.48 vs 89.93 GiB). Its fixed non-routed VRAM is the same (15.67 GiB). With the same 64 GiB VRAM pool on every GPU, rank 3 keeps a smaller share of its experts hot: about 62.5% versus about 71.2% [theoretical]. So it likely needs more PCIe expert fetches per token, which makes it a likely straggler [inference].
The engine (Flare/Helios/Ignition) is Apache-2.0 open source. Its core principles keep MoE tiering logic out of the Rust runtime, in recipes and captured CUDA graphs. The E8 recipe and repacking script that produced this asymmetric split are **not** in the public repos I could read.

### Cited Findings
- **Asymmetric split [spec]:** "repacked to asymmetric TP=4 (752 / 752 / 752 / 848 padded, neutralised Rank 3 tail padding)". Extent pool 89.93 × 3 + 102.48 GiB on rank 3. Fixed VRAM 15.68/15.67/15.67/15.67 GiB. — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **Source TP5 split [spec]:** 16-aligned asymmetric splits `[624, 624, 608, 592, 624]` (sum 3,072). — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Where expert tiering lives [spec]:** "Cross-model capabilities such as dynamic Mixture-of-Experts (MoE) weight tiering … remain outside Helios". "Recipes build complete GPU-resident background services (such as device-HBM/host-NUMA expert tiering, epoch reclamation, routing prediction, asynchronous TMA transfers, and prefill staging) inside captured graphs" (persistent worker graphs in CUDA Green Contexts). The anti-pattern table rejects "a model- or MoE-specific weight-offload subsystem to Helios". — [Flare v0.7.5 docs/core-principles.md](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/core-principles.md)
- **Engine license [spec]:** "Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES … Apache License 2.0". The README calls it a "research prototype … made available via open-source". — [LICENSE v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/LICENSE); [README v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/README.md)
- **Components [spec]:** Ignition (`ignition/`, Python: loading, tuning, memory planning, graph capture, export); Heliopause (`heliopause/`, CPython extension); Flare/Helios (`flare-cli/`, `flare/`, `helios/`, Rust serving). The authoritative CLI flag source is `flare-cli/src/cli.rs`. — [core-design.md](https://github.com/NVIDIA/hyperflare-inference/blob/main/docs/core-design.md); [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **Offload in the public recipes [spec]:** `--enable-offload` is implemented as `TieredMoeOffloadParameters` in `hyperflare_recipes/parameters.py`. Recipes register in `hyperflare_recipes/recipes/__init__.py`. Kimi recipe assets live under `hyperflare_recipes/recipes/kimi31/`. — [recipes model-preparation.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/model-preparation.md); [kimi.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md)
- **Placement policy [spec]:** "Learned 91-layer `ShadowRecurDepthAttn` (`d_model=1024`, `d_attn=256`) + 92-layer knapsack VRAM residency priority". — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)

### Inferences
- **Why rank 3 is bigger [theoretical].** 3,072/4 = 768 would be even. 752×3 + 848 = 3,104, i.e. 32 padded channels, and rank 3 also absorbs the remainder. This likely comes from keeping TP5 block boundaries intact ("exact block permutations", no requantization) [inference; not stated].
- **Effect on speed [estimate].** In TP each layer's all-reduce waits for the slowest rank. Rank 3 has 12.8% more channels to compute and more misses (37.5% vs 28.8% of its expert bytes are not in VRAM). It plausibly sets the decode pace. Whether the knapsack predictor compensates is unknown.
- **"Closed source" [inference].** The engine is open (Apache-2.0). The specific E8 recipe/contract and the learned predictor weights for this package appear unpublished; they ship only inside the signed, compiled core.
  - The public default predictor repo is `local-inference-lab/hyperflare-offload-predictors` (referenced in docs). Its raw README returned 404 to me, so I could not check its contents.

### Gaps
- `api.github.com` was blocked, so I could not search the code for the exact source files and functions (e.g. the tiering persistent worker or `TieredMoeOffloadParameters`). The file paths above come from docs, not from reading the code.
- I found no per-rank utilization, timing, or VRAM-miss telemetry for rank 3.

---

## Q5. Relaxed Ordering (RO) requirement and known issues

### Takeaway
The package README **requires** `NVreg_EnablePCIERelaxedOrderingMode=1`. `flare doctor` checks RO together with the P2P registry keys, ReBAR, IOMMU and ACS. Community reports are mixed:
- RO gave measurable gains on other Flare cores (up to ~30%), and its absence explained poor TP4 speculation results in one case.
- RO caused instability for some users under Proxmox passthrough.
- A 9-GPU Kimi build ran fine with RO off.

I found no WRX90-specific RO bug report. The WRX90 PCIe problems I found involve PEX89144 switch boards and AER errors.

### Cited Findings
- **Package requirement [spec]:** "`NVreg_EnablePCIERelaxedOrderingMode=1` for PCIe P2P relaxed ordering (`RO=1`)" (TP4 and TP5). — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)
- **What `flare doctor` checks [spec]:** for Linux PCIe TP>1:
  - `/proc/driver/nvidia/params`: `EnablePCIERelaxedOrderingMode: 1`, `EnableResizableBar: 1`, `RegistryDwords` with `ForceP2P=0x11`, `RMForceP2PType=1`, `RMPcieP2PType=1 or 2`, `GrdmaPciTopoCheckOverride=1`
  - IOMMU `off`/`identity`
  - ACS redirect disabled on bridges
  - Only `fail` exits nonzero, so RO=0 does not stop serving.
  - — [cli-design.md v0.7.5 §5.4](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **Proxmox instability [diff-config, unconfirmed]:** "sousekd reported instability across Flare packages when PCIe Relaxed Ordering was enabled … hours ran without issues when the NVreg flag was unset"; xRaZx also had issues on Proxmox. — [rtx6kpro 2026-12-14](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-14.md)
- **Missing RO hurt TP4 [diff-config, unconfirmed]:** poor TP=4 speculative decoding versus TP=3 (DS V4.1 1214 core) "was traced to EnablePCIRelaxedOrderingMode not being set". — [rtx6kpro 2026-12-16](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-16.md)
- **Kimi 16-GPU core, RO=0 vs RO=1 [diff-config]:** 8-request decode 529.20 tok/s, "+30.3% vs prior RO=0 v3 (406.23 tok/s) · +9.8% vs prior v3 at RO=1". The test used driver 615.71.10 and CUDA 13.2. — [HF kimi-k3.1-pro-dspark-flare](https://huggingface.co/local-inference-lab/kimi-k3.1-pro-dspark-flare); [issue #398](https://github.com/NVIDIA/hyperflare-inference/issues/398)
- **9-GPU Kimi EXL3 ran with RO off [diff-config]:** "PCIe Relaxed Ordering was OFF (`NVreg_EnablePCIERelaxedOrderingMode=0`)" for its 137.74 tok/s run. — [v9bm4pfnz6-hue/kimi-k31-pro-serve](https://github.com/v9bm4pfnz6-hue/kimi-k31-pro-serve)
- **WRX90 reports, not RO-specific [unconfirmed]:**
  - ASUS WRX90E-SAGE SE with MIwin dual PEX89144: persistent AER errors (BadTLP/BadDLLP, Surprise Down) even with no GPUs — [rtx6kpro 2026-12-18](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-18.md)
  - ASRock WRX90 Evo: recurring Xid79 errors in large switch setups — [same](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-18.md)
  - A working P2P modprobe set (ForceP2P=0x11, RMForceP2PType=1, RMPcieP2PType=1, ReBAR, RO, StreamMemOPs, `pcie_aspm.policy=performance`) — [rtx6kpro 2026-12-12](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-12.md)
- **Driver/RO baseline elsewhere [diff-config]:** one 4× PRO 6000 Server Edition DS V4.1 test ran driver 595.99 with defaults (no RO, no forced P2P). — [FlitAI blog](http://flitai.io/blog/gpuworks-deepseek-v4-1-flash-rtx-pro-6000)

### Inferences
- RO is a stated requirement, but the engine does not hard-enforce it. Expect a lower-speed but working state without it [inference from doctor semantics plus the RO=0 reports].
- On bare-metal WRX90 I found no documented RO failure. On VM passthrough (Proxmox), budget time for RO instability.

### Gaps
- No report pinpoints an RO problem on WRX90 combined with a specific NVIDIA driver version.
- No RO=0 vs RO=1 measurement exists for this TP4 offload package.

---

## Q6. Engine features: speculative decoding/MTP, expert prefetch predictor, dynamic LRU cache, copy/compute overlap, CPU expert compute

### Takeaway
- **Speculative decoding:** yes. The TP4 package uses DFlash2 with 5 drafts, verification widths 1 and 6, and an MXFP8 draft body.
- **Learned prefetch predictor:** yes, plus knapsack VRAM-residency priority.
- **Tiering:** 3 tiers (VRAM / pinned RAM / NVMe), driven by GPU-side persistent workers that do asynchronous transfers.
- **"LRU":** I found no documentation that calls the policy LRU.
- **CPU expert compute:** I found no documented option. A community user believes Flare does not compute on the CPU on a cache miss.

### Cited Findings
- **TP4 speculation [spec]:** "DFlash2, 5 draft tokens (widths 1, 6), MXFP8 draft body, 17 packed graphs (64 token capacity)". TP5 uses 7 drafts (widths 1, 8). — [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md); [gb202 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202/README.md)
- **Speculation is baked in at export [spec]:**
  - The Flare MTP design covers draft/verify/accept and `--include-no-mtp` (export flag).
  - `flare run --mtp-draft-tokens 0` uses non-speculative graphs only if they were exported.
  - `--mtp-max-verification-token-budget` and `--mtp-verification-token-budget` limit the verification capacities used at runtime.
  - Kimi K3.1 Pro defaults to 7 drafts with a packed layout.
  - — [mtp-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/mtp-design.md); [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md); [model-preparation.md](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/main/docs/model-preparation.md)
  - Another lab found that changing draft depth requires re-export, and `--mtp-draft-tokens 0` errored on a core exported with `--mtp-only` — [FlitAI](http://flitai.io/blog/gpuworks-deepseek-v4-1-flash-rtx-pro-6000)
- **Predictor [spec]:** recipe flags `--offload-predictor auto|learned|direct|none` and `--offload-predictor-weights` (default pinned `local-inference-lab/hyperflare-offload-predictors`). This package uses a "learned 91-layer ShadowRecurDepthAttn prefetch predictor with 92-layer knapsack VRAM prioritization". — [recipes model-preparation.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/model-preparation.md); [TP4 README](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw/blob/gb202-tp4-offload/README.md)
- **Same idea on DS V4.1 [diff-config, unconfirmed]:** that core's offload "uses a small baked-in predictor to prefetch/swap MoE data between RAM and VRAM". — [rtx6kpro 2026-12-12](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-12.md)
- **Tiering and overlap mechanism [spec]:**
  - Persistent worker graphs in CUDA Green Contexts (`cuDevSmResourceSplit` SM partitioning) run "device-HBM/host-NUMA expert tiering, epoch reclamation, routing prediction, asynchronous TMA transfers".
  - Transfers are kept "GPU-driven inside captured graphs or persistent workers, or declare explicit asynchronous readiness waits", rather than breaking graphs at layer boundaries.
  - — [core-principles.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/core-principles.md)
  - Kimi recipes also expose `--no-stream-overlap`, which implies stream overlap is on by default — [kimi.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md)
- **KV extension into host RAM [spec]:** `--kv-cache-extend off|auto|ram|<TOKENS>` extends KV pages into host RAM via CUDA VMM, coordinating with `AsyncTransfer` pools. — [cli-design.md v0.7.5](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/cli-design.md)
- **No CPU expert compute [unconfirmed]:** a user "thinks Flare skips CPU inference on a cache miss", comparing it unfavourably with Basalt. — [rtx6kpro 2026-12-21](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-21.md)
- **No runtime fallback by design [spec]:** "Add a runtime fallback (eager execution, Python callback…)" is listed as an anti-pattern. — [core-principles.md](https://raw.githubusercontent.com/NVIDIA/hyperflare-inference/v0.7.5/docs/core-principles.md)

### Inferences
- **CPU usage [inference].** Given the no-fallback, GPU-graph design, a CPU expert-compute path is unlikely in Flare v0.7.5. Host CPU then matters mainly for: pinned DDR5 bandwidth feeding PCIe DMA, ZKV1 CPU compression of the prefix cache, and HTTP/tokenizer work. It does not do MoE math.
  - This makes memory channels and PCIe lanes more important than CPU cores when choosing between EPYC and Threadripper.
- **"Dynamic LRU" [inference].** The README describes a learned predictor plus knapsack priority, not LRU. Whether there is also an LRU-like eviction inside the captured graphs is undocumented.

### Gaps
- No documentation of the eviction policy (LRU or otherwise) or of hit-rate metrics.
- Whether a CPU-expert path exists in any recipe was not verified in code (code search was not possible).

---

## Q7. Official Kimi K3.1 Pro: specs, format, license, hardware, and the quality gap of 1.15 bpw; DeepSeek V4 / V4.1 Flash as a secondary comparison

### Takeaway
- **Official model:** 2.8T total / 104B active MoE; 896 experts with 16 active per token plus 2 shared; 93 layers (69 KDA + 24 Gated DSA); 1,048,576 context; text + image.
- **Native format:** MXFP4 weights with MXFP8 activations (QAT), about **1.56 TB** (1,454.0 GiB stored per the Flare recipe).
- **License:** custom "Kimi K3.1-Pro License". It is permissive. Extra conditions apply to MaaS operators above $20M revenue and to products above 100M MAU or $20M monthly revenue.
- **Hardware for official weights:** 8× B300/GB300-class, or 16× RTX PRO 6000 under Flare.
- **The 1.15 bpw quant's fidelity is author-measured only:**
  - all-token KLD 0.394 nats on 8K windows (Top-1 81.3%)
  - assistant-token KLD 0.049 nats (Top-1 92.6%)
  - GSM8K 97.0% and MMLU-Pro 85.5% on 200-item samples
  - I found no head-to-head benchmark against official-weight scores.
- **DeepSeek V4.1 Flash** has mature 2–4 GPU Flare packages that run several times faster.

### Cited Findings
- **Specs [spec]:** 2.8T total, 104B activated, 93 layers (1 dense), 69 KDA + 24 Gated Sparse-MLA (DSA), 896 experts, 16 selected + 2 shared, 160K vocab, MoonViT-V2 (401M), 1,048,576 context. — [SGLang cookbook](https://docs.sglang.io/cookbook/autoregressive/Moonshotai/Kimi-K3.1-Pro); [PC Watch](https://pc.watch.impress.co.jp/docs/news/2153969.html); [LLMs Blog](https://www.llms.blog/posts/kimi-k3-1-pro-open-weights-license-benchmarks)
- **Format and size [spec]:** "MXFP4 weights, MXFP8 activations, quantization-aware training; total repository files weigh approximately 1.56 TB". — [Neural Brew](https://neuralbrew.ai/en/articles/2026/11/moonshot-releases-kimi-k31-pro-weights-hugging-face); [AICoder](https://aicoder.com/news/news-20261104-kimi-k3-1-pro-open-weights-released-hugging-face-2-8t-mxfp4-license-20m-maas-clause)
  - The Flare recipe gives "1,454.0 GiB stored / 1,401.9 GiB device" for `moonshotai/Kimi-K3.1-Pro@d9e99b07`. 1,454 GiB ≈ 1.561 TB, which is consistent. — [kimi.md](https://raw.githubusercontent.com/local-inference-lab/hyperflare-recipes/main/docs/models/kimi.md)
  - Note: the recipe pins `d9e99b07`, while the E8 quant pins `80aff651`. These are different revisions of the official repo.
- **Release [spec]:** announced 2026-10-23; weights published 2026-11-04/05. — [PC Watch](https://pc.watch.impress.co.jp/docs/news/2153969.html); [S5 Labs](https://s5labs.io/resources/insights/moonshot-kimi-k31-pro-open-weights-20m-maas-license/)
- **License [spec]:**
  - Grant is MIT-like.
  - Clause 2: a MaaS operator whose group has more than $20M revenue over 12 months needs a separate agreement.
  - Clause 3: products above 100M MAU or $20M monthly revenue must display "Kimi K3.1-Pro".
  - Clause 4: these conditions do not apply to internal use.
  - — [LICENSE](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE)
  - The E8 quant carries the same license — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **Hardware for official weights [spec / diff-config]:**
  - vLLM: "TP8 on two GB300 trays or one B300 node, or one MI355X node, for the MXFP4 checkpoint; TP32 on a 4-host TPU slice" — [vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro?hardware=b300&preset=b300_agentx_ep&strategy=single_node_tep)
  - Flare: 16× RTX PRO 6000 Workstation, MXFP4 native, 158.5 tok/s C1 — [HF kimi-k3.1-pro-dspark-flare](https://huggingface.co/local-inference-lab/kimi-k3.1-pro-dspark-flare)
- **Quality of the 1.15 bpw quant [same-model, author-measured]:**
  - 8K windows (128×8K), equal-11 all-token KLD **0.394 nats**: prompt spans 1.074 nats (Top-1 62.99%), assistant spans **0.0495 nats** (Top-1 92.55%)
  - 2K cuts: 0.2885 all-token / 0.0739 assistant
  - KindlingAI panel: 0.374 nats (Top-1 79.7%)
  - Worst domains by all-token KLD: agentic 1.294 and SWE 1.120; their assistant KLD is 0.057 and 0.067
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
  - Author's justification for focusing on assistant tokens: Kimi masks prompt loss in post-training — [rtx6kpro 2026-12-21](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-21.md)
- **Task scores on TP5, temp 1.0 [same-model, diff-config]:**
  - GSM8K 97.0% (194/200), MMLU-Pro 85.5% (171/200)
  - BFCL v4: non-live AST 82.31%, live AST 75.87%, multi-turn base 62.0%, multi-turn long-context 54.0%
  - 1M needle 5/5
  - — [HF main card](https://huggingface.co/brandonmusic/Kimi-K3.1-Pro-E8-1.15bpw)
- **DeepSeek V4.1 Flash Flare options [diff-config]:**

  | Package | GPUs | Size | Measured speed |
  |---|---|---|---|
  | Native MXFP4 unified TP3+TP4 (`local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE`) | 3–4 | 481.38 GiB | TP4 32K decode 478.6 tok/s C1, 4,253 C64 ([README](https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE/blob/gb202/README.md)) |
  | Same model on 4× **Max-Q**, 325 W, Threadripper PRO 9975WX, 512 GB RAM | 4 | — | 817 tok/s C1, 5,037 C64 ([Level1Techs](https://forum.level1techs.com/t/deepseek-v4-1-flash-1017-at-5-037-tok-s-c64-and-817-tok-s-c1-on-4x-rtx-pro-6000-blackwell-max-q-with-nvidia-flare-v0-7-4/262032); [puretensor repo](https://github.com/puretensor/DeepSeek-V4.1-Flash-1214-Flare-4x-RTX-PRO-6000-MaxQ)) |
  | TrellisMX 2.35 bpw TP1/TP2 (1214) | 1–2 | 370.52 GiB | TP2 resident 32K decode 280.7 tok/s C1; TP2-pool (60G VRAM / 160G RAM) 175.1 tok/s C1 ([HF](https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-TrellisMX-2.35bpw-FLARE)) |
  | Same TrellisMX 2.35 on 2× **Max-Q** (AM5 host, 325 W) | 2 | — | 243–248 tok/s C1; 2.65 bpw pool variant 204–222 tok/s; publisher SWE-bench Verified 71/100 vs 72 unquantized ([stondo blog](https://stondo.github.io/posts/deepseek-v4.1-flash-1214-two-rtx-pro-6000-flare/)) |
  | 1017 TrellisMX 3.00 bpw `gb202-tp2-pool` on 2× PRO 6000, **Threadripper 7960X**, 123 GiB RAM | 2 | — | ~87.7–119 tok/s C1 ([rtx6kpro 2026-12-14](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-14.md), unconfirmed) |
  | PRQ 2.45 bpw TP2 (`eidonix`) | 2 | ~366 GiB | needs ≥256 GiB host RAM for 188.8 GiB Engram tables; requires RO and ReBAR ([HF](https://huggingface.co/eidonix/DeepSeek-V4.1-Flash-1214-PRQ-TP2-FLARE)) |

  - The same author (brandonmusic) also published DeepSeek-V4.1-Flash-1214-CSF-Flare, about 200 GB, TP4 — [rtx6kpro 2026-12-15](https://github.com/local-inference-lab/rtx6kpro/blob/master/daily-summaries/2026-12/2026-12-15.md)

### Inferences
- **KLD scale [inference].** A 0.39-nat all-token KLD is large by usual quant standards; for comparison, the DS V4.1 TrellisMX 2.35 bpw quant reports OOD15 KL 0.0387. The metrics and panels differ, so this is not like-for-like. The quant's case rests on the low assistant-token KLD and on task scores. Expect noticeable degradation on long prompt-heavy agentic and SWE contexts, unproven either way [inference].
- **Speed versus DS V4.1 Flash [inference].** On 2–4 Max-Q cards, the measured C1 numbers are:
  - DS V4.1 Flash: about 240–820 tok/s
  - Kimi E8 TP4 offload: about 40–48 tok/s
  - That is a ~5–20× speed gap in exchange for a much larger model (2.8T vs ~0.55–0.75T backbone).

### Gaps
- No official Moonshot benchmark scores were fetched for a direct comparison with the quant's GSM8K/MMLU-Pro/BFCL. Those quant numbers are 200-item samples at temp 1.0.
- No Artificial Analysis page for the quant was found.
- No DeepSeek V4 (non-.1) Flash quant was examined beyond its recipe listing.
