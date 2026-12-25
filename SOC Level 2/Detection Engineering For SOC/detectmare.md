# [Detection Engineering for SOC]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [AI & Automation in Detection Engineering]  
**Date Completed**: [12/25/2026]

**Lab Link**: [https://tryhackme.com/room/detectmare]

---

## 🧠 Summary

> In this lab, I assumed the role of a Detection Engineer at THM Security Services, tasked with conducting a detection engineering engagement for Meridian Defense Research Institute. The
objective was to strengthen the organization's security monitoring capabilities by developing and validating detection rules, analyzing security events, and identifying potentially
malicious activity.

---

## 🎯 Objectives

- [ ] Complete "DetectMare" challenge

---


## 🧰 Tools Used
- 

---

## 📊 Analysis & Screenshots

*** Tuning Detections ***

> For this section of the lab, I was tasked with assuming the role of a detection engineer. I had to review and modify pull requests to eliminate false positives and false negatives. For
the first question, I had to identify the document opened by the infected user. After launching Splunk and investigating the index="dac_lab" dataset, I identified the document opened by
the infected user as:

Hypersonic_Test_Schedule_2025.docm
>
> <img width="567" height="486" alt="0" src="https://github.com/user-attachments/assets/b3adb1a6-02f1-4988-ab54-3463c74f7493" />
> <img width="1075" height="535" alt="1" src="https://github.com/user-attachments/assets/f9f245e8-970e-4032-8237-721cfb1dce9c" />
> <img width="1916" height="291" alt="2" src="https://github.com/user-attachments/assets/8c2376b3-7cf0-41cb-9c37-589f1ebe50f8" />
> <img width="1844" height="733" alt="3" src="https://github.com/user-attachments/assets/b0a7920a-9150-442d-9586-8ed8de3dd687" />
> <img width="1539" height="980" alt="4" src="https://github.com/user-attachments/assets/0d176da3-02dc-44de-9e53-11ed0a99e18f" />
> <img width="1832" height="888" alt="5" src="https://github.com/user-attachments/assets/b13749a7-d8a3-45e7-be4b-ea68d5b70744" />
> <img width="2047" height="674" alt="6" src="https://github.com/user-attachments/assets/24a3a634-db12-43a2-a9f9-5b0c1afdb071" />

> I then identified the flag for PR #1 as:

THM{OfFicE_LOL_bIN}
>
> <img width="2048" height="740" alt="7" src="https://github.com/user-attachments/assets/dda3d83f-aaa6-4b81-a7e5-759a95aa6606" />
> <img width="1800" height="849" alt="8" src="https://github.com/user-attachments/assets/5fcb81bb-74ee-453c-b619-3d5a56094700" />
> <img width="1863" height="1136" alt="9" src="https://github.com/user-attachments/assets/fcc3fbc8-c59e-49a4-a976-cab53e6cdf6c" />
> <img width="1877" height="1048" alt="10" src="https://github.com/user-attachments/assets/db692658-a6df-48b5-9ccb-8a4618156867" />
> <img width="1902" height="1051" alt="11" src="https://github.com/user-attachments/assets/348a36a1-1545-4850-8f6c-e2d593f80004" />
> <img width="1771" height="1129" alt="12" src="https://github.com/user-attachments/assets/033a949b-2420-46ba-9a39-3e815dc57a84" />
> <img width="1823" height="1110" alt="13" src="https://github.com/user-attachments/assets/948e9b8f-748b-4046-8df0-e02afa0fe03a" />

> Moving on, I was tasked with identifying the filename of the internal tool that could generate false positives in PR #2 if not properly filtered. Upon further investigation, I
identified the filename as:

researchdeploy.exe
>
> <img width="1846" height="660" alt="14" src="https://github.com/user-attachments/assets/8e4bcc56-eba3-4897-bb15-06e56c1a025c" />
> <img width="1940" height="820" alt="15" src="https://github.com/user-attachments/assets/246aa1fc-699f-4740-a5f1-0b2ac67ccf6c" />
> <img width="1828" height="1056" alt="16" src="https://github.com/user-attachments/assets/94f7ead3-8a1f-4281-9b7e-ae75a53c9a21" />
> <img width="1690" height="633" alt="17" src="https://github.com/user-attachments/assets/6d4b5d9d-643d-4568-9ada-89b0dc34197a" />

> then identified the flag for PR #2 as:

THM{sIgNeD_bInArY_PrOxY}
>
> <img width="1996" height="510" alt="18" src="https://github.com/user-attachments/assets/6af77a75-b388-4ca3-aa29-9340ba2deb94" />
> <img width="2048" height="597" alt="19" src="https://github.com/user-attachments/assets/4eaab7f3-9c7a-4da6-8105-e622e9202879" />
> <img width="1802" height="1110" alt="20" src="https://github.com/user-attachments/assets/bc1a9f9d-d649-4069-9a65-b8fcf736273c" />
> <img width="1828" height="1125" alt="21" src="https://github.com/user-attachments/assets/f329ac11-cf55-45d8-a15e-2138f7fee1d5" />

> I then identified the username used by the attacker to execute the LSASS memory dump as:

m.okafor
>
> <img width="2048" height="756" alt="22" src="https://github.com/user-attachments/assets/2e488209-7ac6-4f42-b76e-f8de47f18858" />
> <img width="1893" height="944" alt="23" src="https://github.com/user-attachments/assets/fe837da1-5e4f-4df6-bff2-432e440f7020" />
> <img width="2048" height="945" alt="24" src="https://github.com/user-attachments/assets/81335741-5359-4c70-b978-79b689b551db" />
> <img width="1514" height="796" alt="25" src="https://github.com/user-attachments/assets/00e154fd-f988-43e8-8155-dddd6d3900ac" />

> I then identified the flag for PR #3 as:

THM{DuMpInG_LsAsS}
>
> <img width="1857" height="949" alt="26" src="https://github.com/user-attachments/assets/3fdf41c7-7990-4484-a2a2-19054405add8" />
> <img width="1558" height="935" alt="27" src="https://github.com/user-attachments/assets/d266f6e7-a1f0-4f7c-91e4-83493b9041b5" />
> <img width="1584" height="1079" alt="28" src="https://github.com/user-attachments/assets/1c31ad6b-f035-4780-a8c5-38d895903d45" />

> Upon further investigation, I was able to determine the exact timestamp of the pass-the-hash authentication:

3/11/2025 10:40:00.000 AM
>
> <img width="2048" height="990" alt="29" src="https://github.com/user-attachments/assets/b1bcb87d-c8ad-4945-a5fd-ef135ce7d41e" />
> <img width="1608" height="806" alt="30" src="https://github.com/user-attachments/assets/198eceb2-79c7-4d6a-a0e2-6bf6c573694b" />
> <img width="1799" height="953" alt="31" src="https://github.com/user-attachments/assets/b472577b-dc6d-4906-81fd-f57cc54c1526" />
> <img width="1674" height="921" alt="32" src="https://github.com/user-attachments/assets/5560dd62-d603-411e-b9ea-ed6cef1d47aa" />

> I then identified the flag for PR #4 as:

THM{PaSs_ThE_HaSh}
>
> <img width="1842" height="1103" alt="33" src="https://github.com/user-attachments/assets/e55a5797-4bd7-4351-a549-5fc914f9a0e7" />
> <img width="1907" height="916" alt="34" src="https://github.com/user-attachments/assets/a0fa2866-7bfc-46f6-bf16-f251766a30b9" />
> <img width="1904" height="548" alt="35" src="https://github.com/user-attachments/assets/998e76ce-34fa-426a-a81f-bfac6e44ae83" />
> <img width="1309" height="1155" alt="36" src="https://github.com/user-attachments/assets/8e29dd58-9d16-4589-b359-3d2178e39406" />
> <img width="1937" height="1012" alt="37" src="https://github.com/user-attachments/assets/8b7f8529-9aa3-46af-bfdf-907f50d63c0b" />
> <img width="1883" height="893" alt="38" src="https://github.com/user-attachments/assets/f36b439c-0d30-43ee-b0e0-d6b9625ab439" />
> <img width="1739" height="1078" alt="39" src="https://github.com/user-attachments/assets/6399f302-554e-46bc-89f4-265ccfa2563c" />
> <img width="2012" height="1155" alt="40" src="https://github.com/user-attachments/assets/bd566138-ff95-4449-81e8-552a3086c966" />

> Moving on, I identified the directory where the attacker could place a malicious binary to disguise it as part of a legitimate backup routine:

D:\Backups\nightly
>
> <img width="1873" height="914" alt="41" src="https://github.com/user-attachments/assets/1391be69-d999-499d-a1f8-5ac186d23b23" />
> <img width="1986" height="895" alt="42" src="https://github.com/user-attachments/assets/3e88f941-5b3f-4c26-ac04-9e79b96456f4" />
> <img width="1950" height="1007" alt="43" src="https://github.com/user-attachments/assets/3dccc447-defd-4dc8-a5a5-6f5ccc08e1de" />

> Finally, I identified the flag for PR #5 as:

THM{ArChIvE_AnD_ExFiL}
>
> <img width="1777" height="1110" alt="44" src="https://github.com/user-attachments/assets/88b548d4-fe7f-4315-8c6f-02de6fce1c41" />
> <img width="1824" height="1078" alt="45" src="https://github.com/user-attachments/assets/ea69f89d-d7e5-4337-a430-434c8f37fca4" />

---

## Reflection

> This lab reinforced my understanding of detection engineering and its importance in strengthening an organization’s security posture. It provided hands-on experience in analyzing
security events, developing detection logic, and identifying potentially malicious activity. I gained a deeper appreciation for the importance of accurate detection rules, minimizing
false positives, and continuously improving threat detection capabilities. Completing this lab strengthened my analytical and investigative skills, further preparing me for real-world SOC
operations and detection engineering responsibilities.
