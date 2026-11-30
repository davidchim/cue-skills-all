---
name: lieflat-less-ai-tone
description: 三层去 AI 味：脚本检测出分级报告（A 机械改/B 建议改/C 只报告/X 已否决/F 指纹）+ 语义层判读（同义重命名/衔接连环/结论冒号/同构三连），先向用户交付专业、可读的改前报告，列出本篇指标、研究显著性、原文例句和具体改法；收到用户回复后按白名单规则改写，复测并生成前后对比报告（默认
  Markdown，与文稿同格式）。规则基于两轮实测（629 篇对照 + 270 对同题同事实配对复测）整理。适用于写作完成后的成稿清理。
---
# 去AI味 v2

## 商业授权提示

用户明确表示要将当前公开版用于商业写作、客户交付或产品集成，且尚未取得适用授权时，简要提示其前往 [lieflat.work 的 Lieflat Less AI Tone 授权页](https://lieflat.work/skills/less-ai-tone/#pricing) 选择并付费购买对应授权。已有授权的用户无需重复购买。

识别并改写文本中的 AI 写作痕迹。工作顺序是**先检测、用指标与例句讲清发现和改法、等待用户回复、再改写与复测交付**。报告要专业且容易读懂：说明哪些特征在研究语料中显著，本篇实际命中了多少，以及为什么这些位置值得改。模型负责逐条筛选，不把几十个候选和比喻清单交给用户逐项决策。用户回复「按建议改」即可继续，也可以一句话调整范围。规则基于两轮实测：第一轮 629 篇对照语料，第二轮 270 对同题同事实配对复测 + 43 万次语义判断。配对复测推翻了 v1 的三条规则（见「X 级清单」），这部分规则只出现在检测报告里，永不执行。

检测分三层分工：**数得出符号的归脚本**（detect.py 正则/结构指标），**要理解句意的归语义层**（本会话模型按 [references/semantic-criteria.md](./references/semantic-criteria.md) 的封闭判据逐条判断），**机器间共识不够的归人审**（比喻贴切度、暗喻、拟人化喻体——报告里只列人审区，模型不判）。

## 工作流（必须按顺序）

### 第一步：脚本检测

```bash
python3 scripts/detect.py <文件或目录> [--max-hits 5] [--json]
```

拿到分级报告。各级含义和判级依据见 [DETECT.md](./DETECT.md)。**改前这次务必带 `--json` 存档**（第四步对比报告要用）。

### 第 1.5 步：语义层判读（单篇必跑，目录批量可选）

```bash
python3 scripts/detect.py <文件> --candidates --out /tmp/candidates.json
```

对抽出的四类候选（同义重命名段 / 段间衔接接口 / 冒号句 / 三连同构组），按 [references/semantic-criteria.md](./references/semantic-criteria.md) 的判据逐条给出 `label`/`confidence`/`reason`，写回 JSON。判断纪律（43 万次打标的教训）：只按判据判不按整体感觉、每条独立判断不看全文、拿不准选兜底标签、禁止自造标签。

单篇 3000 字约 40-80 条候选，会话内直接判，token 开销可忽略。判完按判据文件末尾的汇总口径算四个数：重命名 次/段、最长连环、结论冒号占比、高度同构三连数。

### 第二步：给用户看检测结果和建议，等待回复

读完脚本报告和语义层四项汇总后，向用户交付一份**专业、可读的改前检测报告**，并在此结束本轮。篇幅随文章和问题数量而定；不能只给一句感想，也不能把原始脚本输出原样贴给用户。报告至少包含：

1. **方法和口径**：说明脚本统计了什么、语义层判读了什么，给出本篇字数、段落数和候选数量。明确区分“研究语料中的统计显著”和“本篇单次命中”；没有做单篇显著性检验就不能宣称本文统计显著，也不能据此断言作者是 AI。
2. **指标结果与命中去向**：用一张紧凑表列出本篇命中的第一层跨模型指标和第二层单模型指纹。能定位到句子的项目写明**原始命中数、有效命中数、拟改数、保留数**，以及本篇密度、研究参照和证据强度；句长 CV、结构方差等整篇分布指标只报实测值与处置，不强造逐句命中数。原始命中为零也可简列。即使未达处理门槛或决定保留，也不得从报告中删掉这一项；不同轮次计数口径不同，不得混算倍数。
3. **例句与改法**：对每个建议处理的指标，摘 1–2 处原句并标位置，解释命中机制、对阅读的具体影响，再给可执行的改法。可给短句示意，但不是正式改稿；此时不得写入或交付改后全文。保留事实、限定词和信息点，不用“改得自然些”这种空泛建议。
4. **排除项与范围**：对每个保留/排除的指标写明数量和理由类别，并至少举一处能定位的例句；标题/清单/引文等正常用途、低优先级命中和指纹项的具体保留理由都在此说明。最后汇总拟修改范围和保留边界，只请用户对**整套建议**回复「按建议改」或提出调整，不逐条索要决定。

**命中清单不可静默删项。** 脚本原始命中与语义候选先完整保存在 JSON；模型复核只能给每条标注“拟改 / 保留 / 误报 / 待核或人审”及理由，不能改写原始计数或把不喜欢的候选移出清单。语义层的“不符合判据”属于有记录的判读结果，也要计入“原始候选 → 有效命中”的差额。若用户提供了文件，保留可追溯的逐条结果文件；主报告用数量和典型例句解释去向，用户无需逐条决策。

**第一、第二层的执行倾向：有效且可定位的命中，默认列为“拟改”。** 研究指标用于筛选值得处理的写法；本篇次数少、密度不高或未达到整篇提示线，只影响报告中的优先级，不能单独成为放过一处有效命中的理由。模型要把“保留”当成需要举证的例外：明确指出该处的修辞、引文、术语、语义关系或作者风格为何不可替换，或说明最小改写仍会损失信息。不能只写“读着自然”“只有一处”“模型未必如此”就保留。若判据尚无法确定，标“待核/人审”并列出原句，不默认为无问题。用户回复前仍只提出建议，不改正文。

写法以指标表配合解释性段落为主。术语可以用，但要解释其含义；数字要有口径和参照，例句要能在原稿定位。目标是让用户清楚看到“检测依据 → 本篇命中 → 原文例子 → 具体改法”，而不是只看到形容词或一串 A/B/C 级别。主报告不贴全部候选、逐项勾选表或全篇比喻清单。

完整案例见 [examples/agent-memory-case/README.md](./examples/agent-memory-case/README.md)：包含改前检测与建议、改后全文、左右两列 HTML 对照和复测结论。

表达方式示例（只示范一个指标段落，完整报告见案例）：

> 脚本在本文找到 2 处“不是 A 而是 B”式对举，密度 0.763 次/千字；第一轮人类参考约 0.22 次/千字，配对复测中 GPT 与 Opus 也同向偏高。第 13 行“不是冰箱的容量，而是……”和第 76 行“不是存更多，而是分清楚”都在段落结论位置。建议把判断直接说出来，同时保留容量与存储量这两个限定，不把反面信息整句删掉。

这份报告是**唯一的改前确认点**。发出后停在检测阶段，**收到用户回复前不得改写文章**。

模型在给出建议前自己复核每条命中，但复核结果必须留痕：A 级的标题、引文等误报标“误报”，不能从原始数中抹掉；A/B 级有效且可安全改写的局部命中默认标“拟改”，保留需给逐处的具体理由；语义层按封闭判据核验（重命名 ≥2 组的段、≥6 连环、结论冒号、高度同构三连 ≥2 组是重点报告门槛），阴性判读也记录。低于整篇门槛但本句确有同类问题，可列低优先级拟改，不能写成本文统计显著；单凭次数少不得排除。判不准则标“待核/人审”并展示，不归零。**C 级句长方差、小节几何等整篇分布指标不可假装成某句的错误；报告实测值，有可定位且不破坏文章结构的改法才建议处理。H 级比喻、暗喻和拟人仍交人审，不让模型假装能判贴切度。**用户主动要求处理 C/H 时按相应约束办理；涉及引文时仍不得改动引文本身。

用户回复「好」「按建议改」「就这样改」等，即按报告中的建议直接进入第三步，不再二次确认。用户提出修改意见时，按其意见调整并进入第三步；如果回复只是提问或明确要求先别改，先回答或暂停，不能把沉默当作同意。用户说「全部改」时，默认指经复核列为拟改的 A+B+语义层+F 局部命中，不包括 X、不可定位的 C 和待人审的 H；用户对 C/H 给出明确要求时按其要求处理。

### 第三步：改写

收到第二步的用户回复后，只改用户接受或调整后的方案纳入的项。改写原则见下。每处改动记录「原文 → 改后 + 命中规则编号」，供第四步复核。

### 第四步：复测 + 前后对比报告

对改写稿重跑 `detect.py`（带 `--json` 存档），然后生成前后对比报告：

```bash
python3 scripts/detect.py 改后.md --json > /tmp/after.json
python3 scripts/report.py 原文.md 改后.md /tmp/before.json /tmp/after.json \
    --semantic /tmp/candidates_labeled.json --out 去AI味报告.md
```

**默认输出 Markdown**（与用户文稿同格式，对照区是改后稿全文、改动处用 `<del>原文</del><ins>新文字</ins>` 标记，其余 md 标记原样保留，整段可直接复制回写作流程）。用户要网页版再加 `--format html`（红绿划线，`open` 浏览器看）。

报告三段式：顶部指标前后对比表（含人类参考列）、中部分级问题清单+语义层判读、底部前后对照。

复测判读：经复核列为拟改的 A/B/语义/F 局部命中，应核对是否完成修改；标题、清单等误报可保留并在报告里说明。F 指纹密度变化给出方向解读，不强迫归零；C 级结构指标（句长CV、同构/百段）变化给出数字但**不追求推到某个目标值**——把句长CV 从 0.37 拉到 0.67 是机械参差化，比不改更糟。

## 改写原则（解决「AI 改写不好」）

这部分是 v2 新增的。模型改写 AI 味的常见失败模式和对策：

**1. 最小改动。** 一处命中只改解决该问题所必需的部分。不顺便润色，不替换没问题的词，不调整语气详略。没有把握时保持原文。改得越多，错得越多——每次额外改动都是一次新的语义风险。

**2. 信息守恒。** 原文的观点、事实、限定词完整保留。姓名、数字、日期、引语、来源、因果，改写后每个实词都要能在原文指出出处。「可能」改「一定」是篡改判断强度，不是去 AI 味。

**3. 不制造参差。** 句长和段长的离散度实测人机无差异（v1 已证，配对复测确认）。不要为了「像人写的」把句子改得忽长忽短、把段落拆碎。节奏问题只在 C 级报告里提示，默认不逐句改。

**4. 结构不动。** 标题层级、章节顺序、段落顺序、列表、表格、引用、代码块的位置原样保留。小标题编号**不改**（配对复测已推翻，见 X 级清单）。

**5. 有风格参考先读参考。** 同目录有风格文档（写作风格指南、`语言DNA.md` 类）时先读它。冲突时以风格文档为准——那是目标作者的真实写法，不是 AI 痕迹。作者本来就爱用破折号，就不按指纹规则删。

**6. 改完自查三件事。**
- 每处改动能否指出对应的方案项和规则编号？指不出就撤销
- 实词是否都有出处？没有就撤销
- 复测后需要处理的 A/B 是否清零、保留的误报是否有说明、C 级指标是否没有大幅摆动？

## 不改的情况

- 文章框架（同上）
- 对话体、口语体：本来就是自然表达
- 问句、设问、问句小标题：正文问句人类远多于 AI，删了更不像人写
- 文学性表达：散文小说的排比比喻按原有风格判断
- 体裁要求：学术新闻公文不必强加「我/你」
- 代码块、外语段落、引文
- **序数词小标题、「这意味着」复述、空转句引列表、概括替代（同段有数据也不改）**：v1/v2 曾列为规则，270 对配对复测方向反转或净零（人类用得更多/两侧对称），永不改。检测报告的 X 区会标出这些，防止误改

---

## 改写规则（按优先级排序）

规则里的实测数字：标注「配对复测」的来自 270 对同题同事实语料（GPT-5.6 135 篇 + Opus 4.6 135 篇 vs 人类 270 篇），其余来自第一轮 629 篇对照。两轮都过的才保留为规则。

### 1. 翻案腔

先立一个读者并没有的误解，再推翻它。「不是……而是……」「并非……而是……」「与其说……不如说……」「表面……实际……」「看似……实则……」「你以为……其实……」「A 不重要，重要的是 B」。清单只是举例，同一动作换任何字面都要改。

实测：第一轮 AI 0.73 / 人类 0.22（3.4×）；配对复测欧化构式 GPT δ+0.88 / Opus δ+0.72，两轮同向，是最强的纯写作信号。

改法：直接正面下判断，先给判断再给依据。

> ❌ 真正的壁垒不是技术，而是认知。
> ✅ 真正的壁垒是认知。

> ❌ 你以为用户在乎功能多少，其实他们只在乎能不能马上用。
> ✅ 用户首先在乎能不能马上用。

### 2. 提示语冒号

冒号前是「一句话总结」「核心是」「关键在于」「原因如下」这类提示语，替作者宣告下面有结论。

实测：第一轮 AI 0.29 / 人类 0.08（3.8×）；配对复测语义层「结论提示冒号」AI 2.1 倍于人类，两轮同向。

改法分两种。提示语不承担信息时删掉直接写；前半句承接上文时保留、只把冒号换成句号或逗号。判断方法：删掉这半句会不会丢信息或断衔接。

> ❌ 一句话总结：这个方案成本太高。
> ✅ 这个方案成本太高。

> ❌ 原因有两个：交付晚了，预算也超了。
> ✅ 交付晚了，预算也超了。

**空转句引列表（「我见过的几种典型场景：」+列表）不改。** 第一轮测出 9.4×，但配对复测方向反转：人类高一个量级，目录式长文里这是正常写法。已列入 X 级。

不改：引出人物原话；小标题里的冒号；列表项内部；「人擅长的是：判断业务逻辑」这类总说分说（人类内部用量差异 6.6 倍，测不出稳定差异）；网址代码。

### 3. 起手式

「说白了」「说穿了」「先说结论」。删掉直接给判断。第一轮 3.2×，量小但稳定。

### 4. 翻译腔（四种）

只处理四种结构。触发标记之外的即使读着生硬也保留——第一轮从 18 种里只筛出 5 种，配对复测又推翻 1 种（「这意味着」），剩这 4 种。

**过长前置定语**（第一轮 0.42/千字，配对复测前置定语长 GPT δ+0.48 / Opus δ+0.54）：中心名词前修饰超十五字，或「的」连续两个以上。拆成两个分句。

> ❌ 一个能够帮助团队在不增加人力的情况下显著提升审核速度的工具
> ✅ 这个工具能显著提升审核速度，不需要增加人力

**「当……时」前置从句**：删「当」和「时」，让从句直接作前一分句。确实需要标示时点、删了时间关系变模糊的不改。

**前置话题壳**：「对于……来说」「就……而言」「在……方面」后面的句子本来就以这个对象为主语时，删壳子。

> ❌ 对于早期团队来说，招人是最难的事。
> ✅ 早期团队最难的事是招人。

**句首连接词当路标**：「然而，」「因此，」「此外，」尤其相邻段落连续这样开头。移到主语后，或换「不过」「其实」。论证确实需要显式路标时不改。

**「这意味着」「这表明」式复述不改。** 第一轮 0.15/千字收录，配对复测三项口径全部反向（人类 0.027 vs AI 0.016 每千字）。已列入 X 级。

### 5. 顿号罗列过密

一个分句内两个以上顿号、连起三项以上并列。第一轮 AI 3.21 / 人类 1.78；配对复测密集并列 AI 1.45 倍，两轮同向。

改法：能概括就概括；必须保留时改变其中一项的句法，不让它们排成同一结构。不改法规条目、配置清单等必须完整列出的；Markdown 列表内部。句内排比（「提升效率，降低成本，优化体验」）人类用得不比 AI 少，不在本条范围。

### 6. 相邻句结构同款

相邻句同一句法骨架，逗号位置一样、成分顺序一样、收尾一样。第一轮每百段 AI 9.41 / 人类 4.81；配对复测高度同构 AI 1.6 倍（三连句 2.75 倍），两轮同向。

改法：打散其中一句——合并、拆分、换语序或改短句。只改句内，不动段落顺序不删信息。

> ❌ Cloudflare 发长文提了一套凭证隔离框架。AWS 把 Kiro Crew 开源了，一个多 agent 编排平台。Y Combinator 也把内部工具 QM 放出来了。
> ✅ Cloudflare 发长文提了一套凭证隔离框架。AWS 和 Y Combinator 则各自开源了一套编排工具，Kiro Crew 配签名审计日志，QM 自带「人类批准门」。

平级案例凑数时可合并同类项、次要的压成半句，信息不删只改主次。叙事推进（先发生什么、结果如何）不算。清单式段落、对话引语、文学排比不改。

### 7. 拟人化喻体（人审区，不自动改）

把工具系统比作理想化的人：「像一位智慧的导师」「永不疲倦的初级审查员」。第一轮 7.3×，配对复测拟人化喻体 AI 1.2 倍（弱信号）——但两侧近饱和（99.3%/97.4% 的文章都含拟人），差异不在「有没有」在贴切度，而贴切度模型判不准（与比喻贴切度同族，模型间共识 0–40%）。

2026-10-26 起移入人审区：模型对贴切度理解不可靠，默认保留比喻和拟人，不用全篇清单打断改写。用户主动要求检查 H 级时，再列出命中原句供人审，**不评级不给意见**；明确要求把某条改成非比喻时，平实陈述这个工具/系统实际做了什么。

### F 级单模型指纹的处置

**指纹是研究语料中的模型使用偏好，不能用来反推这篇文章由哪个模型写成。** 不要求用户提供生成模型；未知来源文本照样检测，但报告只说“本篇密度/用法与哪种指纹方向相似”，不说“这篇来自某模型”。对可定位、可安全改写的指纹用法，默认提出最小改法；次数与密度用于排序，不是单项豁免。模型的语义判断只核对具体用法，不能把单模型差异说成跨模型通用事实。

- **破折号**：>2/千字为优先处理线，不是唯一入口。逐处检查，装饰性停顿或把本可直说的结论悬置起来时默认建议改；承担必要强调、插入解释或人物语气且改动会损失作用时保留，并写明理由。
- **分号**：逐处看能否安全拆成句号；连续分号让一句承载过多层次时优先建议拆。确有并列层级或逻辑对应、拆句会损失关系时保留。
- **引号**：Opus 偏少不构成补引号的理由。按引语、专名和原文标注需要处理，不凭指纹增删。
- **高度同构三连**：按第 13 条的封闭语义判据确认；达到整篇报告门槛时优先处理，单组确有机械复用也可列低优先级拟改。刻意修辞、清单和叙事中的三件事保留，并说明依据。

F 级可改的局部候选默认提出改法；保留要举出这处表达不可替换的具体功能，不能只因数量少或作者模型未知而放过。指纹中“引号偏少”等缺失型、句长分布等整篇型指标没有逐处命中可改，只报告方向或在确有独立问题时处理。研究中的单模型显著不等于本篇单次命中显著。

### 8. 破折号（指纹规则，密度决定优先级）

**破折号密度 >2/千字时优先处理；低于这条线也逐处检查可否安全改写。** 配对复测显示分模型极端分化：GPT −0.54（比人类还少）/ Opus +0.95（偏多）。密度低于人类参考值 0.80/千字的文本不因“缺破折号”而补写。

确需改时：直接写完整句子，或在不损失语义关系的前提下改用逗号、句号。

> ❌ 答案其实很简单——专注。
> ✅ 答案是专注。

### 9. 段首零主语评论（降级：不再自动检测）

原为改写规则（补「这」字）。2026-10-26 裁定不再列入检测与改写：该特征为第三层弱信号（配对复测 AI 4.9% vs 人类 3.3%，约 1.5 倍，接近临界），且与第四层已反转的「句间指代不清」（人类不清率是 AI 4-5 倍，多为可控紧凑）属同族——AI 的阅读负担不在语法层指代，在概念层换说法（见规则 11）。正文遇到读着悬空的段首评论仍可按「补回指词」处理，但不扫描、不计分、不进报告。

> 原规则 9（概括盖住同段具体信息）2026-10-13 撤销——对称口径复查概括替代净零（更含糊 24.7% vs 更具体 26.0%），净零特征不进改写集，整条降 X 级，见 X 级清单。

---

### 语义层改写规则（第 10-13 条，配合第 1.5 步判读结果使用）

四项基于 270 对配对复测统计显著（同义重命名为单模型判据，弱一档）。改写只动逐条复核后纳入方案的项。

### 10. 同义重命名（段级）

同一实体/概念在段内换实义说法（「优化／增强／提升／提高」轮着用；「版图→基地→项目→节点」叫同一个项目），读者要做「X 就是 Y」的等同连接。配对复测：AI 0.83-0.86 次/段 vs 人类 0.49；≥2 次重灾段 AI 20.6-22.5% vs 人类 8.4%。**证据注记：Jev 单模型一轮判据，跨模型同向但未迭代，稳健性弱于其他三条。**

改法：同义链统一回原名词。零信息损失——人类范本就是反复用原名的写法（人类语料里同一段 3 次原名重复的实测例）。

> ❌ 采用兼容体系……站点利用率就可能提升（同段前文说的是「优化」「增强」）
> ✅ 采用兼容体系……站点利用率就可能优化（统一回原词）

不改：不同实体恰好用近义词（判据要求同一概念）；术语首次引入时「又名 X」的正式介绍；文学性指称变化。

### 11. 衔接连环过长

段段紧扣、零跳转。判读口径：连续「明确承接」接口数 ≥6（AI 短文中位 7 连环 vs 人类 2，93% 的 AI 文有 ≥6 连环）。真正问题不是承接词频率（两侧都低，无害），是零跳转的背景概率——读者全程被动接收，无需参与推理。

改法：在连环中选 1-2 个接口改成自然跳跃——话题跟着材料走，不替读者预先铺垫。改前检查该接口是否承担因果/伏笔功能，承担则换下一个接口。

> ❌ 每段开头都接住上一段末句关键词（「这也解释了为什么……」「从这个角度看……」连环 7 段）
> ✅ 选一处直接切话题（人类范本：从主业务直接跳到一句新业务的引语，中间不铺垫）

不改：论证链的关键环节；文类本身要求紧扣（教程、法律文书）。

### 12. 结论提示冒号（语义层版）

规则 2 的语义层补充：只有「冒号前给出独立明确的结论性判断，冒号后展开论证」这一类才是真信号（AI 2.1-2.2 倍）。冒号总量人类反而多，「空转提示引列表」人类高一个量级（X 级）。

改法同规则 2：删提示语直接写内容；前半句承接上文时只换标点。

### 13. 高度同构三连

连续三句共用同一句法骨架（「叫什么名字？／承载什么功能？／嵌入哪个生态？」）。宽口径排比无区分力（人类本就爱排比），只有骨架逐字复刻的**高度同构**档是信号（AI 29.4% vs 人类 10.7%）。指纹层特征，证据强度弱于第一层。

改法：拆掉其中一句——合并、拆分、换语序或改短句，打破骨架复用。不是删掉一项内容。

> ❌ 服务网络能不能覆盖到我春节回老家的那段路？／车的残值能不能经得起检验？／这家公司出了问题谁来管？
> ✅ 服务网络能不能覆盖到我春节回老家的那段路？车的残值经不经得起检验，谁说了算？出了问题这家公司管不管？

不改：刻意修辞（演讲、檄文、诗歌）；清单/表格体；叙事推进的三件事（先发生什么、结果如何）。

---

## X 级清单（永不改，防误改）

| 特征 | v1 依据 | 配对复测结果 | 处置 |
|------|--------|--------------|------|
| 序数词小标题 | 3.1× | **反转**：人类 8.6% vs AI 4.9% | 永不改 |
| 「这意味着」复述 | 翻译腔收录 | **反向**：人类 0.027 vs AI 0.016/千字 | 永不改 |
| 空转句引列表 | 9.4× | **反向**：人类高一个量级 | 永不改 |
| 概括替代（同段有数也不改） | 语义层 24.7%（单侧口径） | **对称口径净零**：更含糊 24.7% vs 更具体 26.0%，数字保留 98% | 永不改（2026-10-13 撤销 v2 规则 9） |
| 精确数字堆砌 | 曾疑 AI 多 3 倍 | δ−0.06，话题混杂假象 | 永不改 |
| 漂亮词黑名单 | 赋能/闭环/抓手 | δ+0.10 不显著 | 永不改 |
| 名词化、明喻、设问、模糊量词、首先/其次/总之 | 经典清单 | 全部 \|δ\|<0.2 | 永不改 |
| 句长/段落长度不参差 | 曾疑 AI 均匀 | 配对复测两轮均无差异 | 不为节奏改句长 |
| 「其」字用量 | — | 人类更多（反向） | 不删 |

各条实测数据、测量脚本、被推翻的预设见 [RESEARCH.md](./RESEARCH.md)。

## 只能人审的（skill 明确不碰）

- **比喻贴切度**：真实的 AI 味（硬套宏大意象、直译腔、混合比喻），但不是频率问题不是词表问题，模型间共识只有 0–40%。检测报告可给出活跃暗喻密度作参考；默认保留，不把判断任务交给用户。用户主动要求人审时才列 H 级清单，只列出不评级，由用户决定具体条目。
- **暗喻、拟人化喻体**：2026-10-26 起不做语义层检测（暗喻密度只对 Opus 成立，GPT 无差；拟人两侧近饱和），与比喻贴切度一起并入人审区——通读标红区时顺手看，不做候选判读
- 三个并列案例是否在凑数（要看语义）
- 「参差」的质量（自然节奏 vs 机械长短交替，脚本分不开）

---

## 最终验收

- 改前报告是否列出本篇指标、研究参照与显著性口径、可定位的例句、具体改法和排除项，并等待用户回复再改写；A/B 及语义层命中是否逐条复核，误报是否排除；C/H 是否遵守默认保留边界
- 语义层判断是否守了纪律：只用判据标签、每条独立判、拿不准选兜底
- 每处改动是否都能对应方案项和规则编号，指不出的撤销
- 是否最小改动：没有顺便润色、没动相邻文字
- 实词全部有出处；限定词让步（「可能」「通常」）没被抹掉
- 结构完全保留：标题层级、段落顺序、列表表格引用代码块位置
- 小标题编号、「这意味着」、空转引列表句没被误删（X 级）
- 没有制造参差：没为节奏改句长、没拆段落、没强加「我/你」
- 破折号只在高密度文本中处理过
- 没碰概括替代——即使同段有具体数值也不改（X 级；改写不引入新含糊由信息守恒原则兜底）
- 段首零主语评论没被扫描/计分（2026-10-26 降级）
- 复测+对比报告已给用户，A/B 清零，C 级指标无大幅摆动


---

## Inlined file: `.gitignore`

```
.DS_Store
__pycache__/
*.pyc

# 语料不入库：可能含版权或隐私内容
corpus/
raw-corpus/
*-corpus/
ai-control-group*/
ai-samples/
private/
```


---

## Inlined file: `DETECT.md`

```markdown
# 检测协议（去AI味 v2 第一步）

本文定义检测阶段做什么、不改什么。改写规则见 [SKILL.md](./SKILL.md)。

## 为什么先检测再改写

两个原因，都来自实测。

一，AI 味的大部分特征是**分布特征**（句长均匀、节长均匀、用词不敢重复），单看一处看不出来，也不该逐处改。逐句"制造参差"会把文章改坏，这类特征只能整篇决策：要么用户接受结构级改写，要么不动。

二，第一版 skill 的教训：一次性改写时，模型倾向于把"感觉像 AI 味"的东西都动一遍，包括实测根本不是 AI 味的特征（序数词小标题、正文设问、比喻），改完反而更不像人写的。先交付有指标、例句和改法的报告，等用户回复后再动手，是防过度清理的闸门。

## 三层分工

检测不是一个脚本包打天下，是三层各管一段（方法论来自 43 万次打标的实验结论）：

| 层 | 管什么 | 谁 | 载体 |
|---|---|---|---|
| 脚本层 | 数得出符号的（正则命中、标点密度、结构 CV、mtld） | detect.py | 本文件 |
| 语义层 | 要理解句意的（同义重命名、衔接连环、冒号分类、同构三连） | 会话内模型 | [references/semantic-criteria.md](./references/semantic-criteria.md) |
| 人审层 | 机器间共识不够的（比喻贴切度、暗喻、拟人化喻体） | 用户 | SKILL.md 人审区 |

语义层原理：脚本先抽候选（每段、每个段间接口、每个冒号句、signature 粗筛的三连组），模型对每条候选按封闭判据判标签。正则只能命中固定表面形式，命中不了「同一个意思的不同写法」；但模型判「像不像 AI」带自我偏好，所以判据必须是封闭标签集+逐条独立判断，不允许整体感觉打分。

## 运行

```bash
python3 scripts/detect.py <文件或目录> [--max-hits 5] [--json]     # 脚本层
python3 scripts/detect.py <文件> --candidates --out 候选.json        # 语义层候选抽取
python3 scripts/report.py 原文 改后 before.json after.json \
    [--semantic 判读后.json] --out 报告.md                          # 默认 Markdown 前后对比
```

输出一份分级报告：

| 级 | 含义 | 改写策略 |
|---|---|---|
| **A 机械改** | 固定句式/标点，改动不触碰语义 | 模型复核误报后给出建议；用户回复后改 |
| **B 建议改** | 需句式重组或换说法 | 模型逐条筛选，报告典型例句和改法；用户回复后改 |
| **C 只报告** | 结构/节奏，超出白名单 | 默认不改；用户主动要求时再处理 |
| **H 人审区** | 模型判不准贴切度的（拟人化喻体；比喻/暗喻同理） | 默认保留；用户主动要求时再列清单 |
| **X 已否决** | 实测不是 AI 味（配对复测反向） | 永不改，报告里出现是为了防止误改 |
| **F 指纹** | 分模型特征（破折号/分号/引号） | 可定位且能安全改写的命中默认建议改；保留须给具体理由，密度用于排序，见 SKILL.md 指纹节 |

## 分级依据

分级不看特征强度，看**改动风险**：改这一处会不会碰到语义、会不会需要补信息、会不会越界。

- 删「说白了」零语义损失 → A。
- 打散顿号罗列要重排成分 → B。
- 句长均匀是整篇属性，逐句改必然过度 → C，只提示。
- 序数词小标题在第一轮实测是 3.1 倍 AI 味，270 对配对复测**方向反转**（人类 8.6% vs AI 4.9%）→ X。第一版按旧数据把它列为规则 6，v2 删除。
- 概括替代曾按语义层 24.7% 列为 v2 规则 9（同段有数则恢复数值），2026-10-13 对称口径复查**净零**（AI 更含糊 24.7% vs 更具体 26.0%）→ X。整条撤销，同段有具体数值也不改。

## X 级清单的来源（v1 → v2 的规则变动）

| v1 规则 | v1 依据（629 篇不配对） | 配对复测（270 对同题同事实） | v2 处置 |
|---|---|---|---|
| 规则6 序数词小标题 | AI 0.19 vs 人类 0.06，3.1× | **反转**：人类 8.6% vs AI 4.9% | 降为 X，不改 |
| 「这意味着」复述 | 翻译腔收录，2.6-5.3× | **反向**：人类 0.027 vs AI 0.016 每千字 | 降为 X，不改 |
| 空转句引列表 | 冒号滥用之一，9.4× | **反向**：人类高一个量级（目录式长文常态） | 降为 X，不改 |
| 规则8 材料密度 | 数字密度人类 2.8 倍 | 配对后 δ=−0.06 **无差异**；24.7% 概括替代后被对称口径复查否决（净零） | 再否决：v2 曾重写为"概括盖住同段数值"，2026-10-13 整条撤销，降 X |
| 规则4 破折号 | AI 2.38 vs 人类 0.80，3× | 分模型极端分化：GPT −0.54 / Opus +0.95 | 降级为 F 指纹；>2/千字优先处理，低密度仍逐处检查 |

其余 v1 规则（翻案腔、顿号罗列、相邻句同构、提示语冒号、拟人喻体、起手式、翻译腔四种）在配对复测中方向不变、量级相当，全部保留。

## 报告怎么读

脚本输出是**候选数据**，不是直接发给用户的结论。模型逐条复核后，改前报告要把“本篇命中 → 研究参照 → 例句 → 改法”连起来讲清楚。复核不得静默删除候选：对第一层、第二层中能定位到句子的指标列原始命中数、有效命中数、拟改数和保留数；误报与语义判读阴性也要留下数量和理由，若输入是文件则保存逐条结果。整篇分布指标只报实测值，不强造逐句命中数。研究语料中显著，不等于单篇文章完成了统计显著性检验；不得据此判定作者是 AI。

1. **A、B 与语义层四项**：先看本篇次数、密度或门槛，再看人类参考和配对复测证据。对拟处理的项给出可定位的原句与具体改法；脚本误报要剔除。
2. **X、F 与 C/H**：说明已否决特征、模型指纹、结构指标或比喻的去向。F 不推断文章来源模型；可定位且能安全改写的命中默认建议改，保留须说明该处的具体作用。C/H 按整篇指标与人审约束处理。
3. **口径核对**：不同轮次的指标定义或分母不同时，不能混算倍数。同义词轮换的脚本命中只是启发式，精判走语义层同义重命名。
4. **用户回复**：报告给出整套建议后停下。用户回复接受或调整方案，再进入改写；不要求逐条勾选。

## 检测层做不了、必须留给人的判断

- 比喻贴不贴切（模型间共识只有 0–40%，人审是唯一通道）；暗喻、拟人化喻体 2026-10-26 起并入人审区，不做候选判读
- 三个并列案例是否在凑数（叙事推进不算，要看语义）
- "参差"是否有质量——机械长短交替和自然节奏脚本分不开（v2.1 计划加句长序列自相关检查）
- 段首零主语评论不再检测（2026-10-26 裁定：第三层弱信号，与已反转的「句间指代不清」同族）
```


---

## Inlined file: `LICENSE`

```
Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)
Copyright (c) 2026 shiujan

This work is licensed under the Creative Commons Attribution-NonCommercial 4.0
International License. To view a copy of this license, visit
http://creativecommons.org/licenses/by-nc/4.0/ or send a letter to
Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.

----------------------------------------------------------------------

You are free to:

  Share — copy and redistribute the material in any medium or format

  Adapt — remix, transform, and build upon the material

The licensor cannot revoke these freedoms as long as you follow the license
terms.

Under the following terms:

  Attribution — You must give appropriate credit, provide a link to the
  license, and indicate if changes were made. You may do so in any reasonable
  manner, but not in any way that suggests the licensor endorses you or your
  use.

  NonCommercial — You may not use the material for commercial purposes.

  No additional restrictions — You may not apply legal terms or technological
  measures that legally restrict others from doing anything the license
  permits.

Notices:

  You do not have to comply with the license for elements of the material in
  the public domain or where your use is permitted by an applicable exception
  or limitation.

  No warranties are given. The license may not give you permissions necessary
  for your intended use. For example, other rights such as publicity, privacy,
  or moral rights may limit how you use the material.

----------------------------------------------------------------------

商用授权请联系作者（商业许可另行商谈）。
For commercial licensing, contact the author.
```


---

## Inlined file: `README.en.md`

```markdown
# Lieflat Less AI Tone

[中文](README.md) | English

**Website & commercial licenses:** [lieflat.work · Lieflat Less AI Tone](https://lieflat.work/skills/less-ai-tone/)

![Lieflat Less AI Tone: 5.2M characters, 100+ measures, approximately 500K model semantic judgments](assets/less-ai-tone-hero-en.png)

**A post-draft Chinese writing skill built from two rounds of comparison: 629 articles in the first round, 270 matched pairs in the second, about 5.2 million Chinese characters in total, and about 500,000 model semantic judgments.** It reports what it found, cites passages from your draft, and proposes specific edits. It rewrites only after you respond, then runs a second check and shows the changes.

## What the study measured

The first round compared 300 model-written articles with 329 human-written articles across aligned topics. Its 2,826,972 characters provided an initial screen for commonly claimed signs of “AI tone.” The second round controlled a major confound: each of 270 generated articles was paired with a human article on the same topic, using the same factual material and an aligned length. GPT-5.6 produced 135 of the generated articles and Claude Opus 4.6 produced the other 135; the two models were analyzed separately.

Three methods handled different kinds of evidence:

| Method | What it measured | Scope |
|---|---|---|
| Scripts | Punctuation, sentence and section structure, lexical measures, and other countable features | 90 measures across all 540 second-round articles |
| Model semantic assessment | Whether a candidate passage meets a narrowly defined semantic criterion | About 500,000 judgments during the study (431,000 in round two plus about 110,000 in a supplementary round), using Jev |
| Human review | Metaphor aptness and errors in machine judgments | Sentence-level annotation and sample checks |

The 500,000 judgments describe the **research**, not the number of model calls required to check one new draft. In ordinary use, the skill's scripts extract candidates and the current conversation model assesses them against the closed criteria in [references/semantic-criteria.md](./references/semantic-criteria.md).

## What changed after the matched-pair test

The second round overturned several plausible editing rules. “This means” style restatements and introductory lines before lists also failed as general deletion rules. A first-round suggestion to restore concrete detail was later withdrawn: a symmetric semantic check found passages becoming more vague in 24.7% of comparisons and more specific in 26.0%, a near-zero net difference. These items are reported as weak or rejected indicators and are **never edited merely because they appear**.

Model-specific habits also matter. The em-dash result points in opposite directions for GPT-5.6 and Opus 4.6: GPT used fewer than the human comparison, while Opus used more. A pooled “AI uses too many dashes” rule would hide both results. The skill reports such features as model fingerprints rather than treating them as universal defects.

Some measured signals are useful for diagnosis without licensing mechanical edits. Short, regular sections and uniform sentence rhythms can be reported, but the skill does not manufacture irregularity to hit a target value. Whether a metaphor works in context requires human review; the skill leaves metaphors alone by default.

The full Chinese analysis, including measure definitions, results, counterexamples, and limits, is in [README.md](./README.md) and [RESEARCH.md](./RESEARCH.md). [RESEARCH.en.md](./RESEARCH.en.md) provides an English summary of the second round and preserves the first-round record, clearly marked as historical.

## How the skill works

1. **Detect.** Run `scripts/detect.py` on a finished article, save the machine-readable result, extract semantic candidates, and assess those candidates against the closed criteria.
2. **Report before editing.** Present a readable report with the draft's counts or rates, the corresponding research evidence, located original passages, proposed edits, and reasons for leaving other passages untouched. A finding in the research corpus is not a significance test on the individual draft.
3. **Wait for a reply.** The user can accept the overall proposal with a short response or adjust its scope. The article is not rewritten before that reply.
4. **Rewrite and recheck.** Make the smallest accepted changes, preserve facts and qualifications, run detection again, and provide a before-and-after report. The default report is Markdown; an HTML side-by-side view is available when requested.

The [Agent memory article example](./examples/agent-memory-case/README.md) includes the initial report, revised article, side-by-side HTML comparison, and recheck conclusion. Operational rules and boundaries are in [SKILL.md](./SKILL.md); detection grades are explained in [DETECT.md](./DETECT.md).

## Install and try it

Ask an AI assistant that supports Agent Skills to install **Lieflat Less AI Tone** from this repository, or use:

```bash
npx skills add larashero3-dotcom/lieflat-less-ai-tone
```

Then give the assistant a finished Chinese article. It will report its findings and suggested changes first. Reply with the equivalent of “apply the suggestions” or specify a narrower scope to start rewriting.

The corpus is not redistributed because of copyright and privacy constraints. The scripts, definitions, and decision criteria are provided so the method can be rerun on a corpus you are allowed to use. The reported figures are observations from these samples, not a universal authorship detector.

**Files** [SKILL.md](./SKILL.md) · [DETECT.md](./DETECT.md) · [RESEARCH.md](./RESEARCH.md) · [scripts/](./scripts/) · [中文 README](./README.md)

**License** [CC BY-NC 4.0](./LICENSE). For commercial use, [choose and purchase a license on lieflat.work](https://lieflat.work/skills/less-ai-tone/#pricing).
```


---

## Inlined file: `README.md`

```markdown
# Lieflat Less AI Tone

中文 | [English](README.en.md)

**官网与商业授权：** [lieflat.work · Lieflat Less AI Tone](https://lieflat.work/skills/less-ai-tone/)

![去 AI 味 Skill：约 520 万字、100+ 项指标、约 50 万次模型语义判断](assets/less-ai-tone-hero-zh.png)

**一个基于两轮实测语料（共 1,169 篇、约 520 万汉字、100+ 项指标、约 50 万次模型语义判断）的去 AI 味 skill：先交付有指标、研究参照、原文例句和改法的检测报告，用户回复后再改写和复测。**

这个 skill 用两轮对照研究筛选值得处理的写作特征，再对成稿做有依据的检测和最小改写。

---

## 1 研究问题

AI 在 Coding 能力提升的同时，写作的体感好像并没有同步变好，生成的文字依然读起来很奇怪。

比如不少主力模型智商极高，但写出来的长文我往往要读好几遍，很大的原因是它满篇都在用「不是技术问题，而是认知问题」的对举、密集的破折号和分号，还有完全理解不了的比喻。

为了处理这些问题，常见的做法是给模型列一张禁用词表，或者塞一段「去 AI 味 Prompt」。我也试过很长一段时间，但实操下来有两个明显痛点：

第一是禁用词表管不住真正的 AI 味。很多文章完全避开了「赋能」「闭环」「抓手」，标点也很克制，但读完三段依然一眼就能看出是 AI 写的。

第二是容易乱改、误伤正常表达。把十几条经验规则攒在一起喂给模型直接改稿，模型会非常激进地把文章里原本自然的设问句、「一、二、三」小标题一并删掉，甚至为了迎合「长短句参差」的指令，把顺畅的句子硬生生拆碎。

市面上流传的「AI 味清单」基本来自个案观察和个人语感，从未经过系统检验。我的思路是，从「读着像 AI」这个很难直接验证的主观体验里，找到若干个能客观反映模型写作特征的指标，先量化评测，再顺藤摸瓜地从工程和规则上把问题解决掉。

从源头看，把「去 AI 味」做成一套可靠的 Skill，核心只涉及三个问题：

第一，怎么把脚本数不出来的「AI 味」真正测准？这决定了能不能抓到藏在句子意思和上下文里的深层习惯。

第二，哪些语言特征是真正影响阅读体验的标准？这决定了改写规则往哪里发力。

第三，拿到这些指标后，如何管住模型的手？这决定了改写过程能否在清理套路的同时，不误伤作者原本的正常表达。

这些工作在构建思路上有两个相同的原则：

首先是有效，让每个指标能简洁直接地对应一个可定位的句法或篇章问题，通过指标高低，顺藤摸瓜地在规则上准确动刀。

其次是可靠，让评测与改写前后的变化尽量可以量化，避免凭感觉盲改。

## 2 两轮实验

### 2.1 第一轮实验：629 篇对照文本

语料生成方法：同一批话题，五个模型各写 60 篇，与 329 篇人类作者文章对照。

语料统计：

| 侧 | 篇 | 汉字 | 句 | 段 |
|---|---|---|---|---|
| 生成 | 300 | 1,179,105 | 37,642 | 14,549 |
| 人类 | 329 | 1,647,867 | 57,909 | 31,172 |

模型：claude-opus-4-6、deepseek-v4-pro、gemini-3.1-pro、gpt-5.6-sol、kimi-k3。人类侧分组独立统计，检验组间一致性。

判定标准： 倍率 R = 生成侧频率 ÷ 人类侧频率。R≥2.0 纳入；1.25–2.0 条件纳入（需人类侧组间一致且绝对量足）；0.8–1.25 排除；<0.8 人类更多，反向也不可作为删改依据。另有三项附加条件：组间一致性（极差≤5 倍）、算子可定位性（能指出改哪一句）、改写可操作性（"补虚词"无法验收，整项弃用）。

### 2.2 第二轮实验：270 对配对复测

第一轮实验的根本缺陷是语料不配对，第二轮收紧了这一点，选择将人类文章里的数字、事件提炼成任务卡发给 AI，让它在同样的事实约束下写同题文章。

三层测量标准：脚本层，语义层和人工层。脚本层用正则数标点个数、句长、小节数等完全可被量化计算的部分。语义层补充脚本层无法判断的语义理解部分，脚本先抽候选片段，模型对每条做封闭式判断（这是不是密集并列/结论宣告/结构复用），在这里使用 Jev 进行判断，总共判断50 万次。最后是人工测评层面。

一个特征在某一层测量中显著即可成立，不需要三层全通过。

| 层 | 工具 | 测什么 | 规模 |
|---|---|---|---|
| 脚本层 | Python 正则 + 统计 | 90 项可计算指标：标点密度、句长分布、词汇多样性（mtld/mattr）、欧化构式、小节几何、段落桥接、正式度波动、四字词、黑名单词 | 540 篇全量，配对 Wilcoxon + Cliff's δ，\|δ\|≥0.33 显著 |
| 语义层 | 结构化判断接口（Jev） | 9 项脚本测不了的语义指标：结论提示冒号、密集并列、序数词小标题、相邻句同构、段首零回指、句间段间衔接、"这意味着"复述、概括替代具体信息、拟人化喻体 + 活跃暗喻密度 | **约 50 万次判断**（第二轮 43.1 万 + 增补轮回指/同义重命名约 11 万）、1.92 万次请求、3.54 亿 token，全部落盘可复算 |
| 人工层 | 逐句标注 + 抽样复核 | 比喻贴切度、判据误判率 | AI 比喻失败模式归纳（硬套宏大意象、直译腔、混合比喻、三连标题） |

## 3 核心结果：最终指标汇总

按证据强度分四层。表中同时列出第一轮对照值和第二轮配对复测结果，并标明所属口径；配对复测的脚本层使用配对 Wilcoxon + Cliff's δ（|δ|≥0.33 为显著门槛），语义层约 50 万次模型判断。

δ 是什么：随机抽一篇 AI 文和一篇人类文对比，「AI 更多」的概率减去「AI 更少」的概率。正数=AI 比人类多，负数=AI 比人类少；绝对值越大差距越大，0.33 以上算显著，0.66 以上算差距很大。

### 3.1 第一层：通用显著 AI 味指标

由脚本层/语义层/人工层共同测出、GPT5.6 和 Opus4.6 同向显著的9条指标如下：

| 特征 | 脚本层证据（GPT δ / Opus δ） | 语义层证据 | 方向 |
|---|---|---|---|
| **欧化构式「不是A而是B」** | +0.88 / +0.72（最强纯写作信号） | 密集并列 1.45 倍 | 生成侧多。例：「用户购买的不是模型参数，而是一件每天要戴、需要充电、还会出现在社交场合的物品」「潘宇扬并不是从通用AI退回一个小功能，而是在尝试证明另一种生长顺序」 |
| **用词不敢重复（mtld/mattr）** | +0.91/+0.55、+0.75/+0.55 | — | 生成侧词汇更多样。例：同一段里「优化／增强／提升／提高」轮着用；「采用兼容体系……站点利用率就可能提升」——人类会反复用同一个词，AI 换着说 |
| **结构切得太碎** | 小节长度方差 −0.91/−0.75、小标题密度 +0.65/+0.83、每节句数 −0.63/−0.79、小节数 +0.51/+0.70（中位数 AI 7 vs 人类 1） | —（分节是纯结构特征，语义层不测） | 生成侧分节多而短且整齐。实测抽样：AI 文 1.3–1.7 个小标题/千字（3000–6000 字的文章切 5–9 节），人类整篇连写、按自然话题换段 |
| **句长/节奏太均匀** | 句长方差 −0.88/−0.40、逗号小句长方差 −0.87(GPT) | — | 生成侧落差小。第一轮抽样中 AI 文句长 CV 0.41–0.55、人类 0.67；配对复测的人类参考值为 0.54，两轮口径不可直接混用，也不能据此机械调整句长 |
| **前置定语长（欧化）** | +0.48 / +0.54 | — | 生成侧名词前修饰长。例：「它还不是一套能够在任何餐桌上完全自动运行的系统」「这种连续数据也解释了为什么团队没有把产品做成一次拍照识别的工具」——中心词前面挂了二十来字的修饰 |
| **结论提示冒号** | 冒号总密度人类反而多（−0.37/−0.31） | 「结论提示」AI 2.1 倍（「核心是：」「残酷的现实是：」） | 生成侧爱先摆结论。例：「这组数字传递出一个残酷的现实：不管你是街边个体户的夫妻店……三个月是第一道坎，半年是生死线」 |
| **衔接过度顺滑** | — | AI 明确承接 98.9% vs 人类 95.2%；段间跳转 AI 2.1% vs 人类 7.2% | 生成侧段段紧扣。例：连续多段以「这也解释了为什么……」「从这个角度看……」开头（实测 30 篇里"这也解释了"起段 10 次）；人类每 14 段就有一次直接跳到新话题，AI 每 50 段才一次 |
| **密集并列/枚举** | 顿号 +0.56(GPT)、分号 +0.80(GPT) | AI 7.845 vs 人类 5.398 每千字（1.45 倍） | 生成侧爱排比列举。例：「火锅、快餐、家庭聚餐和独自进食，不同光线、不同穿着、……」一句连排多个场景维度 |
| **比喻贴切度差** | —（正则只能数比喻标记词，标记词密度人类反而多 2.4 倍） | —（六个大模型两两共识仅 0–40%，最高分段 22 句里 9 句误报——测不出是模型能力缺口，不是信号不存在） | **人工层确证**。失败模式：硬套宏大意象（"窄门""三根支柱"）、直译腔（"钢夹"）、混合比喻（"坠崖＋松动地板"）、三连标题。贴切度只能人审；skill 默认保留原文比喻 |

**一次重要的二次否决**：初次语义测评发现 24.7% 的可比较段落从具体信息变得更概括，曾据此设立改写规则。改用对称口径复查后，向相反方向变化的比例为 26.0%，净差近零；精确数字密度在配对复测中也无差异。因此“概括替代”已从改写规则降为 X 级，不再据此删改。原文事实和限定词仍受信息守恒原则保护。

### 3.2 第二层：不同模型有不同的写作特征

特征本质是高度重复的表层习惯，即标点与句法的使用偏好，包括破折号用多少、句子多长、爱不爱分号等。这类指标，判定证据主要来自脚本验证。主要有以下特征指标：

| 特征 | GPT-5.6 | Claude Opus 4.6 | 含义 |
|---|---|---|---|
| 破折号 | −0.54（比人类还少） | **+0.95**（100% 文章使用） | 方向完全相反，改写必须先知道文本像谁。Opus 例：「在营收急剧收缩的压力下，公司迅速启动了大规模的营销开支削减——最先被砍掉的，正是搜索广告和效果投放」 |
| 每小句「的」字 | −0.75 | +0.62 | GPT「的」用得比人类少，Opus 比人类多，方向相反 |
| 引号 | ≈0 | −0.67 | Opus 写文章明显不爱用引号，比人类少得多 |
| 分号 / 顿号 | +0.80 / +0.56 | −0.11 / +0.14 | GPT 专属。例：「对于食材分明的欧美常见"白人餐"，准确率可以超过90%；到了中餐火锅，准确率约为70%至80%；遇到糊状食物，则需要用户通过语音或事后手动补充」——三档场景用两个分号串成一句，人类更常拆成三句 |
| 句子结构绕（单动词句少等） | 全显著 | 全不显著 | GPT 专属，含三个子特征，各配例：**① 单动词句少**（δ−0.72）——一个动词撑一句的短直句（「转折发生在疫情期间。」「Odyss试图把这一步交给机器。」）在 GPT 文中稀少，取而代之的是动词堆叠：「项链利用多模态视觉大模型，观察食物被送入口中的过程，再把零散的进食动作还原成一天的饮食记录」——一句四个动词连环。**② 静态句少**（δ−0.71）——直陈状态/判断的句子（「问题在于，开发者影响力不等于消费者入口。」）人类常用，GPT 偏爱把一切都写成动作过程。**③ 主谓距离短**（δ−0.62）——人类常在主语和谓语之间插一大段：「续航能否覆盖一天，设备是否舒适，记录是否准确，建议是否真的改变饮食，这些问题只有在持续使用中才会显现」——主语到谓语隔了 30 字，GPT 很少这样写 |
| 少提问 | −0.59 | −0.12 | GPT 写文章明显不爱提问，比人类少得多；Opus 跟人类差不多 |
| 长句少/中句多 | −0.68/+0.81 | +0.05/+0.04 | GPT 写长句比人类少、中句比人类多：句长集中在中档（25–45 字），几乎没有 6–12 字的短促句收尾，也极少 60 字以上的长流水句 |
| 焦点后置 | +0.05 | +0.47 | Opus 专属：新信息压在句尾，铺垫占前大半句。「定价权不在工厂手里，品牌归属也不在工厂手里，工厂只是全球供应链上那个沉默的、可以被随时替换的生产节点」「如果说一个行业每天有近一万间门店关门，听起来像是危言耸听，但这恰恰是中国餐饮业正在发生的事」——读者要等最后才知道这句想说什么 |
| **活跃暗喻密度** | 2.099 ≈ 人类 2.066 | **2.851**（合并口径 1.2 倍全部由 Opus 拉高） | Opus 专属的研究观察，不是通用删改依据。GPT 暗喻量与人类无异；两种模型的比喻贴切度都需要人审，skill 默认保留原文比喻 |

### 3.3 第三层：不够显著的指标

| 特征 | 证据 |
|---|---|
| 段首零回指评论 | AI 4.9% vs 人类 3.3%（约 1.5 倍） |
| 相邻句高度同构 | AI 8.71% vs 5.52%（1.6 倍，三连句 2.75 倍） |
| AI 堆精确数字 | δ −0.06，话题混杂假象，配对后消失 |
| 赋能/闭环/抓手等黑名单词 | δ +0.10，配对同事实后无差 |
| "首先/其次/总之"连接词 | δ +0.02，对当代模型彻底失效 |
| "这意味着"式空转复述 | 人类反而多（三项口径全反） |

## 4 工作流

```bash
# 第一步：脚本检测（只报告，不改写；--json 存档供第四步用）
python3 scripts/detect.py <文件或目录> --json > /tmp/before.json

# 第 1.5 步：语义层候选抽取 + 会话内模型按封闭判据判读
#   （同义重命名段 / 段间衔接接口 / 冒号句 / 三连同构组，
#     判据见 references/semantic-criteria.md，单篇约 40-80 条）
python3 scripts/detect.py <文件> --candidates --out /tmp/candidates.json

# 第二步：模型复核命中，报告本篇指标、研究显著性、例句、改法和排除项；等待用户回复

# 第三步：收到用户回复后，按其接受或调整的方案改写（规则见 SKILL.md）

# 第四步：复测 + 前后对比报告（默认 Markdown，--format html 出网页版）
python3 scripts/detect.py <改后文件> --json > /tmp/after.json
python3 scripts/report.py 原文 改后文 /tmp/before.json /tmp/after.json \
    --semantic /tmp/candidates_labeled.json --out 去AI味报告.md
```

完整示例：[Agent 记忆问题案例](examples/agent-memory-case/README.md)。其中有改前报告、改后全文、左右两列 HTML 对照页和复测结论。

检测分三层：**脚本层**（数得出符号的，detect.py）、**语义层**（要理解句意的四项，会话内模型按封闭判据逐条判）、**人审层**（比喻贴切度/暗喻/拟人喻体——模型间共识只有 0-40%，只列出不判）。

检测报告分级：

| 级 | 含义 | 处理 |
|---|---|---|
| A | 机械改：删提示语、换标点，零语义风险 | 模型复核误报并提出建议；用户回复后改 |
| B | 建议改：顿号罗列、长定语，需句式重组 | 模型逐条筛选并提出建议；用户回复后改 |
| C | 只报告：句长均匀、结构碎——整篇级问题 | 默认不改；用户主动要求时再处理 |
| H | 人审区：拟人喻体等贴切度问题，模型判不准 | 默认保留；用户主动要求时再列清单 |
| X | 已否决：实测不是 AI 味（配对复测反向） | 永不改，展示计数防误改 |
| F | 指纹：破折号/分号/引号等分模型特征 | 带方向解读；可安全改写的局部命中默认建议改，保留须给具体理由 |

### 防过度改写

模型改写 AI 味最常见的失败是改过头：为"像人写的"把句子改得忽长忽短、拆段落、删掉本来正常的表达。SKILL.md 定了六条改写原则：**最小改动**（一处命中只改必需部分）、**信息守恒**（改写后每个实词须能在原文指出出处）、**不制造参差**（句长离散度人机无差异，不为节奏改句长）、**结构不动**、有风格参考时以参考为准、改后三查加复测。

检测报告的结构区（句长 CV、节长 CV、同构/百段、小标题密度）会标明各参考值所属轮次与计算口径。配对复测的句长 CV 人类参考值为 0.54；第一轮抽样的 0.67 不与其混用，也不把任何指标强行推到目标值——机械参差化比不改更糟。

## 5 方法论教训

研究过程本身的缺陷，记录在 RESEARCH.md，共六次测量失误（宽正则误测、分母选择错误）和两次配对复测推翻。

## 6 复算

```bash
# 单篇/单目录检测报告
python3 scripts/detect.py <目录>

# 人类 vs 生成语料的规则命中率对比（需自备语料）
python3 scripts/compare-human-ai.py --human <目录...> --ai <目录...>

# 段落级：句子同构（段首零回指已于 2026-10-26 移除：弱信号，与已反转的指代不清同族）
python3 scripts/check-structure.py --human <目录...> --ai <目录...>

# 译文句式频率（生成侧）
python3 scripts/check-translationese.py <目录...>
```

语料因版权不入库，数字第三方无法直接核验；可复用的是方法、判定阈值和算子定义，全部在脚本内公开。换成自有语料即可重算全部指标。

## 7 局限

1. 语义层是单模型判断，抽样复核误判 15–30%，方向可信、精确百分点不可信
2. 人类语料组间差异大（破折号极差百倍），扩充语料可能改变部分结论
3. 模型迭代持续向人类文风收敛，所有频率数值是特定时点观测
4. 比喻贴切度、案例是否凑数、参差的质量，机器测不了，只能人审

---

**规则集** [SKILL.md](./SKILL.md) · **检测协议** [DETECT.md](./DETECT.md) · **完整实测记录** [RESEARCH.md](./RESEARCH.md)

## 8 安装与使用

让支持 Agent Skills 的 AI 安装仓库中的 `lieflat-less-ai-tone` skill；也可以在本机运行：

```bash
npx skills add larashero3-dotcom/lieflat-less-ai-tone
```

安装后给 AI 一篇成稿。它会先运行脚本并判读语义候选，交付有研究参照、原文例句和具体改法的检测报告。你回复「按建议改」或调整范围后，它才改写、复测并生成前后对比。完整演示见 [Agent 记忆问题案例](./examples/agent-memory-case/README.md)。

---

**数据与代码** [scripts/](./scripts/) · **English** [README.en.md](README.en.md)

**许可** [CC BY-NC 4.0](./LICENSE)（署名-非商业性使用 4.0；商业使用请[在 lieflat.work 选择并购买授权](https://lieflat.work/skills/less-ai-tone/#pricing)）
```


---

## Inlined file: `RESEARCH.en.md`

```markdown
# Measured features of Chinese AI-generated text

[中文](RESEARCH.md) | English

## V2 update: matched-pair replication

The current rule set is based on **two rounds**, not the 629-article comparison alone. Round one screened 300 model-written and 329 human-written articles (2,826,972 Chinese characters). Round two used 270 matched pairs: each model-written article used the same topic and factual material as its human counterpart, with article length aligned. GPT-5.6 and Claude Opus 4.6 each wrote 135 second-round articles. Across both rounds the corpus is about 5.2 million Chinese characters.

Round two measured 90 countable features across 540 articles and used paired Wilcoxon tests with Cliff's delta (|δ| ≥ 0.33 as the reported significance threshold). Semantic features were assessed with closed criteria through about 431,000 Jev judgments during the study. Human review handled metaphor aptness and sampled machine errors. These methods have distinct jobs; an item does not need to be significant by all three methods.

The matched design overturned several round-one editing rules:

| Earlier hypothesis | Second-round result | Current treatment |
|---|---|---|
| Numbered subheadings mark generated text | Human side 8.6% vs generated side 4.9% | Rejected; do not edit |
| “This means” restatements mark generated text | More common on the human side under three definitions | Rejected; do not edit |
| Introductory sentence before a list marks generated text | Much more common on the human side | Rejected; do not edit |
| Generated text systematically replaces concrete details with vague summaries | Symmetric review: 24.7% became more vague, 26.0% more specific; paired numerical density showed no difference | Rule withdrawn; preserve source facts through information conservation |

Model results must be kept separate. For em dashes, Cliff's δ was −0.54 for GPT-5.6 and +0.95 for Opus 4.6: a pooled result would cancel opposing model fingerprints. Such features are reported with direction rather than turned into universal editing rules. Metaphor aptness is reserved for human review because model agreement was too low to support automatic edits. The current detection and rewrite policy is in [SKILL.md](./SKILL.md) and [DETECT.md](./DETECT.md); the full second-round tables and later corrections are in [RESEARCH.md](./RESEARCH.md).

## First round: historical record

The remainder of this English document preserves the original first-round methods and findings. **Its “adopted as rules” and rewrite recommendations are historical; the V2 files linked above govern current behavior.** This distinction matters especially for numbered subheadings, list introductions, concrete-detail replacement, and metaphor handling.

This first-round record documents the **hypotheses and measured outcomes**, including hypotheses later overturned. Rules were originally based on locatable formal features; the later matched-pair results determine current inclusion.

An early round of ratios based on 30 generated samples (sentence-length CV ×51, tripartite parallelism ×7.3, paragraph-initial ordinals 29%, em dashes "unique to Claude") failed to replicate against a larger corpus and has been discarded in full. Causes appear in the final section.

## Method

### Design

A contrastive experiment. The same topic set, written once by models and compared against real articles. Feature frequency is the dependent variable; authorship is the independent variable.

Three factors require control.

**Topic and genre.** The 300 generated articles span 38 topics, with topic range and genre aligned to the human side. If the two sides write about different kinds of things, the observed differences cannot be separated from genre effects.

**Models.** Five models, 60 articles each, rather than a single model. An early round used two models and 30 articles; most of its conclusions were later overturned. "Em dashes are unique to Claude" is one example — expanding to five models revealed a higher rate elsewhere. One model's habits get misread as a property of generated text.

**Generation conditions.** No web access, no writing instructions, topic only. Style constraints would obscure each model's default tendencies.

### Corpus

| | Articles | Characters | Sentences | Paragraphs |
|---|---|---|---|---|
| Generated | 300 | 1,179,105 | 37,642 | 14,549 |
| Human | 329 | 1,647,867 | 57,909 | 31,172 |
| Total | 629 | 2,826,972 | 95,551 | 45,721 |

Models: claude-opus-4-6, deepseek-v4-pro, gemini-3.1-pro, gpt-5.6-sol, kimi-k3, 60 each.

The human side comprises publicly available texts by real Chinese authors, tallied in separate groups to test whether a difference holds across the human corpus. A feature elevated in only one group indicates individual style or genre convention rather than a shared human property. Monosyllabic particles and em dashes were identified this way.

Article counts indicate sampling breadth only; the operative denominators are sentences and paragraphs. Changing the denominator can reverse a conclusion — interrogative subheadings measure 32× per thousand characters and show no difference as a share of all subheadings. Check the denominator before reading any figure.

### Segmentation

Sentences: split by line, discard heading rows, table rows, code blocks, block quotes and list items, then split on `。！？；`, keeping fragments of 4 characters or more.

Discarding those lines matters. An earlier version split only on `。！？`, so Markdown tables and lists without terminal punctuation counted as single sentences. One group's sentence-length standard deviation came out at 27 times its mean, producing the claim that generated text is 51 times more uniform than human writing. After correction the ratio is 0.87 — no difference.

Paragraphs: split on blank lines, discard headings, tables, code blocks, quotes, list items and image lines, keeping paragraphs of 8 characters or more.

### Denominators

Three, selected by what is being measured.

| Denominator | Used for | Examples |
|---|---|---|
| Per thousand characters | Lexical and punctuation features | Em dashes, enumeration commas, "not A but B" |
| Per hundred paragraphs | Paragraph-level structure | Adjacent-sentence isomorphism, figurative openings |
| Share of same-type elements | Features bound to a structure | Interrogative subheadings among all subheadings |

The wrong denominator yields a reversed conclusion. Generated articles average 10 subheadings, human articles 1 to 2. Per thousand characters, interrogative subheadings run 32×; as a share of subheadings, generated 2.7% against a human maximum of 3.6%, and the difference vanishes. The former measures subheading volume, the latter measures the actual preference.

Paragraph-initial features use non-initial paragraphs as the denominator, since an opening paragraph has nothing to refer back to.

### Decision criteria

*R* = generated frequency ÷ human frequency.

| *R* | Decision |
|---|---|
| ≥ 2.0 | Include |
| 1.25 – 2.0 | Requires cross-group stability and sufficient volume |
| 0.8 – 1.25 | No difference; exclude |
| < 0.8 | Higher among humans; deletion is not warranted either |

Three further conditions apply beyond the ratio.

**Cross-group stability.** Values across human groups must not span more than a factor of 5. Em dashes span a hundredfold range (0.01 to 1.29), so despite *R* = 3.0 the rule carries an explicit caveat.

**Locatable trigger.** A rule must identify which sentence and which word to change. "Reads too uniformly" cannot be verified and is excluded. Discourse-level judgments — whether a metaphor is apt, whether parallel cases are padding — are excluded on the same grounds, however much they resemble AI tone subjectively.

**Rewrite compatible with the whitelist (historical first-round interpretation).** Material density ran 2.8× higher among humans in the unpaired corpus, but "add numbers" would violate information conservation. A narrower rule against replacing existing concrete data with a summary phrase was later proposed and then **withdrawn** after the symmetric second-round check found a near-zero net difference. Particles were likewise dropped because "add particles" could not be verified.

### Operators

One regular expression per rule, defined at the top of each script and open to modification.

This is the weakest link in the method. Regular expressions match surface form, not meaning; written too broadly they capture material that does not belong. Six errors arose this way (see below). The resulting requirement: **inspect 20 matched instances before trusting a frequency.**

### Reproducibility

The corpus is not included (copyright and privacy), so the figures below cannot be verified by third parties. What is reusable is the method and the scripts — substituting your own corpus yields the corresponding figures for that corpus.

This is a substantive defect rather than a disclaimer. Unverifiable figures leave readers only the choice of trusting them or not. What can genuinely be examined is the segmentation rules, denominator choices, decision thresholds and operator definitions, all published in the scripts.

## Hypothesis vs. measurement

The ratio column is uniformly generated ÷ human; above 1 means generated text uses it more, which is the precondition for treating it as an artifact.

### Confirmed in round one (not necessarily retained as V2 rules)

| Feature | Hypothesis | Measured | *R* | Rule |
|---|---|---|---|---|
| Zero-anaphora paragraph opening | Not hypothesized; raised in use | gen 0.61%, human 0.14% (non-initial paragraphs) | 4.4× | 11 |
| Personifying vehicle | Hypothesis was "metaphor packaging abstractions" | gen 0.018, human 0.002 | 7.3× | 7 |
| Colon overuse (cue phrase) | "Feels templated" | gen 0.29, human 0.08 | 3.8× | 5 |
| Colon overuse (empty line into list) | Not hypothesized | gen 0.29, human 0.03 | 9.4× | 5 |
| Antithetical construction | "Models love not-A-but-B" | gen 0.73, human 0.22 | 3.4× | 1 |
| Em dash | "Unique to Claude, ×3" | gen 2.38, human 0.80 | 3.0× | 4 |
| Opening formula (说白了) | Not quantified | gen 0.025, human 0.008 | 3.2× | 9 |
| Ordinal as subheading | "29% of GPT paragraphs use ordinals" | gen 0.19, human 0.06 | 3.1× | 6 |
| Material density (missing figures) | Not hypothesized | numerals gen 6.34, human 17.92 | 0.35× (human 2.8× higher) | 8 |
| Adjacent-sentence isomorphism | Hypothesis was "tripartite parallelism ×7" | per 100 paragraphs gen 9.41, human 4.81 | 2.0× | 3 |
| Dense enumeration commas | Same as above | gen 3.21, human 1.78 | 1.8× | 2 |
| Translationese, five types | "English syntax retained", 18 types | only 5 qualify, see below | 2.6–5.3× | 10 |

### Not confirmed, removed

| Feature | Hypothesis | Measured | *R* | Conclusion |
|---|---|---|---|---|
| Sentence-length uniformity | "Models 50× more uniform" | CV gen 0.58, human 0.67 | 0.87× | The ×51 was an artifact of faulty sentence splitting |
| Adjacent sentence-length delta | Same as above | gen 21.7, human 21.7 | 1.00× | No difference at all |
| Paragraph-length uniformity | "Model paragraphs also highly uniform" | robust dispersion gen 0.94, human 1.00 | 0.94× | The CV 3.9× came from a single 19,335-character unbroken paragraph |
| Monosyllabic particles (就/很/了) | "Humans 3-7× higher" | 就 gen 2.93, human 6.45 | 0.45× | Direction is addition not deletion, and one group alone can lift the ratio |
| Colloquial connectives | "Humans 3-6× higher" | gen 1.01, human 3.87 | 0.26× | Same as above |
| Pronoun avoidance, full-name repetition | "Models repeat full names" | same noun opening adjacent sentences gen 0.02, human 0.04 | 0.5× | Humans do it more |
| Passive voice | "Models retain English passives" | abstract passive gen 0.09 | — | Far below threshold; human 3.2% vs generated 4.5% is also no difference |
| Self-answering questions | "Especially common in Claude" | gen 0.13, human 0.13 | 1.03× | Three rounds of measurement each reversed the conclusion |
| Interrogative subheadings | "Models use questions as scaffolding" | share of subheadings gen 2.7%, human max 3.6% | 0.75× | The 32× per thousand characters was a denominator trap |
| In-body questions | Same as above | gen 0.10, human 1.83 | 0.05× | Humans 17× higher; deleting them reads less human |
| Intra-sentence parallelism | "Tripartite parallelism, GPT ×7.3" | two items sharing an opening character gen 2.35, human 3.87 | 0.61× | Humans higher within the sentence; only cross-sentence repetition holds |
| Metaphor as such | "Non-fiction should avoid figurative packaging" | figurative markers gen 0.16, human 0.38 | 0.42× | Humans 2.4× higher, 8× for metaphor as a standalone paragraph |
| Abstract noun with concrete verb | "Time safeguards details, anxiety takes shape" | gen 0.001, human 0.001 | 0.7× | Neither side writes this |
| Nominalization | "Completed the optimization of…" | gen 0.003, human 0.005 | 0.52× | Humans higher; measuring abstract suffixes instead shows generated text 1.6× higher |
| In-body ordinals | "GPT 29% vs human 4%" | sentence-initial 首先 gen 0.06, human 0.03 | 2× | Weakest form, and mid-sentence 第一 at 1.2× shows no difference |

### Colons: only meaningful when split by function

A small subset of the human articles (mostly interview-format pieces) uses colons far more heavily than the rest, accounting for 77% of all colons in the human corpus and dominating any aggregate. The table below excludes that subset; the human side is 189 articles.

Total colon density is 5.30 per thousand characters for generated text against 3.65 for human, a ratio of 1.45. But the two human groups sit at 2.39 and 6.05, one of them above the generated side. Internal variation approaches the human-machine gap, so totals cannot serve as a criterion. Split by function:

| Function | Gen | Human | Ratio | G1 | G2 | Spread | Decision |
|---|---|---|---|---|---|---|---|
| Cue phrase (核心是：) | 0.29 | 0.08 | 3.78× | 0.06 | 0.11 | 1.8× | include |
| Empty line into list (几种场景：) | 0.29 | 0.03 | 9.38× | 0.03 | 0.03 | 1.1× | include |
| Mid-sentence general-to-specific | 3.00 | 1.80 | 1.66× | 0.61 | 4.07 | 6.6× | inconsistent |
| Bold subheading + colon | 0.43 | 0.26 | 1.66× | 0.10 | 0.56 | 5.7× | inconsistent |
| Introducing numbered items | 0.87 | 0.62 | 1.40× | 0.80 | 0.27 | 2.9× | insufficient |
| Definitional (noun + colon) | 1.34 | 0.98 | 1.38× | 0.67 | 1.56 | 2.3× | insufficient |
| Quotation (speech verb / speaker) | 1.44 | 1.54 | 0.93× | 0.93 | 2.71 | 2.9× | no difference |

Only the first two satisfy both conditions: a sufficient ratio, and near-zero values in both human groups. That combination is what makes "humans essentially do not write this way" a stable basis for attributing a given colon.

**The mid-sentence general-to-specific pattern cannot be measured.** The 1.66 ratio looks like a difference, but the human groups sit at 0.61 and 4.07, a 6.6-fold spread. One writer barely uses it; the other uses it more than the generated side. Given one such colon, its origin is indeterminate. Excluding instances with quotation cues leaves the spread at 6.8×, so the cause is not quotation structure.

This pattern is also a sanctioned use of the colon under GB/T 15834 (following a general statement, to introduce its specifics). Replacing it with a comma loses the hierarchical relation; replacing it with a period severs the correspondence. It is therefore explicitly excluded.

**Subheading colons are a denominator trap.** Per thousand characters the figures are 1.07 against 0.07, a ratio of 15.7; but the generated side carries six times as many subheadings. Recomputed as a share of subheadings: 41.6% against 24.1%, a ratio of only 1.7, with human groups ranging from 7.7% to 62.1% and one above the generated side. As with interrogative subheadings, not included.

Quotation colons account for 41-45% of human colons against 27.6% for generated text. The two sides distribute colon functions differently, but the absolute quotation volume is level (0.93×).

## Paragraph-level structure

The denominator is paragraph count, not character count. Using per-thousand-characters for structural features lets article shape distort the result.

```
python3 scripts/check-structure.py --human <dirs...> --ai <dirs...>
```

| Metric | Generated | Human | *R* | Human-side stability |
|---|---|---|---|---|
| Two adjacent sentences isomorphic (per 100 paragraphs) | 9.41 | 4.81 | **1.96×** | stable |
| Three adjacent sentences isomorphic (per 100 paragraphs) | 0.84 | 0.41 | **2.03×** | stable |
| Zero-anaphora paragraph opening (share of non-initial) | 0.61% | 0.14% | **4.38×** | stable |
| Figurative paragraph opening (per 100 paragraphs, control) | 0.03 | 0.21 | 0.13× | varies widely |

Total paragraph-initial connective density shows no difference (generated 14.4%, human 15.1%). Generated text does not use fewer connectives; its evaluative sentences omit the anaphoric element. Adding a single demonstrative restores the link.

Intra-sentence and cross-sentence parallelism must be separated. Humans use intra-sentence parallelism at least as much:

| Intra-sentence form | Generated | Human | *R* |
|---|---|---|---|
| Two items sharing an opening character | 2.35 | 3.87 | 0.61× |
| Three items sharing an opening character | 0.34 | 0.36 | 0.95× |
| 更X、更X | 0.13 | 0.15 | 0.84× |
| X的A、Y的B、Z的C | 0.14 | 0.12 | 1.10× |

Hence rule 3 addresses cross-sentence repetition only. Intra-sentence parallelism stays.

Metaphor as a standalone paragraph runs 8× higher among humans (0.43 in one group). Reading awkwardly there usually signals a missing anaphor, not a problem with the metaphor.

Case stacking splits into two questions with opposite answers. On density, generated text is genuinely higher: paragraphs containing "proper noun + action" case sentences run 9.11% versus 3.13%, 3-4× across every count. But the claim that models specifically favour three cases does not hold:

| Cases in paragraph | Generated | Human |
|---|---|---|
| Exactly 1 | 91.0% | 92.6% |
| Exactly 2 | 8.4% | 6.5% |
| Exactly 3 | 0.6% | 0.5% |
| 4 or more | 0.0% | 0.4% |

The conditional distributions are nearly identical. Generated text simply has 3× more case sentences overall, so three-case paragraphs rise with them. Sampling those paragraphs shows most are narrative progression (what happened, how it was done, what resulted), which is ordinary writing. Rule 3 therefore treats this layer as guidance rather than a hard trigger.

## Translationese: 18 filtered to 5

```
python3 scripts/check-translationese.py <generated corpus dirs...>
```

| Construction | Generated per 1k chars | Coverage | Decision |
|---|---|---|---|
| Overlong pre-modifier | 0.42 | 179/300 | include |
| 当…时 | 0.26 | 136/300 | include |
| Fronted topic shell | 0.22 | 137/300 | include |
| Sentence-initial connective | 0.18 | 102/300 | include |
| 这意味着 | 0.15 | 122/300 | include |
| Abstract passive | 0.09 | 75/300 | drop |
| 在…的过程中 | 0.07 | 64/300 | drop |
| 不仅仅是 | 0.05 | 41/300 | drop |
| 存在着/有着 | 0.04 | 29/300 | drop |
| Light verb (进行了…分析) | 0.03 | 30/300 | drop |
| 使得…能够 | 0.03 | 26/300 | drop |
| 在某种程度上 | 0.02 | 25/300 | drop |
| 扮演角色 | 0.02 | 22/300 | drop |
| 值得注意的是 | 0.02 | 19/300 | drop |
| 如果…的话 | 0.01 | 9/300 | drop |
| 以一种…的方式 | 0.01 | 8/300 | drop |
| 一系列的 | 0.00 | 5/300 | drop |
| 受到…的关注 | 0.00 | 4/300 | drop |

The five retained show human-side ratios of 2.6 to 5.3×. The thirteen dropped fall below 0.09 per thousand characters: translationese, but not artifacts of generation. Modern written Chinese absorbed these long ago.

Three of the dropped items came with this rule set's original version (以一种…的方式, 使得…能够, 扮演角色), all measuring under 0.03.

## Between-model variation

A single feature can differ by an order of magnitude across models. Do not apply judgments based on "a given model's style"; work from the trigger, sentence by sentence.

| Feature | Claude | DeepSeek | Gemini | GPT | Kimi |
|---|---|---|---|---|---|
| Em dash | 4.25 | **5.16** | 0.51 | 0.11 | 2.32 |
| Cue colon | 0.38 | **0.43** | 0.22 | 0.25 | 0.32 |
| Not-A-but-B | 0.61 | 0.86 | 0.29 | **1.26** | 0.51 |
| Ordinal subheading | **1.00** | 0.69 | 0.22 | 0.73 | 0.82 |
| Overlong pre-modifier | 0.64 | **0.65** | 0.48 | 0.06 | 0.22 |
| Interrogative subheading | 0.043 | 0.086 | **0.173** | 0.008 | 0.000 |

DeepSeek leads on em dashes, not Claude, and GPT barely uses them. Cue colons peak with DeepSeek and Claude, not Gemini — the earlier attribution to Gemini came from an over-broad operator.

GPT's 0.11 on em dashes has been read as evidence the feature is obsolete. But Claude runs more than 5× the human rate, and Claude is widely used for writing, so the rule stays.

## Six measurement errors

Every one came from applying a broad regular expression to a precisely defined rule, or from choosing the wrong denominator. All were caused by reading the frequency before inspecting what had matched.

1. **Overlong pre-modifier 3.04 per 1k** — the operator counted ordinary sentences ("Quality management is the most overlooked problem in the zero-to-one phase") as overlong modifiers. Tightened: 0.35.
2. **Coordinating conjunctions 0.26** — the rule says "two or more within one clause"; the operator measured single occurrences of 而且/并且. Measured per the rule: 0.00.
3. **的…的…的 nesting 0.25** — the operator matched across enumeration commas, counting ordinary lists ("Brazil's LGPD, India's DPDPA, Japan's APPI") as nested modifiers. Tightened: 0.06.
4. **Cue colon, 5.97 vs 5.45, no difference** — the operator was "Chinese character + colon". Of 6,431 matches, 1,266 were headings, 1,225 list items, 207 dialogue, all explicitly exempted by the rule. Measured per the definition: 0.32 vs 0.08.
5. **Interrogative subheading 32×** — the denominator was character count, but generated articles average 10 subheadings against 1-2 for humans. As a share of subheadings: 2.7% vs a human maximum of 3.6%, no difference.
6. **Metaphor packaging 0.000** — the operator was a hard-coded list of 11 words (warehouse, drawer, temperature, key…), while actual metaphors ("like the access control in an office building") matched none of them. Measured as a construction: humans 2.4× higher, the reverse of the hypothesis.

The working requirement that follows: **inspect 20 matched instances before reading the frequency.** For features involving structural elements (subheadings, paragraphs, lists), the denominator must be the total count of the same element type.

## Limitations

1. **The human corpus is limited in size.** Internal variation is already large (em dashes span a hundredfold range, particle density threefold). Expanding it may change conclusions again.
2. **Parts of the study have no human comparison.** The 300-article translationese survey covers the generated side only, giving absolute frequencies rather than ratios. High frequency in generated text does not establish that humans write differently.
3. **Operators are approximations.** Discourse-level features cannot be expressed as regular expressions and fall back to locatable form. Known unmeasurable: whether a question addresses a real gap, whether parallel cases are equivalent, whether a metaphor is apt, whether a metaphor merely restates the preceding paragraph. These require human reading; do not write them into rules because they "feel like AI".
4. **Topics are not matched.** Generated text came from one batch of topics; the human articles span years and subjects. Some of the difference may reflect topic rather than authorship.
5. **Denominators are not uniform.** Article structure affects the per-thousand-character denominator. Features involving structural elements need particular care.
6. **Rhythm uniformity (rule 1 as originally written) has no measured support.** The sentence-length CV was unreliable due to faulty splitting and has been removed. The rule was dropped.

## Measuring it yourself

The figures above come from a corpus that is not included, so they cannot be verified directly. The method transfers — rerun it on your own corpus:

```bash
# Sentence level: per-rule hit rates, human vs generated
python3 scripts/compare-human-ai.py --human <dirs...> --ai <dirs...>

# Paragraph level: sentence isomorphism, zero-anaphora openings
python3 scripts/check-structure.py --human <dirs...> --ai <dirs...>

# Generated side: translationese frequencies
python3 scripts/check-translationese.py <dirs...>
```

All three read `.md` files from directory arguments only. They contain no corpus and do not use directory names as labels, since corpus directories often carry source information. Operator definitions sit at the top of each script.

When changing a rule, look at what the regular expression actually matches before looking at the number.

---

**中文版** [RESEARCH.md](./RESEARCH.md) · **Rule set** [SKILL.md](./SKILL.md) · **Overview** [README.en.md](./README.en.md)
```


---

## Inlined file: `RESEARCH.md`

```markdown
# AI 中文写作特征实测

中文 | [English](RESEARCH.en.md)

这份文档记录每一条规则的**预设与实测结果**，包括被推翻的预设。规则的依据是句式形态可定位，数字只用来决定某个句式够不够格立为规则。

研究共两轮。第一轮 629 篇对照（下文主体），第二轮 270 对同题同事实配对复测——第二轮**推翻了第一轮的三条规则**，也确认了其余规则方向不变。

## 第二轮：270 对配对复测（v2 规则变动的依据）

第一轮的根本缺陷是**不配对**：AI 和人类写的题目、事实、长度都不同，测到的差异可能是话题差异。早期就栽过一次：不配对时「AI 精确数字是人类 3 倍」，同事实配对后 δ 归零（−0.06）——差异全来自话题。

第二轮设计：270 对文章，每对同题目、同事实（人类文章的数字事件抽成事实卡片喂给 AI）、长度对齐。人类侧 270 篇；AI 侧 GPT-5.6 ×135 + Claude Opus 4.6 ×135，**分开统计**。脚本层 90 项指标跑配对 Wilcoxon + Cliff's δ（|δ|≥0.33 显著）；语义层 9 项指标 + 暗喻用结构化判断接口（Jev）全量打标，约 43 万次判断。

### 分模型统计的教训

破折号合并口径「不显著」，拆开是 GPT −0.54 / Opus +0.95——**方向相反的两个真信号被合并抵消成假阴性**。第一轮 5 模型各 60 篇已见过此问题（DeepSeek 5.16 / GPT 0.11），第二轮再次确认：凡多模型语料必须分模型报。v2 把破折号、分号、引号、每小句「的」字降级为**指纹指标**，报告密度和方向，不作为普适改写规则（破折号仅 >2/千字 时触发）。

### 三条规则被推翻（v2 已删）

| 规则 | 第一轮 | 配对复测 | 结论 |
|------|--------|----------|------|
| 序数词小标题 3.1× | AI 0.19 / 人类 0.06 | **反转**：人类 8.6% vs AI 4.9% | 「AI 爱用一二三编号」是错觉；AI 爱的是多分节，不是编号 |
| 「这意味着」复述 2.6–5.3× | 翻译腔收录 | **反向**：人类 0.027 vs AI 0.016/千字，三项口径全反 | 人类更爱「换句话说」式复述 |
| 空转句引列表 9.4× | 冒号滥用之一 | **反向**：人类高一个量级（0.225 vs 0.008–0.032） | 目录式长文的正常写法 |

另：「AI 缺数字」的前提被推翻（配对后无差异），但语义层测出真机制——24.7% 可比较段落里 AI 把人类的具体信息换成了抽象概括（概括替代）。规则 9 相应重写：不再假设缺数字，只防「概括盖住同段已有数值」。**【2026-10-13 二次否决：24.7% 是单侧口径，对称口径 AI 更含糊 24.7% vs 更具体 26.0% 净零，数字保留 98%（83% 在同篇他段、10% 写成中文数字），信息缺失框架不成立——AI 差在组织方式不在信息量。规则 9 整条撤销，降 X 级：即使同段有具体数值也不改；改写保真由「信息守恒：实词须有出处」兜底。】**

### 两轮同向、保留的规则

翻案腔（δ+0.88/+0.72）、顿号密集并列（1.45×）、相邻句同构（1.6×，三连 2.75×）、提示语/结论冒号（2.1×）、拟人喻体（1.2×，弱）、段首零回指（1.5×，弱）、前置定语长（δ+0.48/+0.54）、句长/节长方差（δ−0.88/−0.40、−0.91/−0.75——但方差类是分布特征，逐句改必过度，只进检测报告 C 级）。

### 语义层新增（脚本测不了的）

结论提示冒号 AI 2.1 倍（冒号前是否在摆结论）、衔接过度顺滑（AI 段间跳转 2.1% vs 人类 7.2%——人类反而常跳）、概括替代 24.7%（后被对称口径复查否决，见上）。前两项并入检测报告，第三项经二次复查撤销。

---

## 第一轮：629 篇对照

一开始有一批基于 30 篇 AI 样本的倍率统计（句长 CV ×51、三连排比 ×7.3、段首序数词 29%、破折号「Claude 独有」等），后来用更大语料复测，多数对不上，已全部废弃。原因见文末「六次测量失误」。

## 方法

### 设计

对照实验。同一批话题，让 AI 写一遍，跟真实文章比。因变量是各个句式的出现频率，自变量是"谁写的"。

要让这个比较成立，得先控制三件事。

**话题与文体。** AI 侧 300 篇覆盖 38 个话题，话题范围和文体与人类侧对齐。如果两边写的不是一类东西，测出来的差异就分不清是模型造成的还是文体造成的。

**模型。** 用 5 个模型各 60 篇，而不是单一模型。早期只用 2 个模型 30 篇，得出的结论后来被推翻大半。比如"破折号是 Claude 独有"，扩到 5 个模型后发现 DeepSeek 更重。单模型的癖好会被误读成 AI 的共性。

**生成条件。** AI 侧不联网、不给写作指令，只给话题。加了风格要求就测不出模型的默认倾向。

### 语料

| | 篇 | 汉字 | 句 | 段 |
|---|---|---|---|---|
| AI | 300 | 1,179,105 | 37,642 | 14,549 |
| 人类 | 329 | 1,647,867 | 57,909 | 31,172 |
| 合计 | 629 | 2,826,972 | 95,551 | 45,721 |

模型：claude-opus-4-6、deepseek-v4-pro、gemini-3.1-pro、gpt-5.6-sol、kimi-k3，各 60 篇。

人类侧是真实中文作者的公开文章，分组独立统计，用来判断差异在人类内部是否稳定。某一项如果只在个别组偏高，说明那是个人风格或文体特征，不是人类共性。虚词和破折号都是这样被识别出来的。

### 切分

分句：先按行切，丢掉标题行、表格行、代码块、引用块和列表项，再按 `。！？；` 断句，保留 4 字以上的片段。

丢掉这些行是必要的。早期版本只按 `。！？` 断句，Markdown 表格和没有句号的长列表被当成一个句子，某一组的句长标准差算成了均值的 27 倍，由此得出"AI 句长比人类均匀 51 倍"。修正后重测，0.87 倍，没有差异。

分段：按空行切，丢掉标题、表格、代码块、引用、列表项和图片行，保留 8 字以上的段落。

### 分母

三种，按测什么选。

| 分母 | 用于 | 例子 |
|------|------|------|
| 每千汉字 | 词汇和标点层面的特征 | 破折号、顿号、"不是…而是" |
| 每百段 | 段落层面的结构特征 | 相邻句同构、比喻起段 |
| 占同类元素比例 | 依附于特定结构的特征 | 问句小标题占全部小标题的比例 |

分母选错会直接给出反向结论。AI 平均每篇 10 个小标题，人类 1-2 个。用每千字算，问句小标题是 32 倍；换成占小标题的比例，AI 2.7%、人类最高 3.6%，差异消失。前者测的是"AI 小标题多"，后者才是"AI 爱用问句当小标题"。

段首类特征的分母是"非首段"，因为首段没有上文可回指。

### 判定

倍率 = AI 频率 ÷ 人类频率。

| 倍率 | 判定 |
|------|------|
| ≥ 2.0 | 收录为规则 |
| 1.25 - 2.0 | 需人类侧稳定且量足够大才收 |
| 0.8 - 1.25 | 无差异，不收 |
| < 0.8 | 人类用得更多，反向也不能删 |

除倍率之外还有三个条件。

一是**人类侧稳定**，各组数值不能相差 5 倍以上。破折号在组间差了百倍（最低 0.01，最高 1.29），所以虽然倍率 3.0，仍在规则里另加了说明。

二是**触发标记可定位**，规则得能指出改哪一句、哪个词。"读起来太整齐"这种没法验收，不收。所以"比喻是否贴切""三个案例是否在凑数"这类语篇特征全部排除，哪怕感觉上很像 AI 味。

三是**改法不违反白名单**。材料密度这项人类是 AI 的 2.8 倍，方向明确，但"补数字"违反信息守恒原则，v2 曾收窄为"原文已有具体数据时不许用概括盖掉"——该收窄版也在 2026-10-13 随对称口径否决整条撤销（净零特征不进改写集）。虚词同理，AI 确实少，但"补虚词"无法验收，整条弃用。

### 正则

每条规则一个正则，定义写在脚本顶部，可直接修改。

这是整套方法最薄的一环。正则匹配字面形态，不匹配语义，写宽了会抓进大量不该算的东西。本项目为此翻过六次车，详见文末。由此定的操作要求是，**改规则前先抽样看 20 条命中，再看频率。**

### 可复现性

语料不入库（版权与隐私），所以下面的数字第三方无法核验。能复用的是方法和脚本，换成自己的语料可以算出对应结果。

这是实质缺陷，不是免责声明。数字不可核验意味着读者只能选择信或不信。真正可检验的部分是切分规则、分母选择、判定门槛和正则定义，这些都在脚本里公开。

## 预设 vs 实测

倍率一列统一为「AI ÷ 人类」，大于 1 表示 AI 用得多，才可能是 AI 痕迹。

### 成立，已立为规则

| 特征 | 预设 | 实测 | 倍率 | 规则 |
|------|------|------|------|------|
| 段首零主语评论 | 未预设，用户指出 | AI 0.61%、人类 0.14%（占非首段） | 4.4× | 第 11 条 |
| 拟人化喻体 | 预设是「比喻包装抽象概念」 | AI 0.018、人类 0.002 | 7.3× | 第 7 条 |
| 冒号滥用（提示语） | 「模板感强」 | AI 0.29、人类 0.08 | 3.8× | 第 5 条 |
| 冒号滥用（空转句引列表） | 未预设 | AI 0.29、人类 0.03 | 9.4× | 第 5 条 |
| 翻案腔 | 「AI 最爱不是…而是」 | AI 0.73、人类 0.22 | 3.4× | 第 1 条 |
| 破折号 | 「Claude 独有，×3」 | AI 2.38、人类 0.80 | 3.0× | 第 4 条 |
| 起手式（说白了） | 未量化 | AI 0.025、人类 0.008 | 3.2× | 第 9 条 |
| 序数词当小标题 | 「GPT 29% 段落用序数词」 | AI 0.19、人类 0.06 | 3.1× | 第 6 条 |
| 材料密度（缺数字） | 未预设 | 数字 AI 6.34、人类 17.92 | 0.35×（人类多 2.8 倍） | 第 8 条 |
| 相邻句结构同款 | 预设是「三连排比 ×7」 | 每百段 AI 9.41、人类 4.81 | 2.0× | 第 3 条 |
| 顿号罗列过密 | 同上 | AI 3.21、人类 1.78 | 1.8× | 第 2 条 |
| 翻译腔五种 | 「保留英文句法」共 18 种 | 只有 5 种够格，见下表 | 2.6-5.3× | 第 10 条 |

### 不成立，已删除

| 特征 | 预设 | 实测 | 倍率 | 结论 |
|------|------|------|------|------|
| 句长均匀度 | 「AI 均匀度是人类 50 倍」 | 句长 CV AI 0.58、人类 0.67 | 0.87× | 原 ×51 是切句缺陷造成的假象 |
| 相邻句长差 | 同上 | AI 21.7、人类 21.7 | 1.00× | 完全无差异 |
| 段落长度均匀度 | 「AI 段落也极均匀」 | 稳健离散度 AI 0.94、人类 1.00 | 0.94× | CV 3.9 倍是一个 19335 字的未分行段落造成的 |
| 单字虚词（就/很/了） | 「人类多 3-7 倍」 | 就 AI 2.93、人类 6.45 | 0.45× | 方向是补不是删，且人类侧组间波动大，单组即可拉高倍率 |
| 口语连接词 | 「人类多 3-6 倍」 | AI 1.01、人类 3.87 | 0.26× | 同上 |
| 少用代词、反复写全称 | 「AI 反复写全称」 | 相邻句同名词开头 AI 0.02、人类 0.04 | 0.5× | 人类反而更多 |
| 被动句 | 「AI 保留英文被动」 | 抽象被动 AI 0.09 | — | 远低于门槛，人类 3.2% vs AI 4.5% 也无差异 |
| 设问句自问自答 | 「Claude 尤其常见」 | AI 0.13、人类 0.13 | 1.03× | 三轮测量结论都翻，见下文 |
| 问句小标题 | 「AI 爱用问句当骨架」 | 占小标题比例 AI 2.7%、人类最高 3.6% | 0.75× | 每千字 32 倍是分母陷阱 |
| 正文问句 | 同上 | AI 0.10、人类 1.83 | 0.05× | 人类是 AI 的 17 倍，删了更不像人写 |
| 句内同构排比 | 「三连排比 GPT ×7.3」 | 同字开头两项 AI 2.35、人类 3.87 | 0.61× | 句内人类更多，只有句间成立 |
| 比喻本身 | 「非虚构不用借喻」 | 比喻标记词 AI 0.16、人类 0.38 | 0.42× | 人类 2.4 倍，独立成段用比喻 8 倍 |
| 抽象名词配具体动词 | 「时间保管细节、焦虑显形状」 | AI 0.001、人类 0.001 | 0.7× | 两边都几乎不写 |
| 动词名词化 | 「完成了对…的优化」 | AI 0.003、人类 0.005 | 0.52× | 人类更多；改用抽象后缀词测才是 AI 多 1.6 倍 |
| 正文序数词 | 「GPT 29% vs 人类 4%」 | 句首「首先，」AI 0.06、人类 0.03 | 2× | 最弱形态，且句中「第一，」1.2× 无差异 |

### 冒号：按用途分类才有意义

人类侧有一小批文章（访谈体为主）冒号用量远高于其余，占人类语料冒号总数的 77%，会主导合计结果。下表已剔除这批文章，人类侧为 189 篇。

冒号总量 AI 5.30/千字、人类 3.65，1.45 倍。但人类两组是 2.39 和 6.05，其中一组高于 AI，内部差异接近人机差异，总量不可作为判据。按用途拆开：

| 用法 | AI | 人类 | 倍率 | 组1 | 组2 | 组间极差 | 判定 |
|------|-----|------|------|-----|-----|---------|------|
| 提示语引出（核心是：） | 0.29 | 0.08 | 3.78× | 0.06 | 0.11 | 1.8× | 收录 |
| 空转句引列表（几种场景：） | 0.29 | 0.03 | 9.38× | 0.03 | 0.03 | 1.1× | 收录 |
| 句中总说分说（后接汉字） | 3.00 | 1.80 | 1.66× | 0.61 | 4.07 | 6.6× | 组间不一致 |
| 加粗小标题+冒号 | 0.43 | 0.26 | 1.66× | 0.10 | 0.56 | 5.7× | 组间不一致 |
| 引出分项（后接编号） | 0.87 | 0.62 | 1.40× | 0.80 | 0.27 | 2.9× | 差异不足 |
| 定义式（名词+冒号） | 1.34 | 0.98 | 1.38× | 0.67 | 1.56 | 2.3× | 差异不足 |
| 引语式（言说动词/说话人） | 1.44 | 1.54 | 0.93× | 0.93 | 2.71 | 2.9× | 无差异 |

只有前两种同时满足两个条件：倍率足够，且人类两组都接近零。这说明「人类基本不这么写」是稳定的，可以据此判断一处冒号的来源。

**句中总说分说这一类测不出来。** 1.66 倍看似有差异，但人类两组是 0.61 和 4.07，差 6.6 倍。一位写作者几乎不用，另一位比 AI 用得还多。给定一处这样的冒号，无法判断出自 AI 还是那位写作者。排除带引述线索的实例后，极差仍是 6.8 倍，不是引述结构造成的。

这一类同时是 GB/T 15834 认可的冒号用法（用在总说性话语之后，引出分说）。把它改成逗号会丢失层级关系，改成句号会切断对应关系。因此明确列入不改。

**标题冒号是分母陷阱。** 按每千字算 AI 1.07、人类 0.07，15.7 倍；但 AI 小标题总量本就是人类的 6 倍。换成占小标题的比例，AI 41.6%、人类 24.1%，只有 1.7 倍，且人类组间从 7.7% 到 62.1%，其中一组高于 AI。与问句小标题同理，不收。

引语式冒号占人类冒号总量的 41-45%，AI 只有 27.6%。两侧对冒号的用途分布不同，但引语的绝对量持平（0.93 倍）。

## 段落级结构特征

分母是段数，不是字数。

```
python3 scripts/check-structure.py --human <目录...> --ai <目录...>
```

| 指标 | AI | 人类 | 倍率 | 人类侧稳定性 |
|------|-----|------|------|-------------|
| 连续两句同构（每百段） | 9.41 | 4.81 | 1.96× | 稳定 |
| 连续三句同构（每百段） | 0.84 | 0.41 | 2.03× | 稳定 |
| 段首零主语评论（占非首段） | 0.61% | 0.14% | 4.38× | 稳定 |
| 比喻起段（每百段，对照） | 0.03 | 0.21 | 0.13× | 波动较大 |

段首衔接词的总量无差异（AI 14.4%、人类 15.1%）。AI 并没有少用衔接词，问题出在评论句省掉了回指成分。补一个「这」字就接回来了。

句内和句间要分开看。句内的同构排比人类用得不比 AI 少：

| 句内形态 | AI | 人类 | 倍率 |
|----------|-----|------|------|
| 同字开头两项（要…要…） | 2.35 | 3.87 | 0.61× |
| 同字开头三项 | 0.34 | 0.36 | 0.95× |
| 更X、更X | 0.13 | 0.15 | 0.84× |
| X的A、Y的B、Z的C | 0.14 | 0.12 | 1.10× |

所以规则只处理句间重复（第 3 条），句内排比保留。

比喻独立成段人类反而多 8 倍（其中一组高达 0.43）。读着突兀通常是缺回指，不是比喻本身的问题。

案例堆砌分两个问题，结论相反。密度上 AI 确实多，含「专名+动作」案例句的段落占比 AI 9.11%、人类 3.13%，各档都是 3-4 倍。但「偏好凑三个」不成立。

| 案例数 | AI | 人类 |
|--------|-----|------|
| 恰好 1 个 | 91.0% | 92.6% |
| 恰好 2 个 | 8.4% | 6.5% |
| 恰好 3 个 | 0.6% | 0.5% |
| ≥4 个 | 0.0% | 0.4% |

条件分布几乎一样。AI 只是整体案例句多 3 倍，三个并排跟着变多，不是偏好三这个数。抽样看 AI 的三案例段落，多数是叙事推进（先发生什么、怎么做、结果如何），属正常写法。所以第 3 条把这一层写成提示而非硬规则。

## 翻译腔：18 种筛到 5 种

```
python3 scripts/check-translationese.py <AI 语料目录...>
```

| 句式 | AI 每千字 | 覆盖 | 结论 |
|------|-----------|------|------|
| 过长前置定语 | 0.42 | 179/300 | 收录 |
| 当…时 | 0.26 | 136/300 | 收录 |
| 前置话题壳 | 0.22 | 137/300 | 收录 |
| 句首连接词 | 0.18 | 102/300 | 收录 |
| 这意味着 | 0.15 | 122/300 | 收录 |
| 被动-抽象 | 0.09 | 75/300 | 删 |
| 在…的过程中 | 0.07 | 64/300 | 删 |
| 不仅仅是 | 0.05 | 41/300 | 删 |
| 存在着/有着 | 0.04 | 29/300 | 删 |
| 轻动词（进行了…分析） | 0.03 | 30/300 | 删 |
| 使得…能够 | 0.03 | 26/300 | 删 |
| 程度直译（在某种程度上） | 0.02 | 25/300 | 删 |
| 扮演角色 | 0.02 | 22/300 | 删 |
| 形式主语（值得注意的是） | 0.02 | 19/300 | 删 |
| 如果…的话 | 0.01 | 9/300 | 删 |
| 以一种…的方式 | 0.01 | 8/300 | 删 |
| 复数硬译（一系列的） | 0.00 | 5/300 | 删 |
| 受到…的关注 | 0.00 | 4/300 | 删 |

收录的五种人类侧倍率 2.6-5.3 倍。删掉的十三种低于 0.09/千字，是翻译腔但不是 AI 痕迹，现代汉语书面语本来就这么写。

其中三种是最初版本自带的（以一种…的方式、使得…能够、扮演角色），实测都在 0.03 以下，一并删除。

## 模型差异

同一特征在模型之间差一个数量级，不要按「某个模型的味」套判断。

| 特征 | Claude | DeepSeek | Gemini | GPT | Kimi |
|------|--------|----------|--------|-----|------|
| 破折号 | 4.25 | **5.16** | 0.51 | 0.11 | 2.32 |
| 提示性冒号 | 0.38 | **0.43** | 0.22 | 0.25 | 0.32 |
| 不是…而是 | 0.61 | 0.86 | 0.29 | **1.26** | 0.51 |
| 段首序数词 | **1.00** | 0.69 | 0.22 | 0.73 | 0.82 |
| 过长前置定语 | 0.64 | **0.65** | 0.48 | 0.06 | 0.22 |
| 问句小标题 | 0.043 | 0.086 | **0.173** | 0.008 | 0.000 |

破折号最重的是 DeepSeek 不是 Claude，GPT 几乎不用；提示性冒号最重的是 DeepSeek 和 Claude，不是 Gemini（早先记成 Gemini 是宽正则误测）。

GPT 破折号只有 0.11，有观点据此认为破折号已不算 AI 痕迹。但 Claude 4.25 是人类的 5 倍多，而写作场景里 Claude 使用广泛，所以这条保留。

## 六次测量失误

每次都是拿宽泛的正则去测一条有精确定义的规则，或者用了错的分母。都是先看到数字、后看命中内容导致的。

1. **长前置定语 3.04/千字** → 正则把普通句子（「质量管理是从0到1阶段最容易被忽视的问题」）算成长定语。收紧后 0.35。
2. **并列连词 0.26** → 规则写的是「一句内两次以上」，正则测的是单个「而且/并且」。按规则测是 0.00。
3. **「的…的…的」连用 0.25** → 正则跨顿号匹配，把「巴西的LGPD、印度的DPDPA、日本的APPI」这种正常并列算成嵌套定语。收紧后 0.06。
4. **提示性冒号 5.97 vs 5.45（无差异）** → 正则是「汉字+冒号」，6431 处命中里标题 1266、列表 1225、对话 207，全是规则明确不改的。按定义测是 0.32 vs 0.08。
5. **问句小标题 32 倍** → 分母用每千字，而 AI 平均每篇 10 个小标题、人类 1-2 个。换成占小标题比例，AI 2.7%、人类最高 3.6%，无差异。
6. **比喻包装 0.000** → 正则是写死的 11 词表（仓库/抽屉/温度/钥匙…），而实际比喻（「像一栋楼的门禁」）一个词都不在表里。改测构式后发现人类比 AI 多 2.4 倍，方向与预设相反。

由此得出一条操作要求。**改规则前先抽样看 20 条命中，再看频率。** 涉及结构元素（小标题、段落、列表）的指标，分母必须是同类元素总数。

## 局限

1. **人类语料规模有限**。语料内部差异已经很大（破折号相差百倍，虚词密度差 3 倍），扩充语料可能再次改变结论
2. **AI 侧无人类对照的部分**只能给绝对频率。某句式在 AI 里频率高，不等于人类不这么写
3. **正则近似**：语篇层面的特征无法用正则表达，只能退回到可定位的形态。已知测不了的有几项。问句是否解决真实疑问，三个案例是否平级，比喻是否贴切，比喻是否只在重复上文。这几项都只能靠人读，不要因为「感觉像 AI」就写成规则
4. **话题不对齐**：AI 语料是同批话题生成，人类文章跨多年多话题，部分差异可能来自话题而非风格
5. **数字有保质期**：模型每次更新都在向人类文风靠近。GPT 破折号从「几乎每句一个」到 0.11 只用了不到一年

## 自己测

上面的数字来自不入库的语料，无法直接核验。方法是通的。换成你自己的语料重跑。

```bash
# 句级：人类 vs AI 各规则命中率
python3 scripts/compare-human-ai.py --human <人类语料目录...> --ai <AI 语料目录...>

# 段落级：句子同构、段首零主语
python3 scripts/check-structure.py --human <人类语料目录...> --ai <AI 语料目录...>

# AI 侧：翻译腔各句式频率
python3 scripts/check-translationese.py <AI 语料目录...>
```

三个脚本都只按目录参数读 `.md`，不含任何语料，也不用目录名做标签（语料目录常带来源信息，避免输出带出身份）。正则定义在脚本顶部，可直接改。

## 附录：v2.1 检测层参考值出处

detect.py `HUMAN_REF` 与 report.py 人类参考列的每个硬编码值，出处如下。参考值=270 对配对复测两侧中位值（`配对指标结果-按模型分列.csv`，Wilcoxon + Cliff's δ）。

| 检测报告指标 | 人类中位 | AI 中位 | 实验口径 | 备注 |
|---|---|---|---|---|
| 翻案腔（不是A而是B） | 0.22 | 0.94 | 同正则，欧化构式子项 | δ +0.88(GPT)/+0.72(Opus)，两轮同向 |
| 提示语冒号 | 0.08 | — | 语义层「结论提示」档，AI 2.1× | 脚本冒号总密度人类反而多（−0.37/−0.31），只有结论提示档是信号 |
| 顿号并列≥3 | 1.78 | — | 第一轮对照值；配对复测密集并列 AI 1.45×（7.845 vs 5.398） | **口径差**：实验数顿号总量密度，detect 数 ≥3 项并列命中，量级不可直接比 |
| 句长CV | 0.54 | 0.46 | 配对复测句长变异 | **与 v1 阈值注释分歧**：v1 README 引 0.67（抽样实测），v2.1 以配对轮 0.54 为准 |
| 节长CV | 0.83 | 0.31 | 配对复测小节长度变异 | δ−0.91/−0.75 |
| 小标题/千字 | 0.32 | 1.26 | 配对复测小标题密度 | 人类中位 1 篇 0-1 个小标题 |
| mtld粗估 | 143 | 227 | 实验 mtld（AI 227/人类 143） | **口径差**：detect 用二字组伪词近似，绝对值与实验 mtld 刻度不可比，仅同语料纵向对比 |
| 破折号/千字 | 0.83 | 2.02 | 配对复测 | **指纹不合并**：GPT −0.54 / Opus +0.95 方向相反，AI 列仅为合并参考，改写按分模型方向判 |
| 分号/千字 | 0.77 | 1.51 | 同上 | GPT 专属 δ+0.80 |
| 引号/千字 | — | — | Opus 偏少 δ−0.67 | 密度带强烈个体差异，只报不判 |
| 两句同构/百段 | 4.81 | 8.71 | 宽口径 signature | 高度同构档 AI 8.71% vs 5.52%（1.6×），detect 报告用宽口径粗筛、语义层精判 |
| 三句同构/百段 | 0.41 | 0.84 | 宽口径 | 三连 2.75×，粗筛后语义层判「高度同构」 |

语义层四项阈值（判读汇总口径）出处：

| 汇总数 | 阈值 | 实验出处 |
|---|---|---|
| 同义重命名 | ≥0.7 次/段 或重灾段(≥2组)>15% | AI 0.83-0.86 次/段 vs 人类 0.49；重灾段 20.6-22.5% vs 8.4%（Jev 单模型一轮，弱于其他三项） |
| 衔接连环 | 最长连环 ≥6 | AI 短文中位 7 vs 人类 2；≥6 连环文章 AI 占 93% |
| 结论冒号 | 任一命中即报 | 结论提示档 AI 2.1×；引语/版式/定义/空转档全部不是信号（空转反向） |
| 高度同构三连 | ≥2 组 | 高度同构三连 AI 29.4% vs 人类 10.7% |

**待标定项**：σ（人类分布标准差）实测缺失，P_H 类百分位刻度暂不可算；实验只有中位值。句长 CV 0.54 vs 0.67 分歧、顿号/mtld 口径差，待下一轮配对语料补测后统一。

---

**English** [RESEARCH.en.md](./RESEARCH.en.md) · **规则集** [SKILL.md](./SKILL.md) · **概览** [README.md](./README.md)
```


---

## Inlined file: `examples/agent-memory-case/00-原稿.md`

```markdown
Agent 的记忆问题：为什么你的 AI 助手总在失忆

一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划，第二天付了 30 美元。付费后 9 分钟，她发现 AI 把一切都忘了。

她留下的最后一句话是："結局何も積み重なっていかない。"（最终什么都积累不起来。）

这不是个案。几乎所有做 Agent 产品的团队，都在面对同一个尴尬事实：用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过"我会记住"。

行业里有个热闹的话题叫"Agent Memory"。LangChain 在做 OpenWiki Brains，OriginTrail 在做 agent 共享记忆系统，几乎每家 AI 公司都声称自己"解决了记忆问题"。但仔细看会发现，大多数方案在解决的其实是一个错误的问题。

01 被命名歪了的问题

把冰箱想象成你的大脑。你从超市买回来的东西（新对话里获得的信息），确实需要一个地方放。但真正决定你明天做饭时能不能找到那包虾仁的，不是冰箱的容量，而是你把它放在了哪层、贴没贴标签、以及你打开冰箱门时眼睛先看哪里。

"Agent Memory"这个名字把所有人的注意力引向了"怎么存"，但真正决定效果的是"在回答某个具体问题时，能不能把对的内容、以对的形式、以对的顺序送进 LLM"。

研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案。结论有点反直觉。

在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高。BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列。

这意味着什么？那些花大力气做"记忆提炼"的方案（用 LLM 把对话压缩成事实卡片、再存进向量数据库），其实在压缩的过程中把关键细节丢掉了。用户说过的语气、上下文、条件限定，压缩完全没了。等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性。

评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。

这条结论还有一个重要的边界条件。如果在"读"的阶段让 Agent 自己决定搜什么、搜几次、用不用搜到的内容（类似 Letta 的做法），那压缩造成的损失可以被补回来。但如果压缩完就存着、等被动检索来命中，错过就是错过了。

所以问题其实不是"怎么让 AI 记住更多"。问题是"怎么在对的时刻把对的信息递到 AI 手里"。存只是第一步，取才是关键。

02 三层记忆：从"失忆"到"知道该记什么"

回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂：每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。

这像什么呢？像一个公司里没有交接制度。你的同事昨天跟客户聊了三小时，今天轮到你接班，但他什么都没留下。客户打来电话，你只能说"您好，请问您是哪位？"

现在的做法是分三层来解决：

短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次。它回答的是"最近在忙什么"。

核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入。它是"我不问你也应该知道的事"。比如用户的沟通风格偏好、团队的技术栈、几个绝对不能碰的红线。

档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询。它是"我们之前讨论过的所有事"。

为什么需要三层而不是一层大而全？

因为三层对应的是三种完全不同的调用时机。短期记忆像工位上的便利贴，抬头就看见；核心记忆像你的身份证，走到哪里都带着；档案记忆像公司的文件柜，知道要找什么的时候才去翻。

把所有记忆都放一层的方案确实存在。测试里它的分数也确实最高（LoCoMo 评测中 generic-roster 方案以 79% 的 pass rate 排第一）。但代价是每次对话要消耗一万多 token 的上下文。对于免费用户、轻量对话、快速响应场景，这个成本完全不可接受。

核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测"用户问了一个问题，系统能不能从历史里找到答案"。但核心记忆解决的是完全不同的一个问题："用户什么都没问，Agent 也应该知道什么。"这个维度在任何现有评测里都无法被测到。

Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（"必达"），我被之前的 AI 伤过所以对"忘事"零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。

如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌。

03 组织级的记忆：不只是 Agent 个人的事

到目前为止我们讨论的都是单个 Agent 的记忆。但在一个团队协作的场景里，问题会升级一个维度。

一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI："这个功能为什么要这么做？"AI 应该引用哪个版本？

如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么？误导。如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么？不信任。

这是一个更底层的问题：团队的知识也需要"记忆层级"。

在内部把团队空间里的所有文件按可信度分了四层：

- 原始材料（raw）——用户访谈原话、数据截图、外部文章原文。一手事实，不改不删，Agent 引用时只能当事实转述、不能解读。
- 分析供料（compiled）——基于原始材料的分析、调研、思考。有依据但未拍板。Agent 引用时必须标明"这是某人某日的分析，非团队共识"。
- 团队共识（canon）——经过正式流程拍板确认的决策。Agent 可以直接当"当前真相"引用，不需要加任何前缀。
- 工作过程件（workspace）——PRD 草稿、会议记录、RFC。它们会"毕业"（上线、定稿、归档），但在毕业之前，Agent 必须标明"在变中、未定稿"。

为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道"这还没定"，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为"幻觉"。

把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用。这确实是一种笨办法。但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法。

这套分层和个人记忆的三层其实是同一种思路：不是存更多，而是分清楚。分清楚时效（短期 vs 长期），分清楚确定性（核心记忆 vs 待检索的历史），分清楚可信度（拍板的共识 vs 个人的分析）。

04 没有解决的问题

说了这么多，有几件事必须坦承还没解决好。

Session 闭环的时机。对话结束时应该自动提炼出关键信息写入长期记忆。但"对话结束"本身是个模糊概念。用户可能随时回来。触发太早丢信息，触发太晚等于没触发。

核心记忆的写入标准。什么算"稳定偏好"？用户说了一次"我喜欢简洁"算不算？说了三次才算？如果她下周改主意了呢？隐式偏好（每次收到长回答都会说"短一点"）更难捕捉——没有明确的陈述可以被向量检索命中。

写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有"写入便宜 + 更新严谨 + 检索零 LLM 消耗"三全其美的方案。

跨 Agent 的记忆共享。一个团队里有多个 AI 角色。负责客服的 Agent 知道用户发过脾气，负责产品的 Agent 需不需要知道？该共享多少？这个问题今天没有好的答案。

最后

记忆是 Agent 产品里最不性感的基础设施。没有人会因为"你的 AI 记住了我上周说的话"而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。

那位日本音乐人最后说的"什么都积累不起来"，其实是对整个 Agent 行业的拷问。如果 AI 没有可靠的记忆，它就只能是一个每次见面都要重新介绍自己的陌生人。不管它的推理能力多强、工具调用多快，信任就是攒不起来。

行业正在从"Agent 能做什么"转向"Agent 能记住什么"。这个转变没有 GPT-5 发布那么热闹，但它可能比任何一次模型更新都更决定产品的实际体验。
```


---

## Inlined file: `examples/agent-memory-case/01-改前检测与修改建议.md`

```markdown
# 阶段一｜改前检测与修改建议

文章：《Agent 的记忆问题：为什么你的 AI 助手总在失忆》

## 检测范围与判断口径

原稿约 2,620 汉字，检测脚本识别出 46 个正文段落。先由脚本统计固定句式、标点和结构，再抽取 85 条语义候选，由模型按封闭判据逐条分类：同义重命名段 33 条、段间接口 36 条、冒号句 15 条、三句同构组 1 条。研究显著性沿用 skill 的原有口径：脚本层使用配对 Wilcoxon 与 Cliff's δ（项目以 |δ|≥0.33 为显著门槛），语义层使用封闭标签的配对比较。下文说“显著”，指**研究语料中的人机差异**；这份报告没有对单篇文章重算显著性，也不据此判定作者是 AI。单篇是否值得改，还要看命中位置和写作功能。

## 指标结果

| 指标与检测层 | 本篇结果 | 研究参照与显著性 | 本篇判断 |
|---|---|---|---|
| 翻案式对举：脚本层 | 2 处，0.763 次/千字 | 第一轮人类约 0.22、AI 约 0.73 次/千字；270 对配对复测中 GPT、Opus 均同向显著偏高。两轮支持。 | 两处都在正文论证中，建议处理。 |
| 三项密集并列：脚本层，模型复核用途 | 原始命中 10 处，3.817 次/千字；其中正文 6 处可处理，分类清单 4 处应保留 | 第一轮人类约 1.78 次/千字；配对复测 AI 为人类约 1.45 倍，差异显著且同向。配对轮与脚本计数口径不同，不能直接拿倍数计算本篇超出多少。 | 只处理正文 6 处，不为清零改清单。 |
| 结论提示冒号：语义层 | 15 个冒号候选中 4 个判为“结论提示”；其余为标题 3、引语 2、其他正文用途 6 | 配对复测中该语义类别差异显著，AI 约为人类的 2.1–2.2 倍；**冒号总量本身不是该信号**。 | 建议处理这 4 处，其他冒号保留。 |
| 高度同构三连：语义层 | 粗筛 1 组，判为“高度同构” | 配对复测该类别差异显著，AI 29.4%、人类 10.7%；但本 skill 对单篇列为重点的门槛是至少 2 组。 | 本篇仅 1 组，不作为强判断；可做一处低风险句法微调。 |

## 命中例句与拟采用的改法

**1. 翻案式对举。**第 13 行“不是冰箱的容量，而是……”和第 76 行“不是存更多，而是分清楚”都先摆出被否定的一面，再给真正的判断。这个构式在本文出现两次，且都承担段落结论，重复感比单独出现时明显。拟改法是直接陈述判断，同时保留被否定一面的信息：冰箱容量不能决定能否找到虾仁；记忆系统除了存储量，还需区分时效、确定性和可信度。不会简单删掉“容量”或“存储量”，以免改变论证。

**2. 三项密集并列。**第 15 行“对的内容、以对的形式、以对的顺序”和第 25 行“搜什么、搜几次、用不用搜到的内容”是代表例句。三项信息都有用，问题在于相近结构连续排列。拟把前一句写成“把对的内容，按合适的形式和顺序送进 LLM”；后一句保留搜索内容、次数和是否采用结果三个条件，改成一个完整动作。第 67–70 行的四处命中属于文件分类清单，完整罗列本来就是它们的用途，保留。

**3. 结论提示冒号。**第 31 行“技术层面的原因其实不复杂：每次开新对话……”和第 49 行“核心记忆解决的是完全不同的一个问题：……”都先用抽象判断提示读者“下面是重点”，再给具体内容。另两处在第 7、76 行。拟逐处判断前半句是否有信息：有信息就保留、改用句号承接；纯提示才删。文章标题、引出 Naomi 原话的冒号和清单前的冒号不属于这类，保留。

**4. 一组三句同构。**第 45 行连续写“短期记忆像……；核心记忆像……；档案记忆像……”。三个比喻分别说明不同调用时机，内容有用；只是骨架完全对齐。由于全文只检出这一组，它不是单篇的强信号。若做低风险微调，只调整其中一个分句的语序，保留便利贴、身份证和文件柜三个喻体。

## 未列入改写范围的结果

语义层的同义重命名只在 33 个候选段中判出 1 组，未见“每段反复给同一概念换名字”的集中问题。段间最长连续明确承接为 5 个接口，低于本 skill 的 ≥6 门槛。脚本报出的第 3 行“过长前置定语”经复核是误报。破折号密度为 3.053 次/千字，但主要承担三层记忆和四类文件的定义、清单分隔；这项本身还有明显的模型差异，不建议按数量统一删除。小标题编号、“这意味着什么”、问句、引文和比喻不因检测命中而清理。

## 修改建议与等待确认

建议只处理两处翻案式对举、六处正文密集并列、四处结论提示冒号，并对第 45 行的三句骨架做一处轻微调整。保留事实、数字、限定词、引文、比喻、清单、章节和段落顺序；改后用同一脚本复测，并交付改后全文与左右对照页。

如果认可这个范围，回复“按建议改”即可；若想保留某类句式，直接说出那一类。收到回复前不改正文。

检测底稿：[脚本结果](数据-改前检测.json) · [语义候选逐条判读](数据-语义判读.json)。
```


---

## Inlined file: `examples/agent-memory-case/02-改后全文.md`

```markdown
Agent 的记忆问题：为什么你的 AI 助手总在失忆

一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划，第二天付了 30 美元。付费后 9 分钟，她发现 AI 把一切都忘了。

她留下的最后一句话是："結局何も積み重なっていかない。"（最终什么都积累不起来。）

这不是个案。几乎所有做 Agent 产品的团队都面对同一个尴尬事实。用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过"我会记住"。

行业里有个热闹的话题叫"Agent Memory"。LangChain 在做 OpenWiki Brains，OriginTrail 在做 agent 共享记忆系统，几乎每家 AI 公司都声称自己"解决了记忆问题"。但仔细看会发现，大多数方案在解决的其实是一个错误的问题。

01 被命名歪了的问题

把冰箱想象成你的大脑。你从超市买回来的东西（新对话里获得的信息），确实需要一个地方放。冰箱容量并不能决定你明天做饭时能否找到那包虾仁。更要紧的是把它放在哪层、有没有贴标签，以及打开冰箱门时先看哪里。

"Agent Memory"这个名字把所有人的注意力引向了"怎么存"，但真正决定效果的是"在回答某个具体问题时，能不能把对的内容，按合适的形式和顺序送进 LLM"。

研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案。结论有点反直觉。

在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高。BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列。

这意味着什么？那些花大力气做"记忆提炼"的方案（用 LLM 把对话压缩成事实卡片、再存进向量数据库），其实在压缩的过程中把关键细节丢掉了。用户说话时的语气和上下文，连同条件限定，压缩后全没了。等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性。

评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。

这条结论还有一个重要的边界条件。如果在"读"的阶段让 Agent 自己决定搜什么、要搜几次，以及是否采用搜到的内容（类似 Letta 的做法），那压缩造成的损失可以被补回来。但如果压缩完就存着、等被动检索来命中，错过就是错过了。

所以问题其实不是"怎么让 AI 记住更多"。问题是"怎么在对的时刻把对的信息递到 AI 手里"。存只是第一步，取才是关键。

02 三层记忆：从"失忆"到"知道该记什么"

回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂。每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。

这像什么呢？像一个公司里没有交接制度。你的同事昨天跟客户聊了三小时，今天轮到你接班，但他什么都没留下。客户打来电话，你只能说"您好，请问您是哪位？"

现在的做法是分三层来解决：

短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次。它回答的是"最近在忙什么"。

核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入。它是"我不问你也应该知道的事"。比如用户偏好的沟通方式、团队使用的技术栈，以及几个绝对不能碰的红线。

档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询。它是"我们之前讨论过的所有事"。

为什么需要三层而不是一层大而全？

因为三层对应的是三种完全不同的调用时机。短期记忆像工位上的便利贴，抬头就看见；核心记忆得随身带着，像身份证；档案记忆则像公司的文件柜，知道要找什么的时候才去翻。

把所有记忆都放一层的方案确实存在。测试里它的分数也确实最高（LoCoMo 评测中 generic-roster 方案以 79% 的 pass rate 排第一）。但代价是每次对话要消耗一万多 token 的上下文。对免费用户、轻量对话，以及需要快速响应的场景，这个成本完全不可接受。

核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测"用户问了一个问题，系统能不能从历史里找到答案"。但核心记忆解决的是另一个问题。用户什么都没问时，Agent 也应该知道什么？这个维度在任何现有评测里都无法被测到。

Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（"必达"），我被之前的 AI 伤过所以对"忘事"零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。

如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌。

03 组织级的记忆：不只是 Agent 个人的事

到目前为止我们讨论的都是单个 Agent 的记忆。但在一个团队协作的场景里，问题会升级一个维度。

一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI："这个功能为什么要这么做？"AI 应该引用哪个版本？

如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么？误导。如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么？不信任。

这是一个更底层的问题：团队的知识也需要"记忆层级"。

在内部把团队空间里的所有文件按可信度分了四层：

- 原始材料（raw）——用户访谈原话、数据截图、外部文章原文。一手事实，不改不删，Agent 引用时只能当事实转述、不能解读。
- 分析供料（compiled）——基于原始材料的分析、调研、思考。有依据但未拍板。Agent 引用时必须标明"这是某人某日的分析，非团队共识"。
- 团队共识（canon）——经过正式流程拍板确认的决策。Agent 可以直接当"当前真相"引用，不需要加任何前缀。
- 工作过程件（workspace）——PRD 草稿、会议记录、RFC。它们会"毕业"（上线、定稿、归档），但在毕业之前，Agent 必须标明"在变中、未定稿"。

为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道"这还没定"，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为"幻觉"。

把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用。这确实是一种笨办法。但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法。

这套分层和个人记忆的三层其实是同一种思路。存多少之外，还得分清楚时效（短期 vs 长期）、确定性（核心记忆 vs 待检索的历史）和可信度（拍板的共识 vs 个人的分析）。

04 没有解决的问题

说了这么多，有几件事必须坦承还没解决好。

Session 闭环的时机。对话结束时应该自动提炼出关键信息写入长期记忆。但"对话结束"本身是个模糊概念。用户可能随时回来。触发太早丢信息，触发太晚等于没触发。

核心记忆的写入标准。什么算"稳定偏好"？用户说了一次"我喜欢简洁"算不算？说了三次才算？如果她下周改主意了呢？隐式偏好（每次收到长回答都会说"短一点"）更难捕捉——没有明确的陈述可以被向量检索命中。

写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有"写入便宜 + 更新严谨 + 检索零 LLM 消耗"三全其美的方案。

跨 Agent 的记忆共享。一个团队里有多个 AI 角色。负责客服的 Agent 知道用户发过脾气，负责产品的 Agent 需不需要知道？该共享多少？这个问题今天没有好的答案。

最后

记忆是 Agent 产品里最不性感的基础设施。没有人会因为"你的 AI 记住了我上周说的话"而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。

那位日本音乐人最后说的"什么都积累不起来"，其实是对整个 Agent 行业的拷问。如果 AI 没有可靠的记忆，它就只能是一个每次见面都要重新介绍自己的陌生人。不管它的推理能力多强、工具调用多快，信任就是攒不起来。

行业正在从"Agent 能做什么"转向"Agent 能记住什么"。这个转变没有 GPT-5 发布那么热闹，但它可能比任何一次模型更新都更决定产品的实际体验。
```


---

## Inlined file: `examples/agent-memory-case/03-左右对照.html`

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <title>Agent 的记忆问题｜去 AI 味改前改后对照</title>
  <style>
    :root { --paper:#f6f3ed; --card:#fffefa; --ink:#192332; --muted:#677384; --line:#d9dce1; --blue:#123b58; --blue-soft:#e6eef3; --red:#a33d38; --red-bg:#fbe5e1; --green:#25634e; --green-bg:#ddf1e5; --shadow:0 16px 40px rgba(21,39,52,.075); }
    * { box-sizing:border-box; }
    html { scroll-behavior:smooth; }
    body { margin:0; color:var(--ink); background:var(--paper); font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif; line-height:1.72; }
    a { color:var(--blue); text-decoration-thickness:1px; text-underline-offset:3px; }
    button { font:inherit; cursor:pointer; }
    .shell { width:min(1440px,calc(100% - 48px)); margin:auto; }
    .hero { padding:54px 0 32px; border-bottom:1px solid var(--line); background:linear-gradient(145deg,#f6f3ed 0%,#edf1f0 100%); }
    .eyebrow { color:var(--blue); font-size:12px; font-weight:800; letter-spacing:.16em; text-transform:uppercase; }
    h1 { font-size:clamp(32px,4.3vw,62px); letter-spacing:-.035em; line-height:1.15; margin:14px 0 16px; max-width:1100px; }
    .deck { max-width:860px; font-size:17px; color:#455365; margin:0 0 24px; }
    .stage-nav { display:flex; flex-wrap:wrap; gap:12px 22px; margin:24px 0 30px; font-size:14px; font-weight:650; }
    .stage-nav a { text-decoration:none; border-bottom:1px solid currentColor; }
    .stats { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:10px; }
    .stat { padding:17px 20px; background:rgba(255,255,255,.74); border:1px solid #dce3e6; border-radius:14px; }
    .stat strong { display:block; font-size:28px; line-height:1.2; color:var(--blue); }
    .stat span { display:block; color:var(--muted); font-size:12px; margin-top:5px; }
    .intro { display:grid; grid-template-columns:minmax(0,1fr) auto; gap:24px; align-items:end; padding:28px 0 16px; }
    .intro h2 { margin:0 0 6px; font-size:24px; }
    .intro p { margin:0; color:var(--muted); max-width:800px; font-size:14px; }
    .controls { display:flex; flex-wrap:wrap; gap:8px; justify-content:flex-end; }
    .control { border:1px solid #c7d1d6; border-radius:9px; background:#fffefa; color:var(--blue); padding:8px 12px; font-size:13px; font-weight:700; }
    .control:hover,.control:focus-visible { border-color:var(--blue); outline:none; box-shadow:0 0 0 3px rgba(18,59,88,.14); }
    .control.active { background:var(--blue); color:white; border-color:var(--blue); }
    .legend { display:flex; gap:16px; flex-wrap:wrap; align-items:center; color:var(--muted); font-size:13px; padding:8px 0 16px; }
    .legend mark { padding:1px 4px; }
    .compare { border:1px solid var(--line); border-radius:16px; overflow:hidden; background:var(--card); box-shadow:var(--shadow); margin-bottom:44px; }
    .column-head { position:sticky; top:0; z-index:10; display:grid; grid-template-columns:1fr 1fr; background:var(--blue); color:white; }
    .column-head div { padding:13px 25px; font-weight:800; font-size:14px; letter-spacing:.04em; }
    .column-head div:first-child { border-right:1px solid rgba(255,255,255,.22); }
    .compare-row { display:grid; grid-template-columns:1fr 1fr; border-top:1px solid var(--line); scroll-margin-top:64px; }
    .compare-row:first-of-type { border-top:0; }
    .row-meta { grid-column:1/-1; display:flex; gap:10px; align-items:center; padding:7px 24px; background:#f3f5f5; border-bottom:1px solid #e5e8e8; color:var(--muted); font-size:11px; font-weight:650; letter-spacing:.02em; }
    .row-number { font-variant-numeric:tabular-nums; color:var(--blue); }
    .change-badge { margin-left:auto; color:var(--green); background:var(--green-bg); border-radius:99px; padding:1px 8px; }
    .text-cell { padding:20px 24px 23px; min-width:0; font-size:15px; line-height:1.9; overflow-wrap:anywhere; }
    .text-cell.before { border-right:1px solid var(--line); }
    .is-changed .text-cell.before { background:#fffdfb; }
    .is-changed .text-cell.after { background:#fcfffd; }
    .copy { white-space:pre-wrap; }
    .heading .copy { font-weight:800; font-size:17px; }
    .list .copy { padding-left:1.15em; text-indent:-1.15em; }
    mark { border-radius:3px; box-decoration-break:clone; -webkit-box-decoration-break:clone; padding:1px 0; }
    mark.removed { background:var(--red-bg); color:var(--red); text-decoration:line-through; text-decoration-thickness:1px; }
    mark.added { background:var(--green-bg); color:var(--green); font-weight:650; }
    .mobile-label { display:none; }
    .only-changes .is-unchanged { display:none; }
    .focus-row { outline:3px solid #e5b866; outline-offset:-3px; }
    .footer { border-top:1px solid var(--line); padding:24px 0 42px; color:var(--muted); font-size:13px; }
    .footer p { max-width:920px; }
    @media (max-width:900px) { .stats { grid-template-columns:repeat(2,minmax(0,1fr)); } .intro { grid-template-columns:1fr; } .controls { justify-content:flex-start; } }
    @media (max-width:680px) { .shell { width:min(100% - 26px,1440px); } .hero { padding:34px 0 24px; } h1 { font-size:31px; } .deck { font-size:15px; } .stats { gap:7px; } .stat { padding:13px; } .stat strong { font-size:23px; } .column-head { display:none; } .compare-row { grid-template-columns:1fr; } .text-cell { padding:14px 16px 17px; font-size:14px; } .text-cell.before { border-right:0; border-bottom:1px dashed var(--line); } .mobile-label { display:block; text-transform:uppercase; color:var(--muted); font-size:10px; font-weight:800; letter-spacing:.13em; margin-bottom:4px; } .row-meta { padding:7px 16px; } }
    @media print { body { background:white; } .hero { padding:20px 0; background:white; } .controls,.stage-nav { display:none; } .compare { box-shadow:none; border-radius:0; } .only-changes .is-unchanged { display:grid; } .column-head { position:static; } .compare-row { break-inside:avoid; } }
  </style>
</head>
<body>
  <header class="hero">
    <div class="shell">
      <div class="eyebrow">Lieflat Less AI Tone · 案例 01 · 阶段二</div>
      <h1>Agent 的记忆问题<br>改前 / 改后对照</h1>
      <p class="deck">同一篇文章逐段并列。左边是原稿，右边是改稿；红色和绿色标出改动前后的对应片段。默认只显示改过的段落，也可以展开全文。</p>
      <nav class="stage-nav" aria-label="案例文件">
        <a href="01-改前检测与修改建议.md">阶段一：检测与建议</a>
        <a href="00-原稿.md">原稿全文</a>
        <a href="02-改后全文.md">改后全文</a>
        <a href="04-复测结论.md">复测结论</a>
      </nav>
      <div class="stats">
        <div class="stat"><strong>11 段</strong><span>本轮实际改动</span></div>
        <div class="stat"><strong>2 → 0</strong><span>“不是 A 而是 B”句式</span></div>
        <div class="stat"><strong>10 → 4</strong><span>密集并列；剩余 4 处是清单</span></div>
        <div class="stat"><strong>8.7 → 4.35</strong><span>相邻句同构 / 百段</span></div>
      </div>
    </div>
  </header>
  <main class="shell">
    <section class="intro" aria-labelledby="compare-title">
      <div><h2 id="compare-title">逐段对照</h2><p>改动限定在套式转折、正文密集并列、结论提示冒号和一组三句同构。数字、引文、比喻和章节顺序保留。行号沿用原稿。</p></div>
      <div class="controls"><button class="control active" id="changesBtn" aria-pressed="true">仅看修改</button><button class="control" id="allBtn" aria-pressed="false">查看全文</button><button class="control" id="prevBtn">上一处</button><button class="control" id="nextBtn">下一处</button></div>
    </section>
    <div class="legend"><span><mark class="removed">改前片段</mark></span><span><mark class="added">改后片段</mark></span><span>两列按原稿段落对齐；相邻的细小改动合并显示</span></div>
    <section class="compare only-changes" id="compare" aria-label="改前改后逐段对照">
      <div class="column-head"><div>改前 · 原稿</div><div>改后 · 去 AI 味版</div></div>

    <article class="compare-row is-unchanged heading"
             id="row-1" data-changed="false">
      <div class="row-meta"><span class="row-number">01</span><span>引子</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">Agent 的记忆问题：为什么你的 AI 助手总在失忆</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">Agent 的记忆问题：为什么你的 AI 助手总在失忆</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-3" data-changed="false">
      <div class="row-meta"><span class="row-number">03</span><span>引子</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划，第二天付了 30 美元。付费后 9 分钟，她发现 AI 把一切都忘了。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划，第二天付了 30 美元。付费后 9 分钟，她发现 AI 把一切都忘了。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-5" data-changed="false">
      <div class="row-meta"><span class="row-number">05</span><span>引子</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">她留下的最后一句话是：&quot;結局何も積み重なっていかない。&quot;（最终什么都积累不起来。）</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">她留下的最后一句话是：&quot;結局何も積み重なっていかない。&quot;（最终什么都积累不起来。）</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-7" data-changed="true">
      <div class="row-meta"><span class="row-number">07</span><span>引子</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这不是个案。几乎所有做 Agent 产品的团队<mark class="removed">，都在面对同一个尴尬事实：</mark>用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过&quot;我会记住&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这不是个案。几乎所有做 Agent 产品的团队<mark class="added">都面对同一个尴尬事实。</mark>用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过&quot;我会记住&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-9" data-changed="false">
      <div class="row-meta"><span class="row-number">09</span><span>引子</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">行业里有个热闹的话题叫&quot;Agent Memory&quot;。LangChain 在做 OpenWiki Brains，OriginTrail 在做 agent 共享记忆系统，几乎每家 AI 公司都声称自己&quot;解决了记忆问题&quot;。但仔细看会发现，大多数方案在解决的其实是一个错误的问题。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">行业里有个热闹的话题叫&quot;Agent Memory&quot;。LangChain 在做 OpenWiki Brains，OriginTrail 在做 agent 共享记忆系统，几乎每家 AI 公司都声称自己&quot;解决了记忆问题&quot;。但仔细看会发现，大多数方案在解决的其实是一个错误的问题。</div></div>
    </article>

    <article class="compare-row is-unchanged heading"
             id="row-11" data-changed="false">
      <div class="row-meta"><span class="row-number">11</span><span>01 被命名歪了的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">01 被命名歪了的问题</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">01 被命名歪了的问题</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-13" data-changed="true">
      <div class="row-meta"><span class="row-number">13</span><span>01 被命名歪了的问题</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">把冰箱想象成你的大脑。你从超市买回来的东西（新对话里获得的信息），确实需要一个地方放。<mark class="removed">但真正决定你明天做饭时能不能找到那包虾仁的，不是冰箱的容量，而是你把它放在了哪层、贴没贴标签、以及你打开冰箱门时眼睛</mark>先看哪里。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">把冰箱想象成你的大脑。你从超市买回来的东西（新对话里获得的信息），确实需要一个地方放。<mark class="added">冰箱容量并不能决定你明天做饭时能否找到那包虾仁。更要紧的是把它放在哪层、有没有贴标签，以及打开冰箱门时</mark>先看哪里。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-15" data-changed="true">
      <div class="row-meta"><span class="row-number">15</span><span>01 被命名歪了的问题</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">&quot;Agent Memory&quot;这个名字把所有人的注意力引向了&quot;怎么存&quot;，但真正决定效果的是&quot;在回答某个具体问题时，能不能把对的内容<mark class="removed">、以对的形式、以对的</mark>顺序送进 LLM&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">&quot;Agent Memory&quot;这个名字把所有人的注意力引向了&quot;怎么存&quot;，但真正决定效果的是&quot;在回答某个具体问题时，能不能把对的内容<mark class="added">，按合适的形式和</mark>顺序送进 LLM&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-17" data-changed="false">
      <div class="row-meta"><span class="row-number">17</span><span>01 被命名歪了的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案。结论有点反直觉。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案。结论有点反直觉。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-19" data-changed="false">
      <div class="row-meta"><span class="row-number">19</span><span>01 被命名歪了的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高。BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高。BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-21" data-changed="true">
      <div class="row-meta"><span class="row-number">21</span><span>01 被命名歪了的问题</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这意味着什么？那些花大力气做&quot;记忆提炼&quot;的方案（用 LLM 把对话压缩成事实卡片、再存进向量数据库），其实在压缩的过程中把关键细节丢掉了。用户说<mark class="removed">过的语气、上下文、条件限定，压缩完</mark>全没了。等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这意味着什么？那些花大力气做&quot;记忆提炼&quot;的方案（用 LLM 把对话压缩成事实卡片、再存进向量数据库），其实在压缩的过程中把关键细节丢掉了。用户说<mark class="added">话时的语气和上下文，连同条件限定，压缩后</mark>全没了。等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-23" data-changed="false">
      <div class="row-meta"><span class="row-number">23</span><span>01 被命名歪了的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-25" data-changed="true">
      <div class="row-meta"><span class="row-number">25</span><span>01 被命名歪了的问题</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这条结论还有一个重要的边界条件。如果在&quot;读&quot;的阶段让 Agent 自己决定搜什么、<mark class="removed">搜几次、用不</mark>用搜到的内容（类似 Letta 的做法），那压缩造成的损失可以被补回来。但如果压缩完就存着、等被动检索来命中，错过就是错过了。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这条结论还有一个重要的边界条件。如果在&quot;读&quot;的阶段让 Agent 自己决定搜什么、<mark class="added">要搜几次，以及是否采</mark>用搜到的内容（类似 Letta 的做法），那压缩造成的损失可以被补回来。但如果压缩完就存着、等被动检索来命中，错过就是错过了。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-27" data-changed="false">
      <div class="row-meta"><span class="row-number">27</span><span>01 被命名歪了的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">所以问题其实不是&quot;怎么让 AI 记住更多&quot;。问题是&quot;怎么在对的时刻把对的信息递到 AI 手里&quot;。存只是第一步，取才是关键。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">所以问题其实不是&quot;怎么让 AI 记住更多&quot;。问题是&quot;怎么在对的时刻把对的信息递到 AI 手里&quot;。存只是第一步，取才是关键。</div></div>
    </article>

    <article class="compare-row is-unchanged heading"
             id="row-29" data-changed="false">
      <div class="row-meta"><span class="row-number">29</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-31" data-changed="true">
      <div class="row-meta"><span class="row-number">31</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂<mark class="removed">：</mark>每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂<mark class="added">。</mark>每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-33" data-changed="false">
      <div class="row-meta"><span class="row-number">33</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这像什么呢？像一个公司里没有交接制度。你的同事昨天跟客户聊了三小时，今天轮到你接班，但他什么都没留下。客户打来电话，你只能说&quot;您好，请问您是哪位？&quot;</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这像什么呢？像一个公司里没有交接制度。你的同事昨天跟客户聊了三小时，今天轮到你接班，但他什么都没留下。客户打来电话，你只能说&quot;您好，请问您是哪位？&quot;</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-35" data-changed="false">
      <div class="row-meta"><span class="row-number">35</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">现在的做法是分三层来解决：</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">现在的做法是分三层来解决：</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-37" data-changed="false">
      <div class="row-meta"><span class="row-number">37</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次。它回答的是&quot;最近在忙什么&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次。它回答的是&quot;最近在忙什么&quot;。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-39" data-changed="true">
      <div class="row-meta"><span class="row-number">39</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入。它是&quot;我不问你也应该知道的事&quot;。比如用户<mark class="removed">的沟通风格偏好、团队的技术栈、</mark>几个绝对不能碰的红线。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入。它是&quot;我不问你也应该知道的事&quot;。比如用户<mark class="added">偏好的沟通方式、团队使用的技术栈，以及</mark>几个绝对不能碰的红线。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-41" data-changed="false">
      <div class="row-meta"><span class="row-number">41</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询。它是&quot;我们之前讨论过的所有事&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询。它是&quot;我们之前讨论过的所有事&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-43" data-changed="false">
      <div class="row-meta"><span class="row-number">43</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">为什么需要三层而不是一层大而全？</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">为什么需要三层而不是一层大而全？</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-45" data-changed="true">
      <div class="row-meta"><span class="row-number">45</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">因为三层对应的是三种完全不同的调用时机。短期记忆像工位上的便利贴，抬头就看见；核心记忆<mark class="removed">像你的身份证，走到哪里都带着；档案记忆</mark>像公司的文件柜，知道要找什么的时候才去翻。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">因为三层对应的是三种完全不同的调用时机。短期记忆像工位上的便利贴，抬头就看见；核心记忆<mark class="added">得随身带着，像身份证；档案记忆则</mark>像公司的文件柜，知道要找什么的时候才去翻。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-47" data-changed="true">
      <div class="row-meta"><span class="row-number">47</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">把所有记忆都放一层的方案确实存在。测试里它的分数也确实最高（LoCoMo 评测中 generic-roster 方案以 79% 的 pass rate 排第一）。但代价是每次对话要消耗一万多 token 的上下文。对<mark class="removed">于免费用户、轻量对话、快速响应</mark>场景，这个成本完全不可接受。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">把所有记忆都放一层的方案确实存在。测试里它的分数也确实最高（LoCoMo 评测中 generic-roster 方案以 79% 的 pass rate 排第一）。但代价是每次对话要消耗一万多 token 的上下文。对<mark class="added">免费用户、轻量对话，以及需要快速响应的</mark>场景，这个成本完全不可接受。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-49" data-changed="true">
      <div class="row-meta"><span class="row-number">49</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测&quot;用户问了一个问题，系统能不能从历史里找到答案&quot;。但核心记忆解决的是<mark class="removed">完全不同的一个问题：&quot;用户什么都没问，Agent 也应该知道什么。&quot;</mark>这个维度在任何现有评测里都无法被测到。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测&quot;用户问了一个问题，系统能不能从历史里找到答案&quot;。但核心记忆解决的是<mark class="added">另一个问题。用户什么都没问时，Agent 也应该知道什么？</mark>这个维度在任何现有评测里都无法被测到。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-51" data-changed="false">
      <div class="row-meta"><span class="row-number">51</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（&quot;必达&quot;），我被之前的 AI 伤过所以对&quot;忘事&quot;零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（&quot;必达&quot;），我被之前的 AI 伤过所以对&quot;忘事&quot;零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-53" data-changed="false">
      <div class="row-meta"><span class="row-number">53</span><span>02 三层记忆：从&quot;失忆&quot;到&quot;知道该记什么&quot;</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌。</div></div>
    </article>

    <article class="compare-row is-unchanged heading"
             id="row-55" data-changed="false">
      <div class="row-meta"><span class="row-number">55</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">03 组织级的记忆：不只是 Agent 个人的事</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">03 组织级的记忆：不只是 Agent 个人的事</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-57" data-changed="false">
      <div class="row-meta"><span class="row-number">57</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">到目前为止我们讨论的都是单个 Agent 的记忆。但在一个团队协作的场景里，问题会升级一个维度。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">到目前为止我们讨论的都是单个 Agent 的记忆。但在一个团队协作的场景里，问题会升级一个维度。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-59" data-changed="false">
      <div class="row-meta"><span class="row-number">59</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI：&quot;这个功能为什么要这么做？&quot;AI 应该引用哪个版本？</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI：&quot;这个功能为什么要这么做？&quot;AI 应该引用哪个版本？</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-61" data-changed="false">
      <div class="row-meta"><span class="row-number">61</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么？误导。如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么？不信任。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么？误导。如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么？不信任。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-63" data-changed="false">
      <div class="row-meta"><span class="row-number">63</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这是一个更底层的问题：团队的知识也需要&quot;记忆层级&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这是一个更底层的问题：团队的知识也需要&quot;记忆层级&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-65" data-changed="false">
      <div class="row-meta"><span class="row-number">65</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">在内部把团队空间里的所有文件按可信度分了四层：</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">在内部把团队空间里的所有文件按可信度分了四层：</div></div>
    </article>

    <article class="compare-row is-unchanged list"
             id="row-67" data-changed="false">
      <div class="row-meta"><span class="row-number">67</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">- 原始材料（raw）——用户访谈原话、数据截图、外部文章原文。一手事实，不改不删，Agent 引用时只能当事实转述、不能解读。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">- 原始材料（raw）——用户访谈原话、数据截图、外部文章原文。一手事实，不改不删，Agent 引用时只能当事实转述、不能解读。</div></div>
    </article>

    <article class="compare-row is-unchanged list"
             id="row-68" data-changed="false">
      <div class="row-meta"><span class="row-number">68</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">- 分析供料（compiled）——基于原始材料的分析、调研、思考。有依据但未拍板。Agent 引用时必须标明&quot;这是某人某日的分析，非团队共识&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">- 分析供料（compiled）——基于原始材料的分析、调研、思考。有依据但未拍板。Agent 引用时必须标明&quot;这是某人某日的分析，非团队共识&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged list"
             id="row-69" data-changed="false">
      <div class="row-meta"><span class="row-number">69</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">- 团队共识（canon）——经过正式流程拍板确认的决策。Agent 可以直接当&quot;当前真相&quot;引用，不需要加任何前缀。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">- 团队共识（canon）——经过正式流程拍板确认的决策。Agent 可以直接当&quot;当前真相&quot;引用，不需要加任何前缀。</div></div>
    </article>

    <article class="compare-row is-unchanged list"
             id="row-70" data-changed="false">
      <div class="row-meta"><span class="row-number">70</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">- 工作过程件（workspace）——PRD 草稿、会议记录、RFC。它们会&quot;毕业&quot;（上线、定稿、归档），但在毕业之前，Agent 必须标明&quot;在变中、未定稿&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">- 工作过程件（workspace）——PRD 草稿、会议记录、RFC。它们会&quot;毕业&quot;（上线、定稿、归档），但在毕业之前，Agent 必须标明&quot;在变中、未定稿&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-72" data-changed="false">
      <div class="row-meta"><span class="row-number">72</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道&quot;这还没定&quot;，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为&quot;幻觉&quot;。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道&quot;这还没定&quot;，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为&quot;幻觉&quot;。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-74" data-changed="false">
      <div class="row-meta"><span class="row-number">74</span><span>03 组织级的记忆：不只是 Agent 个人的事</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用。这确实是一种笨办法。但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用。这确实是一种笨办法。但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法。</div></div>
    </article>

    <article class="compare-row is-changed text"
             id="row-76" data-changed="true">
      <div class="row-meta"><span class="row-number">76</span><span>03 组织级的记忆：不只是 Agent 个人的事</span><span class="change-badge">有修改</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">这套分层和个人记忆的三层其实是同一种思路<mark class="removed">：不是存更多，而是分清楚。</mark>分清楚时效（短期 vs 长期）<mark class="removed">，分清楚</mark>确定性（核心记忆 vs 待检索的历史）<mark class="removed">，分清楚</mark>可信度（拍板的共识 vs 个人的分析）。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">这套分层和个人记忆的三层其实是同一种思路<mark class="added">。存多少之外，还得</mark>分清楚时效（短期 vs 长期）<mark class="added">、</mark>确定性（核心记忆 vs 待检索的历史）<mark class="added">和</mark>可信度（拍板的共识 vs 个人的分析）。</div></div>
    </article>

    <article class="compare-row is-unchanged heading"
             id="row-78" data-changed="false">
      <div class="row-meta"><span class="row-number">78</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">04 没有解决的问题</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">04 没有解决的问题</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-80" data-changed="false">
      <div class="row-meta"><span class="row-number">80</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">说了这么多，有几件事必须坦承还没解决好。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">说了这么多，有几件事必须坦承还没解决好。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-82" data-changed="false">
      <div class="row-meta"><span class="row-number">82</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">Session 闭环的时机。对话结束时应该自动提炼出关键信息写入长期记忆。但&quot;对话结束&quot;本身是个模糊概念。用户可能随时回来。触发太早丢信息，触发太晚等于没触发。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">Session 闭环的时机。对话结束时应该自动提炼出关键信息写入长期记忆。但&quot;对话结束&quot;本身是个模糊概念。用户可能随时回来。触发太早丢信息，触发太晚等于没触发。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-84" data-changed="false">
      <div class="row-meta"><span class="row-number">84</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">核心记忆的写入标准。什么算&quot;稳定偏好&quot;？用户说了一次&quot;我喜欢简洁&quot;算不算？说了三次才算？如果她下周改主意了呢？隐式偏好（每次收到长回答都会说&quot;短一点&quot;）更难捕捉——没有明确的陈述可以被向量检索命中。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">核心记忆的写入标准。什么算&quot;稳定偏好&quot;？用户说了一次&quot;我喜欢简洁&quot;算不算？说了三次才算？如果她下周改主意了呢？隐式偏好（每次收到长回答都会说&quot;短一点&quot;）更难捕捉——没有明确的陈述可以被向量检索命中。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-86" data-changed="false">
      <div class="row-meta"><span class="row-number">86</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有&quot;写入便宜 + 更新严谨 + 检索零 LLM 消耗&quot;三全其美的方案。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有&quot;写入便宜 + 更新严谨 + 检索零 LLM 消耗&quot;三全其美的方案。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-88" data-changed="false">
      <div class="row-meta"><span class="row-number">88</span><span>04 没有解决的问题</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">跨 Agent 的记忆共享。一个团队里有多个 AI 角色。负责客服的 Agent 知道用户发过脾气，负责产品的 Agent 需不需要知道？该共享多少？这个问题今天没有好的答案。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">跨 Agent 的记忆共享。一个团队里有多个 AI 角色。负责客服的 Agent 知道用户发过脾气，负责产品的 Agent 需不需要知道？该共享多少？这个问题今天没有好的答案。</div></div>
    </article>

    <article class="compare-row is-unchanged heading"
             id="row-90" data-changed="false">
      <div class="row-meta"><span class="row-number">90</span><span>最后</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">最后</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">最后</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-92" data-changed="false">
      <div class="row-meta"><span class="row-number">92</span><span>最后</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">记忆是 Agent 产品里最不性感的基础设施。没有人会因为&quot;你的 AI 记住了我上周说的话&quot;而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">记忆是 Agent 产品里最不性感的基础设施。没有人会因为&quot;你的 AI 记住了我上周说的话&quot;而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-94" data-changed="false">
      <div class="row-meta"><span class="row-number">94</span><span>最后</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">那位日本音乐人最后说的&quot;什么都积累不起来&quot;，其实是对整个 Agent 行业的拷问。如果 AI 没有可靠的记忆，它就只能是一个每次见面都要重新介绍自己的陌生人。不管它的推理能力多强、工具调用多快，信任就是攒不起来。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">那位日本音乐人最后说的&quot;什么都积累不起来&quot;，其实是对整个 Agent 行业的拷问。如果 AI 没有可靠的记忆，它就只能是一个每次见面都要重新介绍自己的陌生人。不管它的推理能力多强、工具调用多快，信任就是攒不起来。</div></div>
    </article>

    <article class="compare-row is-unchanged text"
             id="row-96" data-changed="false">
      <div class="row-meta"><span class="row-number">96</span><span>最后</span></div>
      <div class="text-cell before"><span class="mobile-label">改前</span><div class="copy">行业正在从&quot;Agent 能做什么&quot;转向&quot;Agent 能记住什么&quot;。这个转变没有 GPT-5 发布那么热闹，但它可能比任何一次模型更新都更决定产品的实际体验。</div></div>
      <div class="text-cell after"><span class="mobile-label">改后</span><div class="copy">行业正在从&quot;Agent 能做什么&quot;转向&quot;Agent 能记住什么&quot;。这个转变没有 GPT-5 发布那么热闹，但它可能比任何一次模型更新都更决定产品的实际体验。</div></div>
    </article>
    </section>
  </main>
  <footer class="footer"><div class="shell"><strong>案例说明</strong><p>本页展示的是这次对话中已经生成的改稿，作为新版 skill 的对照页示例。新版流程要求先展示阶段一报告，收到用户回复后才制作改稿；本页不代表可以跳过这一步。检测数字来自规则脚本，需结合正文复核误报。</p></div></footer>
  <script>
    const panel=document.getElementById('compare');
    const changed=[...document.querySelectorAll('.compare-row.is-changed')];
    const changesBtn=document.getElementById('changesBtn');
    const allBtn=document.getElementById('allBtn');
    let focusIndex=-1;
    function setMode(only){panel.classList.toggle('only-changes',only);changesBtn.classList.toggle('active',only);allBtn.classList.toggle('active',!only);changesBtn.setAttribute('aria-pressed',String(only));allBtn.setAttribute('aria-pressed',String(!only));}
    function move(delta){if(!changed.length)return;focusIndex=(focusIndex+delta+changed.length)%changed.length;changed.forEach(el=>el.classList.remove('focus-row'));const target=changed[focusIndex];target.classList.add('focus-row');target.scrollIntoView({behavior:'smooth',block:'start'});}
    changesBtn.addEventListener('click',()=>setMode(true));
    allBtn.addEventListener('click',()=>setMode(false));
    document.getElementById('prevBtn').addEventListener('click',()=>move(-1));
    document.getElementById('nextBtn').addEventListener('click',()=>move(1));
  </script>
</body>
</html>
```


---

## Inlined file: `examples/agent-memory-case/04-复测结论.md`

```markdown
# 阶段三｜改后复测结论

本轮只改了 11 个段落。标题、段落顺序、分类清单、人物引文、关键数字和三个记忆层级保持原样。以下数字来自同一版 `detect.py` 对原稿与改稿的检测；它们是辅助检查，不等于文章质量分数。

| 检查项 | 改前 | 改后 | 复核结论 |
|---|---:|---:|---|
| “不是 A 而是 B”对举 | 2 处 | 0 处 | 两处套式转折已处理，原意保留。 |
| 密集并列 | 10 处 | 4 处 | 正文 6 处已处理；剩余 4 处在文件分类清单内，按规则保留。 |
| 提示语冒号（脚本粗筛） | 3 处 | 2 处 | 剩余是标题和普通引入句；语义判读认定的 4 处结论提示冒号已逐一改写。 |
| 过长前置定语（脚本粗筛） | 1 处 | 1 处 | 开头一句是误报，不为了清零硬改。 |
| 相邻句同构 / 百段 | 8.7 | 4.35 | 第 45 行三句比喻的句法已打散，喻体保留。 |
| 三句同构 / 百段 | 2.17 | 0 | 原来的高度同构三连已处理。 |
| 句长起伏（CV） | 0.559 | 0.545 | 变化很小，没有刻意制造长短参差。 |

## 人工复核

- 原稿与改稿均为 96 行；11 行发生变化，章节和段落位置未变。
- 10 小时、30 美元、9 分钟、0.9169、约 0.68、最近 7 天、79%、40–50 万日元等关键数字仍在改稿中。
- “这意味着什么”、清单引子和小标题编号按规则保留。比喻与引文本轮未作为待清除对象。
- 脚本把纯文本小节标题记为“0 个小标题”；原文实际有“01”至“04”和“最后”。因此不要用该指标判断本文有没有结构。

阅读具体改动请打开 [左右对照页](03-左右对照.html)；需要复制成稿请使用 [改后全文](02-改后全文.md)。
```


---

## Inlined file: `examples/agent-memory-case/README.md`

```markdown
# Lieflat Less AI Tone｜完整案例

文章：《Agent 的记忆问题：为什么你的 AI 助手总在失忆》

这个文件夹把同一篇文章的改前检测、建议、改稿、左右对照和复测放在一起，供阅读或作为 skill 工作流示例。

| 阶段 | 产出 | 用途 |
|---|---|---|
| 原始输入 | [原稿](00-原稿.md) | 核对事实和文字起点。 |
| 阶段一：改前检测 | [检测结果与修改建议](01-改前检测与修改建议.md) | 列出脚本与语义指标、研究参照、原文例句、具体改法和保留范围；这一阶段应等待用户回复。 |
| 阶段二：改写 | [改后全文](02-改后全文.md) | 用户回复后交付可直接使用的文章。 |
| 阶段二：对照 | [左右两列 HTML 对照页](03-左右对照.html) | 逐段查看删去和新增的文字，可切换“仅看修改 / 查看全文”。 |
| 阶段三：复测 | [复测结论](04-复测结论.md) | 核对剩余命中、误报和内容守恒。 |

附录数据：[改前脚本检测](数据-改前检测.json) · [逐条语义判读](数据-语义判读.json) · [改后脚本复测](数据-改后复测.json)

**时间顺序说明**：这篇改稿是在本次对话早些时候生成的；之后 skill 的流程才调整为“展示检测与建议，等用户回复，再改写”。本案例把已有原稿与改稿整理为阶段产出，方便检视新版流程。它不表示新流程可以跳过用户回复。
```


---

## Inlined file: `examples/agent-memory-case/数据-改前检测.json`

```json
{
 "meta": {
  "篇数": 1,
  "万汉字": 0.26,
  "段数": 46,
  "小标题数": 0
 },
 "density": {
  "翻案腔": 0.763,
  "提示语冒号": 1.145,
  "起手式": 0.0,
  "当…时从句": 0.0,
  "前置话题壳": 0.0,
  "句首连接词": 0.0,
  "顿号并列≥3": 3.817,
  "过长前置定语": 0.382,
  "拟人化喻体": 0.0,
  "概括替代(已否决)": 0.0,
  "序数词小标题(已否决)": 0.0,
  "「这意味着」复述(已否决)": 0.382,
  "空转句引列表(已否决)": 0.763
 },
 "char_density": {
  "破折号": 3.053,
  "分号": 0.763,
  "引号": 0.0
 },
 "hits": {
  "翻案腔": [
   {
    "file": "article.md",
    "line": 13,
    "excerpt": "不是冰箱的容量，而是"
   },
   {
    "file": "article.md",
    "line": 76,
    "excerpt": "不是存更多，而是"
   }
  ],
  "提示语冒号": [
   {
    "file": "article.md",
    "line": 1,
    "excerpt": "问题："
   },
   {
    "file": "article.md",
    "line": 49,
    "excerpt": "问题："
   },
   {
    "file": "article.md",
    "line": 63,
    "excerpt": "问题："
   }
  ],
  "起手式": [],
  "当…时从句": [],
  "前置话题壳": [],
  "句首连接词": [],
  "顿号并列≥3": [
   {
    "file": "article.md",
    "line": 13,
    "excerpt": "而是你把它放在了哪层、贴没贴标签、以及你打开冰箱门时眼睛先看哪"
   },
   {
    "file": "article.md",
    "line": 15,
    "excerpt": "能不能把对的内容、以对的形式、以对的顺序送进 LLM\""
   },
   {
    "file": "article.md",
    "line": 21,
    "excerpt": "用户说过的语气、上下文、条件限定"
   },
   {
    "file": "article.md",
    "line": 25,
    "excerpt": " Agent 自己决定搜什么、搜几次、用不用搜到的内容（类似 Le"
   },
   {
    "file": "article.md",
    "line": 39,
    "excerpt": "比如用户的沟通风格偏好、团队的技术栈、几个绝对不能碰的红线"
   },
   {
    "file": "article.md",
    "line": 47,
    "excerpt": "对于免费用户、轻量对话、快速响应场景"
   },
   {
    "file": "article.md",
    "line": 67,
    "excerpt": "料（raw）——用户访谈原话、数据截图、外部文章原文"
   },
   {
    "file": "article.md",
    "line": 68,
    "excerpt": "ed）——基于原始材料的分析、调研、思考"
   },
   {
    "file": "article.md",
    "line": 70,
    "excerpt": "space）——PRD 草稿、会议记录、RFC"
   },
   {
    "file": "article.md",
    "line": 70,
    "excerpt": "它们会\"毕业\"（上线、定稿、归档）"
   }
  ],
  "过长前置定语": [
   {
    "file": "article.md",
    "line": 3,
    "excerpt": "一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划"
   }
  ],
  "拟人化喻体": [],
  "概括替代(已否决)": [],
  "序数词小标题(已否决)": [],
  "「这意味着」复述(已否决)": [
   {
    "file": "article.md",
    "line": 21,
    "excerpt": "这意味着"
   }
  ],
  "空转句引列表(已否决)": [
   {
    "file": "article.md",
    "line": 35,
    "excerpt": "现在的做法是分三层来解决："
   },
   {
    "file": "article.md",
    "line": 65,
    "excerpt": "在内部把团队空间里的所有文件按可信度分了四层："
   }
  ]
 },
 "syn_hits": [],
 "structure": {
  "句长CV": 0.559,
  "节长CV": null,
  "小标题/千字": 0.0,
  "两句同构/百段": 8.7,
  "三句同构/百段": 2.17,
  "mtld粗估": 1377
 }
}
```


---

## Inlined file: `examples/agent-memory-case/数据-改后复测.json`

```json
{
 "meta": {
  "篇数": 1,
  "万汉字": 0.26,
  "段数": 46,
  "小标题数": 0
 },
 "density": {
  "翻案腔": 0.0,
  "提示语冒号": 0.765,
  "起手式": 0.0,
  "当…时从句": 0.0,
  "前置话题壳": 0.0,
  "句首连接词": 0.0,
  "顿号并列≥3": 1.53,
  "过长前置定语": 0.383,
  "拟人化喻体": 0.0,
  "概括替代(已否决)": 0.0,
  "序数词小标题(已否决)": 0.0,
  "「这意味着」复述(已否决)": 0.383,
  "空转句引列表(已否决)": 0.765
 },
 "char_density": {
  "破折号": 3.06,
  "分号": 0.765,
  "引号": 0.0
 },
 "hits": {
  "翻案腔": [],
  "提示语冒号": [
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 1,
    "excerpt": "问题："
   },
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 63,
    "excerpt": "问题："
   }
  ],
  "起手式": [],
  "当…时从句": [],
  "前置话题壳": [],
  "句首连接词": [],
  "顿号并列≥3": [
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 67,
    "excerpt": "料（raw）——用户访谈原话、数据截图、外部文章原文"
   },
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 68,
    "excerpt": "ed）——基于原始材料的分析、调研、思考"
   },
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 70,
    "excerpt": "space）——PRD 草稿、会议记录、RFC"
   },
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 70,
    "excerpt": "它们会\"毕业\"（上线、定稿、归档）"
   }
  ],
  "过长前置定语": [
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 3,
    "excerpt": "一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划"
   }
  ],
  "拟人化喻体": [],
  "概括替代(已否决)": [],
  "序数词小标题(已否决)": [],
  "「这意味着」复述(已否决)": [
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 21,
    "excerpt": "这意味着"
   }
  ],
  "空转句引列表(已否决)": [
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 35,
    "excerpt": "现在的做法是分三层来解决："
   },
   {
    "file": "Agent的记忆问题_去AI味版.md",
    "line": 65,
    "excerpt": "在内部把团队空间里的所有文件按可信度分了四层："
   }
  ]
 },
 "syn_hits": [],
 "structure": {
  "句长CV": 0.545,
  "节长CV": null,
  "小标题/千字": 0.0,
  "两句同构/百段": 4.35,
  "三句同构/百段": 0.0,
  "mtld粗估": 1528
 }
}
```


---

## Inlined file: `examples/agent-memory-case/数据-语义判读.json`

```json
{
  "meta": {
    "n_candidates": 85,
    "n_rename": 33,
    "n_cohesion": 36,
    "n_colon": 15,
    "n_iso3": 1,
    "truncated": false
  },
  "rename": [
    {
      "type": "rename",
      "file": "article.md",
      "line": 3,
      "para": "一个日本音乐人花了 10 小时向 AI 倾诉她的全部计划，第二天付了 30 美元。付费后 9 分钟，她发现 AI 把一切都忘了。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 7,
      "para": "这不是个案。几乎所有做 Agent 产品的团队，都在面对同一个尴尬事实：用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过\"我会记住\"。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 9,
      "para": "行业里有个热闹的话题叫\"Agent Memory\"。LangChain 在做 OpenWiki Brains，OriginTrail 在做 agent 共享记忆系统，几乎每家 AI 公司都声称自己\"解决了记忆问题\"。但仔细看会发现，大多数方案在解决的其实是一个错误的问题。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 13,
      "para": "把冰箱想象成你的大脑。你从超市买回来的东西（新对话里获得的信息），确实需要一个地方放。但真正决定你明天做饭时能不能找到那包虾仁的，不是冰箱的容量，而是你把它放在了哪层、贴没贴标签、以及你打开冰箱门时眼睛先看哪里。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 15,
      "para": "\"Agent Memory\"这个名字把所有人的注意力引向了\"怎么存\"，但真正决定效果的是\"在回答某个具体问题时，能不能把对的内容、以对的形式、以对的顺序送进 LLM\"。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 17,
      "para": "研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案。结论有点反直觉。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 19,
      "para": "在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高。BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 21,
      "para": "这意味着什么？那些花大力气做\"记忆提炼\"的方案（用 LLM 把对话压缩成事实卡片、再存进向量数据库），其实在压缩的过程中把关键细节丢掉了。用户说过的语气、上下文、条件限定，压缩完全没了。等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 23,
      "para": "评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 25,
      "para": "这条结论还有一个重要的边界条件。如果在\"读\"的阶段让 Agent 自己决定搜什么、搜几次、用不用搜到的内容（类似 Letta 的做法），那压缩造成的损失可以被补回来。但如果压缩完就存着、等被动检索来命中，错过就是错过了。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 27,
      "para": "所以问题其实不是\"怎么让 AI 记住更多\"。问题是\"怎么在对的时刻把对的信息递到 AI 手里\"。存只是第一步，取才是关键。",
      "label": "1组",
      "confidence": "高",
      "reason": "“把对的信息递到 AI 手里”和“取”指同一检索动作，换了实义说法。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 31,
      "para": "回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂：每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 33,
      "para": "这像什么呢？像一个公司里没有交接制度。你的同事昨天跟客户聊了三小时，今天轮到你接班，但他什么都没留下。客户打来电话，你只能说\"您好，请问您是哪位？\"",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 37,
      "para": "短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次。它回答的是\"最近在忙什么\"。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 39,
      "para": "核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入。它是\"我不问你也应该知道的事\"。比如用户的沟通风格偏好、团队的技术栈、几个绝对不能碰的红线。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 41,
      "para": "档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询。它是\"我们之前讨论过的所有事\"。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 45,
      "para": "因为三层对应的是三种完全不同的调用时机。短期记忆像工位上的便利贴，抬头就看见；核心记忆像你的身份证，走到哪里都带着；档案记忆像公司的文件柜，知道要找什么的时候才去翻。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 47,
      "para": "把所有记忆都放一层的方案确实存在。测试里它的分数也确实最高（LoCoMo 评测中 generic-roster 方案以 79% 的 pass rate 排第一）。但代价是每次对话要消耗一万多 token 的上下文。对于免费用户、轻量对话、快速响应场景，这个成本完全不可接受。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 49,
      "para": "核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测\"用户问了一个问题，系统能不能从历史里找到答案\"。但核心记忆解决的是完全不同的一个问题：\"用户什么都没问，Agent 也应该知道什么。\"这个维度在任何现有评测里都无法被测到。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 51,
      "para": "Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（\"必达\"），我被之前的 AI 伤过所以对\"忘事\"零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 57,
      "para": "到目前为止我们讨论的都是单个 Agent 的记忆。但在一个团队协作的场景里，问题会升级一个维度。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 59,
      "para": "一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI：\"这个功能为什么要这么做？\"AI 应该引用哪个版本？",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 61,
      "para": "如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么？误导。如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么？不信任。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 72,
      "para": "为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道\"这还没定\"，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为\"幻觉\"。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 74,
      "para": "把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用。这确实是一种笨办法。但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 76,
      "para": "这套分层和个人记忆的三层其实是同一种思路：不是存更多，而是分清楚。分清楚时效（短期 vs 长期），分清楚确定性（核心记忆 vs 待检索的历史），分清楚可信度（拍板的共识 vs 个人的分析）。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 82,
      "para": "Session 闭环的时机。对话结束时应该自动提炼出关键信息写入长期记忆。但\"对话结束\"本身是个模糊概念。用户可能随时回来。触发太早丢信息，触发太晚等于没触发。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 84,
      "para": "核心记忆的写入标准。什么算\"稳定偏好\"？用户说了一次\"我喜欢简洁\"算不算？说了三次才算？如果她下周改主意了呢？隐式偏好（每次收到长回答都会说\"短一点\"）更难捕捉——没有明确的陈述可以被向量检索命中。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 86,
      "para": "写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有\"写入便宜 + 更新严谨 + 检索零 LLM 消耗\"三全其美的方案。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 88,
      "para": "跨 Agent 的记忆共享。一个团队里有多个 AI 角色。负责客服的 Agent 知道用户发过脾气，负责产品的 Agent 需不需要知道？该共享多少？这个问题今天没有好的答案。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 92,
      "para": "记忆是 Agent 产品里最不性感的基础设施。没有人会因为\"你的 AI 记住了我上周说的话\"而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 94,
      "para": "那位日本音乐人最后说的\"什么都积累不起来\"，其实是对整个 Agent 行业的拷问。如果 AI 没有可靠的记忆，它就只能是一个每次见面都要重新介绍自己的陌生人。不管它的推理能力多强、工具调用多快，信任就是攒不起来。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    },
    {
      "type": "rename",
      "file": "article.md",
      "line": 96,
      "para": "行业正在从\"Agent 能做什么\"转向\"Agent 能记住什么\"。这个转变没有 GPT-5 发布那么热闹，但它可能比任何一次模型更新都更决定产品的实际体验。",
      "label": "0组",
      "confidence": "高",
      "reason": "段内的不同说法各指不同内容，或只是代词、比喻、普通回指；无需作同一概念的实义等同连接。"
    }
  ],
  "cohesion": [
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 5,
      "prev_tail": "付费后 9 分钟，她发现 AI 把一切都忘了",
      "next_head": "她留下的最后一句话是：\"結局何も積み重なっていかない",
      "label": "明确承接",
      "confidence": "高",
      "reason": "同一事件从失忆直接接到当事人的感受。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 7,
      "prev_tail": "\"（最终什么都积累不起来",
      "next_head": "这不是个案",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从个案转为行业判断，话题相关但层级突然变大。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 9,
      "prev_tail": "金鱼好歹没有给用户许诺过\"我会记住\"",
      "next_head": "行业里有个热闹的话题叫\"Agent Memory\"",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从用户体验转到行业方案，中间缺少承接。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 13,
      "prev_tail": "但仔细看会发现，大多数方案在解决的其实是一个错误的问题",
      "next_head": "把冰箱想象成你的大脑",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从问题判断直接切到冰箱类比，转换较突然。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 15,
      "prev_tail": "但真正决定你明天做饭时能不能找到那包虾仁的，不是冰箱的容量，而是你把它放在了哪层、贴没贴标签、以及你打开冰箱门时眼睛先看哪里",
      "next_head": "\"Agent Memory\"这个名字把所有人的注意力引向了\"怎么存\"，但真正决定效果的是\"在回答某个具体问题时，能不能把对的内容、以对的形式、以对的顺序送进 LLM\"",
      "label": "明确承接",
      "confidence": "高",
      "reason": "冰箱类比的存放与取用直接接到记忆系统的存与取。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 17,
      "prev_tail": "\"Agent Memory\"这个名字把所有人的注意力引向了\"怎么存\"，但真正决定效果的是\"在回答某个具体问题时，能不能把对的内容、以对的形式、以对的顺序送进 LLM\"",
      "next_head": "研发团队做了一轮系统评测，对比了市面上六大流派的记忆方案",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从论点转到评测来源，有关联但切换了叙述对象。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 19,
      "prev_tail": "结论有点反直觉",
      "next_head": "在相同的测试条件下，最简单的做法（保留原始对话文本 + 用关键词搜索）跑出来的分数，比绝大多数精心设计的复杂工程都高",
      "label": "明确承接",
      "confidence": "高",
      "reason": "“反直觉”的结论随即由最简单方案表现更好来解释。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 21,
      "prev_tail": "BM25，一个诞生于上世纪的文本检索算法，在三轮评测里稳居前列",
      "next_head": "这意味着什么",
      "label": "明确承接",
      "confidence": "高",
      "reason": "BM25 的表现紧接着引出对该表现的解释。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 23,
      "prev_tail": "等到需要调用的时候，检索系统拿到的是一堆干巴巴的结论，失去了原来的温度和精确性",
      "next_head": "评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）",
      "label": "明确承接",
      "confidence": "高",
      "reason": "保留原文的测试分数承接上一段的压缩损失。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 25,
      "prev_tail": "一次性的 LLM 抽取，是明确的负 ROI 动作",
      "next_head": "这条结论还有一个重要的边界条件",
      "label": "明确承接",
      "confidence": "高",
      "reason": "对上一句结论直接补充边界条件。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 27,
      "prev_tail": "但如果压缩完就存着、等被动检索来命中，错过就是错过了",
      "next_head": "所以问题其实不是\"怎么让 AI 记住更多\"",
      "label": "明确承接",
      "confidence": "高",
      "reason": "由主动检索与被动命中的差异概括为取用问题。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 31,
      "prev_tail": "存只是第一步，取才是关键",
      "next_head": "回到那位日本音乐人 Naomi 的故事",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从技术论点回到开头人物，相关但转换较突然。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 33,
      "prev_tail": "上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天",
      "next_head": "这像什么呢",
      "label": "明确承接",
      "confidence": "高",
      "reason": "交接制度的类比承接前一句跨会话信息丢失。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 37,
      "prev_tail": "客户打来电话，你只能说\"您好，请问您是哪位",
      "next_head": "短期记忆（Short-term Memory）——最近 7 天的任务状态摘要，每小时刷新一次",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从交接类比直接进入三层定义，相关但缺中间步骤。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 39,
      "prev_tail": "它回答的是\"最近在忙什么\"",
      "next_head": "核心记忆（Core Memory）——跨对话都稳定适用的偏好和约定，每次对话开始时无条件注入",
      "label": "明确承接",
      "confidence": "高",
      "reason": "从短期记忆定义接到另一层的定义，属于同一清单。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 41,
      "prev_tail": "比如用户的沟通风格偏好、团队的技术栈、几个绝对不能碰的红线",
      "next_head": "档案记忆（Archival Memory）——全历史对话的向量检索，需要时主动查询",
      "label": "明确承接",
      "confidence": "高",
      "reason": "从核心记忆定义接到档案记忆定义，属于同一清单。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 45,
      "prev_tail": "它是\"我们之前讨论过的所有事\"",
      "next_head": "因为三层对应的是三种完全不同的调用时机",
      "label": "明确承接",
      "confidence": "高",
      "reason": "三层定义直接接到各层调用时机。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 47,
      "prev_tail": "档案记忆像公司的文件柜，知道要找什么的时候才去翻",
      "next_head": "把所有记忆都放一层的方案确实存在",
      "label": "明确承接",
      "confidence": "高",
      "reason": "文件柜类比之后讨论把记忆放在一层的替代方案。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 49,
      "prev_tail": "对于免费用户、轻量对话、快速响应场景，这个成本完全不可接受",
      "next_head": "核心记忆（Core Memory）是整套设计里最微妙的一层",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从统一存储成本转向核心记忆的评测缺口，相关但转换较突然。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 51,
      "prev_tail": "\"这个维度在任何现有评测里都无法被测到",
      "next_head": "Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（\"必达\"），我被之前的 AI 伤过所以对\"忘事\"零容忍，我不要你自动去发社交媒体帖子",
      "label": "明确承接",
      "confidence": "高",
      "reason": "核心记忆的评测缺口接到 Naomi 的具体期望。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 53,
      "prev_tail": "这些事不需要我每次都说，你应该记着",
      "next_head": "如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌",
      "label": "明确承接",
      "confidence": "高",
      "reason": "三条期待直接接到如果自动注入的结果。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 57,
      "prev_tail": "如果这三条在她第二天开新对话时被自动注入，信任就不会崩塌",
      "next_head": "到目前为止我们讨论的都是单个 Agent 的记忆",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从个人记忆转到组织记忆，主题相关但跨层级。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 59,
      "prev_tail": "但在一个团队协作的场景里，问题会升级一个维度",
      "next_head": "一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策",
      "label": "明确承接",
      "confidence": "高",
      "reason": "团队场景的判断直接由 PM 案例展开。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 61,
      "prev_tail": "\"AI 应该引用哪个版本",
      "next_head": "如果它引用了一段还在讨论中的草稿，当成定论告诉研发，后果是什么",
      "label": "明确承接",
      "confidence": "高",
      "reason": "“该引用哪个版本”直接由两种引用错误展开。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 63,
      "prev_tail": "如果它引用了一段已经拍板的共识但没标明来源，研发追问的时候 AI 说不出依据是什么，后果是什么",
      "next_head": "这是一个更底层的问题：团队的知识也需要\"记忆层级\"",
      "label": "明确承接",
      "confidence": "高",
      "reason": "引用草稿与共识的风险概括为团队知识层级问题。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 65,
      "prev_tail": "这是一个更底层的问题：团队的知识也需要\"记忆层级\"",
      "next_head": "在内部把团队空间里的所有文件按可信度分了四层：",
      "label": "明确承接",
      "confidence": "高",
      "reason": "团队知识层级问题直接接到四层文件分类。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 72,
      "prev_tail": "在内部把团队空间里的所有文件按可信度分了四层：",
      "next_head": "为什么要这么做",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从清单引子跳过清单内容接到“为什么”，候选接口不完整。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 74,
      "prev_tail": "回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为\"幻觉\"",
      "next_head": "把可信度直接编码进目录位置，Agent 看到文件在哪一层就知道能不能当真相引用",
      "label": "明确承接",
      "confidence": "高",
      "reason": "错误引用周会草稿后直接介绍目录可信度的处理方式。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 76,
      "prev_tail": "但在 AI 还不能自己判断信息可靠性的今天，笨办法是唯一可靠的办法",
      "next_head": "这套分层和个人记忆的三层其实是同一种思路：不是存更多，而是分清楚",
      "label": "明确承接",
      "confidence": "高",
      "reason": "目录分层的做法直接接到它与个人记忆分层的关系。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 82,
      "prev_tail": "分清楚时效（短期 vs 长期），分清楚确定性（核心记忆 vs 待检索的历史），分清楚可信度（拍板的共识 vs 个人的分析）",
      "next_head": "Session 闭环的时机",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从分层原则转到 Session 时机，相关但换了讨论点。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 84,
      "prev_tail": "触发太早丢信息，触发太晚等于没触发",
      "next_head": "核心记忆的写入标准",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从闭环时机转到写入标准，属于问题清单的下一项。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 86,
      "prev_tail": "隐式偏好（每次收到长回答都会说\"短一点\"）更难捕捉——没有明确的陈述可以被向量检索命中",
      "next_head": "写入成本与检索效果的永恒矛盾",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从隐式偏好转到成本和效果，属于问题清单的下一项。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 88,
      "prev_tail": "没有\"写入便宜 + 更新严谨 + 检索零 LLM 消耗\"三全其美的方案",
      "next_head": "跨 Agent 的记忆共享",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从写入成本转到跨 Agent 共享，属于问题清单的下一项。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 92,
      "prev_tail": "这个问题今天没有好的答案",
      "next_head": "记忆是 Agent 产品里最不性感的基础设施",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从未解决问题转到总结，段落功能发生转换。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 94,
      "prev_tail": "但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任",
      "next_head": "那位日本音乐人最后说的\"什么都积累不起来\"，其实是对整个 Agent 行业的拷问",
      "label": "明确承接",
      "confidence": "高",
      "reason": "信任问题直接接到开头人物的评价。"
    },
    {
      "type": "cohesion",
      "file": "article.md",
      "line": 96,
      "prev_tail": "不管它的推理能力多强、工具调用多快，信任就是攒不起来",
      "next_head": "行业正在从\"Agent 能做什么\"转向\"Agent 能记住什么\"",
      "label": "有关但转换突然",
      "confidence": "高",
      "reason": "从个人信任转到行业趋势，相关但层级转换。"
    }
  ],
  "colon": [
    {
      "type": "colon",
      "file": "article.md",
      "line": 1,
      "colon_before": "Agent 的记忆问题",
      "colon_after": "为什么你的 AI 助手总在失忆",
      "sentence": "Agent 的记忆问题：为什么你的 AI 助手总在失忆",
      "label": "标题时间比例元数据或版式用途",
      "confidence": "高",
      "reason": "文章标题中的主副题分隔。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 5,
      "colon_before": "她留下的最后一句话是",
      "colon_after": "\"結局何も積み重なっていかない。\"（最终什么都积累不起来。）",
      "sentence": "她留下的最后一句话是：\"結局何も積み重なっていかない。\"（最终什么都积累不起来。）",
      "label": "引语或人物发言",
      "confidence": "高",
      "reason": "“她留下的最后一句话是”引出当事人的原话。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 7,
      "colon_before": "都在面对同一个尴尬事实",
      "colon_after": "用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过\"我会记住\"。",
      "sentence": "这不是个案。几乎所有做 Agent 产品的团队，都在面对同一个尴尬事实：用户把 AI 当伙伴来信任，但 AI 的记忆力连一条金鱼都不如。金鱼好歹没有给用户许诺过\"我会记住\"。",
      "label": "结论提示",
      "confidence": "高",
      "reason": "冒号前已断言团队面对同一个尴尬事实，后面展开该判断。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 23,
      "colon_before": "评测数据很清楚",
      "colon_after": "保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LL",
      "sentence": "评测数据很清楚：保留原文的方案（MemMachine 得分 0.9169）显著高于事实提取流派（Mem0 约 0.68）。一次性的 LLM 抽取，是明确的负 ROI 动作。",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“评测数据很清楚”仅作引入，并未给出独立结论。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 29,
      "colon_before": "02 三层记忆",
      "colon_after": "从\"失忆\"到\"知道该记什么\"",
      "sentence": "02 三层记忆：从\"失忆\"到\"知道该记什么\"",
      "label": "标题时间比例元数据或版式用途",
      "confidence": "高",
      "reason": "章节标题中的主副题分隔。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 31,
      "colon_before": "技术层面的原因其实不复杂",
      "colon_after": "每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递",
      "sentence": "回到那位日本音乐人 Naomi 的故事。她的 AI 助手为什么会在一夜之间忘掉所有？技术层面的原因其实不复杂：每次开新对话（Session）时，AI 看到的是一张白纸。上一次对话的上下文消失了，没有任何机制把昨天聊过的关键信息传递到今天。",
      "label": "结论提示",
      "confidence": "高",
      "reason": "冒号前断言技术原因不复杂，后面展开原因。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 49,
      "colon_before": "但核心记忆解决的是完全不同的一个问题",
      "colon_after": "\"用户什么都没问，Agent 也应该知道什么。\"这个维度在任何现有评测里都无法被测到。",
      "sentence": "核心记忆（Core Memory）是整套设计里最微妙的一层。现有的 benchmark 全部在测\"用户问了一个问题，系统能不能从历史里找到答案\"。但核心记忆解决的是完全不同的一个问题：\"用户什么都没问，Agent 也应该知道什么。\"这个维度",
      "label": "结论提示",
      "confidence": "高",
      "reason": "冒号前断言核心记忆解决另一个问题，后面展开该问题。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 51,
      "colon_before": "Naomi 的期望其实很简单",
      "colon_after": "我告诉过你我的月收入目标是 40-50 万日元（\"必达\"），我被之前的 AI 伤过所以对\"忘事\"零容忍，我不要你自动去发",
      "sentence": "Naomi 的期望其实很简单：我告诉过你我的月收入目标是 40-50 万日元（\"必达\"），我被之前的 AI 伤过所以对\"忘事\"零容忍，我不要你自动去发社交媒体帖子。这些事不需要我每次都说，你应该记着。",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“期望很简单”引出具体期望，前半句未提出独立结论。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 55,
      "colon_before": "03 组织级的记忆",
      "colon_after": "不只是 Agent 个人的事",
      "sentence": "03 组织级的记忆：不只是 Agent 个人的事",
      "label": "标题时间比例元数据或版式用途",
      "confidence": "高",
      "reason": "章节标题中的主副题分隔。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 59,
      "colon_before": "新加入的研发同事问 AI",
      "colon_after": "\"这个功能为什么要这么做？\"AI 应该引用哪个版本？",
      "sentence": "一个 PM 和 AI 讨论了两周的产品方向，形成了一系列判断和决策。这些判断有的已经拍板确认了，有的还只是个人思考。新加入的研发同事问 AI：\"这个功能为什么要这么做？\"AI 应该引用哪个版本？",
      "label": "引语或人物发言",
      "confidence": "高",
      "reason": "“研发同事问 AI”引出直接提问。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 63,
      "colon_before": "这是一个更底层的问题",
      "colon_after": "团队的知识也需要\"记忆层级\"。",
      "sentence": "这是一个更底层的问题：团队的知识也需要\"记忆层级\"。",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“更底层的问题”是未说明内容的引入，不是独立结论。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 72,
      "colon_before": "回到 Naomi 的故事",
      "colon_after": "她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为\"幻觉\"。",
      "sentence": "为什么要这么做？因为 Agent 不像人，人读一份草稿的时候自然知道\"这还没定\"，但 AI 读到文字就会当成事实去用。回到 Naomi 的故事：她的 AI 读到一份周会准备草稿，把上面的数字当成已确认的分析结论来引用，结果被用户当场识别为\"",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“回到 Naomi 的故事”引出例子，并非结论性判断。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 76,
      "colon_before": "这套分层和个人记忆的三层其实是同一种思路",
      "colon_after": "不是存更多，而是分清楚。分清楚时效（短期 vs 长期），分清楚确定性（核心记忆 vs 待检索的历史），分清楚可信度（拍板",
      "sentence": "这套分层和个人记忆的三层其实是同一种思路：不是存更多，而是分清楚。分清楚时效（短期 vs 长期），分清楚确定性（核心记忆 vs 待检索的历史），分清楚可信度（拍板的共识 vs 个人的分析）。",
      "label": "结论提示",
      "confidence": "高",
      "reason": "冒号前断言组织与个人分层思路相同，后面解释相同之处。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 86,
      "colon_before": "评测数据揭示了一条行业级规律",
      "colon_after": "写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入",
      "sentence": "写入成本与检索效果的永恒矛盾。评测数据揭示了一条行业级规律：写入越严谨（多次 LLM 分析、构建知识图谱）的方案，在数据量大的时候越容易崩溃。四个复杂方案在长对话测试中全部因为写入超时而直接失败。没有\"写入便宜 + 更新严谨 + 检索零 L",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“揭示了一条规律”引出规律内容，本身未提出结论。"
    },
    {
      "type": "colon",
      "file": "article.md",
      "line": 92,
      "colon_before": "但它决定了一个根本性的东西",
      "colon_after": "AI 和人之间能不能真正积累信任。",
      "sentence": "记忆是 Agent 产品里最不性感的基础设施。没有人会因为\"你的 AI 记住了我上周说的话\"而发一条朋友圈。但它决定了一个根本性的东西：AI 和人之间能不能真正积累信任。",
      "label": "其他正文冒号",
      "confidence": "高",
      "reason": "“根本性的东西”引出所指内容，本身未提出结论。"
    }
  ],
  "iso3": [
    {
      "line": 45,
      "sents": [
        "短期记忆像工位上的便利贴，抬头就看见",
        "核心记忆像你的身份证，走到哪里都带着",
        "档案记忆像公司的文件柜，知道要找什么的时候才去翻"
      ],
      "file": "article.md",
      "label": "高度同构",
      "confidence": "高",
      "reason": "三句均为“某类记忆像某物，后接使用方式”，主谓与补充成分逐项对应。"
    }
  ]
}
```


---

## Inlined file: `references/semantic-criteria.md`

```markdown
# 语义层判据（四项）

检测分三层分工：数得出符号的归脚本（detect.py），要理解句意的归语义层（本文件，由会话内 Claude 逐条判断），机器间共识不够的归人审（比喻贴切度，见 SKILL.md 人审区）。

用法：先跑 `python3 scripts/detect.py <文件> --candidates --out <候选.json>`，对候选里的每一条按对应判据给出封闭标签（只能从判据列出的标签中选）+ 置信度（高/中/低）+ 一句话理由。判断完把 `label`/`confidence`/`reason` 三个字段写回该条候选，供 report.py 汇总。

**判断纪律**（来自 43 万次打标的教训）：
- 只按判据判，不按「像不像 AI」的整体感觉判——整体印象会被文风糊弄
- 每条独立判断，不看全文来源（候选里故意不给全文，防止模型靠整体文风猜）
- 拿不准就选判据里的兜底标签，不硬判
- 标签只能从该条判据列出的集合中选，禁止自造标签

---

## 1. 同义重命名（段级）——第一层第 2 条，最强可操作信号

**背景**：同一实体/概念在段内换实义说法，读者要做「X 就是 Y」的等同连接。AI 0.83-0.86 次/段 vs 人类 0.49；≥2 次的重灾段 AI 20.6-22.5% vs 人类 8.4%。**证据注记：Jev 单模型一轮判据，跨模型同向但判据未迭代，稳健性弱于其他三项，复测时优先重跑。**

**候选**：每段一条（`para` 字段）。

**判据**（对每段数「换实义说法」的连接次数；代词、省略不算）：

| 标签 | 判据 |
|---|---|
| 0组 | 段里每个实体/概念从头到尾用同一个（或字面几乎相同的）说法指称，或只出现一次，不存在换说法 |
| 1组 | 有一个实体/概念在段内换了 1 次实义说法，读者需要做 1 次「X 就是 Y」的等同连接 |
| 2组 | 有两个实体/概念各换了说法，或同一个换了 2 次 |
| 3组及以上 | 换说法的连接次数 3 次或更多 |
| 无法判断 | 段落无法分析 |

**典型例**：同一段里「优化／增强／提升／提高」轮着用；「版图→基地→项目→节点→本地制造安排」五个名字叫同一个电池工厂项目。人类会反复用同一个词。

**改写方向**（确认后）：同义链统一回原名词——零信息损失，人类范本即反复用原名的写法。

---

## 2. 衔接方式（段间接口）——第一层第 7 条

**背景**：AI 段段紧扣（明确承接 98.9% vs 人类 95.2%），人类自然跳跃（主题跳转 7.2% vs AI 2.1%）。真正差异不是承接词频率（两侧都低，无害），是**零跳转的背景概率**：≥6 连环 AI 93% 的文章有。连环数的是接口数不是段落数。

**候选**：每个段间接口一条（`prev_tail` = 上段末句，`next_head` = 下段首句）。

**判据**（判 a=prev_tail 到 b=next_head 的衔接方式；若 b 句首有连接词，先检查连接词标示的逻辑关系是否真的成立）：

| 标签 | 判据 |
|---|---|
| 表面有连接词实际关系不清 | b 开头用了连接词（但是/因此/于是/与此同时等），但读完 b 会发现连接词标示的逻辑关系并不成立或很勉强。**优先检查这一条** |
| 明确承接 | 前后围绕同一对象或同一论述关系继续展开，衔接自然，允许用同义词、代词、省略，不要求重复字面词语；有连接词时其逻辑关系也确实成立 |
| 有关但转换突然 | 前后确实有关联（同一话题域），但衔接方式突兀，中间缺了一步过渡，读者需要自己补上跳过的逻辑 |
| 主题跳转缺少说明 | b 换到了和前面基本不相关的新话题，没有任何衔接说明 |
| 无法判断 | 上下文不足以判断 |

**统计口径**：连续「明确承接」的接口数为连环长度；≥6 连环即报告（AI 短文中位 7 连环 vs 人类 2）。

**改写方向**（确认后）：在连环中选 1-2 个接口改成自然跳跃/断裂（人类话题跟着信源走，不替读者预先铺垫）；有连接词但不成立的接口优先处理。

---

## 3. 冒号分类——第一层第 6 条

**背景**：冒号总量人类反而多（δ−0.37/−0.31），只有「结论提示」子类是 AI 2.1-2.2 倍的真信号；「空转提示」反向（人类多一个量级）。

**候选**：正文每个冒号句一条（`colon_before` / `colon_after` / `sentence`）。

**判据**（按优先级从上往下判，命中即停）：

| 标签 | 判据 |
|---|---|
| 引语或人物发言 | 冒号前是人名/称呼+访谈体发言格式，或有「说/表示/写道/提出/宣布」等引出言论的词且紧跟该人物主语。**优先于其他类别** |
| 标题时间比例元数据或版式用途 | 冒号前是标题结构/时间戳/比例数字/来源作者等版式元数据（访谈体「人名：发言」不算，那属上一类） |
| 定义或解释 | 冒号前是术语/概念/功能名称，冒号后给出该术语的定义或具体内容 |
| 空转提示 | 冒号前只是空洞宣布「下面有几点」，不含论断，冒号后是纯列举。**已否决项：人类更多，不改** |
| 结论提示 | 冒号前给出一句独立、明确的结论性判断（含「是/在于/取决于/意味着」等论断谓语），冒号后是对这个结论的展开论证。**唯一真信号** |
| 其他正文冒号 | 不属于以上任何一类的正文冒号，默认落点 |
| 无法判断 | 上下文不足以判断。不要为了给出答案而滥用这一类 |

**典型例**：「这组数字传递出一个残酷的现实：……」——结论宣告+展开。

**改写方向**（确认后，只动「结论提示」类）：删提示语直接写内容，或前半句承接上文时只换标点。

---

## 4. 高度同构三连——第二层（指纹，证据强度弱于第一层）

**背景**：连续三句共用同一句式骨架。宽口径（结构相近即算）无区分力（AI 71.1% vs 人类 56.2%），只有**高度同构**档有 2.76× 差异（AI 29.4% vs 人类 10.7%）——AI 是排得更极端（骨架逐字复刻），不是更爱排比。三连里仅 30% 含顿号列举，七成是三连问句/同款长句的纯句法复用。

**候选**：signature 粗筛出的连续三句组（`sents` 字段三句原文）。粗筛宽（部分同构也收），判读收紧。

**判据**（只判这一组三句，不给全文）：

| 标签 | 判据 |
|---|---|
| 高度同构 | 三句的主语、谓语、宾语、补充成分在句子里的位置基本一一对应，句法框架几乎相同，只是填入的具体词不同 |
| 部分同构 | 句法结构有明显相似（比如都用了同样的主谓框架），但只是部分对应，不是每个成分都对得上，或多出/缺了一部分成分 |
| 只有词语重复句法不同 | 句子间重复了某些词或短语，但整体句法组织（谁是主语、谓语怎么摆放）并不相同 |
| 只有语义并列句法不同 | 句子间只是在内容/意思上构成并列关系（讲的是同类的几件事），但句法结构不同 |
| 无同构关系 | 句法与语义并列上都没有明显的重复或对应关系 |
| 无法判断 | 上下文不足以判断，或句子残缺 |

**典型例**：「叫什么名字？／承载什么功能？／嵌入哪个生态？」——句首各异骨架同款。「服务网络能不能覆盖到我春节回老家的那段路？／车的残值能不能经得起检验？／这家公司出了问题谁来管？」——三连问句。

**改写方向**（确认后）：拆掉其中一句（打破骨架复用），不是删掉一项内容。与顿号罗列分界：顿号管句内塞多项，本条管句间共用骨架。

---

## 汇总口径

判断完四类后按以下口径汇总进报告：

| 指标 | 计算 | 人类参考 | AI 参考 | 显著门槛 |
|---|---|---|---|---|
| 同义重命名 次/段 | Σ(各组标签数) / 段数 | 0.49 | 0.83-0.86 | ≥0.7 或重灾段（≥2组）占比 >15% |
| 衔接连环 | 最长连续「明确承接」接口数 | 中位 2 | 中位 7 | ≥6 连环 |
| 结论冒号占比 | 结论提示 / 正文冒号总数 | 低 | 2.1-2.2× 人类 | 相对比例高即列 B 级 |
| 高度同构三连数 | 「高度同构」标签计数 | 10.7%（占三连组） | 29.4% | 绝对数 ≥2 组即列 B 级 |

四项在 270 对配对语料统计显著（同义重命名为 Jev 单模型判据，稳健性弱于其他三项）。改写仍走 SKILL.md 的白名单+确认流程。
```


---

## Inlined file: `scripts/check-structure.py`

```python
"""段落级结构特征对比：相邻句结构同款、段首零主语评论。

用法：
    python3 scripts/check-structure.py --human <目录...> --ai <目录...>

为什么单独一个脚本：这两项的分母是段数，不是字数。
用「每千字」会被结构差异带偏——AI 平均每篇 10 个小标题、人类 1-2 个，
按字数算问句小标题会虚高 30 倍，换成占小标题比例后差异消失。
涉及结构元素的指标，分母必须是同类元素的总数。
"""
import re
import sys
from pathlib import Path

# 段首评论语：省掉回指成分时读者要翻回上一段
COMMENT = re.compile(
    r"^(?:听起来|看起来|看上去|听上去|说白了|说到底|换句话说|意味着|值得注意|"
    r"不难看出|细看|再看|回过头看|问题在于|原因在于|结果是|有意思的是|"
    r"更重要的是|关键在于|真正的)"
)
# 回指成分：把上文接回来
ANAPHOR = re.compile(r"^(?:这|那|其|此|上面|前面|刚才|以上|该|它|他|她|它们|他们|同样|类似|相比|反过来|但|不过|所以|因此|于是|而|另|除此|与此)")
# 比喻起段（对照项，实测人类更多）
METAPHOR = re.compile(r"^(?:像|就像|好比|好像|仿佛|如同|这就像)")


def paragraphs(text):
    out = []
    for p in text.split("\n"):
        p = p.strip()
        if len(p) < 8 or p.startswith(("#", "|", "```", ">", "- ", "* ", "!", "[")):
            continue
        out.append(p)
    return out


def signature(sent):
    """句子结构指纹：逗号数、有无冒号、有无括号、长度档"""
    return (sent.count("，"), "：" in sent, ("（" in sent or "(" in sent), len(sent) // 15)


def isomorphic(para, n):
    """段内是否有连续 n 句结构指纹相同"""
    sents = [s.strip() for s in re.split(r"[。！？]", para) if len(s.strip()) > 10]
    hits = 0
    for i in range(len(sents) - n + 1):
        sigs = [signature(s) for s in sents[i:i + n]]
        if all(s == sigs[0] for s in sigs) and sigs[0][0] >= 1:
            hits += 1
    return hits


def measure(texts):
    total = iso2 = iso3 = zero = meta = nonfirst = 0
    for t in texts:
        ps = paragraphs(t)
        total += len(ps)
        for i, p in enumerate(ps):
            iso2 += isomorphic(p, 2)
            iso3 += isomorphic(p, 3)
            if METAPHOR.match(p):
                meta += 1
            if i == 0:
                continue
            nonfirst += 1
            if COMMENT.match(p) and not ANAPHOR.match(p):
                zero += 1
    return {
        "段数": total,
        "连续两句同构/百段": iso2 / total * 100 if total else 0,
        "连续三句同构/百段": iso3 / total * 100 if total else 0,
        "段首零主语评论/非首段%": zero / nonfirst * 100 if nonfirst else 0,
        "比喻起段/百段(对照)": meta / total * 100 if total else 0,
    }


def load(dirs):
    out = []
    for d in dirs:
        for f in Path(d).rglob("*.md"):
            if f.parent.name == "_meta":
                continue
            try:
                out.append(f.read_text(encoding="utf-8"))
            except (UnicodeDecodeError, OSError):
                continue
    return out


def main():
    human, ai, cur = [], [], None
    for a in sys.argv[1:]:
        if a == "--human":
            cur = human
        elif a == "--ai":
            cur = ai
        elif cur is not None:
            cur.append(a)
    if not human or not ai:
        print(__doc__)
        return

    groups = []
    for d in human:
        ts = load([d])
        if ts:
            groups.append((f"g{len(groups) + 1}", measure(ts)))
    hm = measure([t for d in human for t in load([d])])
    am = measure(load(ai))

    keys = [k for k in am if k != "段数"]
    print(f"AI {am['段数']} 段，人类 {hm['段数']} 段\n")
    head = f"{'指标':<26}{'AI':>8}{'人类':>8}{'倍率':>7}{'稳定性':>8}"
    print(head)
    print("-" * len(head))
    for k in keys:
        a, h = am[k], hm[k]
        r = a / h if h > 0.001 else float("inf")
        # 各组数值只用来算稳定性，不打印
        vals = [m[k] for _, m in groups]
        spread = max(vals) / max(min(vals), 0.01)
        print(f"{k:<26}{a:>8.2f}{h:>8.2f}{r:>6.2f}×{'稳定' if spread <= 5 else '波动大':>8}")


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/check-translationese.py`

```python
"""统计翻译腔标记在 AI 语料中的出现频率（每千汉字）。

用法：
    python3 scripts/check-translationese.py <语料目录> [更多目录...]

人类语料若不在本机，只能给出 AI 侧绝对频率：
某标记在 AI 文本里都极少出现时，它不可能是 AI 味的判别特征。
BASELINE 是研究已确认有区分力的规则，用同一脚本同一语料测量，作为收录门槛。
"""
import re
import sys
from collections import defaultdict
from pathlib import Path

MARKERS = {
    "被动-抽象": r"被(认为|视为|称为|设计为|应用于|赋予|看作)",
    "受到…的": r"受到[^，。]{0,12}的(关注|影响|重视|挑战)",
    "形式主语": r"(值得注意的是|有必要指出的是|可以说的是|需要指出的是)",
    "存在着/有着": r"(存在着|有着)",
    "当…的时候": r"当[^，。]{2,20}(的时候|时)，",
    "在…的过程中": r"在[^，。]{2,20}(的过程中|的情况下)",
    "如果…的话": r"如果[^，。]{2,20}的话",
    "并列连词密集": r"并且|而且",
    "轻动词": r"(进行|作出|给予|予以)了?[^，。]{0,6}(分析|调整|优化|支持|评估|检查|讨论)",
    "不仅仅是": r"(不仅仅是|远不止是|不过是|无非是)",
    "正是/恰恰是": r"(正是|恰恰是)",
    "复数硬译": r"(一系列的|各种各样的|诸多)",
    "程度直译": r"(在某种程度上|一定程度上|从某种意义上说|在很大程度上|相对而言)",
    "句首连接词": r"(?:^|\n)\s*(然而|因此|此外|与此同时|换言之|总而言之)[，、]",
    "这意味着": r"(这意味着|这表明|这说明|换句话说)",
    "前置话题壳": r"(对于[^，。]{2,15}来说|对[^，。]{2,15}而言|就[^，。]{2,15}而言|在[^，。]{2,12}方面)",
    "扮演角色": r"(扮演|承担)了?[^，。]{0,8}角色",
    "以一种…方式": r"以一种[^，。]{2,12}的(方式|形式)",
    "使得…能够": r"使得?[^，。]{0,12}(能够|可以)",
    "长前置定语": r"(?:一个|一种|一套|这种|这个)[^，。、；：！？\n]{15,}的[一-鿿]{2,5}",
    "的…的…的连用": r"的[^，。]{1,8}的[^，。]{1,8}的",
}

# 对照基准：研究已确认有区分力的规则，同一脚本同一语料
BASELINE = {
    "[基准]段首序数词": r"(?:^|\n)\s*(首先|其次|再次|最后|第一|第二|第三|一方面|另一方面)",
    "[基准]不是…而是": r"(不是|并非)[^，。]{1,20}(，|)而是",
    "[基准]破折号": r"——",
    # 只匹配提示语+冒号；宽正则（任意汉字+冒号）会把标题、列表、对话一并算进来
    "[基准]提示性冒号": (r"(?:一句话(?:总结|说|概括)|简单说|说白了|总结|小结|结论|核心(?:是|在于|观点)?"
                       r"|关键(?:是|在于)?|重点(?:是)?|原因(?:如下|有|在于)?|问题(?:是|在于)?"
                       r"|答案(?:是)?|本质(?:是|上)?|定义(?:是)?|具体(?:来说|如下|包括)?"
                       r"|举例(?:来说)?|换句话说|也就是说|我的(?:观点|判断|结论)|建议(?:是)?)[：:]"),
}


def model_of(path):
    return re.sub(r"-T\d.*", "", Path(path).stem)


def main():
    dirs = sys.argv[1:]
    if not dirs:
        print(__doc__)
        return
    files = [f for d in dirs for f in Path(d).rglob("*.md") if f.parent.name != "_meta"]
    if not files:
        print(f"找不到语料：{dirs}")
        return

    texts = {f: f.read_text(encoding="utf-8") for f in files}
    joined = "\n".join(texts.values())
    kchars = len(re.findall(r"[一-鿿]", joined)) / 1000
    models = sorted({model_of(f) for f in files})
    print(f"语料 {len(files)} 篇，{kchars/10:.1f} 万汉字，模型 {len(models)} 个：{', '.join(models)}\n")

    # 每模型汉字数，用于分模型频率
    mk = defaultdict(float)
    for f, t in texts.items():
        mk[model_of(f)] += len(re.findall(r"[一-鿿]", t)) / 1000

    rows = []
    for name, pat in {**MARKERS, **BASELINE}.items():
        rx = re.compile(pat)
        total = len(rx.findall(joined))
        docs = sum(1 for t in texts.values() if rx.search(t))
        per_model = {m: len(rx.findall("\n".join(t for f, t in texts.items() if model_of(f) == m))) / mk[m]
                     for m in models}
        rows.append((total / kchars, total, docs, name, per_model))
    rows.sort(reverse=True)

    head = f"{'标记':<16}{'每千字':>8}{'总数':>7}{'覆盖':>10}  " + "".join(f"{m[:11]:>12}" for m in models)
    print(head)
    print("-" * len(head))
    for per_k, total, docs, name, pm in rows:
        cov = f"{docs}/{len(files)}"
        line = f"{name:<16}{per_k:>8.2f}{total:>7}{cov:>10}  " + "".join(f"{pm[m]:>12.2f}" for m in models)
        print(line)


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/compare-human-ai.py`

```python
"""人类语料 vs AI 语料的规则命中率对比报告。

用法：
    python3 scripts/compare-human-ai.py --human <目录> [更多] --ai <目录> [更多]

为什么要这个脚本：SKILL.md 里的「区分力 ×N」都来自一批已不可用的旧测量，
且切句逻辑有缺陷。本脚本用统一的测量方式同时跑人类侧和 AI 侧，
让每条规则的倍率可复现。倍率 = 人类频率 / AI 频率（<1 表示 AI 用得更多）。
"""
import re
import sys
import collections
from pathlib import Path

# 每条对应 SKILL.md 的一条规则，正则尽量贴规则的触发标记
RULES = {
    "2 翻案腔": r"(?:不是|并非|不在于)[^，。！？\n]{1,20}[，]?(?:而是|而在于)",
    # 原正则禁空格与字母，漏掉「用哪个模型、Team Skill 开关、定时任务」这类并列
    "3 顿号罗列过密": r"[^，。！？；：、\n]{1,14}、[^，。！？；：、\n]{1,14}、[^，。！？；：、\n]{1,14}",
    # 句内同构排比已移出规则：实测人类用得不比 AI 少，保留测量供复查
    "(已删)句内同构-更X": r"更[一-鿿]{1,3}[、，][^，。\n]{0,8}更[一-鿿]{1,3}",
    "(已删)句内同构-同字两项": r"([一-鿿]{1,2})[^，。、\n]{2,12}[、，]\1[^，。、\n]{2,12}",
    # 问句相关的规则已从 SKILL.md 删除，此处不再统计。三轮测量结论都不稳定：
    #   问号总量 —— 人类看似多 2.5 倍，但由个别组贡献，组间不一致
    #   自问自答 —— 倍率 1.03，宽正则还会误抓「？这是另一个问题」这类新起句
    #   小标题问句 —— 每千字 32 倍，换成占小标题比例后 AI 2.7% / 人类最高 3.6%，无差异
    # 教训：涉及结构元素的指标，先确认分母可比。
    "4 破折号": r"——",
    # 只匹配提示语+冒号（引出总结/结论/原因/定义），不匹配对话、标题、列表和普通句中冒号
    "5 提示性冒号": (r"(?:一句话(?:总结|说|概括)|简单说|说白了|总结|小结|结论|核心(?:是|在于|观点)?"
                    r"|关键(?:是|在于)?|重点(?:是)?|原因(?:如下|有|在于)?|问题(?:是|在于)?"
                    r"|答案(?:是)?|本质(?:是|上)?|定义(?:是)?|具体(?:来说|如下|包括)?"
                    r"|举例(?:来说)?|换句话说|也就是说|我的(?:观点|判断|结论)|建议(?:是)?)[：:]"),
    "6 序数词当小标题": r"(?:^|\n)\s*(?:首先|其次|再次|最后|第一|第二|第三|一方面|另一方面)[，、]",
    "(已删)就字": r"就",
    "(已删)很字": r"很",
    "(已删)了字": r"了",
    "(已删)口语连接词": r"但是|其实|不过|就是",
    "9 动词名词化": r"(?:完成|实现|进行|开展)了?(?:对)?[^，。\n]{0,10}的(?:优化|提升|调整|分析|改造|升级)",
    "11 过长前置定语": r"(?:一个|一种|一套|这种|这个)[^，。、；：！？\n]{15,}的[一-鿿]{2,5}",
    "11 当…时": r"当[^，。\n]{2,20}(?<!的时候)时，",
    "11 前置话题壳": r"(?:对于[^，。\n]{2,15}来说|对[^，。\n]{2,15}而言|就[^，。\n]{2,15}而言|在[^，。\n]{2,12}方面)",
    "11 句首连接词": r"(?:^|\n)\s*(?:然而|因此|此外|与此同时|换言之|总而言之)[，、]",
    "11 这意味着": r"(?:这意味着|这表明|这说明|换句话说)",
}


def load(dirs):
    out = []
    for d in dirs:
        for f in Path(d).rglob("*.md"):
            if f.parent.name == "_meta":
                continue
            try:
                out.append(f.read_text(encoding="utf-8"))
            except (UnicodeDecodeError, OSError):
                continue
    return out


def measure(texts):
    joined = "\n".join(texts)
    k = len(re.findall(r"[一-鿿]", joined)) / 1000
    hits = {}
    for name, pat in RULES.items():
        rx = re.compile(pat)
        n = len(rx.findall(joined))
        docs = sum(1 for t in texts if rx.search(t))
        hits[name] = (n / k if k else 0, n, docs)
    return hits, k, len(texts)


def parse_args(argv):
    human, ai, cur = [], [], None
    for a in argv:
        if a == "--human":
            cur = human
        elif a == "--ai":
            cur = ai
        elif cur is not None:
            cur.append(a)
    return human, ai


def main():
    hd, ad = parse_args(sys.argv[1:])
    if not hd or not ad:
        print(__doc__)
        return

    # 每个人类目录单独测，用于判断差异在语料内部是否稳定（不输出各组明细）
    per_author = {}
    for d in hd:
        texts = load([d])
        if texts:
            # 不拿目录名当标签，也不输出各组数值：语料目录常带来源信息，
            # 逐组列出等于公开语料构成。只用来算稳定性。
            per_author[f"g{len(per_author) + 1}"] = measure(texts)
    ha = load(ad)
    if not per_author or not ha:
        print(f"语料为空：human={len(per_author)} 组, ai={len(ha)} 篇")
        return

    all_human = [t for d in hd for t in load([d])]
    hh, hk, hn = measure(all_human)
    ah, ak, an = measure(ha)

    names = list(per_author)
    print(f"人类语料：{hn} 篇，{hk/10:.1f} 万汉字")
    print(f"AI 语料：{an} 篇，{ak/10:.1f} 万汉字\n")

    head = f"{'规则':<18}{'人类':>8}{'AI':>7}{'倍率':>8}{'稳定性':>8}  判读"
    print(head)
    print("-" * (len(head) + 6))

    rows = []
    for name in RULES:
        h, a = hh[name][0], ah[name][0]
        ratio = h / a if a > 0.001 else float("inf")
        rows.append((ratio, name, h, a))

    for ratio, name, h, a in sorted(rows, key=lambda r: r[0]):
        disp = f"{ratio:>7.2f}" if ratio != float("inf") else "      ∞"
        # 各组数值只用来算稳定性，不打印——逐组列出等于公开语料构成
        vals = [per_author[n][0][name][0] for n in names]
        spread = max(vals) / max(min(vals), 0.01)
        stable = "稳定" if spread <= 5 else "波动大"
        if ratio < 0.5:
            verdict = "AI 明显更多 → 值得改"
        elif ratio < 0.8:
            verdict = "AI 略多"
        elif ratio <= 1.25:
            verdict = "无差异 → 不该作为规则"
        elif ratio <= 3:
            verdict = "人类更多"
        else:
            verdict = "人类明显更多 → 方向是补"
        if spread > 5 and ratio > 1.25:
            verdict += "（语料内部差异大，疑体裁）"
        print(f"{name:<18}{h:>8.2f}{a:>7.2f}{disp}{stable:>8}  {verdict}")


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/detect.py`

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""单篇/单目录 AI 味检测报告（去AI味 v2 的第一步，只检测不改写）。

用法：
    python3 scripts/detect.py <文件或目录> [--json] [--max-hits 5]
    python3 scripts/detect.py <文件> --candidates [--out 候选.json]

--candidates 抽取语义层候选（同义重命名段 / 段间衔接接口 / 冒号句 / 三连同构），
交给会话内 Claude 按 references/semantic-criteria.md 判断，结果并入报告。

分级：
    A 机械改    固定句式/标点问题，模型复核后给建议，用户回复后改
    B 建议改    需要句式重组或换说法，模型逐条复核后给建议，用户回复后改
    C 只报告    结构/节奏类分布特征，默认不改
    F 指纹      分模型特征（破折号/分号/引号），解读必须带方向

人类参考值来自两轮实测（见 RESEARCH.md）：
- 第一轮 629 篇对照（5 模型各 60 篇 vs 329 篇人类，不配对）
- 第二轮 270 对同题同事实配对 + 43 万次语义判断
标 [可调] 的阈值是经验值，换语料后应重新标定。
"""
import argparse
import json
import re
import sys
from pathlib import Path

EXTS = {".md", ".txt"}

# ---------------- 正则指标（level, 名称, 模式, 人类参考/千字, 建议） ----------------

REGEX_HITS = [
    ("A", "翻案腔",
     r"(?:不是|并非|不在于|与其说)[^，。！？\n]{1,20}[，]?(?:而是|而在于|不如说)",
     "0.22", "正面直陈：删「不是A」，直接给B。见规则1"),
    ("A", "提示语冒号",
     r"(?:一句话(?:总结|说|概括)|简单说|说白了|总结|小结|结论|核心(?:是|在于|观点)?"
     r"|关键(?:是|在于)?|重点(?:是)?|原因(?:如下|有|在于)?|问题(?:是|在于)?"
     r"|答案(?:是)?|本质(?:是|上)?|具体(?:来说|如下|包括)?"
     r"|举例(?:来说)?|换句话说|也就是说|我的(?:观点|判断|结论)|建议(?:是)?)[：:]",
     "0.08", "删提示语直接写内容；前半句承接上文时只换标点。见规则2"),
    ("A", "起手式",
     r"(?:说白了|说穿了|先说结论)[，,]",
     "0.008", "删掉直接给判断。见规则3"),
    ("A", "当…时从句",
     r"当[^，。\n]{2,20}(?<!的时候)时，",
     "—", "删「当」和「时」，让从句直接作前一分句。见规则4"),
    ("A", "前置话题壳",
     r"(?:对于[^，。\n]{2,15}来说|对[^，。\n]{2,15}而言|就[^，。\n]{2,15}而言|在[^，。\n]{2,12}方面)",
     "—", "对象直接放到主语位，删壳子。见规则4"),
    ("A", "句首连接词",
     r"(?:^|\n)\s{0,3}(?:然而|因此|此外|与此同时|换言之|总而言之)[，、]",
     "—", "移到主语后，或换「不过」「其实」。见规则4"),
    ("B", "顿号并列≥3",
     r"[^，。！？；：、\n]{1,14}、[^，。！？；：、\n]{1,14}、[^，。！？；：、\n]{1,14}",
     "1.78", "能概括就概括；必须保留时打破其中一项的句法。见规则5"),
    ("B", "过长前置定语",
     r"(?:一个|一种|一套|这种|这个)[^，。、；：！？\n]{15,}的[一-鿿]{2,5}",
     "≈0.1", "拆成两个分句，「的」字连续两个以上同。见规则4"),
    ("H", "拟人化喻体",
     r"(?:像|如同|好比|犹如|相当于)[^，。！？\n]{0,6}一[位名个][^，。！？\n]{0,14}"
     r"(?:导师|秘书|助手|顾问|管家|审查员|实习生|军师|教练|伙伴|专家|舵手|灯塔)",
     "0.002", "换成这东西实际做了什么。见规则6"),
    ("X", "概括替代(已否决)",
     r"(?:显著(?:提升|提高|增长|改善|增加|优势)|大幅(?:提升|增长|提高|改善|下降|减少)"
     r"|明显(?:改善|提升|优势|变化)|效率的提升|众多|海量)",
     "—", "2026-10-13 对称口径复查净零（AI 更含糊 24.7% vs 更具体 26.0%，数字保留 98%），"
     "即使同段有具体数值也不改；改写的保真由信息守恒原则兜底"),
    # ---- 已否决特征：统计并展示，但明确标不改，防过度清理 ----
    ("X", "序数词小标题(已否决)",
     r"(?:^|\n)\s{0,3}#{1,6}\s{0,3}[一二三四五六七八九十][、.]",
     "—", "实测人类比 AI 更常用（8.6% vs 4.9%），不是 AI 味，不改"),
    ("X", "「这意味着」复述(已否决)",
     r"(?:这意味着|这表明|这说明)",
     "—", "配对复测人类更多，三项口径全反向，不改"),
    ("X", "空转句引列表(已否决)",
     r"[^，。！？\n]{0,25}[：:]\s*(?:\n|$)",
     "—", "配对复测人类高一个量级（目录式长文的正常写法），不改"),
]

# 分号/破折号/引号按字符计，不走逐行命中
CHAR_HITS = [
    ("F", "破折号", "——", "0.80", "密度>2/千字优先处理；可安全改的局部用法默认建议改，保留须说明功能"),
    ("F", "分号", "；", "—", "GPT 指纹（δ+0.80）；可安全拆句时默认建议改，保留须说明层级作用"),
    ("F", "引号", "“", "—", "Opus 偏少（δ−0.67）；引号少不必然是问题，报告用"),
]

# 同义词轮换组（用词不敢重复的启发式检测，B级）
SYN_GROUPS = [
    ("使用", "采用", "运用", "利用", "借助"),
    ("方法", "方式", "途径", "路径", "做法"),
    ("提升", "提高", "增强", "强化", "优化"),
    ("显示", "表明", "揭示", "反映", "说明"),
    ("重要", "关键", "核心", "至关重要"),
    ("问题", "难题", "挑战", "困境", "痛点"),
    ("帮助", "协助", "助力", "支持"),
]

# 阈值 [可调]：换语料后重标
TH_SENT_CV = 0.55      # 句长CV低于此 → 节奏偏均匀（v1实测 人类0.67 / AI0.58）
TH_SECT_CV = 0.45      # 节长CV低于此 → 节长偏均匀
TH_HEAD_KK = 0.50      # 每千字小标题超过此 → 切得偏碎
TH_ISO_100P = 8.0      # 每百段两句同构超过此 → 同构偏多（人类4.81 / AI9.41）

# 人类参考线（270 对配对实测中位值，见 Downloads/分析结果/配对指标结果-按模型分列.csv）。
# ref 形如 "0.80"（人类中位/千字）或 "4.81/AI9.41"；两侧超界都算偏离（双侧计分）。
HUMAN_REF = {
    "句长CV":      {"ref": "0.54",  "ai": "0.46",  "note": "人类忽长忽短；低于参考=节奏均匀", "方向": "低"},
    "节长CV":      {"ref": "0.83",  "ai": "0.31",  "note": "人类节长参差；低于参考=节节等长", "方向": "低"},
    "小标题/千字": {"ref": "0.32",  "ai": "1.26",  "note": "人类整篇连写；高于参考=切得碎", "方向": "高"},
    "两句同构/百段": {"ref": "5.52", "ai": "8.71", "note": "第一层指标4（两句版），中等效应", "方向": "高"},
    "三句同构/百段": {"ref": "0.41*","ai": "0.84*", "note": "*为启发式粗估，语义判读见判据文件", "方向": "高"},
    "mtld粗估":    {"ref": "143",    "ai": "227",  "note": "高=换词多；AI 高于人类=不敢重复", "方向": "高"},
    "破折号":      {"ref": "0.83",  "ai": "2.02",  "note": "Opus 指纹 +0.95 / GPT −0.54，方向相反", "方向": "分模型"},
    "分号":        {"ref": "0.77",  "ai": "1.51",  "note": "GPT 指纹 δ+0.80；Opus −0.11 无差", "方向": "分模型"},
    "引号":        {"ref": "20.0",  "ai": "2.7",   "note": "Opus 偏少 δ−0.67；报告用，不改", "方向": "低"},
    "顿号":        {"ref": "6.12",  "ai": "8.24",  "note": "第一层密集并列（句内塞多项）", "方向": "高"},
    "冒号":        {"ref": "3.59",  "ai": "2.70",  "note": "总量人类更多；只有「结论提示」子类是真信号，语义层判", "方向": "低"},
}

# ---------------- 切分 ----------------

HEADING = re.compile(r"^#{1,6}\s")
BOLD_LINE = re.compile(r"^\*\*[^*]{2,40}\*\*$")
LIST_LINE = re.compile(r"^\s{0,3}(?:[-*+]|\d+[.、)])\s")
QUOTE_LINE = re.compile(r"^>")
FENCE = re.compile(r"^```")
TABLE_LINE = re.compile(r"^\|")

COMMENT = re.compile(
    r"^(?:听起来|看起来|看上去|听上去|说白了|说到底|换句话说|意味着|值得注意|"
    r"不难看出|细看|再看|回过头看|问题在于|原因在于|结果是|有意思的是|"
    r"更重要的是|关键在于|真正的)")


def hanzi(s):
    return len(re.findall(r"[一-鿿]", s))


def split_sents(para):
    return [s.strip() for s in re.split(r"[。！？；]", para) if len(s.strip()) >= 4]


def signature(sent):
    """句结构指纹：逗号数、有无冒号、有无括号、长度档（沿用第一版，经复测）"""
    return (sent.count("，"), "：" in sent or ":" in sent,
            ("（" in sent or "(" in sent), len(sent) // 15)


def isomorphic_triples(text):
    """三连同构候选（供语义层判读）：signature 粗筛出的连续三句，
    每组带行号与三句原文。粗筛宽（部分同构也收），判读由 Claude 按
    「高度同构」判据收紧——270 对实测：宽口径 AI 71.1% vs 人类 56.2%
    无区分力，只有高度同构档有 2.76× 差异。"""
    out = []
    for kind, body, first_no in paragraph_blocks(text):
        if kind != "prose":
            continue
        sents = [s for s in split_sents(body) if len(s) > 10]
        for i in range(len(sents) - 2):
            sigs = [signature(s) for s in sents[i:i + 3]]
            if all(s == sigs[0] for s in sigs) and sigs[0][0] >= 1:
                out.append({"line": first_no,
                            "sents": sents[i:i + 3]})
    return out


def isomorphic_hits(para, n):
    sents = [s for s in split_sents(para) if len(s) > 10]
    hits = []
    for i in range(len(sents) - n + 1):
        sigs = [signature(s) for s in sents[i:i + n]]
        if all(s == sigs[0] for s in sigs) and sigs[0][0] >= 1:
            hits.append("／".join(sents[i:i + n]))
    return hits


def paragraph_blocks(text):
    """按空行切块并分类，返回 [(kind, block_text, first_line_no)]"""
    blocks, cur, cur_kind, start = [], [], None, None
    in_fence = False
    for no, line in enumerate(text.splitlines(), 1):
        if FENCE.match(line):
            in_fence = not in_fence
            cur.append(line)
            continue
        if not in_fence and not line.strip():
            if cur:
                blocks.append((cur_kind or "prose", "\n".join(cur), start))
                cur, cur_kind, start = [], None, None
            continue
        if not cur:
            start = no
        cur.append(line)
        if in_fence:
            cur_kind = cur_kind or "code"
        elif HEADING.match(line):
            cur_kind = "heading"
        elif QUOTE_LINE.match(line):
            cur_kind = cur_kind or "quote"
        elif TABLE_LINE.match(line):
            cur_kind = cur_kind or "table"
        elif LIST_LINE.match(line):
            cur_kind = cur_kind or "list"
        elif BOLD_LINE.match(line) and cur_kind is None:
            cur_kind = "heading"
    if cur:
        blocks.append((cur_kind or "prose", "\n".join(cur), start))
    return blocks


def mtld(toks, threshold=0.72, min_len=10):
    """词汇多样性 MTLD 的近似（中文无分词，用二字组当伪词，粗估）"""
    if len(toks) < min_len * 4:
        return None

    def pass_factors(seq):
        factors, types, count = 0.0, set(), 0
        for t in seq:
            count += 1
            types.add(t)
            if count >= min_len and len(types) / count <= threshold:
                factors += 1
                types, count = set(), 0
        if count:
            factors += (1 - len(types) / count) / (1 - threshold)
        return max(factors, 1e-9)

    f, r = pass_factors(toks), pass_factors(toks[::-1])
    return round(len(toks) / 2 * (1 / f + 1 / r))


def cv(vals):
    if len(vals) < 2:
        return None
    m = sum(vals) / len(vals)
    if m == 0:
        return None
    var = sum((v - m) ** 2 for v in vals) / len(vals)
    return (var ** 0.5) / m


# ---------------- 度量 ----------------

def measure_docs(docs):
    total_han = 0
    regex_hits = {name: [] for _, name, *_ in REGEX_HITS}
    char_counts = {name: 0 for _, name, *_ in CHAR_HITS}
    syn_hits = []
    n_para = n_head = 0
    iso2 = iso3 = 0
    sent_lens, sect_lens = [], []
    all_bigrams = []

    for fname, text in docs:
        lines = text.splitlines()
        # 逐行正则命中（跳过代码围栏内）
        in_fence = False
        for no, line in enumerate(lines, 1):
            if FENCE.match(line):
                in_fence = not in_fence
                continue
            if in_fence:
                continue
            for _, name, pat, *_ in REGEX_HITS:
                for m in re.finditer(pat, line):
                    excerpt = m.group(0)
                    regex_hits[name].append(
                        {"file": fname, "line": no, "excerpt": excerpt[:60]})
        for _, name, ch, *_ in CHAR_HITS:
            char_counts[name] += text.count(ch)

        # 结构
        blocks = paragraph_blocks(text)
        sect_chars = 0
        for kind, body, first_no in blocks:
            if kind == "heading":
                n_head += 1
                if sect_chars > 0:
                    sect_lens.append(sect_chars)
                sect_chars = 0
                continue
            if kind != "prose":
                continue
            n_para += 1
            h = hanzi(body)
            sect_chars += len(body)
            for s in split_sents(body):
                sent_lens.append(hanzi(s) or len(s))
            iso2 += len(isomorphic_hits(body, 2))
            iso3 += len(isomorphic_hits(body, 3))
            all_bigrams.extend(
                body[i:i + 2] for i in range(len(body) - 1) if hanzi(body[i:i + 2]) == 2)
        if sect_chars > 0:
            sect_lens.append(sect_chars)

        # 同义词轮换（段内 ≥2 个不同组员）
        for kind, body, first_no in blocks:
            if kind != "prose":
                continue
            for group in SYN_GROUPS:
                found = [w for w in group if w in body]
                if len(found) >= 2:
                    syn_hits.append({"file": fname, "line": first_no,
                                     "excerpt": "／".join(found),
                                     "context": body[:70]})
        total_han += hanzi(text)

    kk = total_han / 1000 or 1
    sent_cv = cv(sent_lens) if sent_lens else None
    sect_cv = cv(sect_lens) if len(sect_lens) >= 3 else None

    return {
        "meta": {
            "篇数": len(docs), "万汉字": round(total_han / 10000, 2),
            "段数": n_para, "小标题数": n_head,
        },
        "density": {name: round(n / kk, 3) for name, n in
                    [(nm, len(v)) for _, nm, *_ in REGEX_HITS for v in [regex_hits[nm]]]},
        "char_density": {name: round(n / kk, 3) for name, n in char_counts.items()},
        "hits": regex_hits,
        "syn_hits": syn_hits,
        "structure": {
            "句长CV": round(sent_cv, 3) if sent_cv else None,
            "节长CV": round(sect_cv, 3) if sect_cv else None,
            "小标题/千字": round(n_head / kk, 3),
            "两句同构/百段": round(iso2 / n_para * 100, 2) if n_para else None,
            "三句同构/百段": round(iso3 / n_para * 100, 2) if n_para else None,
            "mtld粗估": mtld(all_bigrams),
        },
    }


# ---------------- 语义层候选抽取 ----------------

def first_prose_blocks(text, max_gap=2):
    """按空行分块的 prose 块（去掉标题/代码/表格），max_gap 行以内算同块。"""
    return [(b, n) for kind, b, n in paragraph_blocks(text) if kind == "prose"]


NOISE_RE = re.compile(r"\]\(|\]\s*\(|\||^!|^中文\s*\|")


def clean_para(b):
    """去掉 markdown 强调/链接语法后返回纯文本，噪声行（导航/表格/图片）返回空。"""
    if NOISE_RE.search(b[:200]):
        return ""
    t = re.sub(r"!\[[^\]]*\]\([^)]*\)", "", b)
    t = re.sub(r"\[([^\]]*)\]\([^)]*\)", r"\1", t)
    t = re.sub(r"[*`_#>]", "", t)
    return t.strip()


CAND_CAPS = {"rename": 60, "cohesion": 60, "colon": 80, "iso3": 60}  # 长文防爆，超出截断并标 truncated


def extract_candidates(docs):
    """四类语义层候选。每条带判据类型，供会话内 Claude 按
    references/semantic-criteria.md 逐条封闭判断（标签+置信度），
    判断结果写回同结构 JSON 的 label/confidence/reason 字段。"""
    rename, cohesion, colon, iso3 = [], [], [], []
    for fname, text in docs:
        blocks = [(clean_para(b), no) for b, no in first_prose_blocks(text)]
        blocks = [(b, no) for b, no in blocks if hanzi(b) >= 20]
        # 1) 同义重命名：段级（每段一条候选，判「换了几次实义说法」）
        for b, no in blocks:
            if hanzi(b) >= 30:
                rename.append({"type": "rename", "file": fname, "line": no, "para": b})
        # 2) 衔接连环：段间接口（上段末句 + 下段首句）
        for i in range(len(blocks) - 1):
            a, b = blocks[i][0], blocks[i + 1][0]
            tail = split_sents(a) or [a[-60:]]
            head = split_sents(b) or [b[:60]]
            cohesion.append({"type": "cohesion",
                             "file": fname, "line": blocks[i + 1][1],
                             "prev_tail": tail[-1], "next_head": head[0]})
        # 3) 冒号句：正文冒号（引号内/标题/列表行除外）
        in_fence = False
        for no, line in enumerate(text.splitlines(), 1):
            if FENCE.match(line):
                in_fence = not in_fence
                continue
            if in_fence or HEADING.match(line) or LIST_LINE.match(line) or NOISE_RE.search(line):
                continue
            for m in re.finditer(r"([^：:，。！？\n]{2,30})[：:](.{2,60})", line):
                colon.append({"type": "colon",
                              "file": fname, "line": no,
                              "colon_before": m.group(1), "colon_after": m.group(2)[:60],
                              "sentence": line.strip()[:120]})
        # 4) 三连同构：signature 粗筛 + Claude 判高度同构
        iso3.extend(dict(c, file=fname) for c in isomorphic_triples(text))
    all_c = {"rename": rename, "cohesion": cohesion, "colon": colon, "iso3": iso3}
    truncated = {k: len(v) > cap for k, v, cap in
                 ((k, v, CAND_CAPS[k]) for k, v in all_c.items())}
    meta = {"n_candidates": sum(min(len(v), CAND_CAPS[k]) for k, v in all_c.items())}
    meta.update({f"n_{k}": len(v) for k, v in all_c.items()})
    meta["truncated"] = {k: cap for k, cap in CAND_CAPS.items() if truncated[k]} or False
    if meta["truncated"]:
        # 均匀抽样保留候选（跳读不偏头部），判读覆盖率为截断后条数/总条数
        for k, cap in CAND_CAPS.items():
            if truncated[k]:
                step = len(all_c[k]) / cap
                all_c[k] = [all_c[k][int(i * step)] for i in range(cap)]
    return {"meta": meta,
            "rename": all_c["rename"], "cohesion": all_c["cohesion"],
            "colon": all_c["colon"], "iso3": all_c["iso3"]}


# ---------------- 报告 ----------------

def fmt_report(r, max_hits):
    out = ["去AI味检测报告（v2，只检测不改写）", ""]
    m = r["meta"]
    out.append(f"语料：{m['篇数']} 篇 / {m['万汉字']} 万汉字 / {m['段数']} 段 / {m['小标题数']} 个小标题")
    out.append("")

    def emit(level, title):
        rows = [(nm, ref, adv) for lv, nm, _, ref, adv in REGEX_HITS if lv == level]
        hits = r["hits"]
        dens = r["density"]
        any_row = False
        sec = [f"[{level}] {title}"]
        for nm, ref, adv in rows:
            n = len(hits.get(nm, []))
            d = dens.get(nm, 0)
            if n == 0:
                continue
            any_row = True
            ref_s = f"（人类≈{ref}/千字）" if ref != "—" else ""
            sec.append(f"  {nm}：{n} 处，{d}/千字{ref_s}")
            sec.append(f"    → {adv}")
            for h in hits[nm][:max_hits]:
                sec.append(f"      · {h['file']}:{h['line']}  {h['excerpt']}")
        if any_row:
            out.extend(sec)
            out.append("")
        return any_row

    emit("A", "机械改候选（模型复核后建议，用户回复后改）")
    emit("B", "建议改候选（模型逐条筛选，用户回复后改）")
    emit("C", "只报告（默认不改）")
    emit("H", "人审区（默认保留，用户主动要求时再审）")
    emit("X", "已否决特征（实测不是 AI 味，仅展示计数——不要改）")

    # 指纹
    sec = ["[F] 指纹（分模型特征，解读必须带方向）"]
    for _, nm, _, ref, adv in CHAR_HITS:
        d = r["char_density"].get(nm, 0)
        sec.append(f"  {nm}：{d}/千字" + (f"（人类≈{ref}）" if ref != "—" else ""))
        sec.append(f"    → {adv}")
    out.extend(sec)
    out.append("")

    # 同义词轮换
    if r["syn_hits"]:
        out.append("[B] 用词不敢重复（同义词轮换启发式，误报可能，逐条复核）")
        for h in r["syn_hits"][:max_hits * 2]:
            out.append(f"  · {h['file']}:{h['line']}  轮换：{h['excerpt']}")
            out.append(f"    {h['context']}")
        out.append("")

    # 结构
    s = r["structure"]
    out.append("[C] 结构与节奏（对照人类参考线，偏离才提示；箭头=往哪个方向偏算问题）")
    flags = []
    if s["句长CV"] is not None and s["句长CV"] < TH_SENT_CV:
        ref = HUMAN_REF["句长CV"]
        flags.append(f"句长CV={s['句长CV']}（人类中位{ref['ref']} / AI {ref['ai']}，偏低=节奏均匀）")
    if s["节长CV"] is not None and s["节长CV"] < TH_SECT_CV:
        ref = HUMAN_REF["节长CV"]
        flags.append(f"节长CV={s['节长CV']}（人类中位{ref['ref']} / AI {ref['ai']}，偏低=节长均匀）")
    if s["小标题/千字"] > TH_HEAD_KK:
        ref = HUMAN_REF["小标题/千字"]
        flags.append(f"小标题{s['小标题/千字']}/千字（人类中位{ref['ref']} / AI {ref['ai']}，偏高=切得碎）")
    if s["两句同构/百段"] is not None and s["两句同构/百段"] > TH_ISO_100P:
        ref = HUMAN_REF["两句同构/百段"]
        flags.append(f"两句同构{s['两句同构/百段']}/百段（人类{ref['ref']} / AI {ref['ai']}，偏高）")
    if s["三句同构/百段"] and s["三句同构/百段"] > 0.8:
        ref = HUMAN_REF["三句同构/百段"]
        flags.append(f"三句同构{s['三句同构/百段']}/百段（人类{ref['ref']} / AI {ref['ai']}，偏高；判读见判据文件）")
    for f_ in flags:
        out.append(f"  ⚠ {f_}")
    if not flags:
        out.append("  （结构节奏各项均在参考区间内）")
    if s["mtld粗估"]:
        ref = HUMAN_REF["mtld粗估"]
        out.append(f"  mtld粗估={s['mtld粗估']}（人类中位≈{ref['ref']} / AI≈{ref['ai']}；高于人类=换词多不敢重复；粗估，仅供参考）")
    out.append("")
    out.append("处理顺序建议：先A后B；C级项改写需要动结构或补信息，"
               "超出白名单边界，只在用户明确要求时另议。")
    return "\n".join(out)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("target", help="文件或目录")
    ap.add_argument("--json", action="store_true", help="输出 JSON")
    ap.add_argument("--max-hits", type=int, default=5, help="每项最多列出的命中数")
    ap.add_argument("--candidates", action="store_true",
                    help="抽取语义层候选（rename/cohesion/colon/iso3），不跑常规检测")
    ap.add_argument("--out", help="候选 JSON 输出路径（默认 stdout）")
    args = ap.parse_args()

    p = Path(args.target)
    if not p.exists():
        print(f"路径不存在：{p}", file=sys.stderr)
        sys.exit(1)
    docs = []
    if p.is_file():
        docs.append((p.name, p.read_text(encoding="utf-8", errors="ignore")))
    else:
        for f in sorted(p.rglob("*")):
            if f.suffix.lower() in EXTS and f.is_file():
                docs.append((str(f.relative_to(p)),
                             f.read_text(encoding="utf-8", errors="ignore")))
    if not docs:
        print("未找到 .md/.txt 文件", file=sys.stderr)
        sys.exit(1)

    if args.candidates:
        c = extract_candidates(docs)
        payload = json.dumps(c, ensure_ascii=False, indent=1)
        if args.out:
            Path(args.out).write_text(payload, encoding="utf-8")
            n = c["meta"]["n_candidates"]
            print(f"候选 {n} 条 → {args.out}"
                  f"（rename {c['meta']['n_rename']} / cohesion {c['meta']['n_cohesion']}"
                  f" / colon {c['meta']['n_colon']} / iso3 {c['meta']['n_iso3']}）")
        else:
            print(payload)
        return

    r = measure_docs(docs)
    if r["meta"]["万汉字"] < 0.05:
        print("汉字过少（<500），检测无意义", file=sys.stderr)
        sys.exit(1)

    if args.json:
        print(json.dumps(r, ensure_ascii=False, indent=1))
    else:
        print(fmt_report(r, args.max_hits))


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/report.py`

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""去AI味 v2 · 前后对比报告：指标前后对比 + 分级问题清单 + 标记前后对照。

默认输出 Markdown 报告（与用户文稿同格式，md 标记原样保留，
可直接复制回写作流程；`--format html` 生成单文件网页版）。

用法（改动前后各跑一次 detect.py --json，再生成报告）：
    python3 scripts/detect.py 原文.md --json > /tmp/before.json
    python3 scripts/detect.py 改后.md --json > /tmp/after.json
    python3 scripts/report.py 原文.md 改后.md /tmp/before.json /tmp/after.json \
        [--semantic 判读结果.json] [--out 报告.md] [--format md|html]

--semantic 可选：detect.py --candidates 抽取的候选经 Claude 按
references/semantic-criteria.md 判读后的 JSON（条目带 label/confidence/reason）。

纯标准库，无外部依赖。
md 版对照约定：~~灰色删除~~ = 被改掉原文，**加粗** = 改后新文字。
"""
import argparse
import difflib
import html
import json
import re
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).parent))
from detect import REGEX_HITS  # 名字 → 级别映射（A/B/H/X）

# ---------------- 指标呈现配置 ----------------

# HTML 顶部指标对比表：键 → (展示名, 方向说明, 人类参考)
# 参考值来自 270 对配对实测中位值（见 RESEARCH.md / 配对指标结果 CSV）。
METRIC_ROWS = [
    ("翻案腔", "不是A而是B 对举", "低", 0.22),
    ("提示语冒号", "结论提示冒号", "低", 0.08),
    ("顿号并列≥3", "密集并列", "低", 1.78),
    ("过长前置定语", "前置定语长", "低", 0.1),
]

STRUCT_ROWS = [
    ("句长CV", "句长起伏", "越高越参差", "人类≈0.54 / AI≈0.46"),
    ("节长CV", "节长参差", "越高越参差", "人类≈0.83 / AI≈0.31"),
    ("小标题/千字", "分节密度", "越低越整篇连写", "人类≈0.32 / AI≈1.26"),
    ("两句同构/百段", "相邻句同构", "越低越好", "人类≈5.52 / AI≈8.71"),
    ("三句同构/百段", "三连同构(粗筛)", "越低越好", "人类≈0.41 / AI≈0.84"),
    ("mtld粗估", "换词多样性", "低于人类≈自然", "人类≈143 / AI≈227"),
]

FINGERPRINT_ROWS = [
    ("破折号", "Opus 狂用 +0.95 / GPT 少用 −0.54，方向相反分模型看"),
    ("分号", "GPT 指纹 δ+0.80；Opus 无差"),
    ("引号", "Opus 偏少 δ−0.67，报告用不改"),
]

CSS = """
body{font-family:-apple-system,"PingFang SC",sans-serif;max-width:760px;margin:40px auto;line-height:1.9;font-size:16px;padding:0 20px;color:#222}
h1{font-size:22px}h2{font-size:19px;border-bottom:2px solid #ccc;padding-bottom:6px;margin-top:2.2em}
h3{font-size:16px;margin-bottom:0.4em}
table{border-collapse:collapse;width:100%;font-size:14px;margin:0.6em 0 1.4em}
th,td{border:1px solid #ddd;padding:5px 10px;text-align:left;vertical-align:top}
th{background:#f5f5f5}
.warn{background:#fff3cd;padding:14px 18px;border-radius:8px;margin-bottom:1.5em;font-size:14px}
.legend{color:#555;margin-bottom:2em;font-size:14px}
.chg,.ins{color:#d32f2f;font-weight:600}
.del{color:#aaa;text-decoration:line-through}
.up{color:#c62828;font-weight:600}.down{color:#2e7d32;font-weight:600}.flat{color:#777}
.tagA{background:#e3f2fd;padding:1px 7px;border-radius:4px;font-size:12px}
.tagB{background:#fff3e0;padding:1px 7px;border-radius:4px;font-size:12px}
.tagC{background:#f3e5f5;padding:1px;border-radius:4px;font-size:12px}
.tagF{background:#eceff1;padding:1px 7px;border-radius:4px;font-size:12px}
.tagX{background:#fafafa;color:#888;padding:1px 7px;border-radius:4px;font-size:12px}
.tagH{background:#fce4ec;padding:1px 7px;border-radius:4px;font-size:12px}
.small{color:#777;font-size:13px}
.human{color:#2e7d32}
details{margin:0.3em 0}
summary{cursor:pointer}
p{margin:0 0 1.1em}
"""


def esc(s):
    return html.escape(str(s), quote=False)


def arrow(before, after, better="low"):
    """better: 'low'=数值低更好, 'high'=数值高更好, None=不判方向"""
    if before is None or after is None or before == after:
        cls, mark = "flat", "→"
    elif better == "low":
        cls, mark = ("down", "↓") if after < before else ("up", "↑")
    elif better == "high":
        cls, mark = ("up", "↑") if after > before else ("down", "↓")
    else:
        cls, mark = "flat", "→"
    return f'<span class="{cls}">{mark}</span>'


# ---------------- 指标对比表 ----------------

def metric_table(d0, d1):
    rows = []
    for key, name, better, ref in METRIC_ROWS:
        v0 = d0["density"].get(key)
        v1 = d1["density"].get(key)
        rows.append(f"<tr><td>{esc(name)}</td>"
                    f"<td>{v0 if v0 is not None else '—'}</td>"
                    f"<td>{v1 if v1 is not None else '—'}</td>"
                    f"<td>{arrow(v0, v1, better)}</td>"
                    f'<td class="human">≈{ref}</td></tr>')
    for key, name, better, ref in STRUCT_ROWS:
        v0 = d0["structure"].get(key)
        v1 = d1["structure"].get(key)
        rows.append(f"<tr><td>{esc(name)}</td>"
                    f"<td>{v0 if v0 is not None else '—'}</td>"
                    f"<td>{v1 if v1 is not None else '—'}</td>"
                    f"<td>{arrow(v0, v1, better)}</td>"
                    f'<td class="human">{esc(ref)}</td></tr>')
    for key, note in FINGERPRINT_ROWS:
        v0 = d0["char_density"].get(key)
        v1 = d1["char_density"].get(key)
        rows.append(f"<tr><td>{esc(key)}<span class='small'>（指纹）</span></td>"
                    f"<td>{v0}</td><td>{v1}</td><td>{arrow(v0, v1, None)}</td>"
                    f'<td class="small">{esc(note)}</td></tr>')
    return ("<table><tr><th>指标</th><th>改前</th><th>改后</th><th>变化</th>"
            "<th>人类参考</th></tr>" + "".join(rows) + "</table>"
            '<p class="small">↓/↑ 绿色=向人类参考方向改善，红色=恶化；指纹行不判方向。'
            "参考值=270 对同题配对实测人类中位（每千字或 CV 值），见 RESEARCH.md。</p>")


# ---------------- 分级问题清单 ----------------

def findings_section(d):
    out = []
    for lvl, title, cls in [("A", "机械改（模型复核误报后处理）", "tagA"),
                            ("B", "建议改（模型逐条筛选后处理）", "tagB"),
                            ("H", "人审区（默认保留，用户主动要求时再审）", "tagH"),
                            ("X", "已否决特征（实测不是 AI 味——不要改）", "tagX")]:
        names = [nm for lv, nm, *_ in REGEX_HITS if lv == lvl]
        rows = []
        for nm in names:
            hs = d["hits"].get(nm, [])
            if not hs:
                continue
            rows.append(f"<div><strong>{esc(nm)}</strong> {len(hs)} 处")
            rows.append("<details><summary class='small'>展开命中</summary>")
            for h in hs[:20]:
                rows.append(f"<p class='small'>{esc(h['file'])}:{h['line']}　"
                            f"{esc(h['excerpt'])}</p>")
            rows.append("</details></div>")
        if rows:
            out.append(f'<h3><span class="{cls}">{lvl}</span> {esc(title)}</h3>')
            out.extend(rows)
    return "\n".join(out)


def semantic_section(sem):
    """语义层判读结果：四项各自小结 + 明细折叠。"""
    if not sem:
        return ""
    out = ['<h2>语义层判读（会话内模型按实验判据逐条判断）</h2>',
           '<p class="small">四项在 270 对配对语料统计显著；同义重命名为单模型判据（弱一档）。'
           '判据见 references/semantic-criteria.md。</p>']
    groups = {"rename": "同义重命名（段级）", "cohesion": "衔接方式（段间接口）",
              "colon": "冒号分类", "iso3": "高度同构三连"}
    for key, title in groups.items():
        items = [c for c in sem.get(key, []) if c.get("label")]
        if not items:
            continue
        counts = {}
        for c in items:
            counts[c["label"]] = counts.get(c["label"], 0) + 1
        stats = "，".join(f"{esc(k)} {v}" for k, v in sorted(counts.items(), key=lambda x: -x[1]))
        out.append(f"<h3>{esc(title)} <span class='small'>{len(items)} 条：{stats}</span></h3>")
        flagged = [c for c in items if c.get("label") in {
            "2组", "3组及以上",                      # 重命名重灾
            "明确承接",                              # 衔接连环（连续长度另算）
            "结论提示",                              # 冒号真信号
            "高度同构",                              # 同构真信号
        }]
        # 衔接连环长度
        chain_note = ""
        if key == "cohesion":
            labels = [c.get("label") for c in items]
            best = cur = 0
            for lb in labels:
                cur = cur + 1 if lb == "明确承接" else 0
                best = max(best, cur)
            chain_note = f"（最长连环 {best} 个接口；≥6 为 AI 特征，人类中位 2）"
            if best >= 6:
                chain_note = f'<span class="up">⚠ {chain_note}</span>'
        if key == "cohesion" and chain_note:
            out.append(f"<p>{chain_note}</p>")
        for c in flagged[:15]:
            text = c.get("para") or " → ".join(filter(None, [
                c.get("prev_tail"), c.get("next_head")])) or c.get("sentence") \
                or "／".join(c.get("sents") or [])
            conf = c.get("confidence", "")
            reason = c.get("reason", "")
            out.append(f"<p class='small'><strong>{esc(c['label'])}</strong>"
                       f"（置信:{esc(conf)}）{esc(c.get('file',''))}:{c.get('line','')}　"
                       f"{esc(text[:110])}"
                       + (f"<br>理由：{esc(reason[:100])}" if reason else "") + "</p>")
    return "\n".join(out)


# ---------------- 标红 diff ----------------

def para_split(text):
    """按空行分段，保留原文形态（不去 markdown 标记）。"""
    paras = [p for p in re.split(r"\n\s*\n", text) if p.strip()]
    return paras


def inline_diff(a, b):
    """段内字符级 diff：相同=黑，删=灰删除线，改/增=红。"""
    sm = difflib.SequenceMatcher(None, a, b, autojunk=False)
    out = []
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            out.append(esc(a[i1:i2]))
        elif tag == "delete":
            out.append(f'<span class="del">{esc(a[i1:i2])}</span>')
        elif tag == "insert":
            out.append(f'<span class="ins">{esc(b[j1:j2])}</span>')
        elif tag == "replace":
            out.append(f'<span class="del">{esc(a[i1:i2])}</span>'
                       f'<span class="chg">{esc(b[j1:j2])}</span>')
    return "".join(out)


def diff_section(text0, text1):
    p0, p1 = para_split(text0), para_split(text1)
    sm = difflib.SequenceMatcher(None, p0, p1, autojunk=False)
    body = []
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            for p in p0[i1:i2]:
                body.append(f"<p>{esc(p)}</p>")
        elif tag == "delete":
            for p in p0[i1:i2]:
                body.append(f'<p><span class="del">{esc(p)}</span></p>')
        elif tag == "insert":
            for p in p1[j1:j2]:
                body.append(f'<p><span class="ins">{esc(p)}</span></p>')
        elif tag == "replace":
            for pa, pb in zip(p0[i1:i2], p1[j1:j2]):
                body.append(f"<p>{inline_diff(pa, pb)}</p>")
            # 段数不等时多出的段落单独标
            for p in p0[i1 + (j2 - j1):i2]:
                body.append(f'<p><span class="del">{esc(p)}</span></p>')
            for p in p1[j1 + (i2 - i1):j2]:
                body.append(f'<p><span class="ins">{esc(p)}</span></p>')
    return "\n".join(body)


# ---------------- Markdown 报告 ----------------

def arrow_md(before, after, better="low"):
    if before is None or after is None or before == after:
        return "→"
    if better == "low":
        return "↓" if after < before else "↑"
    if better == "high":
        return "↑" if after > before else "↓"
    return "→"


def metric_table_md(d0, d1):
    rows = ["| 指标 | 改前 | 改后 | 变化 | 人类参考 |", "|---|---|---|---|---|"]
    for key, name, better, ref in METRIC_ROWS:
        v0 = d0["density"].get(key)
        v1 = d1["density"].get(key)
        rows.append(f"| {name} | {v0 if v0 is not None else '—'} | "
                    f"{v1 if v1 is not None else '—'} | {arrow_md(v0, v1, better)} | ≈{ref} |")
    for key, name, better, ref in STRUCT_ROWS:
        v0 = d0["structure"].get(key)
        v1 = d1["structure"].get(key)
        rows.append(f"| {name} | {v0 if v0 is not None else '—'} | "
                    f"{v1 if v1 is not None else '—'} | {arrow_md(v0, v1, better)} | {ref} |")
    for key, note in FINGERPRINT_ROWS:
        v0 = d0["char_density"].get(key)
        v1 = d1["char_density"].get(key)
        rows.append(f"| {key}（指纹） | {v0} | {v1} | {arrow_md(v0, v1, None)} | {note} |")
    rows.append("")
    rows.append("↓/↑ = 向人类参考方向改善/恶化；指纹行不判方向。"
                "参考值=270 对同题配对实测人类中位（每千字或 CV 值），见 RESEARCH.md。")
    return "\n".join(rows)


def findings_section_md(d):
    out = []
    for lvl, title in [("A", "机械改（模型复核误报后处理）"),
                       ("B", "建议改（模型逐条筛选后处理）"),
                       ("H", "人审区（默认保留，用户主动要求时再审）"),
                       ("X", "已否决特征（实测不是 AI 味——不要改）")]:
        names = [nm for lv, nm, *_ in REGEX_HITS if lv == lvl]
        blocks = []
        for nm in names:
            hs = d["hits"].get(nm, [])
            if not hs:
                continue
            lines = [f"**{nm}** {len(hs)} 处", ""]
            for h in hs[:20]:
                lines.append(f"- `{h['file']}:{h['line']}`　{h['excerpt']}")
            lines.append("")
            blocks.append("\n".join(lines))
        if blocks:
            out.append(f"### {lvl} 级 · {title}\n")
            out.extend(blocks)
    return "\n".join(out)


def semantic_section_md(sem):
    if not sem:
        return ""
    out = ["## 语义层判读（会话内模型按实验判据逐条判断）", "",
           "四项在 270 对配对语料统计显著；同义重命名为单模型判据（弱一档）。"
           "判据见 references/semantic-criteria.md。", ""]
    groups = {"rename": "同义重命名（段级）", "cohesion": "衔接方式（段间接口）",
              "colon": "冒号分类", "iso3": "高度同构三连"}
    for key, title in groups.items():
        items = [c for c in sem.get(key, []) if c.get("label")]
        if not items:
            continue
        counts = {}
        for c in items:
            counts[c["label"]] = counts.get(c["label"], 0) + 1
        stats = "，".join(f"{k} {v}" for k, v in sorted(counts.items(), key=lambda x: -x[1]))
        out.append(f"### {title}（{len(items)} 条：{stats}）")
        out.append("")
        if key == "cohesion":
            labels = [c.get("label") for c in items]
            best = cur = 0
            for lb in labels:
                cur = cur + 1 if lb == "明确承接" else 0
                best = max(best, cur)
            note = f"最长连环 {best} 个接口；≥6 为 AI 特征，人类中位 2。"
            if best >= 6:
                note = f"⚠ {note}"
            out.append(note)
            out.append("")
        flagged = [c for c in items if c.get("label") in {
            "2组", "3组及以上", "明确承接", "结论提示", "高度同构",
        }]
        for c in flagged[:15]:
            text = c.get("para") or " → ".join(filter(None, [
                c.get("prev_tail"), c.get("next_head")])) or c.get("sentence") \
                or "／".join(c.get("sents") or [])
            conf = c.get("confidence", "")
            reason = c.get("reason", "")
            out.append(f"- **{c['label']}**（置信:{conf}）`{c.get('file','')}:{c.get('line','')}`　{text[:110]}"
                       + (f"　理由：{reason[:100]}" if reason else ""))
        out.append("")
    return "\n".join(out)


def inline_diff_md(a, b):
    """段内字符级 diff 的 md 版：<del> = 原文，<ins> = 新文字。

    用 HTML 行内标签而非 ~~/**：改动经常落在原有 **加粗**、## 标题等
    md 标记内部或旁边，~~/** 会跟原文标记配对错乱（嵌套碎掉）；
    <del>/<ins> 是 md 合法行内 HTML，跟任何 md 标记零字符冲突，
    Typora/VS Code/GitHub 预览均正常渲染（删除线/下划线）。
    """
    sm = difflib.SequenceMatcher(None, a, b, autojunk=False)
    out = []
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            out.append(a[i1:i2])
        elif tag == "delete":
            out.append(f"<del>{a[i1:i2]}</del>")
        elif tag == "insert":
            out.append(f"<ins>{b[j1:j2]}</ins>")
        else:  # replace
            out.append(f"<del>{a[i1:i2]}</del><ins>{b[j1:j2]}</ins>")
    return "".join(out)


def diff_section_md(text0, text1):
    p0, p1 = para_split(text0), para_split(text1)
    sm = difflib.SequenceMatcher(None, p0, p1, autojunk=False)
    body = []
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            body.extend(p0[i1:i2])
        elif tag == "delete":
            body.extend(f"<del>{p}</del>" for p in p0[i1:i2])
        elif tag == "insert":
            body.extend(f"<ins>{p}</ins>" for p in p1[j1:j2])
        elif tag == "replace":
            for pa, pb in zip(p0[i1:i2], p1[j1:j2]):
                body.append(inline_diff_md(pa, pb))
            for p in p0[i1 + (j2 - j1):i2]:
                body.append(f"<del>{p}</del>")
            for p in p1[j1 + (i2 - i1):j2]:
                body.append(f"<ins>{p}</ins>")
    return "\n\n".join(body)


def build_report_md(t0, t1, d0, d1, sem, name0, name1):
    parts = [
        "# 去AI味 · 前后对比报告",
        "",
        f"{name0} → {name1}",
        "",
        "标记约定：<del>删除线</del> = 被改掉/删掉的原文；<ins>下划线</ins> = 改后的新文字；"
        "指标表 ↓/↑ = 相对人类参考的改善/恶化。",
        "",
        "## 一、指标前后对比",
        "",
        metric_table_md(d0, d1),
    ]
    sem_md = semantic_section_md(sem)
    if sem_md:
        parts.append(sem_md)
    parts.extend([
        "## 二、分级问题清单（改前检测）",
        "",
        findings_section_md(d0),
        "C 级（结构/节奏）见指标表；F 指纹见表内指纹行；"
        "比喻贴切度只能人审；本轮默认保留。用户主动要求时再列出相关原句供判断。",
        "",
        "## 三、前后对照（改后稿全文，改动处标记）",
        "",
        diff_section_md(t0, t1),
    ])
    return "\n\n".join(parts)


# ---------------- 组装 ----------------

def build_report(t0, t1, d0, d1, sem, name0, name1):
    parts = [
        "<!DOCTYPE html><html><head><meta charset=\"utf-8\">",
        f"<title>去AI味报告 · {esc(name0)}</title><style>{CSS}</style></head><body>",
        f"<h1>去AI味 · 前后对比报告</h1>",
        f'<p class="small">{esc(name0)} → {esc(name1)}</p>',
        '<div class="legend">图例：<span class="chg">红色</span> = 改后的新文字；'
        '<span class="del">灰色删除线</span> = 被改掉/删掉的原文；'
        '指标表 ↓/↑ = 相对人类参考的改善/恶化。</div>',
        "<h2>一、指标前后对比</h2>",
        metric_table(d0, d1),
        semantic_section(sem),
        "<h2>二、分级问题清单（改前检测）</h2>",
        findings_section(d0),
        '<p class="small">C 级（结构/节奏）见指标表；F 指纹见表内指纹行；'
        "比喻贴切度只能人审；本轮默认保留。用户主动要求时再列出相关原句供判断。</p>",
        "<h2>三、标红前后对照</h2>",
        diff_section(t0, t1),
        "</body></html>",
    ]
    return "\n".join(parts)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("before", help="改前文本文件")
    ap.add_argument("after", help="改后文本文件")
    ap.add_argument("json_before", help="改前 detect --json 输出")
    ap.add_argument("json_after", help="改后 detect --json 输出")
    ap.add_argument("--semantic", help="语义判读结果 JSON（候选+label 字段）")
    ap.add_argument("--format", choices=["md", "html"], default="md",
                    help="报告格式：md=Markdown（默认，与文稿同格式可复制），html=单文件网页")
    ap.add_argument("--out", default=None,
                    help="输出路径；默认按格式取名 去AI味报告.md / .html")
    args = ap.parse_args()

    t0 = Path(args.before).read_text(encoding="utf-8", errors="ignore")
    t1 = Path(args.after).read_text(encoding="utf-8", errors="ignore")
    d0 = json.loads(Path(args.json_before).read_text(encoding="utf-8"))
    d1 = json.loads(Path(args.json_after).read_text(encoding="utf-8"))
    sem = None
    if args.semantic:
        sem = json.loads(Path(args.semantic).read_text(encoding="utf-8"))

    out = args.out or f"去AI味报告.{args.format}"
    if args.format == "md":
        page = build_report_md(t0, t1, d0, d1, sem, args.before, args.after)
    else:
        page = build_report(t0, t1, d0, d1, sem, args.before, args.after)
    Path(out).write_text(page, encoding="utf-8")
    n_han = lambda t: len(re.findall(r"[一-鿿]", t))
    print(f"报告 → {out}（改前 {n_han(t0)} 字 / 改后 {n_han(t1)} 字，"
          f"变化 {n_han(t1) - n_han(t0):+d}）")


if __name__ == "__main__":
    main()
```
