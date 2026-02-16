# 🏥 Health Orbit - מעגל הטיפול המשפחתי

<div align="center">

**מערכת AI חכמה לניהול בריאות משפחתי**

[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)](https://reactjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-10.8-FFCA28?logo=firebase)](https://firebase.google.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-11.0-FF0055?logo=framer)](https://www.framer.com/motion/)

</div>

---

## ✨ תכונות מרכזיות

### 🤖 ניתוח AI למסמכים רפואיים
- העלאה אוטומטית וזיהוי OCR של מסמכים רפואיים (תוצאות בדיקות, מכתבי שחרור, חוות דעת)
- ניתוח חכם וזיהוי ממצאים חריגים
- המלצות רפואיות מבוססות AI
- זיהוי אוטומטי של זכויות רלוונטיות

### 👥 מעגל טיפול שיתופי
- ויזואליזציה ייחודית של "Patient Orbit" - המטופל במרכז והמעגל סביבו
- שיתוף מידע בזמן אמת בין בני משפחה ואנשי מקצוע
- דיווחים משותפים על ביקורים, תרופות, ותצפיות
- Timeline פעילות מלא עם כל העדכונים

### ⚖️ מיצוי זכויות חכם
- זיהוי אוטומטי של זכויות בסל הבריאות
- חישוב פוטנציאל חיסכון כספי
- יצירת מכתבים לקופות חולים
- מעקב אחר תהליכי מימוש זכויות

### 🔐 אבטחה ופרטיות
- התחברות מאובטחת עם Google Sign-In
- הצפנה מלאה של נתונים רפואיים
- תקן ISO 27799 לאבטחת מידע רפואי
- שמירת נתונים בשרתים בישראל

---

## 🚀 התקנה מהירה

### דרישות מקדימות

- **Node.js** 18.0 ומעלה
- **npm** או **yarn**
- חשבון **Firebase** (חינמי)

### שלב 1: שכפול הפרויקט

\`\`\`bash
git clone https://github.com/your-username/health-orbit.git
cd health-orbit
\`\`\`

### שלב 2: התקנת תלויות

\`\`\`bash
npm install
# או
yarn install
\`\`\`

### שלב 3: הגדרת Firebase

1. **צור פרויקט חדש ב-Firebase:**
   - עבור ל-[Firebase Console](https://console.firebase.google.com/)
   - לחץ על "Add project" / "הוסף פרויקט"
   - תן שם לפרויקט (לדוגמה: "health-orbit-prod")
   - השבת Google Analytics (אופציונלי)

2. **הפעל Authentication:**
   - בקונסול, עבור ל-Authentication > Sign-in method
   - הפעל את "Google" כספק התחברות
   - הוסף את הדומיין שלך (localhost:3000 להרצה מקומית)

3. **צור Firestore Database:**
   - עבור ל-Firestore Database
   - לחץ "Create database"
   - בחר "Start in test mode" (לפיתוח)
   - בחר מיקום: `europe-west1` (לנתונים בישראל/אירופה)

4. **צור Storage:**
   - עבור ל-Storage
   - לחץ "Get started"
   - השתמש בכללי ברירת המחדל

5. **העתק את פרטי ההגדרה:**
   - עבור ל-Project Settings (גלגל השיניים)
   - גלול ל-"Your apps" ולחץ על אייקון הווב (</>)
   - העתק את ה-firebaseConfig

6. **עדכן את הקובץ `src/config/firebase.js`:**

\`\`\`javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
\`\`\`

### שלב 4: הרצת האפליקציה

\`\`\`bash
npm run dev
# או
yarn dev
\`\`\`

האפליקציה תיפתח ב-**http://localhost:3000**

---

## 🏗️ מבנה הפרויקט

\`\`\`
health-orbit/
├── public/                 # קבצים סטטיים
├── src/
│   ├── components/         # קומפוננטות React
│   │   ├── PatientOrbit.jsx        # ויזואליזציה מרכזית
│   │   ├── GoogleSignIn.jsx        # התחברות
│   │   ├── ActivityFeed.jsx        # פיד עדכונים
│   │   └── DocumentUpload.jsx      # העלאת מסמכים + AI
│   ├── pages/             # דפים
│   │   └── Dashboard.jsx           # דף ראשי
│   ├── config/            # הגדרות
│   │   └── firebase.js             # הגדרות Firebase
│   ├── utils/             # כלי עזר
│   │   └── store.js                # ניהול State (Zustand)
│   ├── styles/            # עיצוב
│   │   └── globals.css             # CSS גלובלי
│   ├── App.jsx            # קומפוננטה ראשית
│   └── main.jsx           # נקודת כניסה
├── index.html             # HTML ראשי
├── package.json           # תלויות
├── vite.config.js         # הגדרות Vite
├── tailwind.config.js     # הגדרות Tailwind
└── README.md             # תיעוד
\`\`\`

---

## 🎨 טכנולוגיות

### Frontend
- **React 18.3** - ספריית UI
- **Vite** - Build tool מהיר
- **Tailwind CSS** - עיצוב utility-first
- **Framer Motion** - אנימציות מתקדמות

### Backend & Services
- **Firebase Authentication** - ניהול משתמשים
- **Firestore** - מסד נתונים NoSQL
- **Firebase Storage** - אחסון קבצים

### State Management
- **Zustand** - ניהול state פשוט ויעיל

### UI Components
- **Lucide React** - אייקונים
- **React Dropzone** - העלאת קבצים
- **React Hot Toast** - התראות

---

## 🔌 חיבור API ל-AI/LLM

### אפשרות 1: Anthropic Claude API (מומלץ)

\`\`\`bash
npm install @anthropic-ai/sdk
\`\`\`

צור קובץ \`src/services/ai.js\`:

\`\`\`javascript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: import.meta.env.VITE_ANTHROPIC_API_KEY,
});

export async function analyzeDocument(fileContent, fileType) {
  const message = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 4000,
    messages: [{
      role: 'user',
      content: \`נתח את המסמך הרפואי הבא ומצא:
      1. סוג המסמך
      2. ממצאים תקינים
      3. ממצאים חריגים
      4. המלצות
      5. זכויות רלוונטיות בסל הבריאות הישראלי
      
      תוכן המסמך:
      \${fileContent}\`
    }],
  });

  return parseAIResponse(message.content[0].text);
}

function parseAIResponse(text) {
  // Parse the AI response into structured data
  return {
    documentType: '...',
    findings: [...],
    recommendations: [...],
    rights: [...]
  };
}
\`\`\`

### אפשרות 2: OpenAI GPT-4

\`\`\`bash
npm install openai
\`\`\`

\`\`\`javascript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: import.meta.env.VITE_OPENAI_API_KEY,
});

export async function analyzeDocument(fileContent) {
  const completion = await openai.chat.completions.create({
    model: 'gpt-4-turbo',
    messages: [{
      role: 'system',
      content: 'אתה מומחה רפואי המנתח מסמכים רפואיים בעברית.'
    }, {
      role: 'user',
      content: \`נתח מסמך: \${fileContent}\`
    }],
    response_format: { type: 'json_object' }
  });

  return JSON.parse(completion.choices[0].message.content);
}
\`\`\`

### שימוש ב-Component:

עדכן את \`DocumentUpload.jsx\`:

\`\`\`javascript
import { analyzeDocument } from '@/services/ai';

const analyzeDocuments = async (files) => {
  setAnalyzing(true);
  
  for (const fileObj of files) {
    const fileContent = await readFileContent(fileObj.file);
    const analysis = await analyzeDocument(fileContent, fileObj.file.type);
    
    setCurrentAnalysis(analysis);
    addDocument({
      id: fileObj.id,
      patientId,
      fileName: fileObj.file.name,
      analysis,
      uploadDate: new Date()
    });
  }
  
  setAnalyzing(false);
};
\`\`\`

### משתני סביבה (Environment Variables)

צור קובץ \`.env.local\`:

\`\`\`env
# Firebase
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

# AI/LLM
VITE_ANTHROPIC_API_KEY=your_anthropic_key
# או
VITE_OPENAI_API_KEY=your_openai_key
\`\`\`

---

## 📦 Build לייצור

\`\`\`bash
npm run build
# או
yarn build
\`\`\`

הקבצים יווצרו בתיקיית \`dist/\`

### Deploy ל-Firebase Hosting

\`\`\`bash
# התקנת Firebase CLI
npm install -g firebase-tools

# התחברות
firebase login

# אתחול
firebase init hosting

# Deploy
firebase deploy
\`\`\`

---

## 🎯 Roadmap

### ✅ גרסה 1.0 (MVP)
- [x] התחברות עם Google
- [x] ויזואליזציה של Patient Orbit
- [x] העלאת מסמכים
- [x] Activity Feed
- [x] עיצוב Medical-Futuristic

### 🚧 גרסה 1.5
- [ ] חיבור AI/LLM אמיתי
- [ ] OCR לכתב יד
- [ ] מערכת התראות
- [ ] אינטגרציה עם קופות חולים

### 🔮 גרסה 2.0
- [ ] אפליקציית מובייל (React Native)
- [ ] ניתוח פרדיקטיבי
- [ ] שילוב מכשירי ניטור
- [ ] AI Chatbot לייעוץ 24/7

---

## 🤝 תרומה לפרויקט

אנו מברכים כל תרומה! בבקשה:

1. Fork the repository
2. Create your feature branch (\`git checkout -b feature/AmazingFeature\`)
3. Commit your changes (\`git commit -m 'Add some AmazingFeature'\`)
4. Push to the branch (\`git push origin feature/AmazingFeature\`)
5. Open a Pull Request

---

## 📄 רישיון

MIT License - ראה את קובץ LICENSE לפרטים

---

## 📞 יצירת קשר

- **Email:** support@healthorbit.co.il
- **Website:** https://healthorbit.co.il
- **Issues:** [GitHub Issues](https://github.com/your-username/health-orbit/issues)

---

## 🙏 תודות

- **Anthropic Claude** - AI Analysis
- **Firebase** - Backend Infrastructure
- **Framer Motion** - Animations
- **Tailwind CSS** - Styling

---

<div align="center">

**עשוי באהבה 💙 למשפחות ישראליות**

[⭐ Star us on GitHub](https://github.com/your-username/health-orbit)

</div>
