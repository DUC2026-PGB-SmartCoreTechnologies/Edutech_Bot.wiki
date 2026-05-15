# 📱 User Interface Layout (Edu-Tech Bot)

### 1️⃣ Main Menu Structure (មេនុយចម្បង)
យើងរៀបចំប៊ូតុងជា ២ ជួរ ដើម្បីឱ្យមានទំហំធំងាយស្រួលចុចលើទូរស័ព្ទ៖
| 📚 កិច្ចការផ្ទះ (Homework) | 📅 កាលវិភាគសិក្សា (Schedule) |
| :--- | :--- |
| 🏖️ ថ្ងៃឈប់សម្រាក (Holidays) | ☎️ ទំនាក់ទំនងគ្រូ (Contact) |

### 2️⃣ Homework Detail Layout
នៅពេលមាតាបិតាចុចលើ "📚 កិច្ចការផ្ទះ"៖
- **Header:** 📚 **Homework List - [កាលបរិច្ឆេទ]**
- **Content:**
  - 📖 មុខវិជ្ជា៖ English Grammar
  - 📝 កិច្ចការ៖ ធ្វើលំហាត់ទំព័រទី ១២ ក្នុងសៀវភៅការងារ
  - ⏳ ឈប់ទទួល៖ ថ្ងៃសុក្រ ម៉ោង ៥ ល្ងាច
- **Buttons:** [📥 ទាញយក PDF] [✅ បញ្ជូនកិច្ចការ]

### 3️⃣ Holiday & Schedule Layout
នៅពេលមាតាបិតាសួរថា "តើពេលណាឈប់សម្រាក?"៖
- **Response:** បង្ហាញជាបញ្ជីថ្ងៃឈប់សម្រាកបន្ទាប់ (Next 3 Holidays)។
- **Layout:** ប្រើ Inline Buttons ដើម្បីឱ្យពួកគាត់អាចមើល "កាលវិភាគពេញមួយឆ្នាំ" បាន។

### 4️⃣ Logic Flow (Mermaid Diagram)
```mermaid
graph TD
    User((Parent/Student)) --> Start[/start]
    Start --> Menu{Main Menu}
    Menu --> HW[📚 Homework List]
    Menu --> Sch[📅 Next Schedule/Holiday]
    Menu --> Contact[☎️ Contact Teacher]
    
    HW --> HW_Detail[Display Class-based Homework]
    Sch --> Hol_List[Display Upcoming Holidays]