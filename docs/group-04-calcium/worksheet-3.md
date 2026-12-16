# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Person | General person in school with basic personal information | Acts as a parent class so basic personal details will be inherited by other classes linked to it |
| Subject_Teacher | Teacher who signs the admission slip to confirm the student's admission during their subject | Needed to verify and record the student presented an approved slip for missed class |
| Class_adviser | Teacher in charge of the section who keeps completed admission slips | Ensures completed slips are filed and tracked for the section's attendance records |
|Registrar |School personnel who verifies the student's admission slip and provides official approval | Validates student's excuse letter and approves their return to class |
|Student|The student who was absent, tardy, or cut class and processes the admission slip|Tracks who is requesting the slip, grade and section|
|AdmissionSlip|Main digital document detailing offense, date, reason, subjects, and status|Serves as transaction record connecting student, the excuse, and all approvals|
|SigLog| Represents as individual sign off made by a teacher or personnel on the slip| Tracks which specific teachers have signed off and when|
|Subject| The specific academic classes the student missed during their offense| Identifies which subject teachers are required to sign the student's admission slip|

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Inheritance | Student, Registrar, Subject_Teacher, and Class_Adviser are specialized types of Person, inheriting basic personal details |
| Association | Connects Student submitting an AdmissionSlip, the Registrar approving it, the Class_Adviser filing it, and a Subject_Teacher creating a SigLog |
| Composition | AdmissionSlip owns SigLog, a signature log entry that needs the admission slip |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

<img width="927" height="567" alt="Screenshot 2026-12-16 111654" src="https://github.com/user-attachments/assets/b7646ecd-35b9-49eb-ac2b-0e94838f0b16" />

