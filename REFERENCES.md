# References — Predict-lite / Nostos safety research

Curated links for the DIY on-device bike-safety learner (Canyon Predict–inspired, iPhone + BitChat-style mesh). Grouped by pillar. Last updated 2026-09-16.

## A. Ego motion / braking / near-miss (phone IMU)

1. **CycleSense: Detecting Near Miss Incidents in Bicycle Traffic from Mobile Motion Sensors** — Karakaya et al., 2022.  
   https://arxiv.org/abs/2204.10416  
   HTML: https://ar5iv.labs.arxiv.org/html/2204.10416

2. **SimRa dataset** (crowdsourced near-miss rides).  
   https://github.com/simra-project/dataset  
   Project: https://github.com/simra-project/

3. **SimRa: Using crowdsourcing to identify near miss hotspots in bicycle traffic** — Karakaya, Hasenburg, Bermbach, 2020.  
   https://doi.org/10.1016/j.pmcj.2020.101142

4. **BikeSense: Riding Behaviour Recognition Using An Instrumented Bicycle** — PerCom Workshops 2024 (pedalling / coasting / braking).  
   https://doi.org/10.1109/percomworkshops59983.2024.10503127

5. **Brake Detection for Electric Bicycles using Inertial Measurement Units** — Schnee et al., IEEE SAS 2019.  
   https://doi.org/10.1109/sas.2019.8706001

6. **Attention Mechanism-Based Bidirectional LSTM for Cycling Activity Recognition Using Smartphones** — IEEE Access 2023 (CBiAM / CySa).  
   https://doi.org/10.1109/access.2023.3338137

7. **Using Smartphones to Monitor Cycling and Automatically Detect Accidents** — Candefjord et al., 2014 (eCall-oriented CDA).  
   http://hdl.handle.net/2320/14570

## B. Trajectory / risk prediction

8. **PRECOG: PREdiction Conditioned on Goals in Visual Multi-Agent Settings** — Rhinehart et al., ICCV 2019.  
   https://arxiv.org/abs/1905.01296  
   PDF: https://openaccess.thecvf.com/content_ICCV_2019/papers/Rhinehart_PRECOG_PREdiction_Conditioned_on_Goals_in_Visual_Multi-Agent_Settings_ICCV_2019_paper.pdf

9. **Trajectron++: Dynamically-Feasible Trajectory Forecasting With Heterogeneous Data** — Salzmann et al., ECCV 2020.  
   https://arxiv.org/abs/2001.03093  
   Code: https://github.com/StanfordASL/Trajectron-plus-plus

10. **BicycleNet** (lightweight TCN ego-trajectory from IMU + GPS + camera) — de Smit, University of Twente.  
    https://essay.utwente.nl/fileshare/file/106774/de%20Smit_MA_EEMCS.pdf

11. **CycleSafely** — Pointner, TU Wien 2025 (detect → track → PRECOG → TTC; desktop + mobile path).  
    Thesis: https://repositum.tuwien.at/bitstream/20.500.12708/225169/1/Pointner%20Simon%20-%202025%20-%20Cycle%20Safely.pdf  
    Pipeline: https://users.cg.tuwien.ac.at/~stef/cyclesafely/pipeline.php

12. **LiMTR: Time Series Motion Prediction for Diverse Road Users through Multimodal Feature Integration** — 2024.  
    https://arxiv.org/abs/2410.15819  
    HTML: https://arxiv.org/html/2410.15819v1

## C. Swarm / B2X / BLE mesh

13. **B2X: BLE-based bicycle-to-everything wireless communications** — University of Twente.  
    https://research.utwente.nl/en/publications/b2x-ble-based-bicycle-to-everything-wireless-communications/

14. **Modeling of Mutual Connectionless BLE Discovery in the Context of B2X Communications** — IEEE VNC 2025.  
    https://doi.org/10.1109/vnc64509.2025.11054198

15. **Vulnerable Road User Safety Using Mobile Phones with Vehicle-to-VRU Communication** — Electronics 2024 (BLE advertising + TTZ).  
    https://doi.org/10.3390/electronics13020331

16. **Vehicle to Pedestrian Communications for Protection of Vulnerable Road Users (V2ProVu)** — Wi-Fi / CAM-style V2P.  
    https://hal.science/hal-00992759/document

17. **A Framework for Vulnerable Road User Safety using DSRC / Wi-Fi Direct** — arXiv:1808.06463.  
    https://arxiv.org/pdf/1808.06463  
    https://arxiv.org/abs/1808.06463

## D. Product / systems context (not peer-reviewed)

18. **Canyon Predict** — Eurobike 2026 press release.  
    https://media-centre.canyon.com/en-INT/266864-futuristic-prototype-canyon-predict-bike-makes-debut-at-eurobike-to-define-the-future-of-rider-safety/

19. **Canyon Predict Smart Bike Concept: Deep-Dive with the Engineer** — DC Rainmaker, 2026-06-25.  
    https://www.dcrainmaker.com/2026/06/canyon-predict-concept-smart-bike-safety-engineer.html

20. **Eurobike 2026: Canyon Predict Concept and Roadlite:ON V2X** — Velo.  
    https://velo.outsideonline.com/road/road-gear/eurobike-2026-canyon-predict-v2x/

21. **Canyon tech-filled bike and helmet prototypes** — Cyclingnews.  
    https://www.cyclingnews.com/bikes/canyon-says-its-tech-filled-bike-and-helmet-prototypes-can-predict-the-future/

22. **BitChat** — BLE mesh + Nostr P2P messaging (protocol reference).  
    Repo: https://github.com/permissionlesstech/bitchat  
    Whitepaper: https://raw.githubusercontent.com/permissionlesstech/bitchat/main/WHITEPAPER.md  
    Alt whitepaper path: https://raw.githubusercontent.com/jackjackbits/bitchat/main/WHITEPAPER.md  
    App Store: https://apps.apple.com/us/app/bitchat-mesh/id6748219622

## Suggested short read order

1. CycleSense (A1)  
2. BikeSense (A4)  
3. VRU BLE / V2-VRU (C15)  
4. B2X BLE thesis (C13)  
5. PRECOG (B8)  
6. BicycleNet (B10)  
7. Canyon Predict press + DC Rainmaker (D18–D19)
