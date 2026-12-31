# [Threat Hunting]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [Threat Hunting: Introduction]  
**Date Completed**: [12/30/2026]

**Lab Link**: [https://tryhackme.com/room/threathuntingintroduction]

---

## 🧠 Summary

> In this lab, I explored the foundational concepts, approaches, and techniques of threat hunting. I gained an understanding of how security analysts proactively identify potential threats
that may evade traditional detection mechanisms. The lab introduced various threat hunting methodologies, including hypothesis-driven hunting, indicator-based investigations, and
behavioral analysis.

---

## 🎯 Objectives

- [ ] Understand what threat hunting is and how it differs from incident response
- [ ] Learn what threat hunters search for in their environment
- [ ] Understand the different approaches to threat hunting
- [ ] Learn the methods and techniques threat hunters use
- [ ] Apply threat hunting concepts to realistic scenarios

---

## 🧰 Tools Used

- THM Static Site

---

## 📊 Analysis & Screenshots

*** Practical ***

> For this section of the lab, I assumed the role of a threat hunter at a financial services organization. I was tasked with conducting a proactive threat hunt alongside my team to
determine whether the threat actor "APT-Serpent" had gained a foothold within the organization. I then had to answer a series of questions and uncover a hidden flag. For the first
question, I had to determine how many known campaigns APT-Serpent had conducted since 2021. Upon reviewing the report, I identified a total of:

4 known campaigns
>
> <img width="1496" height="625" alt="1" src="https://github.com/user-attachments/assets/21ea756c-b313-4a35-8851-2df9acc13b29" />
> <img width="1249" height="377" alt="2" src="https://github.com/user-attachments/assets/8acf3e8f-8eae-4598-8b70-4489bc33b3a7" />

> Moving on, I identified the phase of the attack during which the CustomBackdoor was deployed as:

Execution & Persistence

> The primary initial access vector employed by APT-Serpent was identified as:

Spear-phishing
>
> <img width="1252" height="641" alt="3" src="https://github.com/user-attachments/assets/662f4802-ca57-4f89-a99d-c30dc2b395a9" />

> The time interval between CustomBackdoor's HTTPS command-and-control (C2) beacons was identified as:

300 seconds
>
> <img width="669" height="385" alt="4" src="https://github.com/user-attachments/assets/49b70161-2607-42cb-9cf9-684c90d1fd46" />

> Finally, after selecting the appropriate threat hunting approach and target, I successfully obtained the following flag:

THM-APT-SERPENT-INTEL
>
> <img width="1502" height="975" alt="5" src="https://github.com/user-attachments/assets/eddf1a8b-54b3-4bae-8025-79cc07e237db" />
> <img width="918" height="681" alt="6" src="https://github.com/user-attachments/assets/4d223d9f-caf9-4ee3-bffe-1aa65026ab93" />
> <img width="777" height="577" alt="7" src="https://github.com/user-attachments/assets/739b2823-6a07-4192-ae31-6b98a16774f1" />

---

## Reflection

> Completing this lab strengthened my understanding of proactive threat detection and its importance in identifying malicious activity within enterprise environments.
