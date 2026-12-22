# sanad-packs — حزم مصادر تطبيق سَنَد

حزم جاهزة للتنزيل يفكّها تطبيق سَنَد. المانيفست (لينك ثابت):

`https://raw.githubusercontent.com/proneer-mohamed/sanad-packs/main/manifest.json`

## شكل حزمة الفهرس (index)
zip بدون مجلدات، جواه ٩ ملفات:
`docs.dat`, `docs.idx`, `pass.dat`, `passlen.dat`, `terms.dat`, `terms.idx`, `post.dat`, `post.idx`, `meta.txt`

- `post.idx`: عدّادات تراكمية للـpostings (مش بايتات) — الكود بيقرا `postOff[ti]` كفهرس بوستنج و`postOff[ti+1]-postOff[ti]` كعدد.
- `post.dat`: كل بوستنج `int32 = (passageId << 6) | tf`.
- `docs.dat`: لكل نص بايت النوع (1 قرآن، 2 حديث، 3 فتوى، 4 تفسير)، ثم varint لرقم المصدر، ثم ref/url/text كل واحد بطول varint.
- `meta.txt`: `version`, `docs`, `passages`, `avgdl`, `count_q/h/f/t`، وأسطر `src=اسم المصدر<TAB>عدد النصوص`.
- التطبيق لازم يتحقق من `sha256` المنشور في المانيفست قبل الفك.

## الحزم الحالية
- تفسير: `tafsir-v1` — الميسر، ابن كثير، السعدي، القرطبي، الطبري (من بيانات quran.com المفتوحة).
- فتاوى: `albani-v1`, `othaimeen-v1`, `binbaz-v1`, `fawzan-v1`, `muqbil-v1`, `hajuri-v1`, `rabee-v1`, `abbaad-v1`, `qaseer-v1`.
- حديث: `bukhari-v1`, `muslim-v1`, `abudawud-v1`, `tirmidhi-v1`, `nasai-v1`, `ibnmajah-v1` (hadith-api المفتوح، بالدرجات وروابط sunnah.com).
- أذكار: `hisn-v1` (حصن المسلم).
- ذكاء: `e5-small-int8-v1` — multilingual-e5-small int8 ONNX + tokenizer.

## حقوق
بيانات التفاسير والحديث من مصادر مفتوحة (quran.com، hadith-api). حزم الفتاوى مبنية من ملفات المكتبات المنشورة علنًا في مستودع رفيق-فايلز بموافقة صاحبها حسب ما أفاد به مالك التطبيق. النصوص منقولة بأمانة عن أصحابها، والتطبيق «نقل لا إفتاء».
