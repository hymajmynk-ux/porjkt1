# NOCTURNE — Luxury Watch Landing Page

موقع تجريبي بتصميم فاخر (dark + gold) لماركة ساعات وهمية باسم **NOCTURNE**، مبني بملف واحد (HTML/CSS/JS) مع ساعة ثلاثية الأبعاد متحركة باستخدام three.js.

⚠️ **ملاحظة مهمة:** الاسم "Rolex" علامة تجارية مسجّلة. استخدمته كمرجع أسلوب فقط، والموقع مبني باسم بديل (NOCTURNE) عشان تقدر ترفعه وتستخدمه في بورتفوليو شغلك من غير مشاكل قانونية. لو حبيت تغيّر الاسم لاسم تاني، دور على "NOCTURNE" في `index.html` واستبدله.

## التشغيل

الموقع ملف واحد، مفيش حاجة تتبني. افتح `index.html` في أي متصفح، أو استخدم أي static server:

```bash
npx serve .
```

## الرفع على GitHub

```bash
git init
git add .
git commit -m "Initial commit: NOCTURNE landing page"
git branch -M main
git remote add origin <رابط الريبو بتاعك>
git push -u origin main
```

## البنية

- `index.html` — كل الصفحة: الـ HTML والـ CSS والـ JS في ملف واحد
- الخطوط: Playfair Display (عناوين), Jost (نصوص), JetBrains Mono (تفاصيل تقنية) — من Google Fonts
- الأنيميشن ثلاثي الأبعاد: three.js عبر CDN (cdnjs)

## أقسام الصفحة

1. **Hero** — ساعة 3D متحركة بالكامل، بتتحرك مع الماوس
2. **Heritage** — قصة الدار + ساعة 3D تانية في فريم منفصل
3. **Collection** — 3 موديلات (Solstice / Meridian / Lunette)
4. **Craft** — 4 مميزات تقنية
5. **CTA + Footer**
