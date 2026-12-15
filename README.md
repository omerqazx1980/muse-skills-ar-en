# مهارات Muse مترجمة — عربي + إنجليزي

فهرس مهارات Muse المترجمة إلى العربية والإنجليزية للمجتمع العربي. كل مهارة في مستودع مستقل خاص بها، مترجمة ومختبَرة ومنسوبة لصاحبها الأصلي.

المصدر: قائمة من منشور [@shimis_88 على X](https://x.com/shimis_88/status/2127324768064131091) (30 نوفمبر 2026) عن 7 مهارات Muse، إضافة إلى مهارة وُجدت أثناء البحث (ffmpeg-skill). طُبّق فلتر واحد على كل المرشحات: **فقط ما يفيد المستخدم العربي فعلاً**.

## المهارات المنشورة

| المهارة | ماذا تفعل | المؤلف الأصلي | نتيجة الاختبار |
|---|---|---|---|
| [scrapling-ar-en](https://github.com/omerqazx1980/scrapling-ar-en) | سحب بيانات صفحات الويب (نص نظيف وجداول، حتى الصفحات المحمية) | [D4Vinci](https://github.com/D4Vinci/Scrapling) — ‏107,298 نجمة | ✅ تعمل |
| [last30days-ar-en](https://github.com/omerqazx1980/last30days-ar-en) | بحث أي موضوع في آخر 30 يوماً عبر Reddit وX ويوتيوب وHN مع تقرير موثّق | [Matt Van Horn](https://github.com/mvanhorn/last30days-skill) — ‏78,311 نجمة | ⚠️ جزئي |
| [muse-grok-x-search-ar-en](https://github.com/omerqazx1980/muse-grok-x-search-ar-en) | بحث منشورات X وردودها عبر Grok (قراءة فقط) | [kgmkm](https://github.com/kgmkm/muse-grok-x-search) — ‏519 نجمة | ⚠️ جزئي |
| [concat-ar-en](https://github.com/omerqazx1980/concat-ar-en) | محرر فيديو مفتوح المصدر مع خادم MCP (قص، عناوين، ترجمة، تصدير 4K) | [jub0t](https://github.com/jub0t/Concat) — ‏23,700 نجمة | ✅ تعمل |
| [better-ui-ar-en](https://github.com/omerqazx1980/better-ui-ar-en) | تحسين واجهات الصفحات بقيم دقيقة (أسطح وأيقونات وظلال) | [Jakub Krehel](https://github.com/jakubkrehel/skills) — ‏13,140 نجمة | ✅ تعمل |
| [better-motion-ar-en](https://github.com/omerqazx1980/better-motion-ar-en) | حركة الواجهات بقيم دقيقة (مدد وتخفيف ودخول وخروج وسحب) | [Jakub Krehel](https://github.com/jakubkrehel/skills) — ‏13,140 نجمة | ✅ تعمل |
| [ffmpeg-skill-ar-en](https://github.com/omerqazx1980/ffmpeg-skill-ar-en) | تحرير فيديو وصوت محلياً بـ41 أداة FFmpeg (قص، 9:16، ترجمة، جهارة، فحص تسليم) | [kajisho5](https://github.com/kajisho5/ffmpeg-skill) — ‏13,085 نجمة | ✅ تعمل |

عدد النجوم بتاريخ الاختبار: 1 ديسمبر 2026.

## نتائج الاختبار باختصار

- **Scrapling — تعمل:** تثبيت `scrapling 0.5.2` من PyPI؛ سحب example.com وجدول ويكيبيديا (242 صفاً) وأمر CLI ناجح. ملاحظة: فئة `Fetcher` تحتاج إضافة `[all]` (تثبيت `pip install scrapling` وحده لا يكفي).
- **last30days — جزئي:** نُفّذ إجراء المهارة يدوياً على موضوع حقيقي وأنتج تقريراً مضغوطاً بالمصادر مطابقاً للصيغة؛ محرك المهارة نفسه لم يُشغَّل، ومسارات X وReddit وTikTok ويوتيوب المباشرة لم تُفحص.
- **muse-grok-x-search — جزئي:** البنية والأوامر متحقق منها؛ الاستعلام الحي يحتاج اشتراك Grok أو مفتاح xAI API الخاص بالمستخدم (غير متاح في بيئة الاختبار).
- **Concat — تعمل:** AppImage الرسمي 0.2.13 (بصمة SHA-256 متطابقة)؛ مصافحة MCP بوضع headless تعرض 50 أداة؛ تدفق تحرير وتصدير كامل (1280×720، ‏H.264 + AAC، 4 ثوانٍ) ناجح.
- **better-ui — تعمل:** 12 قيمة مطابقة على صفحة اختبار (أنصاف أقطار وظلال وأيقونات).
- **better-motion — تعمل:** 13 قيمة مطابقة على صفحة اختبار (مدد وتخفيف ومقاييس).
- **ffmpeg-skill — تعمل:** فحص ملف وتحويل 16:9 إلى 9:16 وحرق ترجمة عربية وضبط جهارة ‎-14.0 LUFS وفحص reels (13 فحصاً بلا فشل) وإزالة صمت.

## كيف تثبّت مهارة

1. افتح مستودع المهارة من الجدول أعلاه.
2. اتبع خطوات التثبيت في README الخاص بها (كل مستودع فيه README عربي + README_EN إنجليزي).
3. فيديو تعليمي يشرح التنزيل من GitHub خطوة بخطوة: [كيف تنزّل المهارة](https://youtube.com/shorts/ChnlfYFDq40) — مسودة سكربته في [`VIDEO_TUTORIAL_BRIEF.md`](VIDEO_TUTORIAL_BRIEF.md)، ويُشار إليه في README كل مهارة.

## ملخصات الفيديو التعريفية

كل مستودع مهارة فيه ملف `VIDEO_BRIEF.md` — ملخص جاهز لفيديو تعريفي ~60 ثانية عن المهارة (ماذا تفعل، لماذا تفيد المستخدم العربي، خطوة التثبيت باختصار).

## ما استُبعد ولماذا

| المهارة | سبب الاستبعاد |
|---|---|
| muse-skills (jasonbitsmith) — 300 مهارة صينية | خدمات صينية حصراً (JD/12306/WeChat/Alipay) + بلا ملف LICENSE أصلاً |
| nuwa-skill (alchaincyf) — تقمّص عقليات المشاهير | ترفيهية بلا فائدة عملية |
| RoadtoASI/MUSE-skills | رخصة CC BY-NC 4.0 تمنع الاستخدام التجاري |
| مهارات الفيديو الصينية/الفيتنامية (muse-video-prompt-skill، muse-video-skill، Muse-animated-short-film، stickman-video-director) | كتابة موجّهات ورسوم متحركة، لا تطابق طريقة إنتاج الشورتات (رسوم حركية + تعليق صوتي) |
| claude-shorts، video-use، OpenMontage، Remotion/HyperFrames، manim-skill، vox-director، ghost-editor، claude-video-edit، talking-head | تداخل مع المهارات المضافة، أو مفاتيح مدفوعة، أو متطلبات منصة، أو تثبيت ضخم |
| LottieFiles/motion-design-skill | نظرية تصميم فقط بلا مكوّن تنفيذي يُختبَر |
| الـ13 مهارة المتبقية من مجموعة jakubkrehel/skills | تصميم واجهات للمطورين، لا صلة بعمل المستخدم العربي هنا |

## مهارات جديدة سُحبت إلى هذا المستودع — 15 ديسمبر 2026

من قائمة 12 مهارة في منشور [@AI_Arabic1 على X](https://x.com/AI_Arabic1/status/2129576603151892526)، وبمعيار واحد: مفتوحة المصدر، نستطيع تطويرها، ونستفيد منها فعلاً. المختارة 8، وكل واحدة في مجلدها تحت [`skills/`](skills/) بنسخة عربية مكيفة (`SKILL.md`) والأصل الإنجليزي (`SKILL.en.md`) وترخيص المؤلف ونسبته.

| المهارة | ماذا تفعل | المؤلف الأصلي والترخيص | اختبار الدخان 15 ديسمبر 2026 |
|---|---|---|---|
| [copywriting](skills/copywriting/) | كتابة تسويقية بلا مبالغة، وكل ادعاء بدليل | Corey Haines — MIT | ✅ بنية ومراجع وملف تقييمات سليم |
| [frontend-design](skills/frontend-design/) | اتجاه بصري مميز للواجهات | Anthropic — Apache-2.0 | ✅ بنية سليمة (مهارة توجيه بلا سكربتات) |
| [pptx](skills/pptx/) | إنشاء وقراءة وتعديل عروض PowerPoint | Anthropic — Apache-2.0 | ✅ إنشاء عرض وقراءة نصه بسكربت المهارة (يحتاج python-pptx وdefusedxml) |
| [webapp-testing](skills/webapp-testing/) | اختبار ويب محلي بـPlaywright | Anthropic — Apache-2.0 | ⚠️ جزئي: سكربت الخادم يعمل حياً، وPlaywright غير مثبت في بيئة الاختبار |
| [gsap](skills/gsap/) | 8 مهارات فرعية لحركة GSAP | GreenSock — MIT | ✅ المهارات الفرعية الثماني موجودة ومثال vanilla سليم الصياغة |
| [canvas-design](skills/canvas-design/) | بوسترات ولوحات PNG وPDF | Anthropic — Apache-2.0 | ✅ إنتاج PNG بخط من خطوطها محلياً؛ الخطوط نفسها (5.6MB) غير منسوخة هنا لأن دفعنا نصي فقط، تراخيص OFL موجودة وتُنزَّل الخطوط من الأصل |
| [ui-ux-pro-max](skills/ui-ux-pro-max/) | قاعدة بيانات تصميم قابلة للبحث | Next Level Builder — MIT | ✅ بحث حي في بياناتها أعاد نتائج صحيحة؛ البيانات (3.9MB) منسوخة كاملة لأن البحث يعتمد عليها |
| [algorithmic-art](skills/algorithmic-art/) | فن توليدي بـp5.js لخلفيات وبوسترات | Anthropic — Apache-2.0 | ✅ قوالبها سليمة الصياغة |

### المستبعدة من قائمة الـ12 ولماذا

| المهارة | سبب الاستبعاد |
|---|---|
| blender (EL4CTEO/blender-skills) | MIT لكنها ثقيلة وبلا استخدام عندنا |
| remotion (remotion-dev/skills) | لا ملف LICENSE في المستودع وترخيص Remotion التجاري مقيد |
| motion-design (LottieFiles) | MIT لكن نظرية فقط بلا مكوّن تنفيذي — نفس حكم 1 ديسمبر، ولم يظهر جديد يغيّره |
| anatomy (skills.wheresryan.sh) | لا ترخيص ولا رابط GitHub ظاهر في صفحتها |


## تنبيه مهم

- كل المهارات **طرف ثالث** — راجعها قبل التثبيت، ولا تمنح أي مهارة بيانات اعتمادك إلا بعد فهم ما تفعله بها.
- الترجمات **عمل مجتمعي غير رسمي**، غير تابعة للمؤلفين الأصليين ولا معتمدة منهم. كل مهارة منسوبة لصاحبها مع رابط مستودعه الأصلي ورخصته في أعلى ملفاتها وفي README الخاص بها.
- النسخة الإنجليزية في كل مستودع صياغة إنجليزية من كتابتنا بنفس التعليمات والأوامر والقيم؛ والأصل الإنجليزي يبقى في مستودع المؤلف.

## الرخصة

نص هذا الفهرس (دليل الفهرس نفسه) تحت رخصة MIT — انظر ملف `LICENSE`. كل مهارة مترجمة تبقى تحت رخصة مؤلفها الأصلي كما هو موضح في مستودعها.
