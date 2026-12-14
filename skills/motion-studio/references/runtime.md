# التشغيل (Claude Code أو Codex)

## المتطلبات
- Node.js بإصدار LTS حديث. تحقق بالأمر `node -v`.
- مشروع Remotion داخل مجلد العمل (يوجد ملف `remotion.config.ts` و`package.json`).
- مهارات Remotion الرسمية داخل المشروع في `.agents/skills` (يقرؤها Codex) و`.claude/skills` (يقرؤها Claude Code).

## إن كان شيء ناقصا
- Node.js غير موجود على ويندوز: `winget install OpenJS.NodeJS.LTS`. ستظهر نافذة صلاحيات يوافق عليها المستخدم، ثم يعيد فتح التطبيق أو الطرفية. على ماك: المثبت الرسمي من https://nodejs.org/en/download .
- لا يوجد مشروع Remotion: نفذ `npx create-video@latest --yes --blank --skills .` (ينشئ المشروع بأحدث إصدار ويثبت مهارات Remotion الرسمية).
- إذا رفض الأمر لأن المجلد غير فارغ: أنشئ المشروع في مجلد فرعي مؤقت، ثم انقل محتواه إلى المجلد الحالي، وضع ملفات المستخدم (الصوت والشعار والصور) في `public/`.
- إذا فشل الأمر لأي سبب (مثل عدم وجود Git): ابن مشروع Remotion يدويا (`package.json` و`remotion.config.ts` و`src/Root.tsx` و`src/Composition.tsx` وثبّت `remotion` و`@remotion/cli` و`react`).
- مهارات Remotion قديمة أو ناقصة: `npx skills add remotion-dev/skills --skill "*" --agent claude-code codex --yes` أو استخدم مهارة `remotion-upgrade`.
- لا تشغل معاينة (npm run dev).
- المقاس: عمودي 1080×1920، يُضبط في `src/Root.tsx` (width وheight) وفي `src/Composition.tsx`، لأن القالب الفارغ بمقاس 1280×720.
- الرندر: `npx remotion render` (أو مهارة `remotion-render`).

## قواعد
- لا تحذف ملفات المستخدم ولا تغير إعدادات الأمان.
- إن فشل التثبيت أو الرندر، اذكر السبب بوضوح وما يمكن تسليمه الآن.

## الترخيص
Remotion مجاني للأفراد وللفرق حتى 3 أشخاص. المؤسسات التعليمية والجهات الحكومية تحتاج إذنا كتابيا من Remotion. التفاصيل: https://www.remotion.dev/docs/license/faq
