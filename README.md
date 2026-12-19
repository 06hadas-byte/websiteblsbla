# בלאבלא סטודיו — פרויקט אתר

אתר תדמית מודרני ורספונסיבי בעברית (RTL) שנבנה ב-HTML, CSS ו-JavaScript טהור — ללא צורך בהתקנת חבילות או שלב build.

## מה כלול בפרויקט
- **עיצוב RTL מלא בעברית** עם פונט `Heebo` ורספונסיביות מלאה לנייד ודסקטופ.
- **מצב כהה / בהיר** עם שמירת הבחירה ב-`localStorage`.
- **ניווט רספונסיבי** כולל תפריט נפתח במובייל.
- **סקשנים:** Hero עם הדמיית דפדפן ומונים מונפשים, שירותים, תיק עבודות, תהליך עבודה ויצירת קשר.
- **תיק עבודות אינטראקטיבי** עם סינון לפי קטגוריה וחלון פרטים (Modal).
- **טופס יצירת קשר** עם ולידציה בצד הלקוח והודעת אישור (Toast).

## מבנה הקבצים
- `index.html` — מבנה העמוד והתוכן
- `styles.css` — עיצוב, משתני צבע, מצב כהה/בהיר ואנימציות
- `script.js` — אינטראקטיביות (מצב תאורה, סינון, מודאל, מונים וטופס)
- `.gitignore` — קבצים שמוחרגים מ-Git

## איך מריצים מקומית
אפשר לפתוח ישירות את `index.html` בדפדפן, או להריץ שרת מקומי פשוט:

```bash
python3 -m http.server 8000
```

ולפתוח בכתובת `http://localhost:8000`.

## העלאה ל-GitHub (ו-GitHub Pages)
```bash
git init
git add .
git commit -m "Initial commit: blabla studio website"
git branch -M main
git remote add origin https://github.com/<USERNAME>/websiteblsbla.git
git push -u origin main
```

לאחר הדחיפה אפשר להפעיל **Settings → Pages → Deploy from a branch (`main`)** כדי לפרסם את האתר אונליין.
