
# Lab 4 — 5G CU/DU Split Deployment and F1-C/F1-U Analysis

**Student handout**
**Environment:** Ubuntu 24.04 LTS · OpenAirInterface (OAI) v2.4.0 · RFsimulator · no SDR required
**Prerequisite:** Lab 3 completed successfully (OAI CN5G, gNB, nrUE, UE tunnel and Ping)

> **Lab objective:** Replace the monolithic gNB from Lab 3 with a split gNB-CU and gNB-DU. Capture and analyze both **F1-C** (F1AP over SCTP) and **F1-U** (GTP-U over UDP) in a single PCAP file. Verify that the UE can still establish a PDU session and reach the external data network.
>
> **Instructor validation:** This lab's CU/DU split, F1 Setup, UE RRC signaling, UE Context procedures, GTP-U T-PDUs, and external-DN Ping were observed on the classroom OAI v2.4.0 environment. Exact IP addresses, frequencies and core network configuration must be checked on each student image.

---

## 1. Learning objectives

After completing this lab, you should be able to:

1. Explain the functional division between gNB-CU and gNB-DU.
2. Deploy a split 5G SA RAN with OAI and RFsimulator.
3. Identify **F1-C** control-plane messages (F1 Setup, RRC transfer, UE Context Setup).
4. Identify **F1-U** user-plane GTP-U packets, including their direction and TEID.
5. Verify UE IP connectivity through the split architecture.
6. Distinguish F1-U from the separate **N3** interface, even though both can use GTP-U.

## 2. Network architecture and experimental parameters

```text
                         OAI 5G Core
                     AMF / SMF / UPF
                           |
                   N2 (NGAP) / N3 (GTP-U)
                           |
                      +----------+
                      |  gNB-CU  |  F1-C IP: 127.0.0.3
                      | RRC/PDCP |  (example classroom setup)
                      +----------+
                         |     |
        F1-C: F1AP/SCTP |     | F1-U: GTP-U/UDP
                         |     |
                      +----------+
                      |  gNB-DU  |  F1 IP: 127.0.0.4
                      |RLC/MAC/PHY|
                      +----------+
                           |
                    RFsimulator (IQ/TCP)
                           |
                         nrUE
                           |
                      oaitun_ue1
                           |
                       ICMP Ping
```

| Parameter | Classroom configuration |
|---|---|
| OAI version | `v2.4.0` |
| RAN | One gNB-CU + one gNB-DU + one nrUE |
| Radio | RFsimulator, no physical SDR |
| NR band | n78 |
| Bandwidth | 106 PRBs |
| Numerology | 1 (30 kHz SCS) |
| CU F1 address (observed) | `127.0.0.3` |
| DU F1 address (observed) | `127.0.0.4` |
| DU SSB NR-ARFCN (observed) | `630048` (3,450.72 MHz) |
| UE frequency argument used in successful split test | `-C 3450720000` |
| UE IMSI | `001010000000001` |
| External DN | `192.168.70.135` |

**Important:** The Lab 3 monolithic gNB config used `absoluteFrequencySSB = 641280` (3,619.20 MHz), whereas the split DU config used `630048` (3,450.72 MHz). The frequency parameters **must match the working DU/UE pair**. Do not reuse Lab 3's `-C 3619200000` without checking the DU configuration. The `-C` argument and effective radio carrier placement should be verified against OAI startup logs; the above value is the one used in the successful classroom test, not a general formula for every DU file.

---

## 3. Task 1 — Inspect the split configurations

### Step 1. Confirm the configuration files exist

```bash
cd ~/openairinterface5g-v2.4.0

ls -l \
  targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-cu.sa.f1.conf \
  targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-du.sa.band78.106prb.rfsim.pci0.conf
```

### Step 2. Check frequency and F1 network settings

```bash
grep -nE \
'absoluteFrequencySSB|dl_absoluteFrequencyPointA|dl_carrierBandwidth|physCellId|min_rxtxtime|local_s_address|remote_s_address|local_n_address|remote_n_address|local_s_portd|remote_s_portd|local_n_portd|remote_n_portd|amf_ip_address' \
  targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-cu.sa.f1.conf \
  targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-du.sa.band78.106prb.rfsim.pci0.conf
```

**Record:** The CU and DU F1 addresses, the DU SSB frequency, and PRB count. If the local settings differ from the table above, adapt the following commands and capture filters accordingly.

![Configuration files and frequency / F1 settings](/readMeImages/lab4/checkFrequencyAndSettings.png)
*Evidence 1 — Configuration files present, and frequency and F1 network settings*

**Questions**

1. Which protocol layers mainly reside in the CU, and which reside in the DU?

    The protocol layers that mainly reside in the CU are RRC, SDAP and PDCP, plus the links toward the core network. The ones in the DU are RLC, MAC and High-PHY.

2. What is the purpose of the F1 interface?

    The F1 interface connects the CU and the DU, and lets one CU manage one or more DUs. It has two parts: F1-C (control plane, F1AP over SCTP) sets up the connection and carries signaling for UEs, and F1-U (user plane, GTP-U over UDP) carries the UE's data between the CU and the DU.

3. Why must the UE radio frequency be compatible with the DU rather than taken blindly from the previous lab?

    A UE can only connect to a cell if it tunes to the frequency where the DU transmits its synchronization signal (SSB). The Lab 4 DU uses 3450.72 MHz (`absoluteFrequencySSB = 630048`), while the Lab 3 gNB used 3619.20 MHz. If the UE kept the Lab 3 frequency, it would search in the wrong place and never synchronize. That is why Lab 4 uses `-C 3450720000`.

---

## 4. Task 2 — Deploy the split 5G SA network

Before starting, stop the monolithic Lab 3 gNB and any old nrUE processes with `Ctrl+C`. Avoid running two gNB/DU RFsimulator servers on the same listening port.

### Terminal 1 — Start CN5G

```bash
cd ~/oai-cn5g
docker compose up -d
docker compose ps
```

![CN5G started with all containers healthy](/readMeImages/lab4/dockerCompose.png)
*Evidence 2 — CN5G started with all containers healthy*

### Terminal 2 — Start gNB-CU

```bash
cd ~/openairinterface5g-v2.4.0/cmake_targets/ran_build/build

sudo ./nr-softmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-cu.sa.f1.conf
```

![gNB-CU connected to the AMF and F1AP started](/readMeImages/lab4/CUconnectedToAMFetF1APdemarre.png)
*Evidence 3 — gNB-CU connected to the AMF (NGSetupResponse) and F1AP started*

### Terminal 3 — Start gNB-DU

**Start the packet capture in Task 3 *before* starting the DU if you want to record the initial F1 Setup handshake.**

```bash
cd ~/openairinterface5g-v2.4.0/cmake_targets/ran_build/build

sudo ./nr-softmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb-du.sa.band78.106prb.rfsim.pci0.conf \
  --rfsim
```

![F1 Setup Request received by the CU](/readMeImages/lab4/F1SetupCU.png)
*Evidence 4 — F1 Setup Request received and accepted by the CU*

![F1 Setup Response received by the DU](/readMeImages/lab4/F1SetupDU.png)
*Evidence 5 — F1 Setup Response received by the DU*

### Terminal 4 — Start nrUE

```bash
cd ~/openairinterface5g-v2.4.0/cmake_targets/ran_build/build

sudo ./nr-uesoftmodem \
  -r 106 \
  --numerology 1 \
  --band 78 \
  -C 3450720000 \
  --uicc0.imsi 001010000000001 \
  --rfsim \
  --rfsimulator.serveraddr 127.0.0.1
```

> **Instructor note:** This UE command reflects the working classroom split configuration. In particular, the original Lab 3 `-C 3619200000` setting was not compatible with this DU configuration. If a provided classroom image has different NR frequencies or UICC credentials, use the instructor-validated values.

![UE connected and synchronized](/readMeImages/lab4/UEconnecte.png)
*Evidence 6 — UE connected to the DU and synchronized (RRC_CONNECTED)*

![UE registered and tunnel created](/readMeImages/lab4/UEregisterandtunnelcreated.png)
*Evidence 7 — UE registered (Registration Accept) and PDU session / tunnel created (oaitun_ue1)*

### Check the UE connection

```bash
ip -4 addr show oaitun_ue1
ping -I oaitun_ue1 -c 10 192.168.70.135
```

![Successful ping through oaitun_ue1](/readMeImages/lab4/successfulPing.png)
*Evidence 8 — Successful ping through oaitun_ue1 to the External DN*

UE IP : 10.0.0.2/24  
 Paquets : 10 transmitted, 10 received, 0% packet loss  
  Average RTT : 171.309 ms (min/avg/max = 148.456/171.309/214.215 ms)   

**Evidence:** Screenshots of CU/DU startup, UE connection, and successful Ping. Record the observed UE IP, transmitted/received packets, packet loss, and average RTT. Do **not** invent values; they vary by machine.

---

## 5. Task 3 — Capture F1-C and F1-U in a single PCAP

The classroom capture showed CU `127.0.0.3` and DU `127.0.0.4` on the Linux loopback interface (`lo`).

### Step 1. Start packet capture

Start CN5G and CU, but **before starting the DU** open another terminal:

```bash
sudo tcpdump -i lo -s 0 -nn \
  -w ~/lab4-f1-complete.pcap \
  'host 127.0.0.3 and host 127.0.0.4 and (sctp or udp port 2152)'
```

This captures:

- **F1-C:** F1AP carried over SCTP.
- **F1-U:** GTP-U carried over UDP port 2152, **provided the configured F1-U endpoints and port match these values**.

### Step 2. Trigger control-plane and user-plane traffic

1. Start the DU to trigger **SCTP association** and **F1 Setup**.
2. Start nrUE to trigger **RRC** and **UE Context** procedures.
3. After the UE tunnel appears, generate traffic:

```bash
ping -I oaitun_ue1 -c 30 -i 0.2 192.168.70.135
```

4. Press `Ctrl+C` in the **tcpdump terminal** to finish and save the PCAP.
5. Verify the file:

```bash
ls -lh ~/lab4-f1-complete.pcap
```

![tcpdump](/readMeImages/lab4/tcpdump.png)
*Evidence 9 — result of steps 1 and 2*



### Alternative: capture all traffic between CU and DU

If you are unsure of the F1-U UDP port, use this **instead of** the filtered capture above:

```bash
sudo tcpdump -i lo -s 0 -nn \
  -w ~/lab4-f1-all.pcap \
  'host 127.0.0.3 and host 127.0.0.4'
```

If the CU and DU are not communicating over `lo`, select the correct interface (`ip -br addr` or `tcpdump -D`) and update the IP filter.

---

## 6. Task 4 — Analyze F1-C (F1AP / SCTP)

Open the capture:

```bash
wireshark ~/lab4-f1-complete.pcap
```

Useful **Wireshark display filters**:

```text
sctp
f1ap
```

![sctp](/readMeImages/lab4/fctpApplied.png)
*Evidence 10 — sctp filter*

![f1ap](/readMeImages/lab4/f1apApplied.png)
*Evidence 11 — f1ap filter*

Find and record these messages:

| Message | Packet No. | Source → Destination | Typical direction | Meaning |
|---|---|---|---|---|
| SCTP INIT / INIT_ACK / COOKIE_ECHO / COOKIE_ACK | 1, 2, 3, 4 | 127.0.0.4 ↔ 127.0.0.3 | DU ↔ CU | Establish SCTP association |
| F1 Setup Request | 5 | 127.0.0.4 → 127.0.0.3 | DU → CU | DU initiates F1 connection and provides served-cell information |
| F1 Setup Response | 7 | 127.0.0.3 → 127.0.0.4 | CU → DU | CU accepts F1 Setup |
| GNBDUConfigurationUpdate | 9 (ack: 10) | 127.0.0.4 → 127.0.0.3 (ack: 127.0.0.3 → 127.0.0.4) | DU → CU | DU informs CU of configuration changes |
| Initial UL RRC Message Transfer (RRC Setup Request) | 16 | 127.0.0.4 → 127.0.0.3 | DU → CU | UE initial RRC request forwarded to CU |
| DL RRC Message Transfer (RRC Setup) | 17 | 127.0.0.3 → 127.0.0.4 | CU → DU | CU delivers RRC Setup toward UE |
| UL RRC Message Transfer (RRC Setup Complete) | 18 | 127.0.0.4 → 127.0.0.3 | DU → CU | UE completes RRC procedure; NAS Registration Request can be carried inside |
| UE Context Setup Request / Response | 33 / 34 | 127.0.0.3 → 127.0.0.4 / 127.0.0.4 → 127.0.0.3 | CU ↔ DU | Establish UE-specific resources/context |
| DL RRC Message Transfer (RRC Reconfiguration) | 35 | 127.0.0.3 → 127.0.0.4 | CU → DU | CU sends further RRC configuration |

**Observed classroom sequence:** The successful capture contained SCTP association, F1 Setup Request/Response, DU Configuration Update/Acknowledgement, RRC Setup messages, Authentication signaling carried through RRC, UE Context Setup/Modification, and RRC Reconfiguration. The exact packet numbers and timing are **not fixed**.

![F1request](/readMeImages/lab4/F1Request.png)
*Evidence 12 — F1 request*

![F1response](/readMeImages/lab4/F1Response.png)
*Evidence 13 — F1 response*

![UEContextSetupRequest](/readMeImages/lab4/UEContextSetupRequest.png)
*Evidence 14 — UE context Setup Request*


**Questions**

1. Which node initiates F1 Setup, and which acknowledges it?

    The node that initiates the F1 Setup is the DU (127.0.0.4) with the F1SetupRequest (packet 5). The node that acknowledges it is the CU (127.0.0.3) with the F1SetupResponse (packet 7).
2. Explain the difference between SCTP association establishment and F1 Setup.

    The difference between SCTP association and F1 Setup is that the SCTP association (packets 1 to 4) is the transport handshake. The F1 Setup (packets 5 to 7) is the F1AP procedure that runs over it to share the DU’s cell configuration.
3. How can a NAS Registration Request be transported over F1-C?

    A NAS Registration Request can be carried over F1-C by being embedded in an RRC message (RRC Setup Complete). It is then sent in an F1AP ULRRCMessageTransfer (packet 18).
4. What is the role of UE Context Setup?

    The role of the UE Context Setup is for the CU to ask the DU to create the UE’s context (bearers, security, resources). It uses the UEContextSetupRequest (packet 33), which is answered by the UEContextSetupResponse (packet 34).
5. Does F1 Setup alone prove successful UE Registration? Explain.

    No, the F1 Setup does not prove UE Registration. The F1 Setup only connects the DU to the CU. The registration happens later in the UE-associated messages (packets 16 to 29).

**Evidence:** Screenshot with F1 Setup Request/Response and screenshot with at least three UE-associated F1AP messages. Include packet numbers and source/destination addresses.

---

## 7. Task 5 — Analyze F1-U (GTP-U / UDP)

In the **same PCAP**, apply:

```text
gtp
```

If necessary, first check:

```text
udp.port == 2152
```

![GTP-U traffic on UDP port 2152](/readMeImages/lab4/gtpAndUdp2152.png)
*Evidence 15 — Display filter `gtp && udp.port == 2152`: 166 GTP-U packets (86 UL + 80 DL)*

Directional display filters (based on the observed classroom CU/DU IP pair):

```text
gtp && ip.src == 127.0.0.4 && ip.dst == 127.0.0.3
gtp && ip.src == 127.0.0.3 && ip.dst == 127.0.0.4
```

![Uplink F1-U packets, DU to CU](/readMeImages/lab4/4to3.png)
*Evidence 16 — Uplink F1-U (DU → CU, 127.0.0.4 → 127.0.0.3): 86 T-PDUs*

![Downlink F1-U packets, CU to DU](/readMeImages/lab4/3to4.png)
*Evidence 17 — Downlink F1-U (CU → DU, 127.0.0.3 → 127.0.0.4): 80 T-PDUs*

In the captured GTP-U packet details, inspect:

```text
Internet Protocol (outer CU/DU addresses)
  User Datagram Protocol
    GPRS Tunneling Protocol (GTP-U)
      Message Type: G-PDU / T-PDU
      Tunnel Endpoint Identifier (TEID)
      Encapsulated user payload (if decodable)
```

**Important:** The classroom trace showed repeated `GTP T-PDU` packets from `127.0.0.4` (DU) to `127.0.0.3` (CU), confirming traffic on the CU–DU user-plane path. The actual TEID was **not recorded** in the provided screenshot: read the TEID from your own packet details instead of assuming a value.

### Distinguish F1-U from N3

Both **F1-U** and **N3** can use GTP-U. Do **not** classify traffic as F1-U solely because Wireshark says `GTP` or the port is `2152`.

- **F1-U:** GTP-U between **gNB-DU and gNB-CU**.
- **N3:** GTP-U between **gNB-CU and 5GC UPF**.

Identify the interface using the actual source/destination endpoints and configuration.


**Questions**

1. Which transport protocol carries F1-U?

    The transport protocol that carries F1-U is UDP on port 2152 (Src and Dst 2152), with GTP-U encapsulation.
2. What does a GTP-U **TEID** identify?

    A GTP-U TEID identifies the tunnel endpoint for a bearer. This lets the receiver know which UE session a packet belongs to. Packet 40 has the TEID "0xe1a67a88".
3. Which direction is `127.0.0.4 → 127.0.0.3` in this setup?

    The direction 127.0.0.4 → 127.0.0.3 is uplink. The DU (127.0.0.4) sends UE data to the CU (127.0.0.3).
4. How would you distinguish F1-U from N3 in a packet capture?

    To distinguish F1-U from N3, we need to check the outer IP addresses. Both use the same protocol (GTP-U), but the endpoints are different. F1-U runs between the DU and the CU, while N3 runs between the CU and the UPF.
5. Why do F1-C and F1-U use different transport protocols?

    F1-C and F1-U use different transport protocols because they have different needs. F1-C carries signaling that needs to arrive reliably and in order, so it uses SCTP. F1-U carries user data, where a late retransmission is worse than a lost packet, so it uses UDP with GTP-U.

![packet 40 with TEID](/readMeImages/lab4/packet40.png)
*Evidence 18 — (packet 40): 127.0.0.4 → 127.0.0.3, TEID 0xe1a67a88*

**Packet counts:** UL (DU → CU) = 86 T-PDUs, DL (CU → DU) = 80 T-PDUs, total 166 on UDP 2152.

**Evidence:** Screenshot of at least one GTP-U T-PDU, with outer IP addresses, UDP ports, message type, and TEID visible. Record the observed UL and DL packet counts (if both directions are present). Do not assume equal counts.

---

## 8. Task 6 — Compare monolithic and split gNB

Complete the table:

| Feature | Lab 3: Monolithic gNB | Lab 4: CU/DU Split |
|---|---|---|
| Number of RAN processes | 1 (nr-softmodem) | 2 (nr-softmodem for CU, nr-softmodem for DU) |
| Location of RRC/PDCP | In the gNB process | CU |
| Location of RLC/MAC/PHY | In the gNB process | DU |
| F1-C interface present? | No | Yes |
| F1-U interface present? | No | Yes |
| UE connected to the same 5GC? | Yes | Yes |
| End-to-end Ping works? | Yes | Yes |

Explain in **3–5 sentences** why splitting a gNB changes the internal RAN interfaces but does not change the UE's need for synchronization, registration and a PDU session.

The internal RAN interfaces change when a gNB is split into CU and DU. RRC and PDCP are moved to CU while RLC, MAC and PHY are moved to DU. This change means that CU and DU communicate over the F1 interface. F1-C is used for control messages while F1-U is used for user data messages. However, there is no change in required radio procedures for the UE.

---

## 9. Troubleshooting

| Symptom | First checks |
|---|---|
| DU cannot establish F1 Setup | CU running; CU/DU F1 IP and ports; SCTP association; `f1ap` capture |
| UE repeatedly fails to decode SIB1 | Verify DU `absoluteFrequencySSB` and UE `-C`; check PHY/MAC synchronization and DU logs |
| UE syncs but Registration fails | Check CU/AMF logs, subscriber credentials (IMSI/key/OPc), RRC/NAS progress |
| UE attaches but no `oaitun_ue1` | Check PDU Session Establishment, 5GC SMF/UPF and UE logs |
| Ping fails | Confirm the tunnel, external DN reachability, routing, and user-plane path |
| Only F1AP appears in PCAP | Run Ping; verify PDU session; verify F1-U endpoints/port and capture interface |
| GTP appears but could be N3 | Check source/destination IPs against DU, CU and UPF addresses |
| Wireshark does not decode UDP 2152 as GTP-U | Examine UDP payload and optionally use **Analyze → Decode As…** |

**Do not** assume a screenshot of F1 Setup proves that UE Registration and end-to-end connectivity have succeeded. Validate each stage separately.

---

## 10. Submission checklist

Submit **one Markdown or PDF report** and **one PCAP file** containing:

- [ ] CU/DU configuration summary and frequency check.
- [ ] CU/DU and nrUE running evidence.
- [ ] UE tunnel IP and successful Ping result (loss and RTT).
- [ ] One PCAP containing **F1-C and F1-U**.
- [ ] F1 Setup Request/Response screenshot.
- [ ] Three or more UE-related F1AP messages with explanation.
- [ ] At least one GTP-U T-PDU screenshot with TEID and endpoints.
- [ ] Explanation distinguishing F1-C, F1-U and N3.
- [ ] Completed monolithic-vs-split comparison table.
- [ ] Answers to all analysis questions.

All screenshots, packet numbers, TEIDs and measurements must come from **your own experiment**.

## 11. Suggested grading rubric

| Category | Points |
|---|---:|
| Correct CU/DU deployment and parameter verification | 20 |
| F1-C capture and F1 Setup analysis | 20 |
| RRC/UE Context messages over F1-C | 20 |
| F1-U GTP-U and TEID analysis | 20 |
| UE tunnel and end-to-end Ping | 10 |
| Monolithic vs split comparison and report quality | 10 |
| **Total** | **100** |

---

## 12. Stop the experiment

Stop nrUE, DU and CU with `Ctrl+C`. Then stop CN5G:

```bash
cd ~/oai-cn5g
docker compose down
```

**Takeaway:** In the same OAI 5G SA network, **F1-C** exchanges RAN control signaling between CU and DU using **F1AP/SCTP**, while **F1-U** transports UE user-plane data between CU and DU using **GTP-U/UDP**. A successful UE Ping validates the end-to-end data path, while the PCAP shows what happens on the internal split-RAN interface.