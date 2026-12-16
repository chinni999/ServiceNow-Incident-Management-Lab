Network Troubleshooting Guide

Project: ServiceNow Incident Management Lab

Objective

To practise basic network diagnostics using Windows Command Prompt and understand how IT Support Engineers investigate connectivity issues.

## 1. IP Configuration Analysis

Command:
```cmd
ipconfig /all
```

Purpose:**
Displays the network adapter configuration, IPv4 address, subnet mask, default gateway, DHCP server and DNS server.

Lab Observation:

- IPv4 Address: 192.168.0.117
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.0.1
- DHCP: Enabled
- DNS Server: 192.168.0.1

Result:** Network configuration was available on the lab workstation.

2. Default Gateway Connectivity

Command:
```cmd
ping -n 4 192.168.0.1
```
Purpose:
Tests connectivity between the workstation and its default gateway.

Lab Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

Conclusion: The default gateway was reachable.

3. External Connectivity Test

Command:
```cmd
ping -n 4 8.8.8.8
```

Purpose:
Tests connectivity to an external IP address.

Lab Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

Conclusion: External IP connectivity was successful.

4. DNS Resolution Test

Command:
```cmd
nslookup google.com
```

Purpose:
Checks whether the configured DNS server can resolve a domain name.

Lab Result:

The DNS server at 192.168.0.1 successfully resolved google.com.

Conclusion: DNS resolution was successful.

5. HTTPS Connectivity Test

Command:
```cmd
curl.exe -I https://www.google.com
```

Purpose:
Checks the HTTP response headers received from a website over HTTPS.

Lab Result:
```text
HTTP/1.1 200 OK
```

Conclusion: The HTTPS request to Google was successful.

6. Overall Diagnostic Findings

All five diagnostic checks were successful on the available lab workstation.

The testing established that:

- IP configuration was available.
- The default gateway was reachable.
- External IP connectivity was working.
- DNS resolution was successful.
- HTTPS connectivity was successful.

7. Troubleshooting Conclusion

The reported Wi-Fi connectivity issue could not be reproduced on the lab workstation.

The affected employee's device was not available for direct investigation. Therefore, no technical repair was claimed.

The findings were documented in the associated ServiceNow training incident.

Learning Outcomes

- Windows network configuration inspection.
- Understanding IP addressing and default gateways.
- Basic network connectivity testing.
- DNS resolution and HTTPS verification.
- Technical documentation and troubleshooting reporting.

Environment: Personal Windows workstation and ServiceNow Personal Developer Instance.
