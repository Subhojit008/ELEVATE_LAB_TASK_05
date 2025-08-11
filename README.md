# Task 5: Capture and Analyze Network Traffic Using Wireshark

## Objective
Capture live network packets, identify basic protocols, and save the results as a `.pcap` file.

---

## Tools Used
- **Wireshark** (Free network packet analyzer)
- **Command Prompt / Terminal** for generating traffic

---

## Steps Followed

1. **Installed Wireshark**  
   - Downloaded from [wireshark.org](https://www.wireshark.org/)  
   - Installed Npcap driver (for packet capturing) on Windows.

2. **Started Capture**  
   - Opened Wireshark and selected active network interface (Wi-Fi).  
   - Clicked the blue shark-fin icon to start capturing.

3. **Generated Network Traffic**  
   - Browsed to `http://example.com` and `https://example.com`.  
   - Used commands:
     ```bash
     ping google.com
     nslookup example.com
     ```

4. **Stopped Capture**  
   - After ~1 minute, clicked the red square (Stop button).

5. **Filtered Traffic**  
   - Applied display filters in Wireshark:
     - `dns` → Domain Name lookups
     - `http` → HTTP requests
     - `icmp` → Ping packets

6. **Identified Protocols**  
   - **DNS** — Queries for example.com returned IP: `93.184.216.34`
   - **HTTP** — GET requests to example.com
   - **ICMP** — Ping request/reply to google.com

7. **Saved Capture**  
   - Saved file as `task5_capture.pcap`.

---

## Findings
- **DNS**: Successful resolution of domain names.
- **HTTP**: Observed clear-text GET request.
- **ICMP**: Verified connectivity with ping.

---

## Conclusion
The capture showed normal, expected network behavior:
- Name resolution (DNS)
- Web browsing (HTTP)
- Connectivity checks (ICMP)

---

## Deliverables
- **Packet Capture File**: `task5_capture.pcap`
- **This README.md**
