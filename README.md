# Lab 02: JML Lifecycle Automation (Joiner-Mover-Leaver) OKTA 


## 🎯 Objective
Design and implement an automated Joiner-Mover-Leaver (JML) lifecycle workflow in Okta. This lab moves beyond simple assignment to handle the full identity lifecycle, ensuring seamless transitions and strict security offboarding.

---

## 🏗️ Architecture & Scenario
In enterprise environments, the JML process is the highest-risk area for identity security. Orphaned accounts and "privilege creep" often stem from manual processing of these stages. This lab automates the full cycle:
1. **The Joiner:** Automated baseline access based on HR-sourced attributes.
2. **The Mover:** Dynamic entitlement updates when an identity changes roles/departments.
3. **The Leaver:** Automated account suspension and session revocation upon termination.

---

## ⚙️ Configuration Steps

### 1. Unified Schema & HR Metadata
* Navigated to **Directory** > **Profile Editor** > **User (default)**.
* Extended the user profile to include critical lifecycle attributes:
  * `department` (String)
  * `employmentStatus` (String: "Active", "Terminated")

### 2. The "Joiner" Logic (Onboarding)
* Created a base-level group: `Base-Access-All`.
* Built an Okta Group Rule to ensure every new `Active` employee receives baseline app access automatically.

### 3. The "Mover" Logic (Role-Based Access Control)
* Created role-specific groups: `Dept-Sales` and `Dept-Engineering`.
* Configured mutual-exclusion group rules:
  ```text
  user.department == "Sales"
