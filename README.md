# Movies Repository

ברוכים הבאים לריפוזיטורי Movies!  
ריפו זה מכיל פרויקטים הקשורים לסרטים, הכוללים ממשק פרונטאנד, רכיבי AI, ופרויקט Backend מלא.

## מבנה תיקיות

```
.
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── AI
│   └── Gender
├── Frontend
│   └── my-app
├── projectAI
│   ├── BL
│   ├── DAL
│   ├── server
│   └── projectAI.sln
```

### תיאור רכיבים

#### AI/
- **Gender/**  
  תיקיית משנה הקשורה ליכולות זיהוי מגדר (כנראה קוד/מודלים בנושא AI).

#### Frontend/
- **my-app/**  
  אפליקציית פרונטאנד, ככל הנראה מבוססת React (בהתאם לשמות קבצי package.json).

#### projectAI/
- **BL/**  
  שכבת לוגיקה עסקית (Business Logic).
- **DAL/**  
  שכבת גישה לנתונים (Data Access Layer).
- **server/**  
  קוד שרת, כנראה API או Backend.
- **projectAI.sln**  
  קובץ פתרון של Visual Studio (.NET/C#).

### קבצים כלליים
- **package.json, package-lock.json**  
  קבצים להגדרת תלויות עבור פרויקט ה-Frontend.
- **.gitignore**  
  הגדרות קבצים שלא ייכנסו ל-Git.

## הוראות הפעלה (כללי)
1. התקנת תלויות (בתיקיית Frontend/my-app):  
   ```
   npm install
   ```
2. הרצת פרונטאנד:  
   ```
   npm start
   ```
3. הרצת השרת/קוד Backend:
   - יש לפתוח את הפתרון `projectAI.sln` ב-Visual Studio ולהריץ.

## תרומות ושיפורים
מוזמנים לפתוח Issues או Pull Requests לשיפורים, תיקונים ותוספות.

---
