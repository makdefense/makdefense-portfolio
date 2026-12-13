# [Detection Engineering for SOC]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [SigHunt]  
**Date Completed**: [12/12/2026]

**Lab Link**: [https://tryhackme.com/room/sighunt]

---

## 🧠 Summary

> In this lab, I was tasked with analyzing newly acquired threat intelligence and developing detection rules to identify potential malicious activities. I gained hands-on experience
translating threat intelligence into actionable detection logic by identifying relevant indicators of compromise (IOCs), tactics, techniques, and procedures (TTPs), and suspicious
patterns within security event data. Throughout the lab, I developed a deeper understanding of how threat intelligence supports detection engineering and how detection rules can be
refined to improve accuracy and minimize false positives. This lab strengthened my analytical, investigative, and technical skills while enhancing my ability to develop effective
detection strategies based on emerging cybersecurity threats.

---

## 🎯 Objectives

- [ ] Complete "Sighunt" Challenge

---


## 🧰 Tools Used
- THM AttackBox
- Sigma Validator

---

## 📊 Analysis & Screenshots

*** Huntme Incident ***

> For this section of the lab, I assumed the role of a detection engineer tasked with creating Sigma rules to enhance my organization's detection capabilities and help prevent future
ransomware incidents. For the first challenge, I was required to modify the detection section of the Malicious MSHTA Sigma rule. After fine-tuning and successfully validating the rule,
I was able to retrieve the following flag:

THM{ph1sh1ng_msht4_101}
>
> <img width="631" height="650" alt="1" src="https://github.com/user-attachments/assets/1f4860ac-54b1-4a5b-a6f8-2322439cf695" />
> <img width="1392" height="1088" alt="2" src="https://github.com/user-attachments/assets/46e23791-d646-472a-895d-36e1db4348da" />
> <img width="1723" height="654" alt="3" src="https://github.com/user-attachments/assets/46f446a8-b8f0-421d-a118-fa469d447bb1" />
> <img width="532" height="241" alt="4" src="https://github.com/user-attachments/assets/6774c99f-84e6-4360-9c95-a24ed700693f" />


> For Challenge #2, I was tasked with fine-tuning the Certutil Download Sigma rule, which was designed to detect the abuse of certutil.exe to download remote files or potentially
malicious payloads. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{n0t_just_4_c3rts}
>
> <img width="1485" height="1103" alt="5" src="https://github.com/user-attachments/assets/a54bea45-428d-4e67-9dbd-03c914dc54af" />
> <img width="1714" height="572" alt="6" src="https://github.com/user-attachments/assets/dc6629b4-d60d-4548-85d0-8ccd0a1f699a" />

> For Challenge #3, I was tasked with fine-tuning the Netcat Execution Sigma rule, which was designed to detect the execution of Netcat associated with potentially malicious activities,
such as establishing reverse shell connections. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{cl4ss1c_n3tc4t_r3vs}
>
> <img width="1683" height="1093" alt="7" src="https://github.com/user-attachments/assets/5b50b9bf-fbb8-4726-80c5-d67f6df1f6c6" />
> <img width="1703" height="510" alt="8" src="https://github.com/user-attachments/assets/bed27314-0515-4036-99c0-c9cef9863475" />

> For Challenge #4, I was tasked with fine-tuning the PowerUp Enumeration Sigma rule, which was designed to detect the use of PowerUp to enumerate potential privilege escalation
vulnerabilities within Windows environments. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{p0wp0wp0w3rup_3num}
>
> <img width="1676" height="1086" alt="9" src="https://github.com/user-attachments/assets/bcf180fd-9b45-4de4-a73a-14e66bee8061" />
> <img width="1717" height="573" alt="10" src="https://github.com/user-attachments/assets/b792a3cc-221e-4f48-9979-7a065e890cab" />

> For Challenge #5, I was tasked with fine-tuning the Service Binary Modification Sigma rule, which was designed to detect suspicious modifications to Windows service binaries that could
indicate potential privilege escalation or persistence attempts. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{ov3rpr1v1l3g3d_s3rv1c3}
>
> <img width="1684" height="1095" alt="11" src="https://github.com/user-attachments/assets/e9f1e780-9b9d-4a98-89af-b65260084ba5" />
> <img width="1713" height="566" alt="12" src="https://github.com/user-attachments/assets/04df99d5-83a3-49ca-8381-aed1fdac7794" />

> For Challenge #6, I was tasked with fine-tuning the RunOnce Persistence Sigma rule, which was designed to detect the abuse of Windows RunOnce registry keys to establish persistence and
execute malicious payloads upon user logon. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{h1d3_m3_1n_run0nc3}
>
> <img width="1697" height="1096" alt="13" src="https://github.com/user-attachments/assets/387a35c4-1a26-4ff2-943d-caaf1e0ba681" />
> <img width="1722" height="571" alt="14" src="https://github.com/user-attachments/assets/94efdccf-a244-4c3f-a814-bb21604fbb5a" />

> For Challenge #7, I was tasked with fine-tuning the 7z Archive Collection Sigma rule, which was designed to detect the suspicious use of 7-Zip to collect and compress files, potentially
indicating data staging in preparation for exfiltration. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{c0ll3ct1ng_7z_ftw}
>
> <img width="1676" height="1097" alt="15" src="https://github.com/user-attachments/assets/3317104d-1b85-4143-be74-ac52d9801998" />
> <img width="1724" height="578" alt="16" src="https://github.com/user-attachments/assets/bfb81173-be67-456d-b0db-b23dd18127da" />

> For Challenge #8, I was tasked with fine-tuning the Curl Data Exfiltration Sigma rule, which was designed to detect the suspicious use of curl.exe to transfer potentially sensitive data
from a compromised Windows system to an external destination. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{cUrling_0n_w1nd0ws}
>
> <img width="1691" height="1099" alt="17" src="https://github.com/user-attachments/assets/b3bc8524-365c-4571-8236-2f9fff916c75" />
> <img width="1730" height="576" alt="18" src="https://github.com/user-attachments/assets/2d3b06cd-723a-469e-825a-b84269d3f195" />

> For the final challenge, Challenge #9, I was tasked with fine-tuning the Ransomware File Encryption Sigma rule, which was designed to detect suspicious file encryption activities
associated with ransomware attacks. After successfully tuning and validating the detection rule, I was able to retrieve the following flag:

THM{huntm3_pl34s3}
>
> <img width="1710" height="1028" alt="19" src="https://github.com/user-attachments/assets/135690d6-9a69-4e59-811f-43ef10be9b99" />
> <img width="1727" height="571" alt="20" src="https://github.com/user-attachments/assets/1c15e15e-061a-42af-8e96-d0a2e250266b" />

---

## Reflection

> This lab reinforced my understanding of how threat intelligence plays a critical role in detection engineering. I learned that developing effective detection rules requires the ability
to analyze threat intelligence, identify relevant attacker behaviors, and translate those findings into actionable detection logic. Through this hands-on experience, I gained a greater
appreciation for the importance of accuracy, contextual awareness, and continuous rule refinement when detecting emerging threats. This lab strengthened my analytical, investigative, and
problem-solving skills while highlighting the importance of proactively adapting detection strategies to an evolving threat landscape. The knowledge gained from this lab will help me
become more proficient in detection engineering and better prepare me for a professional career in cybersecurity.
