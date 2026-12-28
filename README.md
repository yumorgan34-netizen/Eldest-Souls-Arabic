<div dir="rtl" align="center">

# تعريب Eldest Souls — إلدست سولز

تعريب عربي كامل لِـ Eldest Souls (Steam AppID 1108590): القوائم والإعدادات والمهارات والأدوات والأوصاف وحوارات الشخصيات والنصوص التعريفية، مع خط عربي جديد كامل التغطية يُستبدل به خط اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Eldest-Souls-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.2**](https://github.com/yumorgan34-netizen/Eldest-Souls-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Eldest-Souls-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Eldest-Souls-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

Eldest Souls لعبة أكشن RPG قاسية بأسلوب البكسل الفني؛ تدور أحداثها في عالم منهار بعد سقوط البشرية، حيث تقاتل زعماء عظامًا في معابد وقد دمرها الخراب.

**التعريب** يغطي **815 مدخلًا نصيًا في 729 مفتاحًا** من نظام I2 Localization (القوائم، الإعدادات، المهارات، شجرة المواهب، الأدوات، الأوصاف، حوارات الشخصيات، أسماء الزعماء والأماكن، الإنجازات، التلميحات، النصوص التمهيدية). أُضيفت **اللغة العربية كلغة جديدة** إلى قائمة لغات اللعبة، مع **خط عربي جديد (Vazirmatn)** أعيد بناؤه داخل خط اللعبة الديناميكي/الثابت `TMP_RegularText_ar` بأشكال حروف متصلة صحيحة وحركات وتنوين في مواضعها الصحيحة.

| | |
|---|---|
| **اللعبة** | Eldest Souls |
| **المعرّف على Steam** | [1108590](https://store.steampowered.com/app/1108590) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity 2020.1.16f1 (Mono) · I2 Localization · TextMeshPro |
| **الإصدار** | v1.0.2 — 2026-12-28 |
| **ملفات التعريب** | 5 ملفات — 126,453,128 بايت (120.6 م.ب) |
| **حجم حزمة ZIP** | 97.0 م.ب (101,670,090 بايت) — 1,047 ملفًا |
| **صيغة التوزيع** | حزمة ZIP — لانشر + ملفات ترجمة |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات ورسائل اللعب والمهارات والأدوات والأوصاف والإنجازات.
- الحوارات ونصوص السرد وأسماء الزعماء والأماكن والعناصر.
- **اللغة العربية** في قائمة اللغات (13 لغة) — تُفعّل من إعدادات اللعبة: `Settings ← Language ← العربية`.
- **خط عربي جديد (Vazirmatn)** داخل `TMP_RegularText_ar`: أشكال الحروف المتصلة كاملة (كان الخط السابق ينقصه 37 شكلًا فتُستبدل بحروف منفصلة خاطئة)، وحركات/تنوين بمواضع GPOS الصحيحة.
- **لانشر:** تثبيت/إصلاح/إزالة/فحص مع نسخة احتياطية في `%LOCALAPPDATA%\UglaEldestSoulsArabic`، وواجهة عربية ومعاينة. يثبّت 5 ملفات: الملفات الأربعة المعدّلة + المساعد الجديد `TMP_RtlAuto.dll`، ويزيل تلقائيًا بقايا التعديلات القديمة (BepInEx) ويفتح اللعبة عبر Steam ويكتب سجلًّا تشخيصيًا في `launcher.log`. بلا BepInEx وبلا إنترنت.
- لقطات من الإصدار:

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-launcher.png"><img src="docs/screenshots/01-launcher.png" width="420"></a><br><sub>واجهة اللانشر — الإصدار 1.0.2</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-main-menu.png"><img src="docs/screenshots/02-main-menu.png" width="420"></a><br><sub>القائمة الرئيسية بالعربية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-intro.png"><img src="docs/screenshots/03-intro.png" width="420"></a><br><sub>المشهد الافتتاحي بترجمة عربية سفلية</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-loading.png"><img src="docs/screenshots/04-loading.png" width="420"></a><br><sub>نص شاشة التحميل بالخط الجديد</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-gameplay.png"><img src="docs/screenshots/05-gameplay.png" width="420"></a><br><sub>الدخول إلى اللعب الفعلي — «مرسى الصليبيين»</sub></td>
</tr>
</table>

## قبل التثبيت

- نسخة أصلية من **Eldest Souls** على Steam (رقم اللعبة 1108590) — Windows.
- تشغيل Steam وتسجيل الدخول بحساب يملك اللعبة؛ اللعبة نفسها تتطلب ذلك.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا يعتمد على BepInEx (مثل TMLArabic) فأزله أولًا، أو اترك الإصدار 1.0.2 يزيل بقاياه تلقائيًا عند الضغط على «ثبّت التعريب».

## التثبيت

1. نزّل الحزمة `Eldest_Souls_Arabic_v1.0.2.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `EldestSoulsArabic.exe` — يمكنك تجربته بلا تثبيت عبر زر المعاينة، أو الضغط مباشرة على **«ثبّت التعريب»**.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. بعد التثبيت، شغّل اللعبة من Steam أو بزر **«تشغيل اللعبة»** ثم اختر: **الإعدادات ← اللغة ← «العربية»**.

### إذا توقفت اللعبة عند شاشة سوداء أو شاشة التحميل

1. أغلق اللعبة تمامًا من Steam (وتأكد من عدم وجودها في مدير المهام).
2. شغّل `EldestSoulsArabic.exe` واضغط **«ثبّت التعريب»** مرة أخرى؛ يزيل أي بقايا BepInEx قديمة (تُحفظ في `%LOCALAPPDATA%\UglaEldestSoulsArabic\conflicts_*`) ثم يعيد نسخ الملفات ويتحقق من بصماتها.
3. إن بقي التوقف: نفّذ «التحقق من سلامة ملفات اللعبة» في Steam ثم أعد الضغط على «ثبّت التعريب»، وأرسل آخر أسطر `%LOCALAPPDATA%\UglaEldestSoulsArabic\launcher.log` مع `Player.log` من مجلد اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
EldestSoulsArabic.exe --install --dir "مسار مجلد اللعبة"
EldestSoulsArabic.exe --check   --dir "مسار مجلد اللعبة"
EldestSoulsArabic.exe --uninstall --dir "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويحفظ نسخة أصلية من كل ملف يستبدله، ثم يثبّت التعريب. ملفات الحفظ وتقدم اللاعب لا تُلمس.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `EldestSoulsArabic.exe` واضغط **«أزل التعريب»**، أو نفّذ:

```bat
EldestSoulsArabic.exe --uninstall --dir "مسار مجلد اللعبة"
```

3. تعيد الإزالة الملفات الأصلية الأربعة من النسخة الاحتياطية وتحذف الملف الخامس المضاف (`TMP_RtlAuto.dll`) وتترك ملفات الحفظ كما هي.
4. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخة الاحتياطية تُحفظ في `%LOCALAPPDATA%\UglaEldestSoulsArabic`، وتُستعاد تلقائيًا عند الإزالة.

## التحقق من الحزمة

```bat
certutil -hashfile Eldest_Souls_Arabic_v1.0.2.zip SHA256
```

البصمة الصحيحة في `SHA256SUMS.txt`:

`b24ea52f50cb3efd9d9fdb49b83a8886b110708a3458ad87fa2e72000a219d29`

## حدود التعريب

- **اللغة:** أُضيفت العربية كلغة جديدة في اللعبة (بدل استبدال لغة قائمة)، وتُختار من إعدادات اللعبة: `Settings ← Language ← العربية`.
- **الصوت والفيديو:** الحوارات الصوتية والأفلام تبقى بلغاتها الأصلية.
- **الصور:** النصوص المطبوخة داخل الصور لا تتغير؛ التعريب يغطي النصوص داخل ملفات اللعبة.
- **الخط:** خط Vazirmatn (رخصة SIL OFL 1.1) مبني داخل خط اللعبة، فلا حاجة لتثبيت خطوط على الجهاز.
- **الفحص:** فحص ثابت لبصمات الحزمة وتغطية الخط لكل الحروف (بما فيها أشكال الحروف المتصلة والحركات)، واختبار آلي كامل للانشر (تثبيت/فحص/إصلاح/إزالة) على نسخة Steam الحالية؛ وفي 1.0.1 شمل التحقق الدخول إلى اللعب الفعلي بعد شاشة التحميل («متابعة» ← مشهد اللعب) والتحكم بحركة الشخصية، مع اختبار إزالة بقايا BepInEx القديمة. في 1.0.2 أُصلح ملف `TMP_RtlAuto.dll` الناقص وتحقّق الاختبار على نسخة نظيفة تمامًا (بدون أي بقايا من جهاز التطوير): تختفي أخطاء `FileNotFoundException: TMP_RtlAuto` ويصل اللانشر إلى حالة 5/5. لم تُجرَ جولة لعب كاملة لكل الشاشات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0.2 — 2026-12-28

- **إصلاح عدم ظهور التعريب وتوقّف اللعبة على الأجهزة النظيفة:** ملف `Unity.TextMeshPro.dll` المعدّل يستدعي `TMP_RtlAuto.Transform` من المساعد `TMP_RtlAuto.dll`، لكن هذا الملف لم يكن مضمّنًا في حزم 1.0 و1.0.1 (كان موجودًا فقط في جهاز الاختبار). النتيجة على جهاز اللاعب: `FileNotFoundException: Could not load file or assembly 'TMP_RtlAuto'` عند الإقلاع وتوقّف/تجمد اللعبة وعدم ظهور العربية.
- **الحل:** إضافة `Eldest Souls_Data/Managed/TMP_RtlAuto.dll` إلى الحزمة واللانشر (5 ملفات)، وحذفه تلقائيًا عند إزالة التعريب.
- **إصلاح الترقية من 1.0.1:** فحص الحالة يقرأ الآن قائمة ملفات الإصدار الحالي بدل الاعتماد على القائمة القديمة المخزّنة، فيكتشف النقص (4/5) ويضيف الملف عند الضغط على «ثبّت التعريب».
- تحديث الإصدار إلى 1.0.2 في اللانشر والواجهة والملف التنفيذي.

### v1.0.1 — 2026-12-27

- **إصلاح التوقف عند شاشة التحميل/الشاشة السوداء:** إذا بقيت ملفات تعريب قديم يعتمد على BepInEx (مثل `BepInEx`، `winhttp.dll`، `doorstop_config.ini`، `.doorstop_version`) في مجلد اللعبة، كان اللانشر القديم يتركها مع ملفات التعريب الجديدة، فينهار إضافة `TMLArabic.dll` القديمة (MissingMethodException) وتتجمّد اللعبة. الإصدار 1.0.1 يكتشف هذه البقايا تلقائيًا ويزيلها عند الضغط على «ثبّت التعريب» (تُحفظ في `%LOCALAPPDATA%\UglaEldestSoulsArabic\conflicts_*`) ويعرض تنبيهًا واضحًا بحالة «يحتاج إصلاحًا».
- **زر «تشغيل اللعبة»** يفتح اللعبة عبر Steam (`steam://rungameid/1108590`) بدل تشغيل الملف التنفيذي مباشرة، ويمنع التشغيل عند وجود بقايا قديمة أو تثبيت ناقص.
- **سجل تشخيصي دائم:** `%LOCALAPPDATA%\UglaEldestSoulsArabic\launcher.log` يسجّل التثبيت والإصلاح والإزالة والتشغيل وأي خطأ.
- **تحقق بعد النسخ** من بصمات الملفات الأربعة، وفحص وجود التعارضات في `--check`.
- توثيق خطوات حلّ التوقف في `README_AR.txt`.

### v1.0 — 2026-12-27

- الإصدار الأول: تعريب 815 مدخلًا (729 مفتاحًا) من I2 Localization + إضافة اللغة العربية إلى قائمة اللغات.
- خط عربي جديد كامل التغطية (Vazirmatn) داخل `TMP_RegularText_ar` بأشكال متصلة صحيحة وحركات في مواضعها.
- استبدال 4 ملفات فقط (`resources.assets`، `level1`، `Assembly-CSharp.dll`، `Unity.TextMeshPro.dll`) دون BepInEx.
- لانشر مستقل: تثبيت/إزالة/فحص مع نسخة احتياطية واستعادة، ومعاينة للواجهة.

## الاعتمادات والحقوق

- **اللعبة:** Eldest Souls — تطوير Fallen Flag Studio ونشر United Label.
- **الخط:** Vazirmatn — رخصة SIL Open Font License 1.1 (مدمج داخل خط اللعبة).
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Eldest Souls** (Steam AppID 1108590): menus, settings, skills, items, descriptions, NPC dialogues, boss/place names and achievements — 815 entries across 729 keys of I2 Localization. Arabic is added as a new language in the game's language list, with a new fully covering Arabic font (Vazirmatn) rebuilt inside `TMP_RegularText_ar` with correct contextual forms and mark positioning.

Install: close the game, unzip `Eldest_Souls_Arabic_v1.0.2.zip`, run `EldestSoulsArabic.exe`, confirm the game folder and press **ثبّت التعريب** (install), then launch the game from Steam or the **تشغيل اللعبة** button and select **العربية** in Settings → Language. If the game hangs on a black loading screen after an older BepInEx-based patch (e.g. `BepInEx`, `winhttp.dll`, `doorstop_config.ini` left in the game folder), just press **ثبّت التعريب** again: v1.0.1 moves those leftovers to `%LOCALAPPDATA%\UglaEldestSoulsArabic\conflicts_*` and repairs the install. A diagnostic log is written to `%LOCALAPPDATA%\UglaEldestSoulsArabic\launcher.log`. Uninstall from the same tool (restores the four original files) or verify game files in Steam. Voice-over and videos stay in their original languages. No game assets are included; Vazirmatn is licensed under SIL OFL 1.1. The game and its assets belong to their owners.
