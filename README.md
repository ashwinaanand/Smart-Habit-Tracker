# 📊 Smart Habit Tracker (Context-Aware, Rule-Based)

A lightweight, intelligent habit tracking system that adapts to user context using rule-based logic (no heavy ML). It logs habits, analyzes behavior, and provides context-aware suggestions based on time, weather, and calendar events.



## 🚀 Features

### ✅ Habit Logging
- Add and track daily habits (e.g., "Drink water", "Study 30 minutes")
- Each entry stores:
  - Timestamp
  - Habit name
  - Context:
    - Time of day
    - Weather
    - Calendar events



### 🧠 Context Awareness (Rule-Based Engine)

#### 🌦 Weather-Based Suggestions
- Hot weather → "Drink more water"
- Rainy weather → "Do an indoor workout"

#### 📅 Calendar-Based Suggestions
- Exam tomorrow → "Add an extra study session"
- Weekend → "Schedule relaxation time"

#### ⏰ Time-Based Suggestions
- Morning → "Exercise"
- Night → "Stretch or journal before bed"



### 📈 Visualization Dashboard
- Weekly bar chart of completed habits
- Timeline view of habit activity patterns
- Smart Tips panel:
  - Adapts based on recent behavior
  - Example:
    > "You usually study at night. Try a morning session for variety."



### 📤 Export Functionality
- Export weekly logs as:
  - CSV
  - Text file
- Includes summary:
  - Total habits completed
  - Most frequent habit
  - Missed habits



## 🛠 Tech Stack

| Layer       | Technology |
|------------|------------|
| Backend     | Python (Flask / FastAPI) |
| Database    | SQLite |
| Frontend    | React / Next.js |
| APIs        | Weather API, Calendar API |
| Charts      | Chart.js / Plotly |



## 📂 Project Structure
smart-habit-tracker/
│
├── habit_model.py
├── context_rules.py
├── api.py
├── export.py
│
├── frontend/
│ └── dashboard.js
│
└── README.md




## 🔄 Example Workflow

1. User logs:
   "Study 30 minutes" at 9 PM

2. System detects:
   - Time = Night

3. Suggestion:
   "Stretch before bed."

4. Next day:
   - Weather = Hot

5. Suggestion:
   "Drink extra water today."



## 📊 Sample Dashboard Output

- Habits completed this week: 12
- Most frequent habit: Study
- Smart Tip:
  > "You usually study at night. Try a morning session for better retention."



## ⚙️ API Overview

### ➕ Log Habit
POST /habits

### 📋 Get Habits
GET /habits

### 💡 Get Smart Suggestions
GET /suggestions

### 📤 Export Weekly Report
GET /export



## 🧩 Future Improvements
- User authentication
- Custom rule creation
- Notifications & reminders
- Mobile app support
- AI-based habit prediction (optional upgrade)



## 🎯 Goal

Build a smart yet simple system that feels intelligent using:
- Rule-based logic
- Context awareness
- Behavioral insights



## 🧑‍💻 Author

Built as a lightweight intelligent system project using Python + React.
