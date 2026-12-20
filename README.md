<div dir="rtl">

# מעביר ניקוד וטעמים (Nikud Transfer)

![אותו פסוק עם פונטים שונים, לפני ואחרי העברת ניקוד וטעמים](docs/images/showcase.png)

כלי חינמי ובקוד פתוח, שרץ כולו בדפדפן, שמעתיק ניקוד וטעמי מקרא מפונט עברי אחד (**מקור**) לפונט עברי אחר (**יעד**), ומחשב מחדש את מיקום הסימנים על האותיות של פונט היעד.

הקבצים שלכם לא עולים לשום שרת. הכלי בנוי מקובץ HTML יחיד (`index.html`), ומנוע ההעברה (Python עם [fontTools](https://github.com/fonttools/fonttools) ו-NumPy) רץ בתוך הדפדפן באמצעות [Pyodide](https://pyodide.org). אין שלב build, חשבון או מפתח API.

> **גרסה:** V21 (לפי כותרת הדף). [English summary](#english-summary) בסוף הדף.
> **מצב:** כלי עבודה. נבדק על כמה פונטים, ראו [בדיקות ומגבלות ידועות](#בדיקות-ומגבלות-ידועות).

---

## למה זה קיים

פונט עברי עם ניקוד וטעמים מושלמים (למשל Hebrew SR Sheva Na) הוא נדיר, ופונטים יפים אחרים נותרים בלי ניקוד תקין או בלי טעמים. הכלי מאפשר לקחת את הסימנים והמיקומים של פונט אחד ולהחיל אותם על פונט אחר, במקום לעגן ידנית כל סימן על כל אות.

## מה הכלי עושה

- **מעתיק גליפים** של ניקוד וטעמים מפונט המקור אל פונט היעד.
- **מחשב עוגנים מחדש** על האותיות של היעד (GPOS). הדגש מחושב לפי קו המתאר האמיתי של האות, כדי שייפול בשטח הפנוי בתוכה.
- **מעתיק חוקי החלפה ומיקום** (GSUB / GPOS / GDEF) ומשייך אותם לגליפים החדשים.
- **שווא נע (U+05C8):** מתנהג בדיוק כמו שווא רגיל בכל חוקי הפונט (ligatures, הקשרים, mark-to-mark). אפשר גם להציג אותו דרך U+0328 לדפדפנים שאינם מכירים U+05C8.
- **דגש חזק (U+05C9):** יצירה אופציונלית של דגש חזק מרובע, או לפי המקור אם קיים בו.
- **השלמת פיסוק מקראי חסר**, כולל נו״ן הפוכה.
- **תיקוני גאומטריה אחרי ההעברה:** התאמת סימנים מתחת לעי״ן, פשטא לצד חולם, גרש מוקדם לצד נקודת שין.
- **נרמול סיווג GDEF של סימני פיסוק** (U+05BE, U+05C0, U+05C3, U+05C6). פונטים כמו Liberation מסווגים את סוף הפסוק כסימן מחבר, והסימן מתקפל על האות האחרונה. הכלי מסווג אותם מחדש כאותיות רגילות.
- **עריכה חזותית של עוגנים** ושל שילובים בודדים (גרירת סימן ויישום ל-GPOS).
- **סורק חפיפות** על כל התנ״ך, מעל קווי המתאר המלאים אחרי עיבוד HarfBuzz.
- **דוח תיקונים** בפורמט JSON (כולל SHA-256 של הפונטים, בלי הבייטים עצמם).
- **תמיכה בפורמטים:** TrueType (glyf) ו-CFF (OTF) בפונט היעד; פונט משתנה במשקל לבחירה.

## התחלה מהירה

1. מורידים את הריפו (**Code ← Download ZIP**) ומחלצים.
2. פותחים את `index.html` בדפדפן שולחני מודרני. נדרש **חיבור לאינטרנט** לטעינת Pyodide, fontTools, NumPy ו-HarfBuzz מ-CDN (jsDelivr).
3. גוררים לאזור **פונט המקור** פונט עם ניקוד וטעמים מושלמים. הריפו כולל את [Hebrew SR Sheva Na](assets/fonts/HebrewSRShevaNa.ttf) (SIL OFL 1.1) שאפשר להשתמש בו כמקור.
4. גוררים לאזור **פונט היעד** את הפונט שרוצים לנקד. בוחרים אילו סימנים להעביר ולוחצים **העבר ניקוד**.
5. משווים בתצוגה המקדימה, מתקנים עוגנים לפי הצורך, ומורידים את הפונט.

להרצה מקומית דרך שרת: `python -m http.server 8000` בתיקיית הפרויקט, ואז `http://localhost:8000`.

## שימוש

הממשק מחולק לחמישה שלבים.

1. **פונטים.** בוחרים מצב עבודה:
   - *העברת ניקוד:* טוענים פונט מקור (TTF / OTF / WOFF) ופונט יעד (TTF / WOFF), בוחרים מה להעביר (ניקוד, טעמים, פיסוק, שווא נע, דגש חזק), גודל והזזות, ושם למשפחה החדשה. אפשר לבחור איזה סימנים להחליף ואילו להשאיר כפי שהם ביעד.
   - *עריכת פונט קיים:* טוענים פונט שכבר תוקן ועורכים אותו בלי להריץ העברה, עם אפשרות להשוואה מול קובץ מקור.
2. **תצוגה מקדימה.** מקור, יעד לפני, ויעד אחרי. כולל "בדיקת עומס" שמציגה כל אות עם כל ניקוד.
3. **תיקון עוגנים וניסוי שילובים.** כל שורה היא עוגן אחד. גוררים נקודה, לוחצים "החל תיקונים". אפשר לתקן שילוב ספציפי (למשל `וֹ֙`), והתיקון נכתב כחוק GPOS לפי רצף הגליפים אחרי GSUB, בלי לשנות את העוגן הכללי.
4. **הורדה.** מורידים את הפונט ואת דוח התיקונים (JSON).
5. **החלפת גאומטריה בלבד.** שלב עצמאי: מעתיק רק את קו המתאר של סימנים נבחרים מפונט מקור לפונט יעד (TTF), מותאם בקנה מידה אחיד ומרוכז בתיבת הגליף. רוחב, מזהי גליפים, עוגנים, GPOS, GSUB ו-GDEF נשארים זהים בייט לבייט.

**בדיקת חפיפות** (בתחתית הדף): בודקת טווח פרקים, ספר או כל התנ״ך, בעיבוד HarfBuzz עם רזולוציה של 256, 512 או 1024 פיקסלים ל-em, וסף שטח לבחירה. מייצאת CSV או JSON. החפיפות הן ממצאים חשודים ולא בהכרח שגיאות.

## שימוש מסקריפט

מנוע ההעברה הוא קוד פייתון רגיל, והוא מוטמע בקובץ ה-HTML בתוך אובייקט `MODULES` (שורה 306 בקובץ). אפשר לחלץ אותו ולהריץ בלי דפדפן.

```python
import re, json, sys, pathlib

# חילוץ המודולים מתוך ה-HTML
html = pathlib.Path("index.html").read_text(encoding="utf-8").split("\n")
mods = json.loads(re.match(r"const MODULES = (\{.*\});\s*$", html[305]).group(1))
pathlib.Path("engine").mkdir(exist_ok=True)
for name, src in mods.items():
    pathlib.Path("engine", name).write_text(src, encoding="utf-8")

sys.path.insert(0, "engine")
import nk_api                       # דורש: pip install fonttools

opts = {
    "kinds": ["nikud", "taamim"],
    "fillPunctuation": True,
    "shevaNa": True, "mapOgonek": True,
    "dageshHazaq": False, "hazaqShape": "square", "hazaqParent": True, "hazaqSize": 100,
    "markScale": 1, "dx": 0, "dy": 0, "dyBelow": 0, "dyAbove": 0,
    "groups": {},
    # חובה לציין במפורש אילו סימנים להחליף (ברירת מחדל של הממשק: הכול).
    # רשימה ריקה אומרת שום סימן.
    "replaceCps": sorted(set([0x5B0, 0x5B1, 0x5B2, 0x5B3, 0x5B4, 0x5B5, 0x5B6, 0x5B7,
                              0x5B8, 0x5B9, 0x5BA, 0x5BB, 0x5BC, 0x5BD, 0x5BF, 0x5C1,
                              0x5C2, 0x5C4, 0x5C5, 0x5C7, 0x5C8, 0xFB1E]) | set(range(0x591, 0x5B0))),
    "family": "My Font Nikud",
}
src = open("source.ttf", "rb").read()
dst = open("destination.ttf", "rb").read()
font_bytes, report_json = nk_api.run(src, dst, json.dumps(opts), "{}")
open("result.ttf", "wb").write(font_bytes)
print(json.loads(report_json)["report"])
```

## מבנה הקוד

```
nikud-transfer.html      הממשק + מנוע Python מוטמע (MODULES) + סורק חפיפות (JS)
└─ מודולי המנוע
   nk_api.py             נקודות כניסה מהדפדפן או מסקריפט
   nk_core.py            מתזמר: מקור → יעד
   nk_prep.py            הכנת פונט המקור (שינוי שמות, גיזום, קנה מידה ל-UPM)
   nk_glyphs.py          העתקת קווי מתאר ו-cmap (glyf ו-CFF)
   nk_layout.py          מיזוג GSUB / GPOS / GDEF
   nk_anchors.py         חישוב עוגנים מחדש על אותיות היעד
   nk_repair.py          תיקון מיקומים ישירים וחוקים הקשריים
   nk_dagesh.py          דגש חזק (U+05C9)
   nk_shevana.py         שווא נע (U+05C8 ו-U+0328)
   nk_clearance.py       תיקוני גאומטריה אחרי ההעברה
   nk_inspect.py         עריכת GPOS הסופי
   nk_context_edit.py    תיקון שילובים (GPOS הקשרי)
   nk_direct.py          פתיחת פונט קיים לעריכה
   nk_outline.py         החלפת גאומטריה בלבד (שלב 5)
```

## גלריה

בכל דוגמה שלוש שורות: **פונט המקור**, **פונט היעד לפני**, ו**פונט היעד אחרי ההעברה**.

![דוגמה 1](docs/images/transfer-comparison-1.png)
![דוגמה 2](docs/images/transfer-comparison-2.png)
![דוגמה 3](docs/images/transfer-comparison-3.png)
![דוגמה 4](docs/images/transfer-comparison-4.png)

הפונטים בתמונה הראשית (Suez One, David Libre, Karantina) הם פונטי Google Fonts ברישיון SIL OFL 1.1, ללא טעמים במקור. הניקוד והטעמים הועברו אליהם מ-Hebrew SR Sheva Na בעזרת הכלי.

## בדיקות ומגבלות ידועות

הכלי נבדק בדצמבר 2026 (Basic validation): שני פונטי מקור מול שישה פונטי יעד, וסריקה על כל התנ״ך (WLC, 23,213 פסוקים) לאחר עיבוד HarfBuzz.

| מקור | יעד | חפיפות (משוקלל לפי תדירות מילים) |
|---|---|---|
| GOOD_U05C8 | Cardo | 37 |
| GOOD_U05C8 | FreeSerif | 94 |
| GOOD_U05C8 | DejaVu Sans | 235 |
| GOOD_U05C8 | Liberation Sans | 347 (24,285 לפני תיקון GDEF) |
| GOOD_U05C8 | Liberation Serif | 2,828 (26,766 לפני התיקון) |

הממצאים העיקריים, לפי חומרה:

1. **סוף פסוק (׃) נצמד לאות האחרונה** כשפונט היעד מסווג אותו כסימן ב-GDEF (Liberation). **תוקן** בכלי.
2. **אתנחתא וסימנים תחתונים נוגעים ברגל של ך סופית.** חוזר בכל צירופי הבדיקה.
3. **סימנים תחתונים זה על זה** (מונח או אתנחתא עם שווא או סגול). חמור יותר כשהמקור כבר סובל מזה.
4. **חפיפות שיורשות מהמקור** (למשל מונח על ק). הכלי מעביר אותן הלאה.

גם הצירופים שנבדקו אינם מכסים את כל המצבים:

- הבדיקה רצה על טקסט WLC. ב-WLC אין U+05C8 ו-U+05C9, ולכן שווא נע נבדק בהחלפה סינתטית של שווא רגיל. דגש חזק לא נבדק.
- ממשק הדפדפן עצמו לא נבדק בהרצה אוטומטית.
- נבדקו פונטים זמינים בלבד (Cardo, FreeSerif, FreeSans, DejaVu Sans, Liberation Serif ו-Sans). פונטים אחרים עשויים להתנהג אחרת.

## רישוי

קוד הכלי והתיעוד: [MIT](LICENSE). התלויות והפונטים שמיובאים שומרים על הרישיונות שלהם, ראו [THIRD_PARTY.md](THIRD_PARTY.md).

- **Hebrew SR Sheva Na** (כלול ב-`assets/fonts`): הפונט עצמו תחת SIL OFL 1.1, ושכבת הפריסה העברית תחת MIT/X11. שמות שמורים: ״SIL״ ו-״Ezra״. הודעות הרישיון המלאות בקובץ `assets/fonts/LICENSE-HebrewSRShevaNa.txt`.
- **טקסט התנ״ך לבדיקה:** [MAM-basics](https://github.com/bdenckla/MAM-basics). הטקסט תחת CC BY-SA 4.0, ומנוע ה-SDS שלו תחת GPL-3.0-only. הכלי טוען אותו בזמן ריצה ואינו כולל אותו; בדקו את הרישיון לפני שילוב או הפצה משותפת.
- **fontTools, Pyodide, NumPy, harfbuzzjs:** נטענים מ-CDN. לכל אחד רישיון משלו.

**רישיונות הפונטים: חשוב.** העברת קווי מתאר ממקור ליעד יוצרת יצירה נגזרת. **לפני הפצת פונט שנוצר, ודאו שהרישיון של שני הפונטים מתיר שינוי והעתקת גליפים**, ותנו לפונט החדש שם משפחה שעומד בדרישות הרישיון (למשל בלי שם שמור). רישיון ה-MIT של הכלי אינו מעניק זכויות על קווי המתאר ואינו מבטל שמות שמורים. זה אינו ייעוץ משפטי.

## פרויקטים קשורים

- [Hebrew Book Editor](https://github.com/easyvfx/hebrew-book-editor)
- [Blender TTF Glyph Editor](https://github.com/easyvfx/blender-ttf-glyph-editor)

## תרומה ופיתוח

הצעות לשיפור ודיווחי באגים בברכה. בדיווח, צרפו (אם אפשר) את הפונט שנוצר או את דוח התיקונים, מילים להדגמה, ושמות הפונטים.

</div>

## English summary

A free, open-source browser tool that transfers Hebrew niqqud and cantillation (ta'amim) glyphs and their OpenType positioning from a source font to a destination font, recalculating anchors for the destination letter shapes, with visual anchor editing, sheva-na (U+05C8) support, and a whole-Tanakh overlap scanner. Everything runs locally in your browser via Pyodide; font files are never uploaded. Open `index.html`, drop a source and a destination font, pick the marks, and click **העבר ניקוד**. Application code is MIT-licensed; fonts and dependencies keep their own licenses — check the font licenses before distributing a modified font.

