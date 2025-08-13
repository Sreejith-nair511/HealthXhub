 🏥 HealthX Hub

**HealthX Hub** is an AI-powered personal medical assistant platform that helps users monitor, manage, and track their health.  
It includes intelligent tools like **MediMate**, mood tracking, appointment reminders, and emergency support — all in a clean, responsive web app,all with the power of ai

---

## 📌 Features

- **MediMate Symptom Checker** – Describe symptoms and get AI-assisted health guidance.
- **Quick Symptom Tags** – Fast input for common symptoms like *Headache*, *Fever*, *Cough*, *Fatigue*.
- **Medicine Reminders** – Never miss a dose.
- **Appointment Booking** – Schedule and manage doctor visits.
- **MediMood Tracker** – Track mental health with journaling and mood analysis.
- **DocMate First Aid Guides** – Quick access to emergency instructions.
- **PulseChain Emergency Support** – SOS button, vital signs monitor, and emergency contact alerts.
- **Responsive UI** – Works on mobile and desktop.

---

## ⚙️ Tech Stack

- **Frontend:** Next.js 15, React, TypeScript
- **Styling:** Tailwind CSS, Geist UI, shadcn/ui components
- **Package Manager:** pnpm
- **Version Control:** Git & GitHub

---

## 📦 Installation & Setup

```bash
# 1️⃣ Clone the repository
git clone https://github.com/Sreejith-nair511/HealthXhub.git
cd sreejith-nair511-healthxhub

# 2️⃣ Install dependencies
pnpm install

# 3️⃣ Start development server
pnpm dev

📂 Project Structure

sreejith-nair511-healthxhub/
├── components.json
├── next-env.d.ts
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── tailwind.config.ts
├── tsconfig.json
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── bottom-navigation.tsx
│   ├── theme-provider.tsx
│   ├── theme-toggle.tsx
│   ├── welcome-screen.tsx
│   ├── modules/
│   │   ├── doc-mate/
│   │   │   ├── first-aid-guides.tsx
│   │   │   └── index.tsx
│   │   ├── medi-mate/
│   │   │   ├── appointment-booking.tsx
│   │   │   ├── index.tsx
│   │   │   ├── medicine-reminder.tsx
│   │   │   └── symptom-checker.tsx
│   │   ├── medi-mood/
│   │   │   ├── content-suggestions.tsx
│   │   │   ├── index.tsx
│   │   │   ├── journal-entries.tsx
│   │   │   ├── mood-analyzer.tsx
│   │   │   └── mood-picker.tsx
│   │   └── pulse-chain/
│   │       ├── alerts-feed.tsx
│   │       ├── emergency-contacts.tsx
│   │       ├── index.tsx
│   │       ├── sos-button.tsx
│   │       └── vitals-monitor.tsx
│   └── ui/ (shadcn components)
├── hooks/
│   ├── use-mobile.tsx
│   └── use-toast.ts
├── lib/
│   └── utils.ts
└── styles/
    └── globals.css

📝 Git Setup (Fresh Start)

Remove-Item -Recurse -Force .git
git init
git branch -M main

@"
node_modules/
.next/
dist/
.env
.DS_Store
"@ | Out-File -Encoding UTF8 .gitignore

git add .
git commit -m "Initial commit"
git remote add origin https://github.com/Sreejith-nair511/HealthXhub.git
git push -u --force origin main

📜 License

This project is licensed under the MIT License — feel free to use, modify, and share.
👨‍💻 Author

Sreejith Nair
GitHub: Sreejith-nair511
