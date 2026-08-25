# Advanced-Enterprise-DevSecOps-Pipeline-Custom-SIEM-Detection-Automated-Active-Response-Containment
This project demonstrates the engineering and implementation of a hybrid, cross-platform security monitoring and automated incident response infrastructure using Wazuh XDR/SIEM.
Moving beyond default out-of-the-box configurations, I architected a custom Active Response Hook pipeline. When a threat actor triggers a high-severity privilege escalation or asset tampering signature, the defensive framework interceptor dynamically executes localized containment scripts at the operating system kernel layer in under one second.
---
## Engineered Technical Capabilities
* **Dynamic Structural Ingestion:** Configured real-time, user-tracked File Integrity Monitoring (FIM) utilizing the Linux kernel infrastructure loop (whodata="yes") for granular accountability.
* **Tuning Decoders & Rules Custom Overrides:** Authored custom XML detection rulesets, transforming standard baseline anomalies into critical enterprise priority warnings.
* **Automated Defensive Hooks:** Created a standalone cross-platform Active Response interface that binds explicit Rule IDs directly to automated orchestration playbooks.
* **Secure Low-Level Scripting:** Programmed fault-tolerant, path-explicit shell scripts capable of operating flawlessly within restricted sandboxed runtime environments.
---
### Configuration Architecture & Code Blueprints
* The Analyzer Logic Matrix `/var/ossec/etc/rules/local_rules.xml`This custom rule block overrides default, low-priority file tampering alert codes. It binds telemetry data streams directly to advanced enterprise criticality tiers and global matrix threat designations.xml
* The Automation Orchestrator Hook `/var/ossec/etc/ossec.conf`This configuration layout links our custom detection rules engine straight to our native executable defensive shell scripts, enforcing automatic safety timeout controls.
* The Defensive Shell Script Execution `/active-response/bin/soc-alert.sh` A secure, hardened script that executes at the root administrative level. It utilizes absolute binary pathing to bypass environment restrictions imposed by standard host daemon sandboxes.
---
#### Forensic Validation & Detonation Testing
To validate the operational readiness of the incident containment pipeline without compromising laboratory host stability, a live security injection sequence was simulated:
* Malicious Parameter Modification: An administrative text injection payload was forcefully appended to a crown-jewel file path asset: `echo "# Testing Cloned Security Architecture Automation" >> /etc/hosts`
* SIEM Structural Diagnostic Validation: The underlying event string configuration was verified using the native log analysis simulation testbed utility:`/var/ossec/bin/wazuh-logtest` **Result: Phase 2 (JSON Decoder) successfully mapped the properties, and Phase 3 (Rules Matcher) successfully fired Rule ID: 100015 at a critical Level 12 Emergency Rating.**
* Active Script Countermeasure Verification: Executing the file change successfully forced the background manager daemon to automatically launch our threat mitigation script:`cat /tmp/CONTAINMENT_PROOF.txt` Output Verification: `EMERGENCY CONTAINMENT ACTIVATED: TARGET CLOSED DOWN`
---
##### Engineering Insights & Lessons Conquered
During development, several real-world architectural bugs were systematically triaged and resolved:
* JSON Structure Mismatches: Fixed parsing issues where the rules engine dropped raw data streams by building explicit JSON object telemetry rules.
* Sandbox Environment Hardening: Mitigated runtime configuration issues by replacing implicit aliases with absolute path allocations `/usr/bin/echo`
* XML Dependency Conflict Resolution: Remediated duplicate rule logic blocks by auditing and flattening structural <group> tags
