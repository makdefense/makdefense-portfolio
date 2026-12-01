# [Detection Engineering for SOC]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [Sigma Language]  
**Date Completed**: [11/30/2026]

**Lab Link**: [https://tryhackme.com/room/sigmalanguage]

---

## 🧠 Summary

> In this lab, I explored Sigma, a vendor-agnostic detection language used to create and share security detection rules across different SIEM platforms. I gained hands-on experience
reading, writing, validating, and tuning Sigma rules to detect suspicious activities within Windows environments. Throughout the lab, I developed a deeper understanding of Sigma rule
structure, detection logic, field modifiers, conditions, and filters. I also learned how to identify and minimize false positives and false negatives to improve detection accuracy.
This lab strengthened my detection engineering skills and enhanced my ability to develop effective, reliable, and platform-independent detection rules for identifying potential security
threats.

---

## 🎯 Objectives

- [ ] Understand the role of Sigma rules in modern SOCs.
- [ ] Read Sigma rules and understand exactly what it detects.
- [ ] Write your own Sigma rule.
- [ ] Convert a Sigma rule into multiple SIEM query languages.
- [ ] Identify common Sigma syntax mistakes.

---


## 🧰 Tools Used
- THM AttackBox

---

## 📊 Analysis & Screenshots

*** Anatomy of a Sigma Rule ***

> For this section of the lab, I was tasked with analyzing a real Sigma rule and answering a series of questions. For the first question, I had to identify a known malware family that
uses the technique described in the rule's metadata. Upon opening and analyzing the rule, I was able to identify the malware family as:

Emotet
>
> <img width="1188" height="466" alt="1" src="https://github.com/user-attachments/assets/03c60a81-6210-47f5-9a49-6b56f7edb473" />

> I then identified the name of the filter selection used to exclude a specific CommandLine parameter as:

filter_optional_remote_signed
>
> <img width="1158" height="271" alt="2" src="https://github.com/user-attachments/assets/c9cc7a5a-36dd-4801-9593-4af8c738e121" />

> I then identified the field used within selection_img to detect PowerShell execution even when the executable has been renamed. The field was identified as:

OriginalFileName
>
> <img width="706" height="390" alt="3" src="https://github.com/user-attachments/assets/2bee61e7-b891-41ba-b520-7ba60a555888" />

*** Writing a Sigma Rule ***

> Moving on to this section of the lab, I was tasked with creating and validating a Sigma rule before answering a series of questions. For the first question, I had to determine which log
category would be most appropriate for covering both Sysmon Event ID 1 and Windows Security Event ID 4688. After creating and validating the Sigma rule, I identified the appropriate log
category as:

process_creation
>
> <img width="631" height="596" alt="4" src="https://github.com/user-attachments/assets/f1ab78d5-8c15-4643-99f5-c1ecc06d0b40" />
> <img width="893" height="1094" alt="5" src="https://github.com/user-attachments/assets/ad3c648c-c88f-40d1-8afa-99b0f5ff83af" />

> To validate the syntax and structure of the Sigma rule, I used the following command:

sigma check

*** From YAML to SIEM Query ***

> Moving on to this section of the lab, I was tasked with converting the Sigma rule I had previously created, first-detection.yml, into three different SIEM query languages: Splunk SPL,
Microsoft Sentinel KQL, and Elastic EQL. After completing the conversions, I was required to answer a series of questions. For the first question, I had to identify the field that Splunk
SPL uses to represent the CommandLine field. Upon analyzing the converted query, I identified the corresponding field as:

Processes.process
>
> <img width="778" height="97" alt="6" src="https://github.com/user-attachments/assets/2c970f80-4183-4a20-9592-10a9463f15a8" />
> <img width="408" height="215" alt="7" src="https://github.com/user-attachments/assets/56adf9a0-d236-49fb-9135-b7bb26d7a374" />

> For the next question, after converting the Sigma rule into Microsoft Sentinel KQL, I analyzed the converted query and identified the field used to represent the Image field as:

FolderPath
>
> <img width="875" height="83" alt="8" src="https://github.com/user-attachments/assets/eba2977a-e415-4b3e-94b2-bde316856bd3" />
> <img width="295" height="114" alt="9" src="https://github.com/user-attachments/assets/ee35279c-ae17-4c1f-8751-35379eeacad4" />

> For the final question of this section, after converting the Sigma rule into Elastic EQL, I analyzed the converted query and identified the field used to represent the CommandLine field
as:

process.command_line
>
> <img width="785" height="79" alt="10" src="https://github.com/user-attachments/assets/f00e389b-c460-4cc4-9fdb-50ebd94d0347" />
> <img width="426" height="160" alt="11" src="https://github.com/user-attachments/assets/152fc442-4aac-41a1-b57c-05fef3d36380" />

*** Sigma Rule Tuning ***

> For this final section of the room, I was tasked with identifying and correcting errors in Sigma detection rules. The first rule, PowerShell Download Cradle, was designed to detect
PowerShell invoking Net.WebClient download methods to retrieve remote payloads. After correcting and tuning the detection rule, I successfully recovered the following flag:

THM{P0W3R_SH3LL_CR4DL3}
>
> <img width="490" height="376" alt="12" src="https://github.com/user-attachments/assets/da2da5b6-c2ae-412b-b1cc-d3e38fdc4d7b" />
> <img width="1477" height="929" alt="13" src="https://github.com/user-attachments/assets/017b32cc-60a5-4d3a-8589-4799aa36811a" />
> <img width="1495" height="833" alt="14" src="https://github.com/user-attachments/assets/215884ee-a5aa-45d3-acee-13c8319e2346" />
> <img width="1110" height="398" alt="15" src="https://github.com/user-attachments/assets/6809b7e3-7b81-4537-b68e-e46acef18f7d" />

> The next rule, Credential Dump Staging via rundll32, was designed to detect the abuse of rundll32.exe in conjunction with comsvcs.dll or vaultcli.dll for credential dumping, including
execution initiated by suspicious scripting hosts. After correcting and tuning the detection rule, I successfully recovered the following flag:

THM{CR3D_DUMP_4TTCK}
>
> <img width="1496" height="953" alt="16" src="https://github.com/user-attachments/assets/cb37eed8-5065-4046-818b-6ad2d2eee07a" />
> <img width="1171" height="881" alt="17" src="https://github.com/user-attachments/assets/8b50f48a-200c-4f68-8e80-03c00469906d" />
> <img width="1249" height="633" alt="18" src="https://github.com/user-attachments/assets/a1ab0846-3f35-44b6-9b52-81fa3662dd59" />

> The final rule, Renamed PsExec Execution, was designed to detect the execution of renamed PsExec binaries by identifying discrepancies between the original filename metadata and the
current executable name. After correcting and tuning the detection rule to eliminate false positives and false negatives, I successfully recovered the following flag:

THM{R3N4M3D_P53X3C}
>
> <img width="1492" height="997" alt="19" src="https://github.com/user-attachments/assets/7fcb6894-e6e9-46ff-8634-b665eb75557d" />
> <img width="1177" height="716" alt="20" src="https://github.com/user-attachments/assets/e252aadb-daba-4de7-8dd7-c804ab8ef787" />
> <img width="1171" height="599" alt="21" src="https://github.com/user-attachments/assets/a49639ac-c414-482f-add6-2cc4183607f4" />

---

## Reflection

> This lab reinforced my understanding of the importance of Sigma in detection engineering and its ability to provide a standardized approach to threat detection across different SIEM
platforms. Through hands-on exercises, I learned that developing effective detection rules requires careful attention to syntax, detection logic, and the selection of relevant event
fields. Troubleshooting and refining my rules helped me understand how overly broad or restrictive detection criteria can contribute to false positives and false negatives. This
experience strengthened my analytical, technical, and problem-solving skills while emphasizing the importance of continuously testing and tuning detection rules. The knowledge gained from
this lab will help me become more proficient in detection engineering and better prepare me for a professional career in cybersecurity.
