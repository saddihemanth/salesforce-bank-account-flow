<div align="center">

# 🏦 Bank Account Records Flow

### Salesforce Screen Flow for Duplicate-Safe Bank Account Creation



[![Salesforce](https://img.shields.io/badge/Salesforce-Developer%20Edition-00A1E0)](https://developer.salesforce.com/signup)



[![Flow](https://img.shields.io/badge/Flow-Screen%20Flow-1B96FF)](screenshots/flow-canvas.png)




[![Status](https://img.shields.io/badge/Status-Active-brightgreen)](screenshots/flow-variables.png)


[![Trailhead](https://img.shields.io/badge/Trailhead-Project-0B5CAB)](https://www.salesforce.com/trailblazer/hngmlt4abchtvtns5o)



*Create bank accounts through an external service without creating duplicates, then link the result to the User record.*

</div>

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Solution Approach](#-solution-approach)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Flow Architecture](#-flow-architecture)
- [Screenshots](#-screenshots)
- [Setup](#-setup)
- [Usage](#-usage)
- [Folder Structure](#-folder-structure)
- [What I Learned](#-what-i-learned)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📌 Overview
A Salesforce **Screen Flow** that collects bank account details from a user, creates the account through an **external service**, checks whether it already exists, and saves the bank account ID on the Salesforce **User record**.

## 🎯 Problem Statement
When bank accounts are created through an external system, the same account can be created twice. Duplicates cause messy data and confusion. The business needs a simple, guided way to create an account only if it doesn't already exist.

## 💡 Solution Approach
The flow takes user input on a screen, calls an external service action, and uses a **Decision** element to branch:
- **Bank Account Created**: a new account was made, so continue.
- **Bank Account Found**: it already existed, so reuse its ID.

Either way, the correct bank account ID ends up on the User record.

## ✨ Features

| Module | Capabilities |
|---|---|
| 🖥️ Screen | Collects Last Name and Bank Account Type |
| 🔌 External Service Action | Creates the bank account via an external service |
| 🔀 Decision Logic | Detects new vs. existing accounts |
| 🧩 Assignment | Stores the existing account ID in a variable |
| 💾 Update Records | Saves the bank account ID to the User record |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Platform | Salesforce Developer Edition |
| Automation | Flow Builder (Screen Flow) |
| Integration | External Services, Named Credential |
| Data Handling | Apex-Defined Variables (`account`, `existingAccount`) |
| Logic | Decision, Assignment, Update Records |

## 🏗️ Flow Architecture

```mermaid
flowchart TD
    A([Start: Screen Flow]) --> B["Screen: Bank Account Record"]
    B --> C["Action: Add Bank Account"]
    C --> D{"Decision: Bank Account Updated?"}
    D -- Bank Account Found --> E["Assignment: Assign Existing Bank Account ID"]
    D -- Bank Account Created --> F["Update Records: Update Salesforce User Record"]
    E --> F
    F --> G([End])
```

## 📸 Screenshots

| Flow Canvas | Flow Variables | User Screen |
|---|---|---|
| 

![Flow canvas](screenshots/flow-canvas.png)

 | 

![Flow variables](screenshots/flow-variables.png)

 | 

![Flow screen](screenshots/flow-screen.png)

 |
## ⚙️ Setup
1. Create a free [Salesforce Developer Edition](https://developer.salesforce.com/signup) org.
2. Configure the External Service and Named Credential.
3. Build or import the flow **Bank Account Records**.
4. Activate it and run it from **Setup → Flows**.

## ▶️ Usage
1. Open the flow.
2. Enter the **Last Name** and **Bank Account Type**.
3. The flow creates or finds the bank account.
4. The bank account ID is saved on your User record.

## 📁 Folder Structure
```
salesforce-bank-account-flow/
├── screenshots/
│   ├── flow-canvas.png
│   ├── flow-variables.png
│   └── flow-screen.png
└── README.md
```

## 🎓 What I Learned
- Calling external services from a Flow
- Handling duplicate records with Decision logic
- Passing data between elements using Apex-defined variables
- Debugging and activating Screen Flows

## 🚀 Future Enhancements
- Add fault paths for error handling
- Add input validation on the screen
- Show a success or confirmation screen at the end

## 👤 Author
**Saddi Hemanth Reddy**
GitHub: [@saddihemanth](https://github.com/saddihemanth)
Trailhead: [https://www.salesforce.com/trailblazer/hngmlt4abchtvtns5o]

