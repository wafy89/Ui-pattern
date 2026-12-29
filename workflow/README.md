<div dir="rtl" align="right">

# Workflow مبرمج: Claude Pro ($20) + OpenCode Go ($10) + Matt Pocock Skills + GitHub

المبدأ: **Claude هو العقل (قرارات وتخطيط ومراجعة)، وOpenCode Go هو العضلات (تنفيذ كثيف ورخيص)، وGitHub هو مكتب التنظيم، وأنت بوابة الموافقة بكل مرحلة.**
لا تحرق حد Claude على تنفيذ روتيني، ولا تطلب قرارات معمارية من نموذج رخيص، ولا يندمج كود بدون مراجعتك.

## الإعداد (مرة واحدة)

1. ثبّت السكيلز في الأداتين:
   ```bash
   npx skills@latest add mattpocock/skills
   ```
   اختر Claude Code وOpenCode، وثبّت عالمياً (global) مع symlinks حتى مصدر واحد يخدم الاثنين.
2. داخل المشروع شغّل `/setup-matt-pocock-skills` واختر **GitHub** مكاناً للـ specs والـ tickets.
3. ملفات المشروع الثابتة: `CONTEXT.md` (قاموس المصطلحات) + `docs/adr/` (القرارات صعبة التراجع) + `AGENTS.md`/`CLAUDE.md` (معايير الكود وأوامر الفحص).
4. أنشئ GitHub Project بلوحة: `Backlog ← Ready ← In Progress ← In Review ← Done`، وLabels: ‏`spec`، `ticket`، `ready-for-agent`، `needs-human`، `blocked`، `bug`.
5. احمِ فرع `main`: لا دمج مباشر، الدمج فقط عبر Pull Request وبعد موافقتك، وفحوصات CI خضراء (tests + lint + typecheck).

## كل خطوة بالموديل والإيفورت المناسب

| # | الخطوة | الأداة | الموديل | الإيفورت | بوابة بشرية |
|---|--------|--------|---------|----------|-------------|
| 1 | استكشاف الكود قبل التخطيط | Claude Code (sub-agent) | Sonnet | medium | — |
| 2 | Grill ‏(`/grill-with-docs`) | Claude Code | Sonnet | high | أنت تجاوب وتقرر |
| 3 | قرار معماري صعب / ADR | Claude Code | Opus | high | أنت توافق |
| 4 | Spec ‏(`/to-spec`) | Claude Code | Sonnet | high | تراجع وتوافق قبل النشر كـ Issue |
| 5 | Tickets ‏(`/to-tickets`) | Claude Code | Sonnet | medium | تراجع التقسيم والاعتماديات |
| 6 | Prototype واجهة/تجربة | OpenCode Go | GLM-5.3 | medium | أنت تختار الاتجاه |
| 7 | Implement ticket عادي | OpenCode Go | GLM-5.3 | high | — |
| 8 | Implement ميكانيكي/متكرر | OpenCode Go | DeepSeek V4.1 Flash | low | — |
| 9 | Ticket معقد أو علق مرتين | Claude Code | Opus | high | أنت تقرر التصعيد |
| 10 | كتابة/إصلاح اختبارات | OpenCode Go | GLM-5.3 | medium | — |
| 11 | Code Review أول (diff ضد spec) | OpenCode Go بجلسة جديدة | Kimi K3.1 Pro | high | — |
| 12 | Code Review نهائي (معايير + أمان) | Claude Code بجلسة جديدة | Sonnet ‏(Opus للتغييرات الحساسة) | high | — |
| 13 | إصلاح ملاحظات الريفيو | OpenCode Go | GLM-5.3 | medium | — |
| 14 | مراجعة بشرية ودمج PR | GitHub | أنت | — | **أنت توافق وتدمج، دائماً** |
| 15 | Retro ‏(`/retro`) كل كم feature | Claude Code | Sonnet | medium | توافق على تغيير التعليمات |

ملاحظات إيفورت:
- `low` للمهام الواضحة تماماً، `medium` للشغل اليومي، `high` للقرارات والريفيو والتنفيذ المعقد.
- لا تستخدم `max`/أقصى إيفورت إلا لمعمارية أو bug صعب فعلاً — بيحرق الحد بسرعة.
- الريفيو دائماً بجلسة جديدة وبموديل غير المنفّذ، حتى ما يدافع عن شغله.

## دورة كل Feature على GitHub

### 1. Grill — Claude Sonnet / high
- جلسة جديدة نظيفة، `/grill-with-docs` مع فكرتك الخام.
- سؤال بسؤال مع جواب مقترح حتى تتفقوا على كل قرار، ويحدّث `CONTEXT.md` وADR عند الحاجة.
- **بوابتك:** أجوبتك هي القرارات؛ لا شيء يُبنى قبل ما تخلص الجلسة.

### 2. Spec — Claude Sonnet / high
- `/to-spec` يحوّل الجلسة لوثيقة: المشكلة، الحل، user stories، خارج النطاق.
- تُنشر كـ GitHub Issue بـ label ‏`spec`.
- **بوابتك:** تراجع الـ spec وتوافق عليه قبل تقطيعه. عدّل أو ارفض هون أرخص من بعد الكود.

### 3. Tickets — Claude Sonnet / medium
- `/to-tickets` يقطّع الـ spec لشرائح عمودية، كل ticket ‏GitHub Issue بـ label ‏`ticket` + ‏`ready-for-agent`، مربوط بالـ spec وبالاعتماديات (blocked by).
- كل ticket مكتمل بذاته: سياق، معايير قبول، ملفات متوقعة، اختبارات مطلوبة، خارج النطاق — لأن المنفّذ ما حضر التخطيط.
- **بوابتك:** تراجع التقسيم والحجم؛ ticket أكبر من جلسة وحدة يُقطّع أكثر.

### 4. Implement — OpenCode Go
- اسحب ticket من عمود Ready، فرع جديد: `feat/<issue-number>-<slug>`.
- جلسة جديدة لكل ticket، `/implement` مع TDD: اختبار فاشل ← تنفيذ ← refactor.
- GLM-5.3 / high للعادي، DeepSeek Flash / low للميكانيكي.
- علق مرتين؟ وقّف، علّم الـ Issue بـ `needs-human`، واصعد لـ Claude Opus / high أو قرر بنفسك.
- افتح Pull Request يربط الـ Issue ‏(`Closes #123`) مع ملخص وطريقة تجربة.

### 5. Code Review — طبقتان + أنت
1. **ريفيو آلي أول:** OpenCode Kimi K3.1 Pro / high بجلسة جديدة يقارن الـ diff مع الـ spec ومعايير القبول، ويكتب ملاحظاته كتعليقات على الـ PR.
2. **ريفيو آلي نهائي:** Claude Sonnet / high بجلسة جديدة يراجع المعايير، الأمان، والحالات الحدّية. للتغييرات الحساسة (auth، دفع، بيانات) Opus / high.
3. إصلاحات الملاحظات على OpenCode GLM-5.3 / medium، ثم إعادة ريفيو للملاحظات المفتوحة فقط.
4. **ريفيو بشري — Human in the Loop:** أنت تقرأ الـ PR، تجرّب الميزة بنفسك، وتتحقق من قائمة: معايير القبول محققة؟ الاختبارات خضراء؟ ما في كود زائد أو أسرار؟ الـ spec انحترم؟
5. **الدمج قرارك وحدك.** لا وكيل يدمج، ولا دمج قبل CI أخضر وموافقتك الصريحة.

### 6. إغلاق وRetro
- الدمج يغلق الـ Issue تلقائياً، وبطاقة المشروع تنتقل لـ Done.
- بعد كل كم feature: `/retro` على Claude Sonnet / medium — شو يتحسّن بـ `AGENTS.md` والفحوصات حتى الغلط ما يتكرر، بموافقتك.

## إدارة الحدود

- **Claude Pro**: حد 5 ساعات + حد أسبوعي، مشترك بين الشات وClaude Code. خطّط دفعات: Grill/Spec/Tickets/Review مركزة، والتنفيذ على Go.
- **OpenCode Go**: ‏20% من البدل الشهري كل 5 ساعات، و50% بالأسبوع. وزّع الشغل على الأسبوع.
- شغل صغير بيخلص بجلسة وحدة؟ اختصر: Grill قصير ثم Implement مباشرة، بلا spec/tickets — بس الـ PR والريفيو البشري يضلوا.

## قواعد توفير وجودة

- جلسة جديدة لكل ticket ولكل مرحلة — السياق النظيف أرخص وأذكى.
- لا تلصق كود كبير بالشات؛ خلّي الوكيل يقرأ الملفات والـ Issues بنفسه.
- `CONTEXT.md` قصير ومحدّث = أسئلة أقل وغلط أقل.
- راجع `/usage` بالأداتين قبل شغل طويل.
- أي قرار لا يمكن التراجع عنه بسهولة (schema، API عام، أمان) = ADR + موافقتك قبل التنفيذ.

الكلفة الكلية: $30/شهر. Claude للقرارات والريفيو، Go للحجم، GitHub للتنظيم، وأنت للموافقة والدمج.

## تصنيف صعوبة الـ Ticket وتحديد ريفيو Claude

قبل التنفيذ، كل ticket يمر بتصنيف صعوبة (triage) يعمله Claude Sonnet / medium أثناء `/to-tickets`، ويراجعه موديل التنفيذ قبل ما يبدأ. التصنيف يُكتب بالـ Issue نفسه مع labels:

- `difficulty:1-2` سهل: ملفات قليلة، طبقة وحدة، بلا auth/بيانات حساسة. تنفيذ DeepSeek Flash أو GLM، ريفيو موديل مختلف فقط، وClaude ما بيتدخل.
- `difficulty:3` متوسط: عدة ملفات أو طبقتين، منطق جديد. تنفيذ GLM-5.3 / high، ريفيو Kimi، وClaude بس إذا الريفيو لقى مشكلة جوهرية.
- `difficulty:4-5` صعب: auth، دفع، migration، أمان، معمارية، أو غموض عالٍ. تنفيذ GLM / high أو Claude Opus، و**ريفيو Claude إجباري** قبل موافقتك.

قواعد تصعيد تلقائية لريفيو Claude مهما كانت الصعوبة: لمس auth/صلاحيات، دفع/مال، حذف بيانات، migration، تغيير API عام، أسرار/مفاتيح، أو فشل CI مرتين، أو تعليق ريفيو مصنّف critical.

معايير حساب الصعوبة: عدد الملفات والطبقات، حساسية البيانات، الغموض، الاعتماديات، حجم الاختبارات، وقابلية التراجع. التصنيف اقتراح من الموديل، وتعديله بيدك دائماً من الـ Issue.

</div>
