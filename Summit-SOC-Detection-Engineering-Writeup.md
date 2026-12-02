# TryHackMe --- Summit \| SOC Detection Engineering Writeup

**Platform:** TryHackMe\
**Room:** [Summit](https://tryhackme.com/room/summit)\
**Focus:** SOC Operations, Malware Analysis, Detection Engineering,
Sigma, Pyramid of Pain\
**Scenario:** PicoSecure purple-team detection exercise

------------------------------------------------------------------------

## 1. Introduction

The **Summit** room is a simulated purple-team engagement in which a
security analyst works alongside an external penetration tester. The
tester repeatedly attempts to execute malware samples on a simulated
workstation, while the analyst configures security controls to detect
and prevent each attempt.

The challenge follows the **Pyramid of Pain**. As the investigation
progresses, the analyst moves from simple indicators such as file hashes
towards behavioural indicators and patterns that are more difficult for
an adversary to change.

The goal is not simply to identify malware. It is to use evidence from
each sample to improve defensive controls, validate detections, and make
the simulated adversary's work increasingly difficult.

## 2. Objectives

During this room, the investigation involves:

-   Analysing malware samples in the simulated malware sandbox.
-   Extracting indicators such as file hashes, IP addresses, and
    domains.
-   Creating firewall and DNS filtering rules.
-   Reviewing registry activity and building a Sigma detection rule.
-   Analysing network and command logs.
-   Validating detections and collecting the flags delivered through the
    simulated email inbox.

## 3. Understanding the Pyramid of Pain

The Pyramid of Pain describes different types of indicators defenders
can use to detect adversary activity. The higher an indicator sits on
the pyramid, the more effort an attacker may need to change it.

The room progressively introduces several indicator types:

  -----------------------------------------------------------------------
  Indicator               What it represents      Defensive use
  ----------------------- ----------------------- -----------------------
  Hash values             A file's unique         Identify a known sample
                          fingerprint             

  IP addresses            Network endpoints       Block or investigate
                                                  suspicious connections

  Domain names            Internet names used by  Apply DNS filtering
                          malware                 

  Host and system         Changes to system       Detect suspicious
  activity                configuration           behaviour

  Network patterns        Repeated or unusual     Identify recurring
                          communication           malicious traffic
                          characteristics         

  Command and file        Actions performed on a  Detect suspicious file
  activity                host                    creation and activity
  -----------------------------------------------------------------------

The practical lesson is that a hash-only detection is fragile:
recompiling or modifying a file can change its hash. Behavioural
detections can remain useful even when an attacker changes the original
sample.

**Reference:** [TryHackMe --- The Pyramid of
Pain](https://tryhackme.com/room/pyramidofpain)

------------------------------------------------------------------------

## 4. Investigation Walkthrough

### Preparation --- Start the simulated environment

1.  Start the Summit machine from the room's Task 1 section.
2.  Wait for the lab URL to become available.
3.  Open the provided URL and allow the environment to finish loading.
4.  If the application displays a temporary gateway error while
    starting, wait briefly and refresh.
5.  Open the simulated mailbox and read the message from Sphinx. The
    email provides the context and points to the sample or log that
    needs to be investigated.

The lab contains several simulated security tools, including a malware
sandbox, hash management, firewall management, DNS filtering, and a
Sigma Rule Builder.

### Sample 1 --- Detecting a file by its hash

**Question:** What is the first flag you receive after successfully
detecting `sample1.exe`?

**Detection type:** File hash\
**Control used:** Hash blocklist

#### Analysis

1.  Open the email from Sphinx.
2.  Select the `sample1.exe` attachment to open the Malware Sandbox.
3.  Submit the sample for analysis.
4.  Review the analysis results and locate the file's SHA256 hash.
5.  Copy the SHA256 value.
6.  Open the application menu and select **Manage Hashes**.
7.  Select **SHA256**, paste the copied hash, and submit it.
8.  Confirm that the hash was added to the blocklist.
9.  Return to the mailbox and read the new message from Sphinx.

The lab confirms that the sample was prevented from executing after its
hash was added to the blocklist.

**Flag 1:**

``` text
THM{f3cbf08151a11a6a331db9c6cf5f4fe4}
```

#### SOC takeaway

Hash-based detection is useful when a known malicious file has already
been identified. However, a hash changes when the file is modified or
recompiled. It is therefore a useful first layer of detection, not a
complete detection strategy.

------------------------------------------------------------------------

### Sample 2 --- Blocking a suspicious IP address

**Question:** What is the second flag you receive after successfully
detecting `sample2.exe`?

**Detection type:** IP address\
**Control used:** Egress firewall rule

#### Analysis

Sphinx recompiles the malware and provides `sample2.exe`. Since the file
has changed, the previous hash-based detection is no longer sufficient.

1.  Open the new email and select the `sample2.exe` attachment.
2.  In the Malware Sandbox, select `sample2.exe` from the file dropdown.
3.  Submit the sample for analysis.
4.  Review the analysis results, particularly the **Network Activity**
    section.
5.  Identify the suspicious destination IP address:

``` text
154.35.10.113
```

6.  Open **Firewall Manager** from the application menu.
7.  Select **Create Firewall Rule**.
8.  Configure the rule using the values below.

  Field            Value
  ---------------- ---------------
  Type             Egress
  Source IP        Any
  Destination IP   154.35.10.113
  Action           Deny

9.  Save the rule.
10. Confirm that the application reports that `sample2.exe` was blocked.
11. Open the new email from Sphinx and retrieve the flag.

**Flag 2:**

``` text
THM{2ff48a3421a938b388418be273f4806d}
```

#### SOC takeaway

An IP address can provide a useful network-level indicator. An egress
rule can prevent internal systems from connecting to a known suspicious
destination.

In a real environment, analysts should validate the IP's reputation and
business context before blocking it. Shared hosting and cloud
infrastructure can serve legitimate services as well.

------------------------------------------------------------------------

### Sample 3 --- Blocking a malicious domain

**Question:** What is the third flag you receive after successfully
detecting `sample3.exe`?

**Detection type:** Domain name\
**Control used:** DNS filtering rule

#### Analysis

1.  Read the latest email from Sphinx.
2.  Open the `sample3.exe` attachment.
3.  Select `sample3.exe` in the Malware Sandbox and submit it for
    analysis.
4.  Review the **Behaviour Analysis** section.
5.  Scroll through the analysis results and inspect the available
    artifacts.
6.  Identify the suspicious domain:

``` text
emudyn.bresonicz.info
```

7.  Open **DNS Filter** from the application menu.
8.  Select **Create DNS Rule**.
9.  Configure the rule as follows.

  Field         Value
  ------------- -----------------------
  Rule name     Stop Malware download
  Category      Malware
  Domain Name   emudyn.bresonicz.info
  Action        Deny

10. Save the DNS rule.
11. Confirm that the application reports that `sample3.exe` was blocked.
12. Open the new email from Sphinx and retrieve the flag.

**Flag 3:**

``` text
THM{4eca9e2f61a19ecd5df34c788e7dce16}
```

#### SOC takeaway

Domain-based detection provides another layer of protection. Even when a
malware sample changes and its file hash is different, its communication
with a known malicious domain may still be detectable.

DNS filtering can help prevent systems from resolving or communicating
with known malicious domains.

------------------------------------------------------------------------

### Sample 4 --- Detecting Windows Defender tampering

**Question:** What is the fourth flag you receive after successfully
detecting `sample4.exe`?

**Detection type:** Registry modification\
**Control used:** Sigma rule based on Sysmon events

#### Analysis

1.  Read the new email from Sphinx.
2.  Open `sample4.exe` in the Malware Sandbox.
3.  Submit the sample for analysis.
4.  Review the **Behaviour Analysis** section.

The analysis indicates that the malware disables Windows Defender
real-time monitoring.

5.  Scroll down to **Registry Activity**.
6.  Inspect the registry modifications and identify the event associated
    with the Defender setting.
7.  Record the registry key, value name, and modified value.

The relevant registry information is:

**Registry key:**

``` text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection
```

**Registry value name:**

``` text
DisableRealtimeMonitoring
```

**Modified value:**

``` text
1
```

#### Building the Sigma detection

8.  Open **Sigma Rule Builder** from the application menu.
9.  Select **Create Sigma Rule**.
10. For the log source, select **Sysmon Event Logs**.
11. Select **Registry Modifications**.
12. Enter the registry information collected from the malware analysis.
13. Map the activity to the relevant MITRE ATT&CK defensive-evasion
    category (**TA0005**).
14. Select **Validate Rule**.

The application confirms whether the rule detects the simulated malware
activity.

15. Return to the mailbox and open the new email from Sphinx.

**Flag 4:**

``` text
THM{c956f455fc076aea829799c0876ee399}
```

#### SOC takeaway

This stage moves beyond static indicators and focuses on behaviour.

A malware sample may change its hash, IP address, or domain, but
modifying a security configuration is still a meaningful behaviour to
monitor.

A registry modification involving Windows Defender real-time monitoring
should be investigated, especially when it is initiated by an unexpected
process.

**MITRE ATT&CK context:** Defense Evasion (TA0005). The specific
behaviour is associated with impairing or disabling defensive tools.

------------------------------------------------------------------------

### Sample 5 --- Detecting suspicious network communication

**Question:** What is the fifth flag you receive after successfully
detecting `sample5.exe`?

**Detection type:** Network communication pattern\
**Control used:** Sigma rule

#### Analysis

1.  Read the new email from Sphinx.
2.  Open the `outgoing_connections.log` attachment.
3.  Review the connection records and look for recurring patterns.
4.  The reference walkthrough identifies the following repeated
    characteristics:

  Field                 Observed value
  --------------------- ------------------
  Destination IP        `51.102.10.19`
  Destination port      `443`
  Connection interval   Every 30 minutes
  Packet size           `97 bytes`

These repeated characteristics provide useful context for a detection
rule.

#### Building the Sigma detection

5.  Open **Sigma Rule Builder**.
6.  Select **Create Sigma Rule**.
7.  The reference walkthrough selects **Sysmon Event Logs** as the log
    source.
8.  Review the available event categories and choose the option
    appropriate to the network connection evidence.
9.  Use the observed destination and communication characteristics to
    configure the rule.
10. Select **Validate Rule**.
11. Confirm that the application reports a successful detection.
12. Return to the mailbox and retrieve the fifth flag from Sphinx's
    email.

**Flag 5:**

``` text
THM{46b21c4410e47dc5729ceadef0fc722e}
```

> **Documentation note:** The Medium reference does not clearly show the
> exact second-stage event-category selection or all final Sigma rule
> fields for this sample. The observed IP, port, interval, and
> packet-size details above are preserved from the reference; the
> omitted UI selections have not been guessed.

#### SOC takeaway

Repeated network connections can reveal suspicious communication
patterns. A connection to port 443 is not automatically malicious
because HTTPS is widely used by legitimate services.

The timing, destination, packet characteristics, process context, and
surrounding activity should be considered together.

------------------------------------------------------------------------

### Final Stage --- Detecting suspicious file creation

**Question:** What is the final flag you receive from Sphinx?

**Detection type:** File creation and modification\
**Control used:** Sigma rule based on Sysmon events

#### Analysis

1.  Read the latest email from Sphinx.
2.  Open the `commands.log` attachment.
3.  Review the logged command and file activity.
4.  The reference walkthrough identifies a file being created in the
    temporary directory:

``` text
%temp%\exfiltr8.log
```

The file is associated with the simulated malware's preparation of
information for exfiltration.

#### Building the Sigma detection

5.  Open **Sigma Rule Builder**.
6.  Select **Create Sigma Rule**.
7.  Select **Sysmon Event Logs** as the log source.
8.  Select **File Creation and Modification**.
9.  Enter the file location and filename identified during the
    investigation.

  Field                 Value
  --------------------- -----------------------
  File path             `%temp%`
  Filename              `exfiltr8.log`
  MITRE ATT&CK tactic   Exfiltration (TA0010)

10. Select **Validate Rule**.
11. Confirm that the application successfully detects the simulated
    activity.
12. Return to the mailbox and open the final email from Sphinx.
13. Retrieve the final flag.

**Final Flag:**

``` text
THM{c8951b2ad24bbcbac60c16cf2c83d92c}
```

#### SOC takeaway

File creation and modification events can provide useful evidence of
suspicious activity.

Monitoring unusual files created in temporary directories can help
analysts identify malware staging or data-handling activity. However,
file location alone is not enough; analysts should also investigate the
process, user, file contents, and surrounding events.

------------------------------------------------------------------------

## 5. Flag Summary

  -----------------------------------------------------------------------------------------
  Stage                   Detection focus         Flag
  ----------------------- ----------------------- -----------------------------------------
  Sample 1                SHA256 hash             `THM{f3cbf08151a11a6a331db9c6cf5f4fe4}`

  Sample 2                Suspicious IP address   `THM{2ff48a3421a938b388418be273f4806d}`

  Sample 3                Malicious domain        `THM{4eca9e2f61a19ecd5df34c788e7dce16}`

  Sample 4                Registry modification   `THM{c956f455fc076aea829799c0876ee399}`

  Sample 5                Network communication   `THM{46b21c4410e47dc5729ceadef0fc722e}`
                          pattern                 

  Final stage             Suspicious file         `THM{c8951b2ad24bbcbac60c16cf2c83d92c}`
                          creation                
  -----------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 6. What I Learned

The Summit room provided practical exposure to several important SOC
activities.

### 1. Malware Analysis

I practised reviewing sandbox output to identify file hashes, network
indicators, registry activity, and behavioural artifacts.

### 2. Indicator-Based Detection

I learned how different indicators can be used to detect suspicious
activity, including hashes, IP addresses, and domain names.

### 3. Firewall and DNS Controls

The challenge demonstrated how egress firewall rules and DNS filtering
rules can help prevent communication with known malicious
infrastructure.

### 4. Sigma Rule Creation

I gained experience using a Sigma Rule Builder to create and validate
detections based on registry activity, network behaviour, and file
events.

### 5. Sysmon and Windows Telemetry

The room reinforced the value of endpoint telemetry for investigating
process, registry, and file-system activity.

### 6. Detection Engineering

A useful detection is not complete just because a rule has been created.
It should be validated against the activity it is intended to detect.

### 7. Pyramid of Pain

The most important lesson was understanding why behavioural indicators
can provide more resilient detection than relying exclusively on file
hashes.

------------------------------------------------------------------------

## 7. Conclusion

Summit was a practical introduction to SOC detection engineering and
purple-team operations.

Instead of simply identifying malware, the challenge required me to
analyse samples, extract indicators, configure defensive controls,
create detection rules, and validate those rules against simulated
adversary activity.

The progression from hash-based detection to behavioural detection
demonstrated why security teams should build multiple layers of defence.

For a SOC analyst, the key takeaway is that effective detection requires
more than collecting indicators. It requires understanding the evidence,
selecting the right telemetry, building meaningful rules, and validating
that those rules identify the activity they are designed to catch.

**Room:** Summit\
**Status:** Completed\
**Primary Learning Outcome:** Malware analysis, indicator-based
detection, Sigma rule creation, and SOC detection engineering.

------------------------------------------------------------------------

## 8. References

1.  [TryHackMe --- Summit](https://tryhackme.com/room/summit)
2.  [TryHackMe --- The Pyramid of
    Pain](https://tryhackme.com/room/pyramidofpain)
3.  [MITRE ATT&CK](https://attack.mitre.org/)
4.  [Sigma --- Generic Signature Format for SIEM
    Systems](https://sigmahq.io/)
5.  [Sysmon --- Microsoft
    Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

**Source note:** This writeup is an independently written explanation
based on the referenced Summit walkthrough and its reported lab
observations. The exact sample-specific indicators and flags are lab
values, not general-purpose threat intelligence. Where the reference did
not provide enough detail to reproduce a particular UI selection or rule
field, that limitation is stated rather than filled with an assumption.
