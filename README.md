# 🌱 BiteWise

### Eat smarter. Waste less.

![BiteWise Dashboard](assets/screenshots/Dashboard.png)

**BiteWise** is a lightweight food-expiry and food-rescue web application that helps users track groceries, identify what needs to be used first, receive expiry reminders, and discover recipe ideas using ingredients that are about to expire.

> **Don't let good food become forgotten food.** ♻️

---

## 🚨 Problem

Households often forget about groceries stored in their fridge or pantry.

As a result:

- 🍎 Food expires before it is used
- 💰 Money is wasted
- 🧠 People struggle to decide what should be used first
- 🌍 Avoidable food waste contributes to environmental impact

The problem isn't only buying too much food.

It's also **forgetting what we already have.**

---

# 💡 Our Solution

BiteWise turns grocery expiry tracking into an actionable food-rescue system.

Users add grocery items with:

- 🥕 Food name
- 🏷️ Category
- 📦 Quantity
- 📅 Expiry date
- 💰 Optional estimated value

BiteWise automatically organizes food according to urgency:

| Status | Meaning |
|---|---|
| 🔴 **Expired** | Food has already passed its expiry date |
| 🟠 **Eat Today** | Food should be used today |
| 🟠 **Eat Soon** | Food expires within the next few days |
| 🟡 **This Week** | Food should be used within the week |
| 🟢 **Fresh** | Food has plenty of time remaining |

The most urgent items appear first so users immediately know what to consume.

---

# ⭐ Key Features

## 🛒 Grocery Tracking

Add grocery items with:

- Item name
- Category
- Quantity
- Expiry date
- Optional price/value

All grocery information is stored locally in the browser.

---

## 🧠 How BiteWise Works

       🛒 ADD FOOD
            ↓
       📅 SET EXPIRY
            ↓
    ⏳ CALCULATE URGENCY
            ↓
      🔔 REMINDER
            ↓
    🍳 RESCUE MY FOOD
            ↓
       🥗 RECIPE IDEA
            ↓
        ✓ MARK USED
            ↓
      ♻️ FOOD RESCUED
            ↓
       💰 MONEY SAVED

## ⏳ Smart Expiry Prioritization

BiteWise automatically calculates the remaining time for every grocery item and organizes food according to urgency.

Instead of showing a simple list of dates, BiteWise answers:

> **"What should I use first?"**

---

## 🔔 Browser Expiry Alerts

Users can enable browser notifications to receive reminders about food approaching its expiry date.

Example:

> 🔔 **BiteWise: Use it soon**  
> Milk expires tomorrow.

---

# 🍳 Rescue My Food

### ⭐ Our signature feature

BiteWise doesn't stop at:

> **"Your food is expiring."**

It asks:

> **"What can you make with it?"**

The application looks at ingredients that are closest to expiry and suggests a relevant meal idea.

For example:

```text
🥛 Milk
🥬 Spinach
🍅 Tomatoes

        ↓

🍳 Rescue My Food

Creamy Spinach Pasta

Uses:
✓ Milk
✓ Spinach

🛠️ Technology Stack

Frontend
HTML5
CSS3
JavaScript

Browser APIs
LocalStorage API
Notification API

Development Tools
Visual Studio Code
Git
GitHub

Deployment
Vercel

💾 Data Storage

BiteWise currently uses the browser's LocalStorage API.

This provides:

⚡ Fast performance
🔒 Local-first storage
📴 No backend dependency
🚀 Simple deployment
🙌 No signup required

Example data structure:

{
  id: "uuid",
  name: "Milk",
  category: "Dairy",
  quantity: "1 L",
  expiryDate: "2026-08-11",
  addedDate: "2026-08-09",
  price: 60,
  status: "active"
}
🌟 What Makes BiteWise Different?

Traditional expiry trackers mainly answer:

"When does my food expire?"

BiteWise goes one step further:

"What should I use first, and what can I make with it?"

Traditional approach
Food
 ↓
Expiry Date
 ↓
Reminder
BiteWise approach
Food
 ↓
Expiry
 ↓
Priority
 ↓
Reminder
 ↓
Recipe / Action
 ↓
Food Rescued
 ↓
Money Saved

The combination of:

Expiry Tracking + Smart Prioritization + Reminders + Recipe Suggestions + Impact Tracking

makes BiteWise more than a simple grocery list.

🎯 Target Users

BiteWise can help:

🏠 Households
👩‍🍳 Home cooks
🎓 Students
👨‍👩‍👧 Families
💰 Budget-conscious users
🌱 Sustainability-conscious users
📸 Screenshots
🏠 Dashboard

The main dashboard gives users an instant overview of groceries and their urgency.

🛒 Add Grocery

Users can quickly add food items with their category, quantity, expiry date and optional value.

🍳 Rescue My Food

BiteWise uses ingredients approaching expiry to suggest practical ways to use them.

♻️ Food Rescue Impact

Users can see how many food items they have rescued and the estimated value saved.

📱 Mobile Experience

BiteWise adapts to smaller screens for a responsive mobile experience.

🧪 Demo Flow

A simple demonstration of BiteWise:

Step 1 — Add groceries
🥬 Spinach
Expiry: Today

🥛 Milk
Expiry: Tomorrow

🍅 Tomatoes
Expiry: 2 days
Step 2 — BiteWise prioritizes them

The most urgent food automatically appears first.

Step 3 — Open Rescue My Food

Click:

🍳 Find a recipe →

Step 4 — Get a food-rescue suggestion

BiteWise suggests a meal using ingredients that need attention.

Step 5 — Mark food as used

Click:

✓ Used

Step 6 — Track the impact
♻️ Food Rescued
💰 Money Saved
🚀 Future Roadmap

BiteWise can be expanded with:

🤖 AI-powered recipe generation
📸 AI product recognition
☁️ Cloud synchronization
👨‍👩‍👧 Shared household pantry
📊 Food-waste analytics
🔔 Persistent push notifications
🛒 Smart grocery planning
💰 Monthly savings reports
🌍 Environmental impact tracking
🌐 Multi-language support
🔐 Privacy

BiteWise stores grocery information locally in the user's browser.

No account or signup is required for the current version.

⚠️ Current Limitations

The current version uses local browser storage.

Therefore, grocery data is tied to the current browser/device.

Clearing browser storage may remove saved grocery data.

Cloud synchronization is planned as a future improvement.

Browser notifications also depend on the user's browser and notification permissions.

🏆 HackDevengers 1.0
Project: BiteWise

Track: Web Development / Artificial Intelligence

Theme: Food Waste Reduction

BiteWise was developed as an open-innovation solution to help households reduce avoidable food waste through simple expiry tracking, smart prioritization, reminders, and food-rescue suggestions.

👩‍💻 Developer

Jothi A

B.Sc. Artificial Intelligence & Machine Learning

📄 License

This project is developed for educational and hackathon purposes.

🌱 BiteWise
Eat smarter. Waste less.

Don't let good food become forgotten food. ♻️