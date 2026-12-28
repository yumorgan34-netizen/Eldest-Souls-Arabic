# تعريب Eldest Souls — إلدست سولز · الإصدار 1.0.2

**التاريخ:** 2026-12-28 · **GitHub:** https://github.com/yumorgan34-netizen/Eldest-Souls-Arabic/releases/tag/v1.0.2

## سبب الإصدار (مشكلة الصديق)

بعد تثبيت الإصدار 1.0.1 على جهاز الصديق كانت اللعبة تتجمّد/تنكسر ولا يظهر التعريب. ملفات اللعبة التي أرسلها طابقت الحزمة 4/4، لكن التشخيص كشف السبب:

- `Unity.TextMeshPro.dll` المعدّل في الحزمة يستدعي `TMP_RtlAuto.Transform(...)` من المساعد **`TMP_RtlAuto.dll`**.
- هذا المساعد كان موجودًا في مجلد لعبة جهاز التطوير من مرحلة سابقة، **ولم يكن مضمّنًا في حزمة 1.0 ولا 1.0.1**.
- على أي نسخة نظيفة (جهاز الصديق) يظهر عند الإقلاع:
  `FileNotFoundException: Could not load file or assembly 'TMP_RtlAuto, Version=1.0.0.0'`
  عند `Game_LoadingScreen.Hide` و`I2.Loc.LocalizeTarget_TextMeshPro_UGUI.DoLocalize`، فتتجمّد/تنكسر اللعبة ولا تظهر العربية.

## ما الجديد في 1.0.2

- **إضافة `TMP_RtlAuto.dll` إلى الحزمة واللانشر** (5 ملفات بدل 4): `resources.assets`، `level1`، `Assembly-CSharp.dll`، `Unity.TextMeshPro.dll`، و`TMP_RtlAuto.dll` (ملف جديد يُحذف تلقائيًا عند الإزالة).
- **إصلاح الترقية من 1.0.1:** اللانشر يفحص الآن جميع ملفات الحزمة الحالية (5) وليس القائمة القديمة المخزّنة، فيكتشف النقص (4/5) ويعرض «تثبيت ناقص» ويضيف الملف عند الضغط على «ثبّت التعريب».
- تحديث الإصدار إلى 1.0.2 (اللانشر والواجهة والملف التنفيذي).

## التحقق

- على نسخة نظيفة تمامًا (بدون `TMP_RtlAuto.dll`): إعادة إنتاج خطأ الصديق بالضبط قبل الإصلاح (`FileNotFoundException: TMP_RtlAuto`).
- بعد الإصلاح:
  - الترقية من حالة 1.0.1 (4/5) → `--check` أعطى `partial 4/5` ثم `--install` أعطى `installed 5/5` دون لمس النسخ الاحتياطية.
  - الإزالة: أعادت الملفات الأصلية الأربعة وحذفت `TMP_RtlAuto.dll` (`restored=4، removed=1`).
  - التثبيت النظيف: 5/5 ببصمات مطابقة، وتشغيل اللعبة لم يُنتج أي `FileNotFoundException` (اختفت أخطاء TMP_RtlAuto من `Player.log`).
- فحص الحزم القديمة والجديدة: 1.0.2، 1,047 مدخلًا.

## البصمات (v1.0.2)

| الملف | الحجم (بايت) | SHA-256 |
|---|---|---|
| `Eldest_Souls_Arabic_v1.0.2.zip` | 101,670,090 | `b24ea52f50cb3efd9d9fdb49b83a8886b110708a3458ad87fa2e72000a219d29` |
| `EldestSoulsArabic.exe` | 7,094,550 | `94f893cd08d211236b6c75ef4d4fad54e140130a2d25887e736844d5c7be808e` |
| `README_AR.txt` | 5,029 | `901eea95b2b044f3b8016501b8a9572f06a28a541a798862ac97c427abe0de66` |
| `manifest.json` | 1,868 | `008a7f099e037e12cd7c60076067d40104bf4635db31c66f1a8a493e3a56ea63` |
| `payload/Eldest Souls_Data/Managed/TMP_RtlAuto.dll` | 6,144 | `552f11ea77030b176c060ecd4bc4f046105a12d5fcc20230063b0fc8f78acc4a` |

بقية ملفات الحزمة لم تتغير: `resources.assets ccead7a5…` · `level1 114a5249…` · `Assembly-CSharp.dll 65a938cf…` · `Unity.TextMeshPro.dll 35b6ccf5…`

## الترقية من 1.0.1

1. أغلق اللعبة تمامًا.
2. نزّل `Eldest_Souls_Arabic_v1.0.2.zip` وفك ضغطه في مجلد فارغ.
3. شغّل `EldestSoulsArabic.exe` واضغط «ثبّت التعريب» — سيظهر «تثبيت ناقص» ثم يكمل الملف الناقص. لا حاجة لإزالة 1.0.1 أولًا، وملفات الحفظ لا تتأثر.
4. افتح اللعبة واختر: الإعدادات ← اللغة ← «العربية».
