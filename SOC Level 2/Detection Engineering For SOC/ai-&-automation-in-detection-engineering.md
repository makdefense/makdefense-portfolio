# [Detection Engineering for SOC]

**TryHackMe Path**: [SOC Level 2]  
**Lab Topic**: [AI & Automation in Detection Engineering]  
**Date Completed**: [12//2026]

**Lab Link**: [https://tryhackme.com/room/aiautomationdetectioneng]

---

## 🧠 Summary

> In this lab, I explored how automation and artificial intelligence can enhance the detection engineering process. I gained a deeper understanding of how automated workflows can
streamline the development, validation, and refinement of detection rules while reducing manual effort. I also learned how AI can assist in analyzing threat intelligence, generating
detection logic, identifying potential errors, and improving detection efficiency. Throughout the lab, I developed a greater appreciation for the importance of human oversight when
utilizing AI-generated detection rules to ensure accuracy and reliability. This lab strengthened my understanding of detection automation and enhanced my ability to leverage AI effectively
to develop scalable and efficient detection strategies against evolving cybersecurity threats.

---

## 🎯 Objectives

- [ ] Explain why the detection engineering lifecycle is hard to run manually, and identify which stages detection engineers usually automate.
- [ ] Describe what Detection-as-Code (DaC) is, and walk through a real review-and-deploy pipeline.
- [ ] Identify the most useful applications of AI in detection engineering, along with the risks that come with relying on it.
- [ ] Critically review an AI-generated detection rule, spot the gaps it introduces, and explain why human review is still essential.

---


## 🧰 Tools Used
- THM AttackBox
- THM Detection Engineer Copilot

---

## 📊 Analysis & Screenshots

*** Detection-as-Code: Reviewing a Detection ***

> For this section of the lab, i had to review a detection as a detection engineer for Aurora Logistics. After reviewing the detection i then had to answer a few questions. For the first
question i had to figure out the flag after successfully reviewing the faults in the detection. After the review i was able to retrieve the flag:
THM{pr0c_cr34t10n_l0gs0urc3_fix3d}
>
> <img width="1022" height="665" alt="1" src="https://github.com/user-attachments/assets/e724f3dc-89fc-4ea1-805e-5cf2614d99c5" />
> <img width="1037" height="549" alt="2" src="https://github.com/user-attachments/assets/113e20cb-00f7-4f09-9073-e6689a76f6a9" />
> <img width="1389" height="1123" alt="3" src="https://github.com/user-attachments/assets/8ae4ba83-1a0e-4390-83f4-399f8c2dbe2b" />
> <img width="1220" height="591" alt="4" src="https://github.com/user-attachments/assets/60d89d81-0321-4131-8033-8b20113743e8" />
> <img width="1244" height="356" alt="5" src="https://github.com/user-attachments/assets/d8d59144-b290-42de-a96f-33251471e5a9" />
> <img width="780" height="657" alt="6" src="https://github.com/user-attachments/assets/51eebfdb-75f7-47cb-999c-b05a22af0af1" />
> <img width="1477" height="847" alt="7" src="https://github.com/user-attachments/assets/22bd47a1-347f-40b3-b4d2-188f6cfda133" />

> Moving on, the detection that should be prioritized for tuning activity is:
Suspicious PowerShell Encoded Cmd
>
> <img width="1452" height="708" alt="8" src="https://github.com/user-attachments/assets/420b8070-8f67-4c2b-980a-71dcca5f4596" />

*** Practice: Detection Engineer Copilot ***

> For this section, i was tasked to build a detection for DCSync Abuse using the AI workflow, then retrieve a hidden flag. After generating the detection using the AI workflow i was able
to retrieve the hidden flag:
THM{A1_D3T3CT1ON_ENG}
>
> <img width="1245" height="931" alt="10" src="https://github.com/user-attachments/assets/fb80d5bb-8533-4a51-b297-305ea4b802af" />
> <img width="1496" height="704" alt="11" src="https://github.com/user-attachments/assets/3e09a12d-416d-40da-a99f-7a7066cce6eb" />
> <img width="1502" height="169" alt="12" src="https://github.com/user-attachments/assets/da6d75d5-11e0-4847-b6f3-43b451b8eda2" />
> <img width="1133" height="922" alt="13" src="https://github.com/user-attachments/assets/47c7e31c-5163-4f4f-96b6-dd0b96e04de1" />
> <img width="1109" height="628" alt="14" src="https://github.com/user-attachments/assets/dca37385-ac7b-4498-a639-bc4cd7803dce" />

---

## Reflection

> This lab reinforced my understanding of how automation and artificial intelligence can improve the efficiency and scalability of detection engineering. I learned that automating
detection rule development can reduce repetitive tasks, accelerate threat detection, and allow security professionals to focus on more complex investigations. I also gained a greater
appreciation for the importance of human oversight when using AI-generated detection rules, as these rules must be carefully reviewed, validated, and refined to minimize false positives
and false negatives. This lab strengthened my analytical and technical skills while highlighting the importance of balancing automation with independent critical thinking. The knowledge
gained from this lab will help me leverage AI responsibly and effectively in detection engineering while preparing me for a professional career in cybersecurity.
