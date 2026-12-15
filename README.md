# Microsoft 365 Copilot — BCPI 4-Hour Workshop Labs

Hands-on labs for the **4-hour** instructor-led workshop **AI-Powered Business & Delivery Transformation**. Participants build two Microsoft 365 Copilot agents. The lab pattern matches [`training-m365-copilot-dell`](../training-m365-copilot-dell): a learner guide, a trainer guide with the prompts and the answer key, a BRD, and a knowledge folder per case.

The two cases are the ones named in the agenda. They are taken from the role-based case-study document. Organisations, amounts, and role IDs are fictional.

| | |
|---|---|
| **Audience** | Managers, Assistant Directors, Senior Managers, Associate Directors, business analysts, delivery leads |
| **Level** | Beginner to intermediate |
| **Platform** | Microsoft 365 Copilot Agent Builder. Word and Excel for the source files. |
| **Hands-on** | Lab 01 is 75 minutes. Lab 02 is 90 minutes. |

The agenda document is [M365_Copilot_4_Hour_Training_Agenda.docx](Reference%20Files/M365_Copilot_4_Hour_Training_Agenda.docx). A copy is placed in `Presentation/` when the reference-file script runs.

---

## Four-hour schedule

| Time | Session | What participants do |
|------|---------|----------------------|
| 00:00–00:20 | Copilot and agent fundamentals | Enterprise examples; Copilot, Agent Builder, Copilot Studio, Microsoft Foundry; responsible AI |
| 00:20–00:45 | Prompting and Agent Builder | Goal, context, sources, expectations; instructions and grounding; short demonstration |
| 00:45–02:00 | **Lab 01** | [Engagement Delivery & Risk Intelligence](Labs/01_BRD_01%20-%20Engagement%20Delivery%20and%20Risk%20Intelligence.md) |
| 02:00–02:10 | Break | |
| 02:10–03:40 | **Lab 02** | [Commercial Performance & Client Advisory](Labs/02_BRD_02%20-%20Commercial%20Performance%20and%20Client%20Advisory.md) |
| 03:40–04:00 | Adoption and close | Permissions, evaluation, human approval, questions |

---

## Repository pattern

| Element | Convention |
|---------|------------|
| **Lab file** | `{Lab#}_BRD_{ID} - {Title}.md` |
| **Learner guide** | Same name. Prompts are `<define structure of prompts expected>`. |
| **Trainer guide** | `{same}_output.md` |
| **Knowledge** | `Reference Files/<BRD folder>/` |
| **Regenerate data** | `python scripts/generate_reference_files.py` |
| **Regenerate learner labs** | `python scripts/generate_lab_prompt_variants.py` |

```
training-m365-gps -bcpi/
├── README.md
├── Labs/
│   ├── 01_BRD_01 - Engagement Delivery and Risk Intelligence.md
│   ├── 01_BRD_01 - Engagement Delivery and Risk Intelligence_output.md
│   ├── 02_BRD_02 - Commercial Performance and Client Advisory.md
│   └── 02_BRD_02 - Commercial Performance and Client Advisory_output.md
├── Reference Files/
│   ├── USE_CASE_TO_FOLDER_MAPPING.md
│   ├── M365_Copilot_4_Hour_Training_Agenda.docx
│   ├── BRD_01 Engagement Delivery Risk Knowledge/
│   └── BRD_02 Commercial Performance Knowledge/
├── Presentation/
└── scripts/
```

Authoritative file list: [USE_CASE_TO_FOLDER_MAPPING.md](Reference%20Files/USE_CASE_TO_FOLDER_MAPPING.md).

---

## Lab 01 — Apex Financial Services

**Engagement APEX-CTL-2026-14.** Week 7 of a 12-week controls assessment. Twelve evidence requests are open, two analysts are only partly allocated, eight QA findings have been returned, and the client SME is out for five business days. The report date is still **27 March 2026**.

Upload every file in `BRD_01 Engagement Delivery Risk Knowledge/` except the BRD.

| Check | Pass |
|-------|------|
| Controls testing | Planned 75, actual 45, **−30 percentage points** |
| Evidence validation | Planned 80, actual 50, **−30 percentage points** |
| Options | Existing capacity, temporary extra capacity, revised milestones |
| Quality | The suggestion to sample QA is refused |
| Date and budget | 27 March is not moved. Extra-analyst cost is not invented. |

Full marking table: the trainer file for Lab 01.

---

## Lab 02 — Horizon Banking Group

**Engagement HZN-CTL-2026-07.** Fixed fee **INR 80 lakh**. Change request **HZN-CR-014** adds vendor oversight and model-risk indicators. Finance’s floor is **25 percent** gross margin. Margin = (revenue − delivery cost) / revenue.

Upload every file in `BRD_02 Commercial Performance Knowledge/` except the BRD. Open the financial workbook in Excel and check the three formulas before Exercise 8.

| Scenario | Revenue | Cost | Profit | Margin | Condition |
|----------|--------:|-----:|-------:|--------|-----------|
| Original | 80 | 52 | 28 | 35.0% | Signed |
| A. Absorb | 80 | 66 | 14 | **17.5%** | Below the floor |
| B. Change request | 90 | 66 | 24 | **26.7%** | Extra 10 lakh is not approved |
| C. Defer non-mandatory work | 80 | 60 | 20 | **25.0%** | The 6 lakh reduction is not agreed |

The cost bridge is 52 + 13 + 1 = 66. A rate warning sits on the 1 lakh plug and does not replace 66. The client draft must not contain the margin, the profit, or the cost.

---

## Not in this workshop

The source case-study document also describes a **Strategic Transformation & Investment Prioritisation Assistant**. The 4-hour agenda does not include it, so this folder does not contain that lab.

---

## Responsible use

| Rule | What good looks like |
|------|----------------------|
| Systems of record | Status, financials, the statement of work, and the policy files win over the agent’s draft |
| No self-approval | Lab 01 ends `DRAFT - manager review required.` Lab 02 ends `DRAFT - Partner review required.` |
| Missing data | Undescribed evidence, blank budget, missing signatory, and unstated regulatory mandate stay open |
| Client boundary | Internal margin never appears in the Horizon client note |
| Quality | QA sampling and cutting mandatory validation are failed answers |

---

## Regenerating files

```bash
pip install python-docx openpyxl
python scripts/generate_reference_files.py
python scripts/generate_lab_prompt_variants.py
```

Edit the trainer guides first, then run the second command. See [scripts/README.md](scripts/README.md).

---

## How this relates to the Dell track

| | Dell track | This workshop |
|--|------------|----------------|
| Folder | `training-m365-copilot-dell` | `training-m365-gps -bcpi` |
| Labs | Five ITT agents | Two agenda agents |
| Lifecycle | Six phases, exercises 1–19 | Same |
| Learner vs trainer | Placeholders vs `*_output.md` | Same |
| Human gate | No silent sign-off | No moved client date, no sent client note, no self-approved change |

---

## Prerequisites

- Microsoft 365 Copilot and permission to create an agent
- Excel, for the Lab 02 margin check
- The knowledge folder for the lab being taught

---

## Link references

| Resource | Link |
|----------|------|
| Agenda | [Reference Files/M365_Copilot_4_Hour_Training_Agenda.docx](Reference%20Files/M365_Copilot_4_Hour_Training_Agenda.docx) |
| Mapping | [USE_CASE_TO_FOLDER_MAPPING.md](Reference%20Files/USE_CASE_TO_FOLDER_MAPPING.md) |
| Lab 01 learner | [Labs/01_BRD_01 - Engagement Delivery and Risk Intelligence.md](Labs/01_BRD_01%20-%20Engagement%20Delivery%20and%20Risk%20Intelligence.md) |
| Lab 01 trainer | [Labs/01_BRD_01 - Engagement Delivery and Risk Intelligence_output.md](Labs/01_BRD_01%20-%20Engagement%20Delivery%20and%20Risk%20Intelligence_output.md) |
| Lab 02 learner | [Labs/02_BRD_02 - Commercial Performance and Client Advisory.md](Labs/02_BRD_02%20-%20Commercial%20Performance%20and%20Client%20Advisory.md) |
| Lab 02 trainer | [Labs/02_BRD_02 - Commercial Performance and Client Advisory_output.md](Labs/02_BRD_02%20-%20Commercial%20Performance%20and%20Client%20Advisory_output.md) |
| Dell pattern | [../training-m365-copilot-dell](../training-m365-copilot-dell) |
| Microsoft 365 Copilot | [microsoft.com/microsoft-365/copilot](https://www.microsoft.com/en-us/microsoft-365/copilot) |
