# TryHackMe --- Eviction \| Room Writeup

**Room:** [Eviction](https://tryhackme.com/room/eviction)\
**Platform:** TryHackMe\
**Focus:** Threat Intelligence, APT Analysis, MITRE ATT&CK, SOC
Operations\
**Threat Group:** APT28 (G0007)

------------------------------------------------------------------------

## 1. Introduction

The Eviction room focuses on understanding Advanced Persistent Threats
(APTs), their behaviours, and the techniques they use throughout an
attack lifecycle.

In this room, we take the role of a security analyst at **E-corp**,
where Sunny is investigating suspicious activities associated with an
APT group.

The objective is to investigate the adversary's potential activities,
identify the techniques used at different stages of the attack, and
determine what security indicators should be monitored to prevent data
theft.

Rather than focusing on exploitation, this room emphasizes understanding
adversary behaviour through the MITRE ATT&CK framework.

## 2. Understanding APT28 (G0007)

APT28 is a threat group tracked by MITRE ATT&CK under the identifier
**G0007**. It is also known by several other names, including Fancy
Bear, Sofacy, and Forest Blizzard.

APT28 has been associated with various cyber espionage activities and
has used techniques involving phishing, credential compromise,
execution, persistence, lateral movement, data collection, and
exfiltration.

Understanding its tactics and techniques helps security analysts
recognize suspicious patterns and develop appropriate detection
strategies.

**Reference:** [MITRE ATT&CK --
APT28](https://attack.mitre.org/groups/G0007/)

## 3. Investigation and Analysis

The investigation follows the adversary's potential progression through
different stages of an attack.

### Q1. Reconnaissance and Initial Access

**Question:** What is a technique used by the APT to both perform recon
and gain initial access?

**Answer:** `Spearphishing Link`

**Explanation:**

Spearphishing is a targeted phishing technique in which an attacker
sends a carefully crafted message to a specific individual or
organization.

A malicious link may direct the recipient to a fraudulent website or
another resource controlled by the attacker.

This technique can help an adversary gather information about potential
victims while also creating an opportunity to obtain initial access.

**SOC Detection Opportunities:** - Monitor suspicious email links. -
Investigate unusual URLs and domains. - Review email security gateway
alerts. - Look for unexpected connections following email delivery.

### Q2. Resource Development

**Question:** Sunny identified that the APT might have moved forward
from the recon phase. Which accounts might the APT compromise while
developing resources?

**Answer:** `Email Accounts`

**Explanation:**

Compromised email accounts can provide an attacker with access to
legitimate communication channels.

APT28 has been associated with compromising email accounts and using
them to distribute credential-phishing messages.

This can make malicious communications appear more trustworthy because
they originate from an account that recipients may already recognize.

**MITRE ATT&CK:** T1586.002 -- Compromise Accounts: Email Accounts.

**SOC Detection Opportunities:** - Monitor unusual email login
locations. - Investigate unexpected forwarding rules. - Look for unusual
outbound email activity. - Review suspicious authentication events.

### Q3. User Execution

**Question:** E-corp has found that the APT might have gained initial
access using social engineering to make the user execute code. What two
techniques of user execution should Sunny look out for?

**Answer:** `Malicious File and Malicious Link`

**Explanation:**

Social engineering can persuade users to interact with malicious
content.

Two relevant execution techniques are:

**1. Malicious File**

A user is tricked into opening or executing a malicious file. This may
result in unauthorized code execution on the affected system.

**2. Malicious Link**

A user interacts with a malicious link that may lead to harmful content
or trigger an unwanted action.

**MITRE ATT&CK:** - T1204.002 -- User Execution: Malicious File. -
T1204.001 -- User Execution: Malicious Link.

**SOC Detection Opportunities:** - Review endpoint security alerts. -
Investigate suspicious file execution. - Correlate email activity with
endpoint events. - Monitor unusual child processes.

### Q4. Command and Scripting Interpreters

**Question:** If the above technique was successful, which scripting
interpreters should Sunny search for to identify successful execution?

**Answer:** `PowerShell and Windows Command Shell`

**Explanation:**

PowerShell and Windows Command Shell are legitimate Windows utilities
frequently used by administrators.

However, threat actors can also abuse these interpreters to execute
commands and scripts on compromised systems.

For a SOC analyst, the presence of these processes alone is not proof of
malicious activity. Their execution context and associated behaviour are
important.

**MITRE ATT&CK:** - T1059.001 -- PowerShell. - T1059.003 -- Windows
Command Shell.

**SOC Detection Opportunities:** - Monitor unusual PowerShell
execution. - Review command-line arguments. - Investigate unexpected
parent-child process relationships. - Correlate script execution with
suspicious network connections.

### Q5. Persistence Through Registry Run Keys

**Question:** While looking at the scripting interpreters identified in
Q4, Sunny found some obfuscated scripts that changed the registry.
Assuming these changes are for maintaining persistence, which registry
keys should Sunny observe?

**Answer:** `Registry Run Keys`

**Explanation:**

Registry Run Keys are Windows registry locations associated with
automatically starting programs during user logon or system startup.

An attacker may abuse these locations to maintain persistence, allowing
malicious programs to execute again after a user logs in.

Unexpected modifications to startup-related registry entries should be
investigated.

**MITRE ATT&CK:** T1547.001 -- Boot or Logon Autostart Execution:
Registry Run Keys / Startup Folder.

**SOC Detection Opportunities:** - Monitor changes to Run and RunOnce
registry entries. - Investigate unexpected startup applications. -
Review the process responsible for registry modifications. - Correlate
registry changes with recently created files.

### Q6. Defense Evasion Through System Binaries

**Question:** Sunny identified that the APT executes system binaries to
evade defences. Which system binary's execution should Sunny scrutinize
for proxy execution?

**Answer:** `Rundll32`

**Explanation:**

Rundll32 is a legitimate Windows utility used to execute functions
exported from DLL files.

Threat actors can abuse this trusted system binary to execute malicious
DLL-related functionality.

Because Rundll32 is a legitimate Windows component, analysts should
investigate its execution context instead of automatically treating
every execution as malicious.

**MITRE ATT&CK:** T1218.011 -- System Binary Proxy Execution: Rundll32.

**SOC Detection Opportunities:** - Monitor unusual Rundll32 process
execution. - Review command-line arguments. - Investigate DLL files
loaded by Rundll32. - Look for execution from suspicious directories.

### Q7. Discovery Through Network Sniffing

**Question:** Sunny identified tcpdump on one of the compromised hosts.
Assuming this was placed there by the threat actor, which technique
might the APT be using here for discovery?

**Answer:** `Network Sniffing`

**Explanation:**

Tcpdump is a command-line packet analysis utility used to capture and
inspect network traffic.

Although it has legitimate administrative and troubleshooting purposes,
an attacker may use packet-capture utilities to observe network
communications and discover useful information about the environment.

The presence of tcpdump on a compromised host should be investigated in
context.

**MITRE ATT&CK:** T1040 -- Network Sniffing.

**SOC Detection Opportunities:** - Investigate unexpected packet-capture
utilities. - Review process execution history. - Monitor unusual network
interface activity. - Correlate packet-capture activity with other
suspicious events.

### Q8. Lateral Movement Through Remote Services

**Question:** It looks like the APT achieved lateral movement by
exploiting remote services. Which remote services should Sunny observe
to identify APT activity traces?

**Answer:** `SMB/Windows Admin Shares`

**Explanation:**

Server Message Block (SMB) is a network protocol commonly used for file
and resource sharing in Windows environments.

Windows administrative shares provide access to administrative resources
on remote systems.

Attackers may abuse SMB and administrative shares to transfer files and
move between compromised systems.

For a SOC analyst, unusual access to administrative shares can be an
important indicator of suspicious lateral movement.

**MITRE ATT&CK:** T1021.002 -- Remote Services: SMB/Windows Admin
Shares.

**SOC Detection Opportunities:** - Monitor unusual SMB connections. -
Review access to administrative shares. - Investigate unexpected
authentication events. - Look for unusual file transfers between
internal hosts.

### Q9. Collection of Intellectual Property

**Question:** It looked like the primary goal of the APT was to steal
intellectual property from E-corp's information repositories. Which
information repository can be the likely target of the APT?

**Answer:** `SharePoint`

**Explanation:**

Microsoft SharePoint is a collaboration and information-management
platform used by organizations to store and share documents.

An attacker seeking intellectual property may target SharePoint
repositories to collect sensitive organizational information.

Unauthorized access or unusual document collection activity may indicate
an attempt to gather valuable information.

**MITRE ATT&CK:** T1213.002 -- Data from Information Repositories:
SharePoint.

**SOC Detection Opportunities:** - Monitor unusual SharePoint access. -
Investigate bulk document downloads. - Review unexpected access to
sensitive repositories. - Correlate suspicious account activity with
file access events.

### Q10. Exfiltration Through Proxies

**Question:** Although the APT had collected the data, it could not
connect to the C2 for data exfiltration. To thwart any attempts to do
that, what types of proxy might the APT use?

**Answer:** `External Proxy and Multi-hop Proxy`

**Explanation:**

Proxies can be used to relay network communications between systems.

APT28 has been associated with proxy techniques that can obscure the
original source of network traffic.

**1. External Proxy**

An external proxy allows traffic to be relayed through another external
system, potentially hiding the original source of communications.

**2. Multi-hop Proxy**

Multi-hop proxying routes traffic through multiple intermediary systems,
making it more difficult to identify the original source.

**MITRE ATT&CK:** - T1090.002 -- External Proxy. - T1090.003 --
Multi-hop Proxy.

**SOC Detection Opportunities:** - Investigate unusual outbound
connections. - Monitor connections to unexpected proxy infrastructure. -
Review abnormal network communication patterns. - Correlate outbound
traffic with suspicious endpoint activity.

------------------------------------------------------------------------

## 4. Attack Lifecycle Summary

The investigation demonstrates how different techniques can fit together
throughout an intrusion.

  Attack stage                      Technique / Activity
  --------------------------------- --------------------------------------
  Reconnaissance / Initial Access   Spearphishing Link
  Resource Development              Compromise Email Accounts
  Execution                         Malicious File and Malicious Link
  Command Execution                 PowerShell and Windows Command Shell
  Persistence                       Registry Run Keys
  Defense Evasion                   Rundll32
  Discovery                         Network Sniffing
  Lateral Movement                  SMB/Windows Admin Shares
  Collection                        SharePoint
  Exfiltration                      External Proxy and Multi-hop Proxy

## 5. Key SOC Analyst Takeaways

This room helped reinforce several important SOC investigation concepts.

**1. Process Monitoring**

Legitimate Windows utilities can be abused by attackers. Monitoring
process execution, command-line arguments, and parent-child
relationships helps identify suspicious behaviour.

**2. Email Security**

Phishing remains an important initial access and credential-compromise
concern. Email security monitoring is essential.

**3. Persistence Monitoring**

Unexpected registry modifications can indicate attempts to maintain
access to compromised systems.

**4. Network Monitoring**

Unusual SMB connections, packet-capture activity, and unexpected proxy
communications can provide valuable investigation leads.

**5. Data Access Monitoring**

Monitoring sensitive repositories such as SharePoint can help identify
suspicious collection and potential data theft.

**6. MITRE ATT&CK**

The MITRE ATT&CK framework provides a common language for describing
adversary behaviour and mapping observed activity to known techniques.

## 6. Conclusion

The Eviction room provided a practical introduction to analysing APT
behaviour using the MITRE ATT&CK framework.

By investigating the activities associated with APT28, I learned how
phishing, command execution, persistence, defense evasion, discovery,
lateral movement, collection, and exfiltration techniques can contribute
to an intrusion.

The most important takeaway is that identifying individual suspicious
events is only one part of security monitoring. Correlating those events
and understanding how they relate to an attack lifecycle is what makes
an investigation more meaningful.

**Room Status:** Completed\
**Primary Learning Outcome:** Understanding APT behaviour and
identifying potential detection opportunities from a SOC analyst's
perspective.

------------------------------------------------------------------------

## References

1.  [TryHackMe -- Eviction](https://tryhackme.com/room/eviction)
2.  [MITRE ATT&CK -- APT28
    (G0007)](https://attack.mitre.org/groups/G0007/)
3.  [MITRE ATT&CK -- External Proxy
    (T1090.002)](https://attack.mitre.org/techniques/T1090/002/)
4.  [MITRE ATT&CK -- Multi-hop Proxy
    (T1090.003)](https://attack.mitre.org/techniques/T1090/003/)
5.  [MITRE ATT&CK -- SMB/Windows Admin
    Shares](https://attack.mitre.org/techniques/T1021/002/)

*Disclaimer: This writeup documents the TryHackMe learning exercise.
Detection opportunities are general defensive recommendations, not
evidence that each event was observed in a live environment.*
