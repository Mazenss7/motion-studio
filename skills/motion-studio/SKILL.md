---
name: motion-studio
description: Produce Arabic motion-graphics videos with Remotion in Claude Code or Codex - script and narration timing, style choice, scene plan, render and MP4 review. Use for any Arabic motion video, explainer, announcement, data story or edit of footage; also use the motion-styles skill to pick a visual style. Do not use for slides, still images or websites.
---

# استديو الموشن

## قبل البدء
- اعمل داخل مجلد المشروع الحالي فقط.
- موضوع الفيديو في رسالة المستخدم، ولا تسأله أي سؤال. اقرأ ما وضعه في المجلد من نص أو صوت أو شعار أو صور أو ملف الهوية `BRAND_TEMPLATE.md` إن وجد.
- ما لم يذكره المستخدم فاختر له الأنسب (الجمهور، النبرة، الأسلوب من مهارة `motion-styles`).
- المقاس الافتراضي عمودي 1080×1920 (9:16). القالب الفارغ في Remotion بمقاس 1280×720، فاضبط المقاس 1080×1920 في `src/Root.tsx` و`src/Composition.tsx` وفي أمر الرندر قبل بناء المشاهد.

## التشغيل
اقرأ [التشغيل](references/runtime.md). المحرك هو Remotion، واتبع مهارات Remotion الرسمية المثبتة في المشروع (`remotion-best-practices` و`remotion-create` و`remotion-render`). لا تنتقل إلى محرك آخر تلقائيا.

## التصميم والتوقيت
- اقرأ [أنواع الفيديو](references/playbooks.md) ثم النوع المناسب فقط، ثم [العربية](references/arabic.md) و[الصوت](references/audio.md).
- إذا وجد ملف صوت: استخرج توقيت الجمل من تفريغ زمني فعلي أو مراجعة يدوية، وسجله في `AUDIO_TIMING.csv` (قالبه في [assets](assets/AUDIO_TIMING.csv)). لا تخمن التوقيت من طول النص.
- إذا لم يوجد صوت: ابن فيديو نصيا حركيا بإيقاع مريح للقراءة بدون صوت، ولا تسأل عن الصوت.
- لا تنتظر موافقة على خطة المشاهد؛ خطط ونفذ حتى يصبح ملف MP4 جاهزا.
- اكتب للمستخدم بعربية بسيطة وجمل قصيرة، وتجنب المصطلحات التقنية.
- اجعل كل حركة تشرح معنى الكلام. حافظ على اتصال حروف العربية والهوية المعتمدة.

## التنفيذ والمراجعة
- لا تشغل معاينة (npm run dev). نفذ الرندر الفعلي إلى MP4، ثم طبق [المراجعة](references/review.md): المدة، الأبعاد، وجود الصوت، لقطات من مواضع الانتقال.
- عالج ما ثبت من أخطاء وأعد الرندر. لا تدع أنك شاهدت أو سمعت ما لم تفعل.
- سلم مسار ملف MP4 الحقيقي مع بيان قصير بالفحوصات. كتابة الكود وحدها ليست تسليما.

## التعديل
إذا ذكر المستخدم أي مشكلة بكلامه العادي (مثل: كبّر الخط، أو بطّئ المشهد الثاني) فنفذها مباشرة وأعد الرندر. لا تطلب منه صيغة معينة.

## ملفات مساعدة
- [قالب الهوية](assets/BRAND_TEMPLATE.md)
- [قائمة المراجعة](assets/QA_CHECKLIST.md)
- [جدول التوقيت](assets/AUDIO_TIMING.csv)
- [المصادر](references/sources.md)
