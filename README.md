# Macro→Trade Copilot (Analysis‑Only)

בוט טלגרם שרץ בענן, קולט פרסומי מאקרו חשובים (CPI, PPI, NFP, החלטות ריבית) ומחזיר **ניתוח בלבד**:
`Actual / Forecast / Previous`, `Surprise`, והטיה `hawkish/dovish` — **בלי** הוראות קנייה/מכירה.

---

## מה יש פה? (קבצים)

- `macro_copilot_mvp.py` — קוד הבוט (פייתון).
- `requirements.txt` — ספריות להתקנה בזמן ה‑Deploy.
- `render.yaml` — קובץ הגדרה אוטומטי ל‑Render (Blueprint).
- `README.md` — העמוד הזה.

> לא “מדביקים באמצע”. כל קובץ הוא מלא — מעלים אותו כמו שהוא.

---

## איך מפרסמים את זה בחינם, צעד‑אחר‑צעד

### 1) GitHub
1. היכנס ל‑github.com → **New repository** → שם: `macro-copilot` → Create.
2. במסך הריפו → **Add file → Upload files**.
3. גרור את **ארבעה** הקבצים לתוך הדפדפן:
   - `macro_copilot_mvp.py`
   - `requirements.txt`
   - `render.yaml`
   - `README.md`
4. גלול למטה ולחץ **Commit changes**.

### 2) Render (Blueprint)
1. היכנס ל‑render.com.
2. לחץ **New +** → **Blueprint**.
3. חבר את GitHub ובחר את הריפו `macro-copilot`.
4. Render יקרא את `render.yaml` ויציע להקים **Worker** בשם `macro-copilot` (תוכנית **free**).
5. בתהליך ההקמה הוסף משתני סביבה (Environment):
   - `TELEGRAM_BOT_TOKEN` — הטוקן שקיבלת מ‑BotFather.
   - `TE_CLIENT` — `guest:guest` (לטסט; בהמשך אפשר `KEY:SECRET` מ‑TradingEconomics).
   - `TE_COUNTRY` — `United States` (אפשר להחליף אח"כ).
6. לחץ **Apply/Deploy**. אחרי הבילד הסטטוס צריך להיות **Live**.

### 3) בדיקה בטלגרם
1. פתח את הבוט (הקישור שקיבלת מ‑BotFather).
2. שלח `/start` ואז `/subscribe`.
3. כשהתפרסם נתון מאקרו, תקבל הודעה אוטומטית עם הניתוח.

---

## שאלות נפוצות

**זה חינם?**  
כן. ה‑Worker רץ על תוכנית **free** (750 שעות/חודש — מספיק לשרת אחד כל החודש).

**מה זה “לוקאל”?**  
מחשב שלך. פה אנחנו עובדים **ישירות בענן**, אז אין צורך להתעסק במחשב המקומי.

**אין הודעות הרבה זמן — למה?**  
כנראה שלא יצא אירוע מאקרו רלוונטי בינתיים, או שהיה Rate‑Limit לאורח (`guest:guest`).  
זה בסדר לבדיקות. להפקה — בקש מפתח אמיתי ושם אותו כ‑`TE_CLIENT=KEY:SECRET`.

**איך משנים מדינה/סינון אירועים?**  
שנה את `TE_COUNTRY` ב‑Render. כרגע מוגדר High‑Impact בלבד.

---

## ריצה מקומית (אופציונלי)
אם אתה כן רוצה לבדוק אצלך:
```bash
python -m venv .venv && source .venv/bin/activate  # או .venv\Scripts\activate ב‑Windows
pip install -r requirements.txt
export TELEGRAM_BOT_TOKEN=... ; export TE_CLIENT=guest:guest ; export TE_COUNTRY="United States"
python macro_copilot_mvp.py
```
(הבוט חייב חלון פתוח כדי לרוץ; לענן אין את המגבלה הזו)
