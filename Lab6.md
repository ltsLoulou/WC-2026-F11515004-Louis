# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.serveraddr 127.0.0.1 \
  --rfsimulator.prop_delay 20 \
  --rfsimulator.options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:


![LEO Channel Sync Evidence](/readMeImages/lab6/LEOChannelSyncEvidence.png)
*Evidence 1 —  The LEO channel and synchronization evidence*

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?

    The propagation delay (20 ms) is the nominal delay configured in the simulator. The first Downlink delay (18.885 ms) is computed from the satellite's actual position at that moment, so the two differ.
2. Which line proves that the UE successfully found and synchronized with the cell?

    [PHY] Initial sync successful, PCI: 0 (line 101).
 

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 18 (packet 1)
MIB transport channel = BCH
SIB1 frame number = 18 (packet 2)
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 40960
```

Briefly answer below the screenshots:


![MIB](/readMeImages/lab6/MIB.png)
*Evidence 2 —  MIB packet evidence*


![SIB1](/readMeImages/lab6/SIB1.png)
*Evidence 3 —  SIB1 packet evidence*

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?

    They are broadcast periodically so any UE can acquire them at any time.
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

    The UE needs the cell configuration (PRACH, PLMN, TAC) before it can send a preamble.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

![SIB19](/readMeImages/lab6/SIB19.png)
*Evidence 4 —  SIB19 packet evidence*

```text
SIB19 frame number = 720
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4633409
ta-CommonDrift-r17 = -230429
ephemerisInfo-r17 type = positionVelocity-17
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

![FoundSIB19timingAdvance](/readMeImages/lab6/FoundSIB19timingAdvance.png)
*Evidence 5 —  Found SIB19 and timing advance logs*

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?

    It adds NTN parameters: ta-Common, ta-CommonDrift, cellSpecificKoffset, and the satellite ephemeris (position and velocity).
2. Why does an NTN UE need timing/drift and satellite position/velocity information?

    It need timing, drift, position and velocity informations so the UE can compensate the very large, time-varying delay and Doppler of a LEO link.
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

    Yes, cellSpecificKoffset-r17 = 40 matches k_offset = 40 ms in the UE log. This proves the UE applies the value broadcast in SIB19.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 1
Successful-chain PRACH frame.slot = 822.4
Successful-chain preambleIndex = 39
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 822 (packet 907)
RAPID = 39
RACH Attempt Number = 0
```

![PRACH](/readMeImages/lab6/Msg1PRACH.png)
*Evidence 6 — Msg1 PRACH in logs*


![PRACHwireshark](/readMeImages/lab6/Msg1PRACHWireshark.png)
*Evidence 7 —   Msg1 PRACH in wireshark*


Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?

    preambleIndex = 39 matches RAPID = 39, so the gNB detected the preamble the UE sent.
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

    If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, we cannot conclude that the others were never sent. The tracer only shows what the gNB recorded, and other PRACH transmissions may have been lost or undetected. Only the UE log proves what was sent.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 823 (packet 908)
RA-RNTI = 57
RAPID = 39
Timing Advance = 2
Temporary C-RNTI = 0x8f5b
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

![MAC-NR](/readMeImages/lab6/Msg1RARWireshark.png)
*Evidence 8 —   MAC-NR RAR in wireshark*

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?

    The RAR RAPID match the preambleIndex of the successful chain, so the RAR answers that exact preamble.
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

    The purpose of the Temporary C-RNTI is to identifies the UE for Msg3 and Msg4. The same RNTI must appear again as the context RNTI of RRCSetupRequest and the later messages.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 827 (packet 915)
Context RNTI = 0x8f5b
ue-Identity type = randomValue (1)
establishmentCause = mo-Signalling (3)
```

Briefly answer below the screenshot:

![Msg3RRCSetupRequest](/readMeImages/lab6/Msg3RRCSetupRequest.png)
*Evidence 9 —   Msg 3 RRCSetupRequest in wireshark*

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?

    The Context RNTI match the RAR from the Temporary C-RNTI. Msg3 was sent on the grant given in the RAR.
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

    The RRC connection cannot be considered complete when only the `RRCSetupRequest` has been observed. It is only a request. RRCSetup and RRCSetupComplete are still needed.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 828 (packet 916)
Context RNTI = 0x8f5b
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

![Msg4RRCSetup](/readMeImages/lab6/Msg4RRCSetup.png)
*Evidence 10 —   Msg4 RRCSetup in wireshark*

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?

    This message is sent from the gNB to the UE (downlink). It is Msg4 of the four-step procedure: it answers the RRCSetupRequest (Msg3) and completes the contention resolution, so the UE knows it was the one the gNB selected.
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

    The gNB completes the contention resolution, which confirms the UE's identity and makes the Temporary C-RNTI valid for this UE. At the same time it configures SRB1 and the masterCellGroup, which gives the UE the dedicated signaling bearer and cell group configuration it needs to send RRCSetupComplete.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 844 (packet 937)
Context RNTI = 0x8f5b
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

Briefly answer below the screenshot:


![FindRRCSetupComplete](/readMeImages/lab6/FindRRCSetupComplete.png)
*Evidence 11 —  RRCSetupComplete in wireshark*


1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?

    Yes. The RNTI (0x8f5b) is the same as the RAR Temporary C-RNTI, and the transaction ID (1) is the same as in RRCSetup. This proves that all the messages belong to one UE and one procedure, from the preamble to the completion.
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

    RRCSetupComplete completes the RRC Connection Setup procedure. Even though it carries a dedicatedNAS-Message, we cannot conclude that 5GC Registration is complete. That request still has to be processed by the AMF, and none of this is shown by this message.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 124
Received NR_RRCSetup = line 125
State = NR_RRC_CONNECTED = line 127
Generating RRCSetupComplete = line 130
```

Briefly answer below the screenshot:

![Confirm the RRC state](/readMeImages/lab6/ConfirmTheRRCState.png)
*Evidence 12 —  Confirm the RRC state in logs*

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
    
    Alone the `4-Step RA procedure succeeded` is not sufficent to proves that the MAC-layer random access and contention resolution succeeded because the RRC connection setup also needs RRCSetup to be received and RRCSetupComplete to be sent, so the RA success alone is not enough.
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

    Alone the `State = NR_RRC_CONNECTED` proves that the UE's RRC layer is in the connected state. It does not prove that 5GC Registration or PDU Session establishment are complete, because those are NAS procedures handled by the AMF/SMF, after the RRC connection.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

![NTN Initial Access MSC](/readMeImages/lab6/NTNInitialAccessMSC.png)
*Evidence 13 —  NTN initial access message sequence chart*

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Same six messages, from MIB/SIB1 to RRCSetupComplete | Same messages, same order, same directions | Same | Frames 822, 823, 827, 828 and 844, UE log lines 124, 125, 127 and 130 |
| System information the UE must read | MIB and SIB1 | MIB, SIB1 and SIB19 (`ntn-Config-r17`) | Different | Frame 18 (MIB and SIB1), frame 720 (SIB19), Evidence 4 and 5 |
| Timing between Msg2 (RAR) and Msg3 (RRCSetupRequest) | RAR at SFN 554 slot 10, RRCSetupRequest at SFN 554 slot 19  | RAR at SFN 823, RRCSetupRequest at SFN 827 (about 40 ms), matching `cellSpecificKoffset-r17 = 40` | Different | Packets 908 and 915 (Evidence 8 and 9), `k_offset = 40 ms` in the UE log (Evidence 5) |
| Number of Msg1 transmissions | One | One | Same | UE log PRACH and frame 822 with `RACH Attempt Number = 0` (Evidence 6 and 7) |
| Source of the timing advance | RAR carries TA = 0 (packet 490), UE starts with no pre-compensation | UE computes a large TA from SIB19 before the PRACH, RAR only corrects a small residual | Different | UE log `computed timing_advance` (Evidence 5), RAR `Timing Advance = 2` (Evidence 8) |
| Final RRC state | `RRC_CONNECTED` | `RRC_CONNECTED` | Same | UE log line 127, frame 844 |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.

     - Message sequence (row 1): Identical procedure, the same six messages are exchanged in the same order and direction (frames 822–844).

    - System information (row 2): Parameter/content difference. Lab 6 use SIB19 who uses standard SI broadcast procedures while carrying NTN-specific parameters (common TA, drift, K offset).

    - Msg2 to Msg3 timing (row 3): Timing difference, the ~40 ms gap is the results of cellSpecificKoffset-r17 = 40 rather than a new procedure.

    - Source of the TA (row 4): Parameter difference, the UE pre-compensates using SIB19 before PRACH while RAR still sends a TA command (Timing Advance = 2).

    - Number of Msg1 transmissions (row 5): identical, on lab 5 and 6 the first  attempt succeeded (RACH Attempt Number = 0, frame 822).

    - Final state (row 6): Identical, both end in RRC_CONNECTED.
  
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

    In both labs, RRC_CONNECTED means the UE has completed Random Access, contention resolution, and RRC setup with SRB1 established, while proving neither 5GC Registration nor PDU Session establishment (handled later via NAS with AMF/SMF). In NTN, it additionally shows initial delay/Doppler compensation allowed uplink decoding, but does not guarantee ongoing validity without periodic refresh before expiry (e.g., ntn-UlSyncValidityDuration-r17 = s5 / T430), unlike terrestrial links that rely on routine TA updates without an NTN validity timer.


Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |