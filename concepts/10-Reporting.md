# 10 — Reporting: The Secret of the Fishing Net

> **Keywords**: `报表`, `查询`, `SE16N`, `SQ01`, `ALV`, `BW`, `S/4HANA CDS`, `Reporting`, `Query`, `ALV`, `CDS`, `BW`

---

## 📖 The Metaphorical Story

By the sea there was a fishing village where villagers made their living by catching fish. The village had a mysterious craft — not fishing, but "net weaving" — not nets for catching fish, but **nets for catching information**.

The village's net weaver, Old Hai, could weave various miraculous nets:

**The first was the "Detail Net."** Its mesh was extremely fine, capable of catching everything in the sea — every drop of water, every grain of sand, every small fish. Old Hai said: "This net doesn't catch fish; it tells you what's in the sea." But the Detail Net's flaw was that it caught too much, requiring slow sorting afterward.

**The second was the "Gold-Sifting Net."** Its mesh size was just right, only catching golden fish. Old Hai said: "This net doesn't ask what's in the sea; it asks what you want." The prerequisite for the Gold-Sifting Net was that you must first know what "golden" means.

**The third was the "Cage-Grouping Net."** It wasn't one net, but many nets stacked together. The first net caught everything and sorted by size; the second sorted by color; the third sorted by fatness. In the end, the fish were divided into neat compartments, each compartment holding "the same kind of fish." Old Hai said: "This net doesn't tell you one fish's story; it tells you the pattern of a group of fish."

**The fourth was the "Prophecy Net."** Old Hai himself didn't fully understand this net. It didn't catch present fish, but "traces left by past fish." By analyzing these traces, Old Hai could say: "Next March, the fish school east will swim north." Not always accurate, but seven times out of ten.

The village had a rule: anyone could buy a net from Old Hai, but he would ask three questions:

1. "What do you want to catch?" — Everything, or a specific kind?
2. "How do you want to look at it?" — One by one, or grouped, or just the total?
3. "When do you want to see it?" — Right now, or delivered to your door every night?

Based on the answers, Old Hai would weave different nets. Sometimes a simple net, sometimes a complex array of dozens of nets stacked together.

One day, the young villager Young Hai invented a "Living Net" — the mesh size, shape, and color could change at any time. Want to see big fish? The mesh grew larger. Want to see small fish? The mesh shrank. Want to see red fish? The net turned red (red nets only let red light through, making red fish most visible). Even more miraculous, the Living Net could "remember" — if you said "want to see big fish" yesterday, opening the net today, it automatically still had large mesh.

Old Hai looked at the Living Net in silence for a long time, then said: "I've woven nets all my life, and only now understand — a net is not a tool; **the question is the tool**. If you ask the right question, a broken net can catch treasure; if you ask the wrong question, a golden net will only catch sand."

Young Hai didn't understand. Years later, when he became the new net weaver, he finally understood what Old Hai meant — this is **Query and Reporting**.

---

## 💡 Concept Explanation

**SAP Query and Reporting** is the capability to extract, process, and display data from the system, answering the questions "what happened, why it happened, and what will happen."

---

## 🔗 Metaphor Mapping Table

| Story Element | SAP Concept | Explanation |
|--------------|-------------|-------------|
| Detail Net | **Data Browser / Table Query (SE16N / SQL)** | Directly views raw data in database tables; most comprehensive information but requires manual filtering |
| Gold-Sifting Net | **Conditional Query / Selection Screen** | Filters data based on specific conditions (time range, material type, customer group) |
| Cage-Grouping Net | **ALV Report / Grouping & Aggregation (Group / Sum)** | Groups data by dimensions, aggregates, and sorts to display statistical patterns |
| Prophecy Net | **BW / Predictive Analytics / Machine Learning** | Trend analysis and future prediction based on historical data |
| Old Hai's three questions | **Report Design Three Elements** | 1. Data source and filter conditions 2. Display method (detail / summary / chart) 3. Real-time requirements (real-time / scheduled / on-demand) |
| Living Net | **CDS Views / Self-Service Query (Query Browser / Fiori)** | Flexible and configurable data models where users can customize fields, filter conditions, and display methods |
| Net remembers preferences | **Variant** | Saves commonly used query conditions for direct recall next time, without re-entering |
| The question is the tool | **Core of Report Design: Understanding Business Questions** | Technical means (the net) are secondary; the key is first understanding what business questions need to be answered |
| Broken net catches treasure | **Data Insight** | The right business perspective is more important than complex tools |

---

## 🔄 Related Modules

- **All modules**: Every module generates data; reporting is the window into all modules
- **FI**: Financial reports from FI show the enterprise's financial position
- **CO**: CO reports analyze costs by cost center, profit center, and internal order
- **MM**: Inventory reports track material movements and stock levels
- **SD**: Sales reports analyze customer behavior, pricing effectiveness, and revenue trends
- **HR**: HR reports track headcount, turnover, compensation benchmarks, and organizational health
- **Integration**: Cross-module reports (like Order-to-Cash cycle time) require data from SD, MM, FI, and CO simultaneously
