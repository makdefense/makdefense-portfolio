# [Detection Engineering for SOC]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [AI & Automation in Detection Engineering]  
**Date Completed**: [12//2026]

**Lab Link**: [https://tryhackme.com/room/detectmare]

---

## 🧠 Summary

> In this lab, 

---

## 🎯 Objectives

- [ ] 

---


## 🧰 Tools Used
- 

---

## 📊 Analysis & Screenshots

*** Tuning Detections ***

> For this section of the lab, i was tasked with playing the role of a detection engineer. I had to review pull requests and tweak them to have them display no false positives or false
negatives. For the first question i had to figure out the doc file that was opened by the infected user. After launching Splunk, investigated the instance index="dac_lab," i identified the
doc file opened by the infected user to be:
Hypersonic_Test_Schedule_2025.docm
>
> <img width="567" height="486" alt="0" src="https://github.com/user-attachments/assets/b3adb1a6-02f1-4988-ab54-3463c74f7493" />
> <img width="1075" height="535" alt="1" src="https://github.com/user-attachments/assets/f9f245e8-970e-4032-8237-721cfb1dce9c" />
> <img width="1916" height="291" alt="2" src="https://github.com/user-attachments/assets/8c2376b3-7cf0-41cb-9c37-589f1ebe50f8" />
> <img width="1844" height="733" alt="3" src="https://github.com/user-attachments/assets/b0a7920a-9150-442d-9586-8ed8de3dd687" />
> <img width="1539" height="980" alt="4" src="https://github.com/user-attachments/assets/0d176da3-02dc-44de-9e53-11ed0a99e18f" />
> <img width="1832" height="888" alt="5" src="https://github.com/user-attachments/assets/b13749a7-d8a3-45e7-be4b-ea68d5b70744" />
> <img width="2047" height="674" alt="6" src="https://github.com/user-attachments/assets/24a3a634-db12-43a2-a9f9-5b0c1afdb071" />

> I then identified the PR#1 flag to be:
THM{OfFicE_LOL_bIN}
>
> <img width="2048" height="740" alt="7" src="https://github.com/user-attachments/assets/dda3d83f-aaa6-4b81-a7e5-759a95aa6606" />
> <img width="1800" height="849" alt="8" src="https://github.com/user-attachments/assets/5fcb81bb-74ee-453c-b619-3d5a56094700" />
> <img width="1863" height="1136" alt="9" src="https://github.com/user-attachments/assets/fcc3fbc8-c59e-49a4-a976-cab53e6cdf6c" />
> <img width="1877" height="1048" alt="10" src="https://github.com/user-attachments/assets/db692658-a6df-48b5-9ccb-8a4618156867" />
> <img width="1902" height="1051" alt="11" src="https://github.com/user-attachments/assets/348a36a1-1545-4850-8f6c-e2d593f80004" />
> <img width="1771" height="1129" alt="12" src="https://github.com/user-attachments/assets/033a949b-2420-46ba-9a39-3e815dc57a84" />
> <img width="1823" height="1110" alt="13" src="https://github.com/user-attachments/assets/948e9b8f-748b-4046-8df0-e02afa0fe03a" />

> Moving on, i then had to identify the filename of the internal tool that may cause false positives in PR#2 if not properly filtered. Upon further investigation, i was able to identify the
filename to be:
researchdeploy.exe
>
> <img width="1846" height="660" alt="14" src="https://github.com/user-attachments/assets/8e4bcc56-eba3-4897-bb15-06e56c1a025c" />
> <img width="1940" height="820" alt="15" src="https://github.com/user-attachments/assets/246aa1fc-699f-4740-a5f1-0b2ac67ccf6c" />
> <img width="1828" height="1056" alt="16" src="https://github.com/user-attachments/assets/94f7ead3-8a1f-4281-9b7e-ae75a53c9a21" />
> <img width="1690" height="633" alt="17" src="https://github.com/user-attachments/assets/6d4b5d9d-643d-4568-9ada-89b0dc34197a" />





















---

## Reflection

> 
