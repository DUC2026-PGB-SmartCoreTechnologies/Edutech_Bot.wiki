# ទម្រង់ Table សំខាន់ៗដែលគួរមានក្នុង ERD សម្រាប់ Bot ៖
ផ្អែកលើទ្រឹស្តីក្នុងសប្ដាហ៍ទី ៨ នេះ (User IDs, Session States, Logs) គំនូសបំព្រួញ ERD របស់អ្នកគួរមាន Table គោលៗចំនួន ៣ ដូចខាងក្រោម៖


1. Table: users (រក្សាទុកទិន្នន័យអ្នកប្រើប្រាស់)
- id (PK): លេខសម្គាល់ក្នុងប្រព័ន្ធ (Auto Increment)
- telegram_user_id / discord_user_id: ID ផ្ទាល់ខ្លួនរបស់សមាជិកដែលបានមកពី platform Bot (ធានាថា Unique)
- username: ឈ្មោះគណនីរបស់អ្នកប្រើប្រាស់
- created_at: កាលបរិច្ឆេទចាប់ផ្ដើមប្រើប្រាស់ Bot ដំបូង

2. Table: bot_sessions (រក្សាទុក State របស់ Bot - State Management)
- id (PK): លេខសម្គាល់ Session
- user_id (FK): ភ្ជាប់ទៅកាន់ Table users (ម្នាក់មាន ១ session)
- current_state: ស្ថានភាពបច្ចុប្បន្នដែលអ្នកប្រើប្រាស់កំពុងស្ថិតនៅ (ឧទាហរណ៍៖ AWAITING_NAME, CONFIRMING_ORDER, MAIN_MENU)
- context_data: រក្សាទុកទិន្នន័យបណ្ដោះអាសន្នជាទម្រង់ JSON (ឧទាហរណ៍៖ ទំនិញដែលទើប چរើសរើស ឬព័ត៌មានដែលបំពេញមិនទាន់ចប់)
- updated_at: ពេលវេលាដែលប្រែប្រួល State ចុងក្រោយ

3. Table: interaction_logs (រក្សាទុកប្រវត្តិប្រតិបត្តិការ - Bot Transaction History)
- id (PK): លេខសម្គាល់ Log នីមួយៗ
- user_id (FK): ភ្ជាប់ទៅកាន់ Table users (អ្នកណាជាអ្នកផ្ញើ)
- message_in: សារ ឬ Command ដែលអ្នកប្រើប្រាស់ផ្ញើចូលមក (ឧទាហរណ៍៖ /start)
- message_out: សារឆ្លើយតបដែល Bot ផ្ញើទៅវិញ
- timestamp: កាលបរិច្ឆេទ និងម៉ោងدقیق នៃប្រតិបត្តិការ