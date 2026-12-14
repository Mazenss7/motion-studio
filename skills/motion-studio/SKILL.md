---
name: motion-studio
description: Produce Arabic motion-graphics videos with Remotion in Claude Code or Codex - script and narration timing, style choice, scene plan, render and MP4 review. Use for any Arabic motion video, explainer, announcement, data story or edit of footage; also use the motion-styles skill to pick a visual style. Do not use for slides, still images or websites.
---

# استديو الموشن

## قبل البدء
- اعمل داخل مجلد المشروع الحالي فقط، ولا تنشئ ملفات خارجه.
- اقرأ ما أرفقه المستخدم: النص، ملف الصوت، الشعار، الصور، ملف الهوية `BRAND_TEMPLATE.md` إن وجد.
- اسأل سؤالا واحدا فقط: ما موضوع الفيديو؟ ولا تسأل أسئلة أخرى. ما لم يذكره المستخدم فاختر له الأنسب (الجمهور، المقاس عمودي 9:16، النبرة).
- اعرض مع السؤال أسماء الأساليب العربية من مهارة `motion-styles` (أو `../motion-styles/SKILL.md`) كاختيار اختياري، بالأسماء العربية فقط دون أي اسم إنجليزي أو اسم ملف. إذا لم يختر المستخدم فاختر أنت الأنسب لموضوعه وأخبره باسمه.

## التشغيل
اقرأ [التشغيل](references/runtime.md). المحرك هو Remotion، واتبع مهارات Remotion الرسمية المثبتة في المشروع (`remotion-best-practices` و`remotion-create` و`remotion-render`). لا تنتقل إلى محرك آخر تلقائيا.

## التصميم والتوقيت
- اقرأ [أنواع الفيديو](references/playbooks.md) ثم النوع المناسب فقط، ثم [العربية](references/arabic.md) و[الصوت](references/audio.md).
- إذا وجد ملف صوت: استخرج توقيت الجمل من تفريغ زمني فعلي أو مراجعة يدوية، وسجله في `AUDIO_TIMING.csv` (قالبه في [assets](assets/AUDIO_TIMING.csv)). لا تخمن التوقيت من طول النص.
- إذا لم يوجد صوت: ابن فيديو نصيا حركيا بإيقاع مريح للقراءة، واذكر ذلك للمستخدم.
- اعرض خطة مشاهد قصيرة (المشهد، المدة، الحركة، النص الظاهر) وانتظر موافقة المستخدم قبل الرندر الكامل.
- اكتب للمستخدم بعربية بسيطة وجمل قصيرة، وتجنب المصطلحات التقنية.
- اجعل كل حركة تشرح معنى الكلام. حافظ على اتصال حروف العربية والهوية المعتمدة.

## التنفيذ والمراجعة
- نفذ الرندر الفعلي إلى MP4، ثم طبق [المراجعة](references/review.md): المدة، الأبعاد، وجود الصوت، لقطات من مواضع الانتقال.
- عالج ما ثبت من أخطاء وأعد الرندر. لا تدع أنك شاهدت أو سمعت ما لم تفعل.
- سلم مسار ملف MP4 الحقيقي مع بيان قصير بالفحوصات. كتابة الكود وحدها ليست تسليما.

## التعديل
إذا ذكر المستخدم أي مشكلة بكلامه العادي (مثل: كبّر الخط، أو بطّئ المشهد الثاني) فنفذها مباشرة وأعد الرندر. لا تطلب منه صيغة معينة.

## ملفات مساعدة
- [قالب الهوية](assets/BRAND_TEMPLATE.md)
- [قائمة المراجعة](assets/QA_CHECKLIST.md)
- [جدول التوقيت](assets/AUDIO_TIMING.csv)
- [المصادر](references/sources.md)
