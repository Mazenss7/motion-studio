---
name: motion-studio
description: Produce Arabic motion-graphics videos with Remotion in Claude Code or Codex - script and narration timing, style choice, scene plan, render and MP4 review. Use for any Arabic motion video, explainer, announcement, data story or edit of footage; also use the motion-styles skill to pick a visual style. Do not use for slides, still images or websites.
---

# استديو الموشن

## قبل البدء
- اعمل داخل مجلد المشروع الحالي فقط، ولا تنشئ ملفات خارجه.
- اقرأ ما أرفقه المستخدم: النص، ملف الصوت، الشعار، الصور، ملف الهوية `BRAND_TEMPLATE.md` إن وجد.
- اسأل فقط عن الناقص المؤثر في النتيجة: الموضوع أو الهدف، الجمهور، الأسلوب، المقاس. لا تكرر سؤالا أجاب عنه.
- إذا لم يحدد أسلوبا، استخدم مهارة `motion-styles` (أو اقرأ `../motion-styles/SKILL.md`) ورشح أسلوبين يناسبان الموضوع.

## التشغيل
اقرأ [التشغيل](references/runtime.md). المحرك هو Remotion، واتبع مهارات Remotion الرسمية المثبتة في المشروع (`remotion-best-practices` و`remotion-create` و`remotion-render`). لا تنتقل إلى محرك آخر تلقائيا.

## التصميم والتوقيت
- اقرأ [أنواع الفيديو](references/playbooks.md) ثم النوع المناسب فقط، ثم [العربية](references/arabic.md) و[الصوت](references/audio.md).
- إذا وجد ملف صوت: استخرج توقيت الجمل من تفريغ زمني فعلي أو مراجعة يدوية، وسجله في `AUDIO_TIMING.csv` (قالبه في [assets](assets/AUDIO_TIMING.csv)). لا تخمن التوقيت من طول النص.
- إذا لم يوجد صوت: ابن فيديو نصيا حركيا بإيقاع مريح للقراءة، واذكر ذلك للمستخدم.
- اعرض خطة مشاهد قصيرة (المشهد، المدة، الحركة، النص الظاهر) وانتظر موافقة المستخدم قبل الرندر الكامل.
- اجعل كل حركة تشرح معنى الكلام. حافظ على اتصال حروف العربية والهوية المعتمدة.

## التنفيذ والمراجعة
- نفذ الرندر الفعلي إلى MP4، ثم طبق [المراجعة](references/review.md): المدة، الأبعاد، وجود الصوت، لقطات من مواضع الانتقال.
- عالج ما ثبت من أخطاء وأعد الرندر. لا تدع أنك شاهدت أو سمعت ما لم تفعل.
- سلم مسار ملف MP4 الحقيقي مع بيان قصير بالفحوصات. كتابة الكود وحدها ليست تسليما.

## ملفات جاهزة للمستخدم
- [مطالبات التعديل](assets/PROMPTS.md)
- [قالب الهوية](assets/BRAND_TEMPLATE.md)
- [قائمة المراجعة](assets/QA_CHECKLIST.md)
- [جدول التوقيت](assets/AUDIO_TIMING.csv)
- [المصادر](references/sources.md)
