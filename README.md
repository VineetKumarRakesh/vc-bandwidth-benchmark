Bandwidth-Aware Performance Analysis of Video Conferencing Platforms
====================================================================

Authors: Vineet Kumar Rakesh, Soumya Mazumdar, Ahana Bhattacharjee, Tapas Samanta, Hemendra Kumar Pandey, Amitabha Das, Sarbajit Pal

This repository contains artifacts, experiment guidelines, and paper-derived results
(values + graphs) for bandwidth-aware benchmarking of video conferencing platforms.


Key Findings
-----------------------------
- MBR and HBR are stable operating regimes for all evaluated platforms.
- LBR is a transition zone with higher variability; adaptation strategies diverge.
- ULBR is effectively non-viable (join failures / audio-only / video disabled).


Figures
-------------------------------

(1) End-to-end experimental workflow
![](figures/fig1_workflow.png)

(2) Bandwidth tiers and nominal impairment envelopes (rate anchors + RTT/jitter/loss envelope)
![](figures/fig2_tiers_impairments.png)

(3) Receiver throughput across platforms under MBR/5G conditions (log scale)
![](figures/fig3_receiver_throughput_mbr.png)

(4) Resolution vs platform under MBR/5G conditions (pixels)
![](figures/fig4_resolution_mbr.png)

(5) Packet loss comparison across platforms under MBR/5G conditions (log scale)
![](figures/fig5_packet_loss_mbr.png)

(6) Video jitter vs platform under MBR/5G conditions (ms)
![](figures/fig6_jitter_mbr.png)


Values
------------------------------

A) Bandwidth tiers
---------------------------------------------------
| Tier | Range (Uplink/Downlink caps)              |
|:----:|------------------------------------------|
| ULBR | ≤ 2 kbps                                  |
| LBR  | 2 kbps – 100 kbps                         |
| MBR  | 100 kbps – 10 Mbps                        |
| HBR  | 10 Mbps – 1 Gbps                          |
| UHBR | ≥ 1 Gbps (not feasible at present)        |


B) Official network requirements
--------------------------------------------------------------
DAE Meet:
- Minimum: Not stated
- Recommended/HD: Not stated

BharatVC:
- Minimum: Not stated (“high speed Internet” recommended)
- Recommended/HD: Not stated

Google Meet:
- Minimum: Group meeting: 250 kbps and up (outbound)
- Recommended/HD: 720p up to 1.7 Mbps (in/out); 1080p up to 3.6 Mbps (in/out)

Zoom:
- Minimum: 1:1 high-quality video: 600 kbps (up/down)
- Recommended/HD: 720p 1.2 Mbps (up/down); 1080p 3.8/3.0 Mbps (up/down)

Microsoft Teams:
- Minimum: Video meetings: 150/200 kbps (up/down)
- Recommended/HD: Video meetings 2.5/4.0 Mbps (up/down); 1:1 calls 1.5/1.5 Mbps

Zoho Meeting:
- Minimum: 1:1/Meeting: 150/150 kbps (up/down)
- Recommended: Meeting 650/2000 kbps (up/down); 1:1 suggested 1500/1500 kbps

JioMeet:
- Minimum: Not stated
- Recommended/HD: Not stated

Cisco Webex:
- Minimum: Standard quality: 0.5/0.5 Mbps (recv/send)
- Recommended/HD: High quality 1.0/1.5 Mbps (recv/send); HD 2.5/3.0 Mbps

Jitsi Meet:
- Minimum: Deployment-dependent (adaptive)
- Recommended/HD: Deployment-dependent (adaptive)

BlueJeans:
- Minimum: 2 Mbps (upload/download) for HD video
- Recommended/HD: Not stated  

C) Performance characteristics under MBR conditions
---------------------------------------------------

| Application      | Max Bitrate (kbps) | Median FPS | Resolution   |
|-----------------|--------------------:|-----------:|-------------|
| DAE Meet         | 842                 | 29         | 1280 × 720  |
| BharatVC         | 1505                | 6          | 1440 × 868  |
| Google Meet      | 3825                | 29         | 1328 × 748  |
| Zoom             | -                   | -          | 1280 × 720  |
| Microsoft Teams  | 1379                | 14         | 1700 × 956  |
| Zoho Meet        | 1707                | 10         | 1280 × 720  |
| JioMeet          | 1134                | 5          | 1328 × 748  |
| Cisco Webex      | 3420                | 30         | 1470 × 956  |
| Jitsi            | 2595                | 27         | 1700 × 956  |
| BlueJeans        | N/E                 | N/E        | N/E         |



D) LBR viability matrix
-----------------------

| Platform         | Join | Audio | Video |
|------------------|:----:|:-----:|:-----:|
| DAE Meet         | Yes  | Yes   | No    |
| BharatVC         | No   | No    | No    |
| Google Meet      | Yes  | No    | No    |
| Zoom             | No   | No    | No    |
| Microsoft Teams  | Yes  | No    | No    |
| Zoho Meet        | Yes  | No    | No    |
| JioMeet          | No   | No    | No    |
| Cisco Webex      | No   | No    | No    |
| Jitsi Meet       | Yes  | Yes   | No    |
| BlueJeans        | N/E  | N/E   | N/E   |
