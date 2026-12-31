# david-story-content — תוכן סיפורי דוד

ריפו התוכן של [סיפורי דוד](https://david-story.vercel.app/)
(קוד האתר: [ChaimBaror/david-story](https://github.com/ChaimBaror/david-story)).

הסיפורים חיים כאן, לא בקוד האתר. **פרסום סיפור חדש = commit לכאן** —
האתר קורא מכאן דרך CDN עם cache קצר, בלי build ובלי פריסה מחדש.

## מבנה

```
index.json                  רשימת הסיפורים (מטא לסינון + סטטוס + גרסה)
characters.json             מילון דמויות משותף (מצב מעורב)
concepts.json               מילון מושגים משותף (מצב מעורב)
moderation.json             סטטוסי סיפורי שותף
media-manifest.json         מפתח מדיה -> מקור, גודל, sha256
stories/<slug>/story.json   מסמך הסיפור הקנוני (כל השפות, עמודים, הקראה, שאלות)
stories/<slug>/cover.svg
stories/<slug>/page-01.svg
stories/<slug>/audio/he/page-01.mp3.b64   הקראה כטקסט base64 (אילוץ העלאה)
```

הסכמה הקנונית מוגדרת בקוד האתר:
`src/lib/content/canonical.ts` (תוכנית מלאה: `docs/generic-content-architecture.md`).

## פרסום סיפור חדש

1. מוסיפים `stories/<slug>/story.json` + מדיה באותה תיקייה.
2. מוסיפים רשומה ל־`index.json` עם `status: "approved"`.
3. commit ל־`main`. האתר יציג אותו אחרי רענון ה־cache (עד דקה).

שפות חלקיות נתמכות: סיפור יכול להיות רק בעברית+אנגלית; הוספת שפה
אחר כך היא הוספת ערכים למפות השפה בלבד.

## קרדיטים

קרדיטי מחבר/מאייר של כל סיפור נמצאים בתוך `story.json` שלו.
סיפורי השותף של דב בר לא מועתקים לכאן — הם נשלפים מהמקור בזמן ריצה.
