# UnrealIRCd 3.2.8.1 Penetration Testing Lab

## Overview

This project documents a hands-on penetration testing exercise conducted in an isolated virtual lab environment using Kali Linux and Metasploitable 2.

The objective was to identify a vulnerable UnrealIRCd service, investigate the corresponding Metasploit module, and demonstrate the security impact of the known backdoor vulnerability.

## Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Metasploitable 2
- Tool: Metasploit Framework
- Scanner: Nmap
- Target Service: UnrealIRCd
- Target Port: TCP 6667
- Exploit Module: `exploit/unix/irc/unreal_ircd_3281_backdoor`

## Methodology

### 1. Host Discovery and Service Enumeration

- Verified target connectivity using ICMP Ping.
- Performed service and version detection using Nmap.
- Identified UnrealIRCd running on TCP port 6667.

### 2. Metasploit Module Discovery

- Started the Metasploit Framework.
- Searched for UnrealIRCd-related modules.
- Identified the corresponding backdoor exploitation module.
- Reviewed the module information and required options.

### 3. Exploit Configuration

- Configured the attacker and target addresses.
- Reviewed the required exploit and payload parameters.
- Verified the configuration before execution.

### 4. Exploitation and Session Verification

- Executed the selected module against the isolated lab target.
- Successfully established a Meterpreter session.
- Confirmed access to the target environment.

### 5. Post-Exploitation Exploration

- Inspected the target filesystem.
- Navigated to `/etc/unreal`.
- Listed UnrealIRCd configuration and runtime files.

## Results

The exercise successfully demonstrated how an outdated and vulnerable UnrealIRCd installation could be compromised through its known backdoor vulnerability.

A Meterpreter session was established, allowing basic filesystem inspection within the target environment.

## Security Recommendations

- Upgrade vulnerable services to clean and supported versions.
- Verify the integrity of installed software packages.
- Disable unnecessary and outdated network services.
- Restrict service access through firewall rules.
- Monitor unexpected outbound connections and suspicious network activity.

## Learning Outcomes

- Practical Nmap service and version enumeration.
- Metasploit module discovery and configuration.
- Understanding the relationship between service vulnerabilities and exploitation.
- Initial hands-on experience with Meterpreter.
- Basic post-exploitation filesystem inspection.
- Understanding security remediation and attack surface reduction.

## Scope and Ethical Considerations

This exercise was performed exclusively within an isolated and controlled Metasploitable 2 virtual lab for educational purposes.

The private IP addresses used in the exercise belong to the lab environment.

No unauthorized systems were targeted.

## Documentation

The complete step-by-step walkthrough, including terminal screenshots and practical evidence, is available in:

`report/Metasploit_UnrealIRCd_Task.pdf`

## Author

Abdullah Yahya Al-Lahham

Cybersecurity Trainee | Informatics Engineering Student
