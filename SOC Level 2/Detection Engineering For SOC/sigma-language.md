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

> For this section of the lab, i had to practice analyzing a real sigma rule. I then had to answer a select set of questions. For the first question i had to figure out a known malware
that uses the technique based on the metadata. Upon launching the rule and analyzing it i was able to identify the known malware as:
Emotet
>
> <img width="1188" height="466" alt="1" src="https://github.com/user-attachments/assets/03c60a81-6210-47f5-9a49-6b56f7edb473" />

> I then identified the name of the selection that is excluding a specific CommandLine parameter to be:
filter_optional_remote_signed
>
> <img width="1158" height="271" alt="2" src="https://github.com/user-attachments/assets/c9cc7a5a-36dd-4801-9593-4af8c738e121" />

> The field that is used on selection_img to prevent the usage of a renamed PowerShell executable was identified as:
OriginalFileName
>
> <img width="706" height="390" alt="3" src="https://github.com/user-attachments/assets/2bee61e7-b891-41ba-b520-7ba60a555888" />

*** Writing a Sigma Rule ***

> Moving onto this section, i had to create a sigma rule, validate it then answer a select set of questions. For the first question i had to figure out which category is best for covering
both Sysmon Event ID 1 and Windows Security Event ID 4688. After creating the sigma rule, i identified the category:
process_creation
>
> <img width="631" height="596" alt="4" src="https://github.com/user-attachments/assets/f1ab78d5-8c15-4643-99f5-c1ecc06d0b40" />
> <img width="893" height="1094" alt="5" src="https://github.com/user-attachments/assets/ad3c648c-c88f-40d1-8afa-99b0f5ff83af" />

> To validate that the sigma rule was working correctly i used the command:
sigma check

*** From YAML to SIEM Query ***

> Moving onto this section, i was tasked with converting the sigma rule i created "first-detection.yml." I had to convert it into three different SIEM query languages which was Splunk SPL,
Microsoft Sentinel KQL, and Elastic EQL. I then had to answer a select set of questions. For the first question, after converting it to Splunk SPL, i identified the field used for
CommandLine to be:
Processes.process
>
> <img width="778" height="97" alt="6" src="https://github.com/user-attachments/assets/2c970f80-4183-4a20-9592-10a9463f15a8" />
> <img width="408" height="215" alt="7" src="https://github.com/user-attachments/assets/56adf9a0-d236-49fb-9135-b7bb26d7a374" />

> For the next question, after converting the sigma rule to Microsfot Sentinel KQL, i then identified the field used for Image to be:
FolderPath
>
> <img width="875" height="83" alt="8" src="https://github.com/user-attachments/assets/eba2977a-e415-4b3e-94b2-bde316856bd3" />
> <img width="295" height="114" alt="9" src="https://github.com/user-attachments/assets/ee35279c-ae17-4c1f-8751-35379eeacad4" />

> For the last question of this section, after converting the sigma rule to Elastic EQL, i then identified the field used for CommandLine to be:
process.command_line
>
> <img width="785" height="79" alt="10" src="https://github.com/user-attachments/assets/f00e389b-c460-4cc4-9fdb-50ebd94d0347" />
> <img width="426" height="160" alt="11" src="https://github.com/user-attachments/assets/152fc442-4aac-41a1-b57c-05fef3d36380" />

*** Sigma Rule Tuning ***

> For this final section of the room i had to tune sigma rule mistakes. For the first PowerShell Download Cradle rule which was configured to detect PowerShell invoking Net.WebClient
download methods to fetch remote payloads. After tuning the rule i recovered the flag:
THM{P0W3R_SH3LL_CR4DL3}
>
> <img width="490" height="376" alt="12" src="https://github.com/user-attachments/assets/da2da5b6-c2ae-412b-b1cc-d3e38fdc4d7b" />
> <img width="1477" height="929" alt="13" src="https://github.com/user-attachments/assets/017b32cc-60a5-4d3a-8589-4799aa36811a" />
> <img width="1495" height="833" alt="14" src="https://github.com/user-attachments/assets/215884ee-a5aa-45d3-acee-13c8319e2346" />
> <img width="1110" height="398" alt="15" src="https://github.com/user-attachments/assets/6809b7e3-7b81-4537-b68e-e46acef18f7d" />

> For the Credential Dump Staging via rundll32 rule which was configured to detect rundll32.exe abusing comsvcs.dll or vaultcli.dll for credential dumping, including execution spawned
from suspicious scripting hosts. After tuning the rule i recovered the flag:
THM{CR3D_DUMP_4TTCK}
>
> <img width="1496" height="953" alt="16" src="https://github.com/user-attachments/assets/cb37eed8-5065-4046-818b-6ad2d2eee07a" />
> <img width="1171" height="881" alt="17" src="https://github.com/user-attachments/assets/8b50f48a-200c-4f68-8e80-03c00469906d" />
> <img width="1249" height="633" alt="18" src="https://github.com/user-attachments/assets/a1ab0846-3f35-44b6-9b52-81fa3662dd59" />

> For the final Renamed PsExec Execution rule after tuning it i recovered the flag:
THM{R3N4M3D_P53X3C}
>
> <img width="1492" height="997" alt="19" src="https://github.com/user-attachments/assets/7fcb6894-e6e9-46ff-8634-b665eb75557d" />
> <img width="1177" height="716" alt="20" src="https://github.com/user-attachments/assets/e252aadb-daba-4de7-8dd7-c804ab8ef787" />
> <img width="1171" height="599" alt="21" src="https://github.com/user-attachments/assets/a49639ac-c414-482f-add6-2cc4183607f4" />

---

## Reflection

> 
