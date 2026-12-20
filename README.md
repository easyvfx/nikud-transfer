# מעביר ניקוד וטעמים | Nikud Transfer

<p align="center">
  <strong>העברת ניקוד וטעמי מקרא בין פונטים עבריים — עם חישוב עוגנים, עריכה חזותית ובדיקת חפיפות.</strong>
</p>

<p align="center">
  <a href="https://github.com/easyvfx/nikud-transfer/actions/workflows/pages.yml"><img alt="Deploy to GitHub Pages" src="https://github.com/easyvfx/nikud-transfer/actions/workflows/pages.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-blue.svg"></a>
  <img alt="Browser based" src="https://img.shields.io/badge/runs-in%20the%20browser-0b7a6e">
  <img alt="Hebrew typography" src="https://img.shields.io/badge/Hebrew-OpenType-6b7280">
</p>

<p align="center">
  <a href="https://easyvfx.github.io/nikud-transfer/">הפעלת הכלי</a> ·
  <a href="#התחלה-מהירה">התחלה מהירה</a> ·
  <a href="#תיעוד-ומגבלות">תיעוד ומגבלות</a> ·
  <a href="#english">English</a>
</p>

---

## מה הכלי עושה?

**Nikud Transfer** הוא כלי חינמי ובקוד פתוח להעברת גליפים של ניקוד וטעמי מקרא מפונט עברי אחד (מקור) לפונט אחר (יעד). הוא מעביר גם את נתוני המיקום של הסימנים ומחשב מחדש את העוגנים בהתאם לצורות האותיות בפונט היעד.

הכלי מיועד למעצבי פונטים, למפתחי טיפוגרפיה עברית ולמי שצריך להוסיף ניקוד וטעמים לפונט קיים בלי לעגן כל סימן ידנית.

### ממשק הכלי

![צילום מסך של ממשק Nikud Transfer](docs/images/interface.png)

### דוגמת תוצאה

![השוואת פונט לפני ואחרי העברת ניקוד וטעמים](docs/images/showcase.png)

## יכולות עיקריות

- העתקת גליפים של ניקוד וטעמים מפונט המקור לפונט היעד.
- חישוב עוגני GPOS מחדש לפי קווי המתאר של אותיות היעד.
- העברת חוקי OpenType מסוג GSUB, GPOS ו-GDEF והתאמתם לגליפים שהועברו.
- תמיכה בשווא נע (U+05C8), לרבות מיפוי חלופי ל-U+0328.
- יצירה אופציונלית של דגש חזק (U+05C9).
- השלמת סימני פיסוק מקראיים חסרים, כולל נו״ן הפוכה.
- תיקוני גאומטריה לאחר ההעברה.
- עריכה חזותית של עוגנים ותיקון שילובים נקודתיים.
- סריקת חפיפות על טקסט התנ״ך לאחר עיבוד HarfBuzz.
- ייצוא דוח תיקונים בפורמט JSON.
- תמיכה בפונטי יעד מסוג TrueType (glyf) ו-CFF (OTF), וכן בחירת משקל בפונט משתנה.
- מצב נפרד להחלפת קווי מתאר של סימנים בלי לשנות את נתוני המיקום והפריסה.

## פרטיות ועיבוד מקומי

קובצי הפונטים שהמשתמש בוחר מעובדים בדפדפן ואינם מועלים לשרת של הפרויקט. סביבת Python נטענת באמצעות Pyodide, והספריות הנדרשות נטענות מ-CDN. לכן נדרש חיבור לאינטרנט בזמן טעינת הכלי.

אין צורך בחשבון, במפתח API או בהתקנה של תוכנה מקומית.

## התחלה מהירה

1. פותחים את [הגרסה המקוונת](https://easyvfx.github.io/nikud-transfer/), או מורידים את המאגר באמצעות **Code → Download ZIP**.
2. אם עובדים מהורדה מקומית, מחלצים את הקבצים ופותחים את `index.html` בדפדפן שולחני עדכני. אפשר גם להריץ שרת מקומי:
   ```bash
   python -m http.server 8000
   ```
   ואז לפתוח `http://localhost:8000`.
3. טוענים פונט מקור עם ניקוד וטעמים ופונט יעד שרוצים להוסיף לו את הסימנים.
4. בוחרים אילו סימנים להעביר ואת אפשרויות ההעברה.
5. מפעילים **העבר ניקוד**, בודקים את התוצאה בתצוגה המקדימה ומתקנים עוגנים לפי הצורך.
6. מורידים את הפונט שנוצר ואת דוח התיקונים.

המאגר כולל את [Hebrew SR Sheva Na](assets/fonts/HebrewSRShevaNa.ttf) כפונט מקור לדוגמה. יש לקרוא את הרישיון המצורף לפני שימוש או הפצה של פונט שנוצר ממנו.

## תיעוד ומגבלות

הכלי הוא כלי עבודה, ולא הבטחה לתוצאה מושלמת בכל פונט ובכל צירוף. יש לבדוק את הפונט שנוצר בתוכנת היעד ובטקסטים המייצגים את השימוש המתוכנן.

- [בדיקות ותוצאות אימות](VALIDATION.md)
- [רכיבי צד שלישי ורישיונות](THIRD_PARTY.md)
- [דיווח על באג](https://github.com/easyvfx/nikud-transfer/issues/new/choose)

### מגבלות ידועות

- תוצאות המיקום תלויות במבנה הפונט, בקווי המתאר ובנתוני OpenType שלו.
- חפיפה שמזוהה בסורק היא ממצא לבדיקה, ולא בהכרח שגיאה טיפוגרפית.
- בדיקות על סט פונטים מסוים אינן מבטיחות התנהגות זהה בפונטים אחרים.
- בדיקת העומס והסריקה אינן מחליפות הגהה חזותית של טקסט אמיתי.
- טעינת סביבת העבודה והספריות דורשת חיבור לאינטרנט.

## מבנה הפרויקט

| קובץ / תיקייה | תפקיד |
|---|---|
| `index.html` | דף כניסה המפנה לממשק |
| `nikud-transfer.html` | הממשק ומנוע העיבוד המוטמע |
| `assets/fonts/` | פונט המקור וקובצי הרישיון שלו |
| `docs/images/` | צילומי מסך ודוגמאות |
| `VALIDATION.md` | תיעוד בדיקות |
| `THIRD_PARTY.md` | תלויות ורישיונות |

מנוע ההעברה כולל מודולי Python המוטמעים בתוך קובץ ה-HTML, ומורץ בדפדפן באמצעות Pyodide.

## רישיונות

קוד הפרויקט והתיעוד המקורי מופצים תחת רישיון [MIT](LICENSE).

רישיונות של פונטים, ספריות, טקסטים ונכסים חיצוניים נשארים בתוקף בנפרד. בפרט, העתקת קווי מתאר מפונט מקור לפונט יעד עשויה ליצור פונט נגזר. לפני הפצה של פונט שנוצר, יש לוודא שרישיונות שני הפונטים מתירים זאת, לרבות שינוי, הפצה ושימוש בשמות משפחה.

ראו [THIRD_PARTY.md](THIRD_PARTY.md) ואת הודעות הרישיון שבתיקיית הפונטים. רישיון MIT של הכלי אינו מעניק זכויות על פונטים של צד שלישי.

## תרומה ודיווח על בעיות

דיווחי באגים, הצעות לשיפור ותרומות קוד מתקבלים בברכה. לפני פתיחת דיווח, מומלץ לבדוק אם כבר קיים דיווח דומה.

בעת דיווח על בעיה, כדאי לצרף:
- גרסת הכלי והדפדפן.
- שמות הפונטים ותיאור הפעולה שבוצעה.
- טקסט קצר שמדגים את הבעיה.
- צילום מסך או דוח JSON, אם ניתן.

אין לצרף פונטים מסחריים או קבצים שאין לכם הרשאה לשתף. אפשר לתאר את הבעיה ולצרף דוגמה מינימלית במקום.

---

## English

**Nikud Transfer** is a free, open-source browser tool for transferring Hebrew niqqud and cantillation glyphs from a source font to a destination font, recalculating OpenType positioning for the destination letter shapes.

Features include GSUB/GPOS/GDEF transfer, anchor recalculation, visual anchor editing, sheva-na support (U+05C8), optional dagesh hazaq generation, biblical punctuation completion, geometry corrections, and a Tanakh-wide overlap scanner using HarfBuzz.

Font files selected by the user are processed locally in the browser and are not uploaded to the project server. Pyodide and runtime dependencies are loaded from CDNs, so an internet connection is required when starting the tool.

**Quick start:** Open the [online tool](https://easyvfx.github.io/nikud-transfer/), or download the repository, open `index.html`, load a source font and a destination font, choose the marks to transfer, run the transfer, inspect the preview, and download the resulting font.

The project code is MIT-licensed. Third-party fonts and dependencies retain their own licenses. Check the licenses of both source and destination fonts before distributing a modified font.
