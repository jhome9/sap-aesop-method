# 09 — Master Data: The Blacksmith's Identity Plate

> **Keywords**: `主数据`, `物料主数据`, `客户主数据`, `供应商主数据`, `主数据管理`, `Master Data`, `Material Master`, `Customer Master`, `Vendor Master`, `MDM`

---

## 📖 The Metaphorical Story

In a city filled with guilds, every craftsman had an **identity plate**.

The identity plate was not a simple name tag, but a miniature "life archive." The blacksmith's plate was engraved with:

- Who he was: name, master, year of entry, guild rank
- What he could do: could forge farm tools, could forge weapons, could forge jewelry, but **could not** forge clocks
- What he used: commonly used three jin of pig iron, one jin of refined iron, five jin of charcoal; finished product weighed two jin
- Who he sold to: East Market Zhang's shop ten pieces monthly, West Market Li's shop five pieces monthly, scattered customers irregular quantity
- How much he charged: fifty wen per farm tool, two hundred wen per weapon, jewelry priced by material negotiation
- Where he lived: No. 3 Blacksmith Lane, deliveries best through East Gate

This identity plate was the blacksmith's "root." Without it, he couldn't take orders, buy materials, deliver goods, or collect money. All transactions in the city were not done person-to-person, but **plate-to-plate**.

When the blacksmith wanted to sell a farm tool to Zhang's shop, he didn't need to introduce himself. He showed his identity plate, Zhang's shop showed theirs, and the two plates touched at the guild's "verification platform" — the transaction was established. The system already knew: the blacksmith could forge farm tools, Zhang's shop bought ten monthly, the price was fifty wen, and the delivery address was No. 3 Blacksmith Lane. All that remained was for the blacksmith to make the tool and deliver it to Zhang's shop.

In the city, there was a "Plate Master," the sole administrator of identity plates. Whenever a new blacksmith entered the trade, the Plate Master would cast a new plate with all information blank, to be filled in by the blacksmith item by item. The Plate Master had a rule: **the same plate can only exist once in the entire city**. If the blacksmith moved, the Plate Master wouldn't cast a new plate, but would modify the address on the old one. If the blacksmith learned to forge clocks, the Plate Master wouldn't cast a separate "clock plate," but would add "can forge clocks" to the old plate.

The Plate Master said: "The identity plate is this person's 'sole truth.' If truth is scattered across ten plates, sooner or later they will conflict."

One year, a clever young man arrived in the city and invented a "movable type plate" — the information on the identity plate could be broken into individual movable type pieces, combined when needed, and disassembled when not. For example, "blacksmith → farm tool → Zhang's shop" was one combination; "blacksmith → weapon → Li's shop" was another. The advantage of movable type plates was that not all information needed to be engraved on a single plate — it could be combined as needed.

The Plate Master initially opposed it, but later discovered that the core rule of movable type plates hadn't changed: **the same blacksmith's movable type pieces could only exist in one set in the entire city**. Combinations could vary, but the movable type pieces themselves could not change.

Later, all transactions in the city were built upon identity plates (or movable type plates). People discovered that the city's efficiency didn't lie in how many blacksmiths there were, but in **how accurate, comprehensive, and unique the blacksmiths' plates were**.

When someone asked the Plate Master what he managed, he answered: "I don't manage plates; I manage **the foundation of this city's trust**."

This is **Master Data**.

---

## 💡 Concept Explanation

**Master Data** is the "sole truth" in SAP that describes core business entities (materials, customers, suppliers, employees, etc.). It is the foundation of all business processes.

---

## 🔗 Metaphor Mapping Table

| Story Element | SAP Concept | Explanation |
|--------------|-------------|-------------|
| Identity plate | **Master Data** | Core information describing business entities, shared across modules, long-term existence |
| Blacksmith plate contents | **Material Master / Customer Master / Vendor Master** | Different perspectives of master data, containing information at multiple levels |
| Can do / cannot do | **Master Data Views** | Specific information for the same master data in different modules (e.g., purchasing view, sales view, accounting view) |
| Same plate exists only once in the city | **Master Data Uniqueness / Golden Record** | One business entity has only one master record in the system, avoiding duplication and conflict |
| Moving modifies old plate | **Master Data Change Management** | When master data changes, update the existing record rather than creating a new one, maintaining historical continuity |
| Movable type plate | **Multi-Dimensional Organization / Classification of Master Data** | Master data can be organized and used by different dimensions (e.g., by plant, by sales organization, by purchasing organization) |
| Verification platform | **Master Data Validation / Matching** | The system automatically validates master data completeness and consistency during transactions |
| Plate Master | **Master Data Administrator (MDM)** | Responsible for creating, maintaining, and governing master data to ensure data quality |
| Foundation of trust | **Data Governance** | Master data quality directly affects the accuracy and efficiency of business processes |

---

## 🔄 Related Modules

- **MM**: Material master data is the foundation of MM procurement and inventory management
- **SD**: Customer master data drives SD pricing, delivery, and billing
- **FI**: Vendor master data determines FI payment terms and reconciliation accounts
- **HR**: Employee master data is the foundation of HCM payroll and organizational management
- **PP**: Production versions in material master data guide PP production planning
- **All modules**: Without accurate master data, all modules produce garbage-in-garbage-out results
