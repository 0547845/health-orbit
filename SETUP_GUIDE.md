# 📖 מדריך התקנה מפורט - Health Orbit

## תוכן עניינים
1. [הכנת סביבת העבודה](#1-הכנת-סביבת-העבודה)
2. [הגדרת Firebase](#2-הגדרת-firebase)
3. [הגדרת AI/LLM](#3-הגדרת-aillm)
4. [הרצה מקומית](#4-הרצה-מקומית)
5. [פריסה לייצור](#5-פריסה-לייצור)
6. [פתרון בעיות](#6-פתרון-בעיות)

---

## 1. הכנת סביבת העבודה

### התקנת Node.js

1. **הורד והתקן Node.js 18+:**
   - עבור ל-[nodejs.org](https://nodejs.org/)
   - הורד את גרסת LTS (Long Term Support)
   - התקן עם הגדרות ברירת המחדל

2. **וודא התקנה תקינה:**
   \`\`\`bash
   node --version  # צריך להראות v18.0.0 ומעלה
   npm --version   # צריך להראות 9.0.0 ומעלה
   \`\`\`

### שכפול הפרויקט

\`\`\`bash
# שכפול מ-GitHub
git clone https://github.com/your-username/health-orbit.git

# כניסה לתיקייה
cd health-orbit

# התקנת כל התלויות
npm install
\`\`\`

זה ייקח כמה דקות להתקין את כל החבילות.

---

## 2. הגדרת Firebase

### יצירת פרויקט Firebase חדש

1. **כניסה ל-Firebase Console:**
   - עבור ל-[console.firebase.google.com](https://console.firebase.google.com/)
   - התחבר עם חשבון Google שלך

2. **יצירת פרויקט חדש:**
   ```
   - לחץ "Add project" / "הוסף פרויקט"
   - שם הפרויקט: "health-orbit-prod" (או שם אחר לבחירתך)
   - לחץ Continue
   - (אופציונלי) השבת Google Analytics
   - לחץ Create Project
   - המתן עד שהפרויקט ייווצר (כ-30 שניות)
   ```

### הגדרת Authentication

1. **הפעלת Google Sign-In:**
   ```
   - במסך הראשי, לחץ על "Authentication"
   - לחץ "Get started"
   - בטאב "Sign-in method", לחץ "Google"
   - הפעל את ה-Toggle
   - בחר את כתובת המייל לתמיכה
   - לחץ Save
   ```

2. **הוספת Authorized Domains:**
   ```
   - בטאב "Settings" של Authentication
   - גלול ל-"Authorized domains"
   - localhost כבר אמור להיות שם (לפיתוח)
   - בשלב הפריסה, תוסיף את הדומיין שלך (למשל: health-orbit.app)
   ```

### יצירת Firestore Database

1. **יצירת מסד הנתונים:**
   ```
   - בתפריט הצד, לחץ "Firestore Database"
   - לחץ "Create database"
   - בחר "Start in test mode" (לפיתוח)
   - Location: בחר "europe-west1" (הכי קרוב לישראל)
   - לחץ Enable
   ```

2. **הגדרת Rules (חשוב!):**
   ```
   - בטאב "Rules", החלף את הקוד ב:
   ```
   \`\`\`javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Allow authenticated users to read/write their own data
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
       
       // Patients collection
       match /patients/{patientId} {
         allow read: if request.auth != null && 
                        (resource.data.ownerId == request.auth.uid || 
                         request.auth.uid in resource.data.careCircle);
         allow write: if request.auth != null && resource.data.ownerId == request.auth.uid;
       }
       
       // Documents collection
       match /documents/{documentId} {
         allow read, write: if request.auth != null;
       }
       
       // Activities collection
       match /activities/{activityId} {
         allow read, write: if request.auth != null;
       }
     }
   }
   \`\`\`

### הגדרת Storage

1. **יצירת Storage:**
   ```
   - בתפריט הצד, לחץ "Storage"
   - לחץ "Get started"
   - בחר "Start in test mode"
   - Location: שוב "europe-west1"
   - לחץ Done
   ```

2. **הגדרת Storage Rules:**
   ```javascript
   rules_version = '2';
   service firebase.storage {
     match /b/{bucket}/o {
       match /documents/{userId}/{allPaths=**} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
       
       match /profile-images/{userId}/{allPaths=**} {
         allow read: if request.auth != null;
         allow write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

### קבלת פרטי התצורה

1. **מציאת ה-Config:**
   ```
   - לחץ על גלגל השיניים (⚙️) ליד "Project Overview"
   - בחר "Project settings"
   - גלול מטה ל-"Your apps"
   - לחץ על אייקון הווב (</>)
   - תן שם לאפליקציה: "Health Orbit Web"
   - לחץ "Register app"
   ```

2. **העתקת הקונפיגורציה:**
   ```
   העתק את כל האובייקט firebaseConfig שמופיע
   ```

3. **עדכון הקובץ בפרויקט:**
   - פתח את `src/config/firebase.js`
   - החלף את הערכים ב-firebaseConfig
   
   \`\`\`javascript
   const firebaseConfig = {
     apiKey: "AIzaSy...",
     authDomain: "health-orbit-prod.firebaseapp.com",
     projectId: "health-orbit-prod",
     storageBucket: "health-orbit-prod.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef123456"
   };
   \`\`\`

---

## 3. הגדרת AI/LLM

### אפשרות A: Anthropic Claude (מומלץ)

1. **קבלת API Key:**
   ```
   - עבור ל-[console.anthropic.com](https://console.anthropic.com/)
   - צור חשבון או התחבר
   - נווט ל-API Keys
   - לחץ "Create Key"
   - תן שם: "Health Orbit Production"
   - העתק את ה-Key (לא תראה אותו שוב!)
   ```

2. **הוספת התלות:**
   \`\`\`bash
   npm install @anthropic-ai/sdk
   \`\`\`

3. **הגדרת המשתנה:**
   - צור קובץ `.env.local` בשורש הפרויקט
   - הוסף:
   \`\`\`
   VITE_ANTHROPIC_API_KEY=sk-ant-api03-...
   \`\`\`

4. **ביטול הערה בקוד:**
   - פתח `src/services/ai.js`
   - בטל הערה לשורות של Anthropic (שורות 12-16)
   - בטל הערה לדוגמת השימוש (שורות 35-44)

### אפשרות B: OpenAI GPT-4

1. **קבלת API Key:**
   ```
   - עבור ל-[platform.openai.com](https://platform.openai.com/)
   - צור חשבון
   - נווט ל-API Keys
   - לחץ "Create new secret key"
   - העתק את ה-Key
   ```

2. **הוספת התלות:**
   \`\`\`bash
   npm install openai
   \`\`\`

3. **הגדרת המשתנה:**
   \`\`\`
   VITE_OPENAI_API_KEY=sk-...
   \`\`\`

4. **ביטול הערה בקוד:**
   - פתח `src/services/ai.js`
   - בטל הערה לשורות של OpenAI

---

## 4. הרצה מקומית

### הפעלת שרת הפיתוח

\`\`\`bash
# ודא שאתה בתיקיית הפרויקט
cd health-orbit

# הרץ את שרת הפיתוח
npm run dev
\`\`\`

התוצאה צריכה להיות:
\`\`\`
  VITE v5.1.4  ready in 523 ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: use --host to expose
  ➜  press h to show help
\`\`\`

### בדיקת האפליקציה

1. **פתח דפדפן:**
   - נווט ל-http://localhost:3000
   - אתה אמור לראות את מסך ההתחברות

2. **התחבר עם Google:**
   - לחץ על כפתור "המשך עם Google"
   - בחר חשבון Google
   - אשר הרשאות
   - תועבר לדשבורד

3. **בדוק תכונות:**
   - נווט בין הטאבים (מעגל טיפול, פעילות, מסמכים)
   - נסה להעלות מסמך (תראה ניתוח סימולציה)
   - בדוק את ה-Patient Orbit animation

---

## 5. פריסה לייצור

### Build האפליקציה

\`\`\`bash
# יצירת build אופטימלי
npm run build
\`\`\`

הקבצים ייווצרו בתיקיית `dist/`

### Deploy ל-Firebase Hosting

1. **התקנת Firebase CLI:**
   \`\`\`bash
   npm install -g firebase-tools
   \`\`\`

2. **התחברות:**
   \`\`\`bash
   firebase login
   \`\`\`

3. **אתחול Hosting:**
   \`\`\`bash
   firebase init hosting
   \`\`\`
   
   בחר:
   - Use existing project: health-orbit-prod
   - Public directory: dist
   - Single-page app: Yes
   - GitHub deployment: No (בינתיים)

4. **Deploy:**
   \`\`\`bash
   firebase deploy --only hosting
   \`\`\`

5. **קבלת ה-URL:**
   ```
   תקבל URL כמו: https://health-orbit-prod.web.app
   ```

6. **עדכון Authorized Domains:**
   ```
   - חזור ל-Firebase Console > Authentication > Settings
   - הוסף את ה-URL החדש ל-Authorized domains
   ```

### Deploy ל-Vercel (אלטרנטיבה)

1. **התקנת Vercel CLI:**
   \`\`\`bash
   npm install -g vercel
   \`\`\`

2. **Deploy:**
   \`\`\`bash
   vercel
   \`\`\`

3. **הגדרת משתני סביבה:**
   ```
   - בדשבורד של Vercel
   - Project Settings > Environment Variables
   - הוסף את כל המשתנים מ-.env.local
   ```

---

## 6. פתרון בעיות

### בעיה: "Module not found"

**פתרון:**
\`\`\`bash
rm -rf node_modules
rm package-lock.json
npm install
\`\`\`

### בעיה: Firebase Authentication לא עובד

**פתרון:**
1. בדוק ש-Google Sign-In מופעל ב-Firebase Console
2. ודא ש-localhost:3000 ב-Authorized domains
3. נקה cookies ו-cache של הדפדפן

### בעיה: "Firestore permission denied"

**פתרון:**
1. בדוק את ה-Firestore Rules
2. ודא שהמשתמש מחובר
3. בדוק שה-ownerId ב-documents תואם ל-auth.uid

### בעיה: Build נכשל

**פתרון:**
\`\`\`bash
# נקה cache
npm run build -- --force

# או עם Vite
npx vite build --force
\`\`\`

### בעיה: AI Analysis לא עובד

**בדיקות:**
1. ודא ש-API Key נכון ב-.env.local
2. בדוק ב-Console אם יש שגיאות
3. נסה את המצב Mock (ברירת המחדל)

---

## 📞 קבלת עזרה

אם נתקלת בבעיות:

1. **בדוק את הקונסול:**
   - פתח Developer Tools (F12)
   - בדוק את הטאב Console לשגיאות

2. **בדוק Logs:**
   ```bash
   npm run dev -- --debug
   ```

3. **פתח Issue ב-GitHub:**
   - תאר את הבעיה בפירוט
   - צרף screenshots
   - הוסף את הודעות השגיאה

4. **קבוצת Telegram:**
   - [הצטרף לקבוצה](https://t.me/healthorbit)

---

## ✅ Checklist להפעלה

- [ ] Node.js 18+ מותקן
- [ ] הפרויקט שוכפל
- [ ] `npm install` הושלם בהצלחה
- [ ] Firebase project נוצר
- [ ] Authentication (Google) מופעל
- [ ] Firestore Database נוצר
- [ ] Storage מוגדר
- [ ] Firebase config עודכן ב-`src/config/firebase.js`
- [ ] API Key ל-AI (Anthropic/OpenAI) התקבל
- [ ] `.env.local` נוצר עם כל המשתנים
- [ ] `npm run dev` עובד
- [ ] אפשר להתחבר עם Google
- [ ] Dashboard נטען כראוי
- [ ] העלאת מסמכים עובדת

**מזל טוב! 🎉 האפליקציה שלך פועלת!**
