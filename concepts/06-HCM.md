# 06 — HCM: The Rules of the Chess Academy

> **Keywords**: `HR`, `HCM`, `人事`, `组织管理`, `薪酬`, `考勤`, `招聘`, `Human Capital Management`, `Organizational Management`, `Payroll`

---

## 📖 The Metaphorical Story

In a certain place in Jiangnan, there was a century-old chess academy that had produced countless national champions. The academy's management style was known to outsiders as "the most human-like machine."

The academy had a "Personnel Room" filled not with chessboards, but with dense volumes. Each volume represented one person, from newly admitted children to white-haired instructors — one volume per person.

The first page of each volume was the "Root Page": name, birth date, place of origin, date of admission, who recommended them, and whose disciple they were. This was "the root of this person."

The second page was the "Chess Strength Page": from ninth rank to first rank, each rank had detailed examination records — when examined, what was examined, wins and losses, and which instructor evaluated. This was "the ability of this person."

The third page was the "Conduct Page": how many days attended each month, how many times late, how many days absent, and reasons for absence. This was "the diligence of this person."

The fourth page was the "Provision Page": how much rice, oil, and monthly money received each month, when promoted and increased, when penalized and deducted. This was "the gain of this person."

The fifth page was the "Academy Position": what position this person held in the academy — child, disciple, instructor, elder, or academy master. Each position had clear superior-subordinate relationships: beneath the academy master were four great elders, beneath the elders were eight instructors, beneath the instructors were various disciples, and beneath the disciples were children. This was an inverted tree, with roots at the academy master and branches at the children.

The academy's most exquisite feature was the "Promotion Chess Match": every winter solstice, all qualified disciples were examined simultaneously. The examination was not a single game of chess, but a composite "total score" combining the "Chess Strength Page," "Conduct Page," and "Provision Page." Those with sufficient scores were automatically promoted; those insufficient waited another year. There was no favoritism, no exceptions — everything was clearly recorded in the volumes.

Once, the court wanted to hold a national chess tournament and needed ten representatives from the academy. The academy master opened the "Personnel Room," first filtering first-rank players by the "Chess Strength Page," then excluding those with excessive recent absences using the "Conduct Page," and finally confirming via the "Provision Page" whether they were willing to accept the court's salary (academy disciples competing outside had different salary distribution methods). In half an hour, the ten-person list was set.

Someone asked the academy master: "How can you decide in half an hour?"

The academy master pointed to the room full of volumes and said: "I am not selecting people; I am letting the volumes speak for themselves. Each volume is a 'person,' and the five pages together form a 'complete person.' When needed, they automatically aggregate into 'the needed form.'"

Outsiders didn't understand, but the academy's disciples knew — this was **Human Capital Management**.

---

## 💡 Concept Explanation

**HCM (Human Capital Management)** is the SAP module that manages the enterprise's "people." It covers organization, personnel, compensation, attendance, recruitment, and performance, with the core mission of ensuring "the right people, in the right positions, receiving the right compensation, doing the right things."

---

## 🔗 Metaphor Mapping Table

| Story Element | SAP Concept | Explanation |
|--------------|-------------|-------------|
| Personnel Room | **Personnel Administration (PA)** | Stores all employee master data, one file per person |
| Root Page | **Basic Information (Infotype 0001-0002)** | Name, birth date, hire date, organizational assignment, and other basic information |
| Chess Strength Page | **Qualifications / Competency Management** | Records employee skills, certifications, training history, and performance ratings |
| Conduct Page | **Time Management / Attendance** | Records attendance, absences, overtime, and leave |
| Provision Page | **Payroll** | Wages, bonuses, deductions, social insurance, and tax calculation and distribution |
| Academy Position (inverted tree) | **Organizational Management (OM)** | Enterprise position architecture, reporting relationships, and department staffing, represented using object relationships (like O-O-S relationships) |
| Promotion Chess Match | **Performance Management / Talent Assessment** | Comprehensive evaluation and promotion decisions based on multi-dimensional data (ability, attendance, performance) |
| Half-hour list determination | **Ad Hoc Query / Report** | Quickly filtering and combining personnel data based on multi-dimensional conditions |
| Volumes automatically aggregating | **HR Analytics / Workforce Planning** | Using system data for analysis to support talent decisions and planning |

---

## 🔄 Related Modules

- **FI**: When salaries are paid, HCM's payroll results automatically post to FI's expense accounts
- **CO**: Employee costs are allocated to CO cost centers based on organizational assignment
- **MM**: When the academy needs new chess sets, MM handles procurement
- **SD**: If the academy sells training courses, SD manages the sales process
