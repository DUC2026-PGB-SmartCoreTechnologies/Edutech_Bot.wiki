# User Interface Layout (Edu-Tech Bot)

### Main Menu Structure
We arrange the buttons in 2 rows to ensure they are large and easy to press on mobile devices:
| Homework | Schedule |
| :--- | :--- |
| Holidays | Contact |

### Homework Detail Layout
When parents or students click on "Homework":
- **Header:** **Homework List - [Date]**
- **Content:**
  - Subject: English Grammar
  - Assignment: Complete exercises on page 12 in the workbook
  - Deadline: Friday at 5:00 PM
- **Buttons:** [ Download PDF ] [ Submit Assignment ]

### Holiday & Schedule Layout
When parents ask, "When is the next school holiday?":
- **Response:** Display a list of the next 3 upcoming holidays.
- **Layout:** Use Inline Buttons so they can seamlessly navigate to view the "Full-Year Schedule".

### Logic Flow (Mermaid Diagram)
```mermaid
graph TD
    User((Parent/Student)) --> Start[/start]
    Start --> Menu{Main Menu}
    Menu --> HW[Homework List]
    Menu --> Sch[Next Schedule/Holiday]
    Menu --> Contact[Contact Teacher]
    
    HW --> HW_Detail[Display Class-based Homework]
    Sch --> Hol_List[Display Upcoming Holidays]