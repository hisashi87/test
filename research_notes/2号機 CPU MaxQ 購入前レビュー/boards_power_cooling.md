# Boards, systems, power and cooling for 12/8-channel DDR5 + 2–4× RTX PRO 6000 Blackwell Max-Q (Japan, as of 2026-12-22)

Labels used: **[spec]** = manufacturer/vendor specification; **[3rd-party]** = third-party measurement or report; **[est]** = my estimate/arithmetic; **[unconfirmed]** = plausible but no source verified it.

## SP5 single-socket boards: slots, spacing, lane sharing, memory speed; can H13SSL-NT take 4 GPUs?

### Takeaway
No common SP5 board found gives **12 populated DIMMs + four 2-slot GPUs plugged straight into four Gen5 x16 slots**. Supermicro H13SSL-NT/H14SSL-N(T) have 12 DIMMs but only 3 electrical x16 slots at single-slot pitch, so 3 Max-Q fit directly. A 4th Gen5 x16 link can only come from the MCIO connectors through cables and an adapter, which is unverified. ASRock Rack GENOAD8X-2T/TURIND8-2T take four 2-slot cards directly (slots 0/2/4/6), but they wire only 8 of 12 memory channels and need a 9-bracket case. Gigabyte MZ33-AR1 has 12 channels and 4 Gen5 x16 slots, but two of them sit next to each other.

### Cited Findings
**Supermicro H13SSL-N / H13SSL-NT**
- [spec] 3× PCIe 5.0 x16 (CPU SLOT1/3/5) + 2× PCIe 5.0 x8 (SLOT2/4); 2× M.2 PCIe 5.0 x4; MCIO: 2× PCIe 5.0 x8 + 1× PCIe 5.0 x8/SATA hybrid. Memory: 12 DIMMs 1DPC. With EPYC 9004 it runs DDR5-4800. With EPYC 9005 it runs 6000 MT/s on board rev 2.00 and 6400 MT/s on rev 2.01 or later. EPYC 9005 needs board rev 2.x. — [Supermicro manual MNL-2545](https://www.supermicro.com/manuals/motherboard/H13/MNL-2545.pdf); [H13SSL-NT product page](https://www.supermicro.com/en/products/motherboard/H13SSL-NT)
- [spec] The QRG for the original revision lists "up to a 400 W TDP" SP5 CPU and DDR5-4800 — [H13SSL QRG](https://www.tpole.it/wp-content/uploads/2025/04/DM_H13SSL-NT.pdf)
- [spec] H13SSL-NT uses 2× 10GBase-T (Broadcom BCM57416). H13SSL-N uses 2× 1GbE BCM5720 — [MNL-2545](https://www.supermicro.com/manuals/motherboard/H13/MNL-2545.pdf)
- Some third parties list the M.2 slots as "PCIe 4.0 x4" ([Geizhals](https://geizhals.de/supermicro-h13ssl-nt-retail-mbd-h13ssl-nt-o-a2952750.html), [TMC](https://www.tmc-uk.com/motherboards/supermicro-h13ssl-nt-amd-epyc-motherboard)). The Supermicro manual says PCIe 5.0 x4. This conflict may come from board revisions.
- [3rd-party, from the block diagram] Lane map: G0 = 4 PCIe3 lanes to the BCM57416 10GbE (12 unused); **G1 = SLOT2 x8 + SLOT4 x8**; **G2 = SLOT3 x16**; G3 = M.2-H1/H2 x4 each; P0 = JMCIO3 x8 + 8 SATA; **P1 = JMCIO1 x8 + JMCIO2 x8**; **P2 = SLOT1 x16**; **P3 = SLOT5 x16** — [Level1Techs forum post reading the H13SSL-NT block diagram](https://forum.level1techs.com/t/amd-sp5-genoa-motherboards-from-the-usa-now-available-on-newegg/193980?page=2). This means 10GbE and M.2 do **not** share lanes with the x16 slots.
- [3rd-party] H13SSL-N slots are "3× x16 + 2× x8, consecutive", with a 20.05 mm pitch, so they hold **3 double-width cards** — [ninabot hardware-notes](https://github.com/ninabot-ch/intel-arc-pro-benchmarks/blob/main/hardware-notes.md)
- [3rd-party] A Level1Techs user advises Supermicro boards for full-size GPUs because "you'll lose a lot of slots with the card overhang". The same user says PCIe 5.0 risers are "not advised". Another reply points to C-Payne "MCIO PCIe gen5 Host Adapter x16 (retimer)" (EUR 240) and "MCIO PCIe gen5 Device Adapter x8/x16", which takes 2 MCIO 8i inputs and gives one x16 slot — [Level1Techs HPC build thread](https://forum.level1techs.com/t/hpc-build/223627); [C-Payne device adapter](https://c-payne.com/products/mcio-pcie-gen5-device-adapter-x8-x16)

**Supermicro H14SSL-N / H14SSL-NT (successor)**
- [spec] ATX 12"×10.1". Supports EPYC 9005/9004 up to **500 W TDP**. 12 DIMMs, 1DPC: DDR5-6400 with 9005 (1R/2R 6400-grade DIMMs) and 4800 with 9004. Same slot set as H13: **3× PCIe 5.0 x16 + 2× PCIe 5.0 x8**. 2× M.2 PCIe 5.0 x4. MCIO: 1 hybrid x8/SATA + 2× x8/SATA. H14SSL-NT adds 2× 10GBase-T (BCM57416) — [H14SSL-N page](https://www.supermicro.com/en/products/motherboard/h14ssl-n); [H14SSL-NT page](https://www.supermicro.com/en/products/motherboard/h14ssl-nt?x=1); [MNL-2821](https://www.supermicro.com/manuals/motherboard/H14/MNL-2821.pdf)

**ASRock Rack GENOAD8X-2T/BCM and TURIND8(X)-2T**
- [spec] EEB 12.63"×13". **8 DIMM slots (8-channel)**. GENOAD8X runs DDR5-4800 (manual), up to 400 W TDP. Slots: SLOT0–6 are PCIe 5.0 x16 (0/2/4/6 also CXL), SLOT7 is PCIe 5.0 x8. **SLOT1 shares lanes with MCIO4 + M2_2 and drops to x8 when those are populated.** SLOT7 shares lanes with MCIO1/2. 2× 10GbE BCM57416 on separate PCIe Gen3 x4 (P4) lanes — [ASRock Rack spec](https://www.asrockrack.com/general/productdetail-print.asp?model=GENOAD8X-2T%2FBCM); [GENOAD8X manual](https://download.asrock.com/Manual/GENOAD8X-2TBCM.pdf)
- [spec] The Turin-generation board (TURIND8X-2T manual; ASRock Rack 2025 Q2 EPYC 9005 brochure) supports DDR5-6400 on 8 DIMMs and up to 500 W, with the same 7×x16 + 1×x8 layout — [TURIND8X-2T manual](https://download.asrock.com/Manual/TURIND8X-2T500W.pdf); [ASRock Rack 2025Q2 brochure](https://www.asrockrack.com/general/2025Q2AMDEPYC9005.pdf)
- [3rd-party] GENOAD8X pitch is 20.2 mm. It takes **4 double-width cards**, but "its eight consecutive slots push the fourth card's cooler into a ninth bracket position". A 4U rack case (8 positions) cannot fit this, so it is "tower-only". It also has Phison PS7101 redrivers — [ninabot hardware-notes](https://github.com/ninabot-ch/intel-arc-pro-benchmarks/blob/main/hardware-notes.md)

**Gigabyte MZ33-AR1 (Rev 3.x)**
- [spec] E-ATX 304.8×330.2 mm. EPYC 9005/9004 cTDP up to 500 W. **24 DIMMs, 12-channel.** EPYC 9005: DDR5-5200 at 1DPC, 4400 (1R)/4000 (2R) at 2DPC. EPYC 9004: 4800 at 1DPC. **4× PCIe x16 Gen5 slots located at Slot_3, 4, 6, 7.** MCIO: 2× 8i Gen5 x8/SATA, 3× 8i Gen5 x8, 1× 8i Gen4 x8. 1× M.2 Gen4. 2× 10GbE BCM57416. BIOS can bifurcate each slot to x16/x8x8/x4x4x4x4 — [Gigabyte MZ33-AR1](https://www.gigabyte.com/Enterprise/Server-Motherboard/MZ33-AR1-rev-3x); [datasheet](https://download.gigabyte.com/FileList/DataSheet/GIGABYTE%20MZ33-AR1%20(Rev.%203.x)_datasheet.pdf?v=8aa9c1871442bd2b90cba5796e5060ff); [manual](https://download.gigabyte.com/FileList/Manual/server_manual_mz33ar1_e_v3.0.pdf?v=1bb5e694edc0f667add839e7409b6c35)
- [3rd-party] On a Gigabyte SP5 board discussed on Level1Techs, "you cannot have a full length PCIe card without interference with the RAM DIMMs". The thread does not clearly say which Gigabyte model, so treat this as **unconfirmed for MZ33-AR1** — [Level1Techs](https://forum.level1techs.com/t/hpc-build/223627)

**ASUS K14PA-U12**
- [spec] CEB 12"×10.5". 12 DIMMs (DDR5-4800 with 9004 per the 2023 datasheet). **Only 3× PCIe 5.0 x16 slots** (P1/P2/P3). 8 MCIO Gen5 connectors. 2× SFP28 25GbE (BCM57414 on PCIe Gen3 x8) — [K14PA-U12 manual](https://dlcdnets.asus.com/pub/ASUS/server/K14PA-U12/Manual/E28198_K14PA-U12_UM_V3_WEB.pdf); [datasheet](https://dlcdnets.asus.com/pub/ASUS/server/K14PA-U12/Datasheet/DataSheet_K14PA-U12_20230925.pdf)

**Gigabyte MZ73** (dual-socket) was not researched; see Gaps.

### Inferences
- **H13SSL-NT with 4 GPUs, no board swap [est/unconfirmed]:** Slots 1, 3 and 5 each give a Gen5 x16 link from a separate CPU root (P2, G2, P3). A 2-slot card in slot 1 covers slot 2, and one in slot 3 covers slot 4. The card in slot 5 hangs past the board edge, so the case needs ≥8 bracket positions. The only spare x16 worth of CPU lanes is **P1 (JMCIO1 + JMCIO2, 2× x8)**. In principle 2× MCIO 8i cables into an MCIO-to-x16 device adapter (e.g. C-Payne x8/x16) could give a 4th Gen5 x16 GPU mounted off-board (vertical bracket or riser area). This needs all of the following: BIOS support for running both MCIO ports as one x16 link (default is x4x4 NVMe), Gen5 signal integrity over the cable (a retimer may be needed), a power feed to the adapter slot, and physical mounting. Supermicro does not document this. The fallback is a Gen5 x8 link from slot 2 or 4 via a riser, since G1 only gives x8 per slot. This would also use up the MCIO ports otherwise used for U.2 NVMe.
- **Smallest change that keeps 12 channels:** keep the H13SSL-NT and add the MCIO→x16 adapter path above, after checking board revision (≥2.01 for DDR5-6400 with 9005, ≥2.0 for 9005 at all). Alternatives: (a) Gigabyte MZ33-AR1, which also has 12 channels but has two adjacent x16 slots (3/4), so one GPU still needs a riser or MCIO path; (b) GENOAD8X/TURIND8-2T, where four cards fit directly but memory drops to 8 channels (−33% theoretical bandwidth); (c) a 3-GPU configuration.
- Only one 2-slot card fits per two slot positions on 20 mm pitch. Max-Q is a blower, so cards can sit adjacent, but see the cooling section for thermal limits.

### Gaps
- No primary source found for H13SSL physical form factor and slot positions vs case brackets (third-party pitch only). No Supermicro document confirms JMCIO1+2 can be bonded to x16 for a GPU.
- Gigabyte MZ73 (dual SP5) slot layout was not researched. GENOAD8X/TURIND8 real-world DIMM-latch clearance with four Max-Q is not confirmed. The ASRock "TURIND8-2T" product page was not opened (only the TURIND8X-2T manual and brochure).
- No ServeTheHome review of a 4-GPU H13/H14SSL build was found.

## ASUS Pro WS WRX90E-SAGE SE: slots, sharing, recommended slots, NUMA, PCIe switch

### Takeaway
All 7 slots come directly from the Threadripper PRO CPU, each on its own root port, and there is no PCIe switch. Six slots are Gen5 x16; slot 6 is x8 because its other lanes go to M.2_3/M.2_4. ASUS recommends slots **1/3/5/7** for 4 GPUs and **1/4/7** for 3. For 2 GPUs, any two of 1–5 or 7 works; 1+4 or 1+5 leaves the most air gap [est]. Memory is 8-channel RDIMM.

### Cited Findings
- [spec] TR PRO 9000/7000 WX: "6 x PCIe 5.0 x16 slots, 1 x PCIe 5.0 x16 slot (x8 mode)". 8 DIMMs, 8-channel. 4× M.2 PCIe 5.0 x4 from the CPU. 2× SlimSAS PCIe 4.0 x4 and 4 SATA from the WRX90 chipset — [ASUS tech spec](https://www.asus.com/motherboards-components/motherboards/workstation/pro-ws-wrx90e-sage-se/techspec); [ASUS manual E27563](https://dlcdnets.asus.com/pub/ASUS/mb/SocketsTR5/Pro_WS_WRX90E-SAGE_SE/E27563_Pro_WS_WRX90E-SAGE_SE_EM_V4_WEB.pdf)
- [spec, block diagram in manual] Slot#2 = P1[0:15], #3 = P2, #4 = P3, #5 = G1 (redriver), #6 = G0[0:7] x8 (redriver), #7 = G2 (redriver). M.2_1/2 = G3[4:7]/[8:11]. **M.2_3/4 = G0[8:15]**, which is why slot 6 runs x8. 10GbE X710 runs on PCIe Gen3 x4 — [ASUS manual](https://dlcdnets.asus.com/pub/ASUS/mb/SocketsTR5/Pro_WS_WRX90E-SAGE_SE/E27563_Pro_WS_WRX90E-SAGE_SE_EM_V4_WEB.pdf). Slot#1 = P0 per [Level1Techs](https://forum.level1techs.com/t/need-help-root-complex-on-asus-pro-ws-wrx90e-sage-se/235983).
- [spec] Recommended VGA configuration: **3-way = slots 1, 4, 7; 4-way = slots 1, 3, 5, 7.** Bifurcation is x4x4x4x4 on slots 1–5 and 7, x4x4 on slot 6. Slots 1, 3, 5 and 7 are therefore all full x16 Gen5. When two or more graphics cards are installed, the PCIE_8P_PWR connectors must be connected or BIOS halts — [ASUS manual](https://dlcdnets.asus.com/pub/ASUS/mb/SocketsTR5/Pro_WS_WRX90E-SAGE_SE/E27563_Pro_WS_WRX90E-SAGE_SE_EM_V4_WEB.pdf)
- [3rd-party reseller summary] "No expansion slot shares lanes with an M.2 or SlimSAS port". Board has 24-pin + six 8-pin (2× CPU, 2× PCIe-to-CPU, 2× PCIe) — [Tech Syndicate](https://tech-syndicate.co.uk/products/asus-pro-ws-wrx90e-sage-se-eeb-workstation-motherboard). This conflicts slightly with the diagram, where slot 6 is reduced because G0 also feeds M.2_3/4. The precise statement: slot 6 is fixed at x8 whether or not the M.2 slots are used.
- [3rd-party] Pitch 20.3 mm. Four double-width cards fit in 8 bracket positions — [ninabot hardware-notes](https://github.com/ninabot-ch/intel-arc-pro-benchmarks/blob/main/hardware-notes.md)
- [3rd-party] Every x16 slot is on a different top-level root, so NCCL topology shows **NODE** at best. "The bottom slot shares its root with the onboard 10g, and slots 1 and 3 at least share root with the m2 slots." There is no PCIe switch; 4 GPUs cannot share one root complex except via x4 bifurcation — [Level1Techs root-complex thread](https://forum.level1techs.com/t/need-help-root-complex-on-asus-pro-ws-wrx90e-sage-se/235983)
- [3rd-party] ASUS support confirmed slots 4, 5 and 7 are acceptable for 3 GPUs and advised against riser or extension cables — [ROG forum](https://rog-forum.asus.com/t5/gaming-motherboards/asus-pro-ws-wrx90e-sage-se-motherboard-gpu-placement/td-p/1050206)
- [3rd-party measurement] A 4× Max-Q system on WRX90E-SAGE SE (BIOS 1317, TR PRO 9965WX) reports **1 NUMA node**, all 4 GPUs at Gen5 x16 (bus 01, c1, e1, f1) — [Local Inference Lab bench mY37E7CJd6IK](https://docker.local-inference-lab.ai/bench/collectives/mY37E7CJd6IK)

### Inferences
- [est] For 2 GPUs, slots 1 and 5 (or 1 and 7) give full x16 Gen5 with maximum spacing. For 4 GPUs, use 1/3/5/7, which leaves no air gap between cards (see cooling).
- [est] Default 1 NUMA node is what the measured system shows. TR PRO may expose NPS settings in BIOS, but none was confirmed for this board.

### Gaps
- BIOS NPS/NUMA option names and values on WRX90E-SAGE SE were not found in a primary source.
- Measured DDR5 speeds with 8× RDIMM on TR PRO 9000 were not researched here.

## Complete systems / BTO in Japan and OEM towers with 4× Max-Q

### Takeaway
Japanese 4× Max-Q systems are published at roughly ¥7.7M–¥25M. Almost all are 8-channel Xeon or Threadripper PRO, or dual-Xeon. **I found no published Japanese BTO with 12-channel single-socket EPYC plus 4× Max-Q.** The OEM towers rated for 4× Max-Q are HP Z8 Fury G6i, Lenovo ThinkStation PX, Dell Precision 7960 and Dell Pro Precision 9 T6.

### Cited Findings
- [spec/price] **テガラ** PC-TAAA254413, rackmount-capable tower: Xeon 6731P (32C, DDR5-6400 8ch), 512 GB (64 GB×8), 4× Max-Q, 2800 W Titanium. Supplied with a 16A 250V C19–C20 cable; assumes **200 V L6-20, one circuit, server room ≤25 °C**. Reference price **¥9,878,000** incl. tax — [Tegsys case](https://www.tegsys.net/case/example/78144)
- [spec/price] **アプライド** HPC-XS6530x2AL3Q2TTSD: 2× Xeon Gold 6530, 256 GB (32 GB×8) DDR5-5600, 4× Max-Q, tower 436×720×175 mm, 2,000 W (200 V) redundant PSU, **¥14,999,800** incl. tax — [Applied](https://www.applied.ne.jp/rs/lp/rtx-pro6000workstation)
- [spec/price] **UNITCOM (パソコン工房 iiyama PC)** SOLUTION-W110-LCTP9Z-BQQX: TR PRO 9995WX, 512 GB (64 GB×8) DDR5 RDIMM, 4× Max-Q, 360 mm AIO, full tower, from **¥25,098,000** — [pc-koubou](https://www.pc-koubou.jp/products/detail.php?product_id=1170963). Two-card models at ¥5.3M–6.0M — [UNITCOM press release 2025-08-21](https://www.unitcom.co.jp/info/press/2025082102.pdf)
- [spec] **HPCテック** HPCT WCX61P-4GP/SP: full-tower "silent" 1CPU+4GPU, Xeon 6700P/6500P (≤350 W), 8 DIMMs DDR5-6400, 7× PCIe 5.0 x16 + 1× x8, 2× 10GbE X710, **1300 W Titanium ×2, AC 100 V/200 V**, recommended ambient ≤25 °C. With 4 GPUs, no SATA storage is possible. Price by web quote — [HPC Tech](https://www.hpctech.co.jp/product/hpct_wcx61p-4gp_ap)
- [spec] **日本コンピューティングシステム** VCXW-W4USR08H1401: Xeon 600 (LGA4710-2), DDR5-6400, up to 4× 2-slot GPUs, tower/4U, redundant PSU — [JCS](https://www.jcsn.co.jp/jcs-news-202609-vcxw-w4usr1401)
- [spec/price] **ジーデップ・アドバンス** GSV-IGRSM-2U4G: 2U rack, 2× Xeon 6960P, up to 4× Max-Q, 2× 2600 W Titanium (1+1) on 200 V. Standard model **¥15,257,990** incl. tax (listed spec shows 2× Max-Q). **4× Max-Q requires ambient ≤25 °C** — [GDEP](https://www.gdep.co.jp/products/list/v/686494a7194f8)
- [spec/price] **テックウインド (Supermicro)** SYS-551A-T: 5U/full tower, X13SWA-TF (W790), Xeon W-3400/3500, 16 DIMMs (4800), 6× PCIe 5.0 x16, up to 4 double-width GPUs, 2000 W Platinum (AC 100–264 V), **200 V recommended**. Reference config (w5-3525, 512 GB, 4× Max-Q) **¥7.7M** incl. tax — [Tekwind](http://www.tekwind.co.jp/SPM/information/entry_1344.php)
- [spec] Supermicro AS-5126GS-TNRT: 5U dual-SP5, 24 DIMMs DDR5-6400, 8 double-width GPUs direct-attached (dual root, 4 per CPU), 2700 W PSUs (200–240 V only). Its GPU list names RTX PRO 6000 **Server** Edition, not Max-Q — [Supermicro datasheet](https://www.supermicro.com/en/products/system/datasheet/as-5126gs-tnrt); [manual spec](https://www.supermicro.com/en/support/manuals/product/system/as-5126gs-tnrt-tnrt2/Content/appendix/warnings/system-specifications-as-5126gs.htm). Supermicro AS-531AW-TC (TR PRO mid-tower) supports at most 2 double-width GPUs — [Supermicro](https://www.supermicro.com/en/products/system/datasheet/as-531aw-tc)
- [spec] **HP Z8 Fury G6i**: single Xeon 600 (≤86C), DDR5-6400 ECC up to 2 TB, up to 4× Max-Q, up to 9 PCIe slots. Z8 Fury G5 also takes 4× Max-Q (option B11E9AA, max qty 4) — [HP](https://www.hp.com/us-en/workstations/z8-fury.html); [HP G5 QuickSpecs](https://www8.hp.com/h20195/v2/GetDocument.aspx?docname=c08481500). [3rd-party] G6i has 4× Gen5 x16 on one CPU. Each PSU gives 1,350 W at 115 V or 1,700 W at 200 V+, up to 2,700 W aggregate. G5 has 2× Gen5 + 2× Gen4 x16 — [sourceit.com.sg](https://sourceit.com.sg/blogs/news/one-vs-four-rtx-pro-6000-oem-workstation-design)
- [spec] **Lenovo ThinkStation PX**: dual Xeon, model 30EYS0QJ00 with 4× Max-Q, 2× 1850 W in team mode — [Lenovo PSREF](https://psref.lenovo.com/Detail/ThinkStation_PX?M=30EYS0QJ00). [3rd-party] Cards are split across sockets, the 4th card sits in a Gen4 slot, and team mode gives "up to 2350W". ThinkStation P8 (TR PRO) supports 3× Max-Q — [sourceit](https://sourceit.com.sg/blogs/news/one-vs-four-rtx-pro-6000-oem-workstation-design)
- [3rd-party] Dell Precision 7960 takes 4× Max-Q (2× Gen5 x16 + 2× Gen4 x16; 2,200 W at its full rating needs 180 V+). Dell Pro Precision 9 T6 takes 5× 300 W GPUs with 2,400 W at 200–240 V. Dell Pro Max Tower T2 has no Max-Q option — [sourceit](https://sourceit.com.sg/blogs/news/hp-vs-lenovo-vs-dell-vs-asus-rtx-pro-6000-workstation); [eurokommerz](http://eurokommerz.at/blog/four-rtx-pro-6000-max-q-workstation)
- [3rd-party] **ASUS ExpertCenter Pro ET900N G3 is a GB300 DGX Station-class system**, not a Max-Q tower. ET900A X9 (TR PRO) supports four 2-slot cards with 1,650/2,000 W, but ASUS does not list RTX PRO 6000 for it — [sourceit](https://sourceit.com.sg/blogs/news/hp-vs-lenovo-vs-dell-vs-asus-rtx-pro-6000-workstation)

### Inferences
- [est] Every published 4× Max-Q system is 8-channel per socket, or dual-socket with 8 channels each (Lenovo PX, Applied). A 12-channel single-socket EPYC with 4× Max-Q would need a custom order (e.g. GPU-server vendors building on SP5) or a self-build.
- [est] Every Japanese vendor that states conditions for 4× Max-Q requires **200 V and ambient ≤25 °C** (Tegara, GDEP, Tekwind, HPC Tech recommendation).

### Gaps
- No published pages found for HPCシステムズ, サイコム, or Gigabyte W-series 4× Max-Q in Japan. Japanese prices for Dell, HP and Lenovo with 4× Max-Q were not found; they are quote-only.

## GPU-to-GPU P2P on RTX PRO 6000 (no NVLink): support, IOMMU/ACS, Relaxed Ordering

### Takeaway
PCIe P2P works on RTX PRO 6000. NVIDIA states that bare-metal Linux P2P is **not supported with the IOMMU in translated mode**, and that ACS must not redirect peer traffic. The fix is `iommu=pt`, or IOMMU off, plus ACS off. That fixed a documented NCCL hang on WRX90 + 2× RTX PRO 6000. On WRX90 + 4× Max-Q, forcing GPU Relaxed Ordering removed an all-to-all collapse but made custom-transport and p2pmark runs stall, with all GPUs 100% busy and no progress. That run used a translated IOMMU, which is itself an unsupported setting.

### Cited Findings
- [spec] "On Linux specifically, CUDA and the display driver do not support IOMMU-enabled bare-metal PCIe peer-to-peer memory transfer… The IOMMU must be disabled when running Linux on a bare metal system to prevent silent device memory corruption." ACS "redirects all PCI point-to-point traffic through the CPU root complex" — [CUDA Programming Guide 3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/multi-gpu-systems.html)
- [spec] NCCL: avoid translated IOMMU for GPU P2P. ACS "can cause… a significant performance reduction or even a hang". Disable it per bridge with `setpci -s <bdf> ECAP_ACS+0x6.w=0000`. Check with `nvidia-smi topo -p2p p` — [NCCL troubleshooting](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html); `NCCL_P2P_LEVEL` values — [NCCL env](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [3rd-party] NCCL P2P hung on the first collective with 2× RTX PRO 6000 WS on WRX90E-SAGE SE. `NCCL_P2P_DISABLE=1` worked around it. The final fix was **disabling IOMMU and ACS (BIOS + kernel)** — [NVIDIA forum](https://forums.developer.nvidia.com/t/nccl-p2p-hang-on-dual-rtx-pro-6000-blackwell-workstation-edition-wrx90e-sage-se/365048)
- [3rd-party] With 2× RTX PRO 6000 WS, simpleP2P failed verification and stalled with GPUs at 100%. It was fixed by `iommu=pt`, after which simpleP2P measured 49.79 GB/s — [cuda-samples #390](https://github.com/NVIDIA/cuda-samples/issues/390)
- [3rd-party measurement] **WRX90E-SAGE SE, BIOS 1317, TR PRO 9965WX, 4× Max-Q, kernel 6.8.0-147, IOMMU translated (DMA-FQ), driver 615.71.09**: stock run (config A) uses NCCL 2.30.7 with `NCCL_P2P_LEVEL=SYS` — [mY37E7CJd6IK](https://docker.local-inference-lab.ai/bench/collectives/mY37E7CJd6IK). With `NVreg_EnablePCIERelaxedOrderingMode=1`: "with RO the SM all-to-all collapse disappears… **b12x transports and p2pmark stalled under RO (all GPUs 100% busy, no progress)**" — [YrXewlhzb9jr](https://docker.local-inference-lab.ai/bench/collectives/YrXewlhzb9jr). Both pages were reachable; only excerpts were read, not the full numeric tables.
- [3rd-party] On 4× RTX PRO 6000 **Server** Edition + EPYC 9335, P2P was enabled with `NVreg_RegistryDwords="ForceP2P=0x11;RMPcieP2PType=1"` (the second key raised throughput 52.5→56.4 GB/s). In that setup NCCL took 26.8–52.4% of GPU-busy time at TP=4 — [vLLM RFC #56128](https://github.com/vllm-project/vllm/issues/56128)
- [3rd-party] P2P also needs Above-4G decoding and Resizable BAR. `iommu=pt` "removes DMA isolation" — [aikitoria P2P README](https://github.com/aikitoria/open-gpu-kernel-modules); [ete.ua](https://ete.ua/en/p2p-iommu-acs-nccl-rtx-pro-6000-max-q)

### Inferences
- [est] The RO hang report is confounded: it ran with translated IOMMU, which NVIDIA does not support for P2P. Do not enable driver-level RO on WRX90 until it has been re-tested with `iommu=pt` or IOMMU off.
- [est] On both SP5 and WRX90, every GPU slot is on its own root port with no switch, so P2P traffic crosses the CPU's internal fabric (NODE/PHB). Expect the ~50–56 GB/s per-pair class seen in the reports above, not switch-local PIX.

### Gaps
- No published RO results for EPYC SP5 with 4× Max-Q. No NVIDIA statement on official RO support for RTX PRO 6000.

## Power: system peak/transient, HELA 2500Rz at 100 V vs 200 V, Japanese circuits, UPS

### Takeaway
The HELA 2500Rz claim is **verified and refined**: 2500 W needs 200–240 V input, 1650 W needs 103–264 V, and 1350 W is guaranteed from 90 V. A 4× Max-Q + 400 W EPYC build draws roughly 1.9 kW DC and ~2.1 kW AC [est]. That **requires 200 V** in Japan, because a 100 V 15 A outlet allows 1500 W, or about 1200 W continuous.

### Cited Findings
- [spec] RTX PRO 6000 Max-Q: TBP 300 W, 1× PCIe CEM5 16-pin, 4.4"×10.5" dual slot, active cooling — [NVIDIA datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/workstation-datasheet-blackwell-rtx-pro-6000-max-q-nvidia-us-5349650-web.pdf)
- [spec] EPYC 9575F: 64C, default TDP **400 W**, cTDP 320–400 W, 12-channel DDR5-6400, 128 PCIe 5.0 lanes — [AMD](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9575f.html); [SPEC cTDP table](http://www.spec.org/cpu2017/flags/Supermicro-Platform-Settings-V1.2-Turin-revD.html)
- [spec] **SilverStone HELA 2500Rz (SST-HA2500R-PM)**: input **2500 W @ 200–240 Vrms; 1650 W @ 103–264 Vrms; 1350 W @ 90–264 Vrms**. +12 V 208.3 A. Efficiency 89–91% at 20–100% load. Cybenetics Platinum, 4× native 12V-2x6. 150×86×200 mm. Tekwind notes: under 1300 W on a household 1500 W outlet; the Japan-bundled cable is **100 V/15 A only**; no 200 V or 100 V/20 A cable is included — [Tekwind](https://www.tekwind.co.jp/SilverStone/products/entry_19358.php)
  - Note: Tekwind also writes that 2500 W at 100 V "needs ≥19 A, use a 20 A environment". This contradicts its own input table, which gives 2500 W only at 200 V, and the arithmetic (2500 W ÷ 0.9 ÷ 100 V ≈ 28 A). Treat that sentence as erroneous.
- [spec] ATX 3.1 requires PSUs to tolerate 200% excursions for 100 µs — [XPG](https://www.xpg.com/rs/knowledgehub/power-supply-unit/99)
- [3rd-party] A Level1Techs user ran 4× Max-Q + WRX90 on one 1600 W PSU. Power-offs occurred and the plug got hot, so the user concluded "a single PSU was not sufficient" — [Level1Techs](https://forum.level1techs.com/t/wip-blackwell-rtx-6000-pro-max-q-quickie-setup-guide-on-ubuntu-24-04-lts-25-04/230521/320)
- [3rd-party] Validated or integrator 4× Max-Q PSUs: VRLA 2800 W; Exxact 2500 W; Tegara 2800 W Titanium on 200 V — [VRLA](https://vrlatech.com/4x-rtx-pro-6000-max-q-vs-workstation-edition-thermal-test); [Exxact](https://www.exxactcorp.com/blog/news/exxact-validates-4x-nvidia-rtx-pro-6000-blackwell-max-q-in-a-workstation); [Tegsys](https://www.tegsys.net/case/example/78144)
- [3rd-party/JP] Japanese outlets: 15 A/125 V, so 1500 W at 100 V; continuous use ~80% (12 A, ~1200 W). The limit is per circuit, not per outlet. 2× Max-Q + TR PRO ≈ 1,120 W AC / 11.2 A fits a dedicated 100 V circuit. **Max-Q ×3 and above does not work on 100 V.** A Supermicro 2000 W PSU gives 1000 W at 100–127 V. A single-phase 3-wire panel allows a 200 V circuit (licensed electrician required). A dedicated outlet costs from about ¥15k and a new breaker about ¥20k — [TodoONada](https://todoonada.co.jp/blog/gpu-workstation-office-power-200v/)
- [spec/JP] Typical branch breaker is 20 A, outlet 15 A — [Panasonic](https://panasonic.jp/support/useful/basic.html). 200 V outlet shapes: 15 A tandem, 20 A エルバー, NEMA L6-20 locking — [hayamihyou](https://hayamihyou.net/outlet); [American Denki 3220-L6](https://www.americandenki.co.jp/products/10rcpt/10rcpt/020amp). The 内線規程 requires a dedicated branch circuit for equipment above 10 A — [Daiichi Denka](https://daiichi-mottainai.com/electricity)
- [spec] Example of a 200 V UPS: APC Smart-UPS RT 5000 (Fsas PY-UPAC5K3), 5200 VA/4600 W, online double-conversion, input NEMA L6-30P, outputs L6-20R×2 + L6-30R×2 — [Fsas](https://www.fsastech.com/ja-jp/products/primergy/peripheral/ups/pdf/py-upac5k3.pdf)

### Inferences
- [est] **Load budget, 4× Max-Q + EPYC 9575F:** GPUs 1200 W + CPU 400 W + 12 RDIMM ~100–150 W + board/BMC/NIC/NVMe/fans ~100–150 W ≈ **1.8–1.9 kW DC**. Divided by ~0.91 efficiency, that is ≈ **2.0–2.1 kW AC (~10 A at 200 V; ~21 A at 100 V, impossible on 15 A)**.
- [est] For 2× Max-Q: ≈ 1.2–1.3 kW DC ≈ 1.35–1.45 kW AC. This is above the 1200 W continuous guideline on 100 V/15 A, so use a dedicated 20 A 100 V circuit or 200 V.
- [est] The HELA 2500Rz has about 25% headroom at 200 V. At 100 V it is capped at 1350 W (1650 W only if the line holds ≥103 V, which is not guaranteed on Japanese 100 V). So at 100 V it can carry only 2× Max-Q.
- [est] Transient load: GPU millisecond-scale excursions over 300 W TBP are not published for Max-Q. ATX 3.1 PSUs cover 2× rating for 100 µs, so a 2500 W ATX 3.1 unit is adequate at 200 V.
- [est] 200 V circuit: single-phase 200 V **20 A dedicated** (エルバー or NEMA L6-20 locking) with a matching C19/C20 or C13/C14 cable of correct gauge (check the HELA's AC inlet type; see Gaps).
- [est] UPS: about 2.1 kW continuous plus margin points to a **≥3 kVA / 2.7 kW 200 V online UPS**. 5 kVA gives runtime margin. A 100 V 1.5 kVA UPS is insufficient.

### Gaps
- HELA 2500Rz AC inlet type (C20 vs C14) was not found. SilverStone's global page did not render its specs. Measured wall power of a 4× Max-Q + 9575F system was not found. Alternative PSUs (Super Flower, Seasonic, FSP 2.5–3 kW) were not researched individually beyond the integrator choices above.

## Cooling: ARCTIC Freezer 4U-SP5 vs 400 W, Noctua, case fit, heat and noise

### Takeaway
ARCTIC's marketing figure is 360 W TDP. ARCTIC support says the SP5 version was lab-tested to 400 W, and Phoronix ran a 400 W EPYC 9655 for 8 h with results close to a 360 mm AIO. A sustained 400 W 9575F is plausible with good case airflow but has the least margin of any option. **Noctua NH-U14S TR5-SP6 does not fit SP5 (sTR5/SP6 only)**, so it is an option only for WRX90. Four stacked Max-Q blowers are the real thermal problem: inner cards throttle in ordinary towers.

### Cited Findings
- [spec] ARCTIC Freezer 4U-SP5: "cools… 128 cores and **360 W TDP**". Dimensions 124×147×145 mm, 10× 6 mm direct-touch heatpipes, 2× 120 mm 300–3300 rpm, 0–40 °C ambient — [ARCTIC product page](https://www.arctic.de/en/Freezer-4U-SP5/ACFRE00158A); [spec sheet](https://www.arctic.de/media/d2/27/24/1731948520/Spec_Sheet_Freezer_4U_SP5_EN.pdf)
- [3rd-party] ServeTheHome notes "the official spec page does not have a TDP range". An ARCTIC representative replied: "tested… up to 550W on the SP6 model, for SP5… **we tested only to 400W**". A commenter notes **Noctua makes no SP5 cooler** — [STH](https://www.servethehome.com/arctic-freezer-4u-sp5-mini-review-a-great-amd-sp5-cooler)
- [3rd-party measurement] Phoronix tested an EPYC 9655 (400 W TDP) on H13SSL-N with 12× DDR5-6000 in a 4U Rosewill chassis for over 8 h. The Freezer "nearly matched" the SilverStone XE360-SP5 AIO and beat the XED120S-WS — [Phoronix p2](https://www.phoronix.com/review/arctic-freezer-4u-sp5/2); [p1](https://www.phoronix.com/review/arctic-freezer-4u-sp5)
- [spec] Noctua NH-U14S TR5-SP6 / NH-D9 TR5-SP6 4U support **sTR5/SP6** only. NH-U14S is 165 mm tall — [Noctua announcement](https://www.noctua.at/en/news/noctua-announces-cpu-coolers-for-amd-s-new-threadripper-and-epyc-processors); [servercoolerguide](https://servercoolerguide.com/posts/noctua-vs-arctic-vs-dynatron-server-coolers/)
- [spec] Phanteks Enthoo Pro II Server Edition: full tower 240×580×560 mm, SSI-EEB/E-ATX/XL-ATX support, **11 PCI slots** — [Phanteks manual v1.1](https://www.phanteks.com/manuals/Enthoo_Pro2_Server_Edition_Manual_v1.1.pdf). The product page was blocked by a bot check.
- [3rd-party] 4× Max-Q stacked side by side on WRX90 in a Define 7 XL: inner cards hit 92 °C and throttled, with "vacuum cleaner" noise. Moving to an 11-slot case (ALTA D1) with one empty slot between cards, using a PCIe 5.0 riser for one card, gave 85–88 °C at <75% fan and about **52 dB at arm's length (phone app)** — [Level1Techs](https://forum.level1techs.com/t/wip-blackwell-rtx-6000-pro-max-q-quickie-setup-guide-on-ubuntu-24-04-lts-25-04/230521/320)
- [3rd-party] Exxact: stock 4× Max-Q throttled. With custom cooling, all four held 300 W at ≤85 °C peak over a 3 h OCCT run at 24 °C ambient (WRX90 + 9995WX, 2500 W PSU) — [Exxact](https://www.exxactcorp.com/blog/news/exxact-validates-4x-nvidia-rtx-pro-6000-blackwell-max-q-in-a-workstation). VRLA validated 4× Max-Q on air in a tower and 5U, side panels on, 2800 W PSU — [VRLA](https://vrlatech.com/4x-rtx-pro-6000-max-q-vs-workstation-edition-thermal-test). Puget caps desktops at 3 Max-Q with a gap between cards — [ete.ua](https://ete.ua/en/robocha-stantsiia-chotyry-rtx-pro-6000-max-q)
- [3rd-party] No official dBA data exists for Max-Q workstations. Estimated wall draw is about 1.8 kW with 4 cards. Heat in BTU/h = W × 3.412 — [ete.ua noise/heat](https://ete.ua/en/max-q-v-ofisi-shum-teplo-de-stavyty-stantsiiu)

### Inferences
- [est] 9575F at a sustained 400 W in a closed tower: the 4U-SP5 is at its tested ceiling. Phoronix's open 4U at 400 W is the closest evidence, but the 9575F's high-clock dies and the GPU exhaust environment may differ. Mitigations: cap cTDP at 320–360 W, or use an SP5 AIO such as the SilverStone XE360-SP5. A 145 mm height fits the Enthoo Pro II.
- [est] Enthoo Pro II Server Edition: 11 slots allows GENOAD8X slots 0/2/4/6 (9 positions needed) or WRX90 slots 1/3/5/7 (8 positions). Neither leaves a free slot between cards on the motherboard. A gap needs a riser for one card, as in the Level1Techs build. Blower exhaust needs open space behind the case.
- [est] Room heat: ~2.0–2.1 kW ≈ **7,000 BTU/h**, comparable to a 6–8畳-class room air conditioner's full cooling capacity (~2.2 kW). Vendors require ambient ≤25 °C. Noise: plan on ≥50 dB(A) near the machine at full load; keep it away from desks.

### Gaps
- No primary thermal test of the ARCTIC 4U-SP5 specifically on a 9575F. No measured dBA for a 4× Max-Q system from a lab. The Enthoo Pro II Server Edition maximum GPU length and fan-bracket details were not read, since the product page was blocked.
