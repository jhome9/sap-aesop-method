# SAP Aesop Method 🏛️

> **Learn SAP through metaphorical stories — no spoilers until the end.**

[![Skill Type](https://img.shields.io/badge/Skill-Learning%20Method-blue)](https://github.com/jhome9/sap-aesop-method)
[![Concepts](https://img.shields.io/badge/Concepts-10%20Core%20Modules-green)]()
[![Language](https://img.shields.io/badge/Language-中文%20%7C%20Chinese-red)]()

---

## 📖 What is the Aesop Method?

The **SAP Aesop Method** is a storytelling-based learning framework for SAP beginners. 

Inspired by Aesop's Fables — where moral lessons are hidden inside engaging narratives — each SAP concept is explained through a metaphorical story. **The answer is never revealed until the very end**, creating a moment of genuine insight ("Aha!" moment) when the learner realizes what the story was truly about.

After each story, a detailed **Metaphor Mapping Table** connects every narrative element to its corresponding SAP technical concept, bridging intuitive understanding with precise terminology.

---

## 🎯 Core Philosophy

```
Intuition First → Delayed Revelation → Concept Mapping → Deep Understanding
```

1. **Intuition First**: The story builds a mental model without SAP jargon
2. **Delayed Revelation**: The SAP concept is only named at the story's conclusion
3. **Concept Mapping**: Every story element is mapped to a technical term
4. **Deep Understanding**: The learner owns both the intuition and the vocabulary

---

## 📚 Covered Concepts (10 Core SAP Modules)

| # | Story Title | SAP Module | Keywords |
|---|-------------|-----------|----------|
| 1 | [The Town Bakery](concepts/01-MM.md) | **MM** — Material Management | MRP, Procurement, Inventory, Goods Movement |
| 2 | [The Ferryman of the River](concepts/02-SD.md) | **SD** — Sales & Distribution | Pricing, Customer Master, Order-to-Cash |
| 3 | [The Village Ledger](concepts/03-FI.md) | **FI** — Financial Accounting | General Ledger, Double Entry, AR/AP, Balance Sheet |
| 4 | [The Family Kitchen Ledger](concepts/04-CO.md) | **CO** — Controlling | Cost Center, Profit Center, Internal Order, Cost Element |
| 5 | [The Secret of the Orchestra](concepts/05-PP.md) | **PP** — Production Planning | BOM, Routing, Work Order, MRP |
| 6 | [The Rules of the Chess Academy](concepts/06-HCM.md) | **HCM** — Human Capital Management | Org Management, Payroll, Time Management, PA/OM |
| 7 | [The Dialect of the Inn](concepts/07-ABAP.md) | **ABAP** — Programming | SELECT, BAPI, RFC, Enhancement, Report |
| 8 | [The City of Eight Arms](concepts/08-Integration.md) | **Integration** | IDoc, ALE, RFC, BAPI, PI/PO |
| 9 | [The Blacksmith's Identity Plate](concepts/09-MasterData.md) | **Master Data** | Material Master, Customer Master, Vendor Master, MDM |
| 10 | [The Secret of the Fishing Net](concepts/10-Reporting.md) | **Reporting** | ALV, Query, CDS, BW, SE16N, Variant |

---

## 🚀 How to Use This Skill

### Quick Start

```bash
# Clone the repository
git clone https://github.com/jhome9/sap-aesop-method.git

# Navigate to any concept
cd sap-aesop-method/concepts
open 01-MM.md
```

### Learning Path

1. **Read the story first** — Don't peek at the explanation or mapping table
2. **Pause at the ending** — Let the "Aha!" moment happen naturally
3. **Read the Concept Explanation** — Now the technical term has emotional resonance
4. **Study the Metaphor Mapping Table** — Build precise mental bridges
5. **Cross-reference modules** — Use [The City of Eight Arms](concepts/08-Integration.md) to understand how modules connect

### For Educators

- Each story is self-contained and can be used in 15-20 minute training sessions
- The mapping tables serve as assessment rubrics
- The "delayed revelation" design prevents cognitive overload

---

## 🗂️ Repository Structure

```
sap-aesop-method/
├── README.md                 # This file
├── skill.json                # Skill metadata & configuration
├── concepts/                 # Individual concept stories
│   ├── 01-MM.md             # Material Management
│   ├── 02-SD.md             # Sales & Distribution
│   ├── 03-FI.md             # Financial Accounting
│   ├── 04-CO.md             # Controlling
│   ├── 05-PP.md             # Production Planning
│   ├── 06-HCM.md            # Human Capital Management
│   ├── 07-ABAP.md           # ABAP Programming
│   ├── 08-Integration.md    # Cross-Module Integration
│   ├── 09-MasterData.md     # Master Data Management
│   └── 10-Reporting.md      # Query & Reporting
├── assets/                   # Images, diagrams (future)
└── .github/                  # GitHub templates (future)
    └── ISSUE_TEMPLATE/
```

---

## 🎓 Learning Tips

| Challenge | Solution in This Skill |
|-----------|----------------------|
| SAP jargon is overwhelming | Stories use zero SAP terms until the ending |
| Modules feel disconnected | [The City of Eight Arms](concepts/08-Integration.md) shows the invisible threads |
| Concepts don't stick | Emotional narratives create memory anchors |
| Don't know where to start | Follow the numbered order — each builds on the last |
| Need quick reference | Each concept has a searchable keyword list |

---

## 🤝 Contributing

We welcome new metaphorical stories! If you have a story that makes an SAP concept click, please:

1. Fork the repository
2. Create a new file in `concepts/` following the naming convention `XX-ModuleName.md`
3. Follow the story structure: **Story → Delayed Revelation → Concept Explanation → Metaphor Mapping Table**
4. Submit a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines (coming soon).

---

## 📜 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Aesop** — For proving that the deepest truths hide in the simplest stories
- **SAP** — For building a system complex enough to need metaphors
- **Every SAP beginner** — Who ever stared at a transaction code and wondered "What does this actually *do*?"

---

> *"The best way to understand a system is to forget it's a system — until the very last moment."*
>
> — The Aesop Method
