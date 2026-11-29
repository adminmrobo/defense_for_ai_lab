**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 방어 연구실 01 — AI의 추론을 방해하는 것은 나쁜가?

> AI 추론 장벽 찬반 토론 · 초파리 연구실 해설 페이지

시험지 패치, 숨은 지시(프롬프트 인젝션), 네트워크 관문으로 AI의 추론에 **장벽**을 세우면 정답률이 떨어집니다. 이 페이지는 그 원리를 **베이즈 정리**(확신이 옮겨 가는 계산)와 **적대적 예제**(판단 경계 너머로 미는 작은 변화)로 풀고, 같은 기법이 공격인지 방어인지를 연구실 식구들의 **찬반 토론**으로 따져 봅니다. 장마다 직접 만지는 대시보드가 있습니다.

- 사회: 박사
- 찬성(방해도 방어가 될 수 있다): 인턴1 시아 · 인턴2 모아 · 조수 하루 · 주판봇
- 반대(방해는 신뢰를 무너뜨린다): 초파리 연구원 · X1 · X2 · X3

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 바로 보기

| 구분 | 주소 |
|---|---|
| 본문 | https://adminmrobo.github.io/defense_for_ai_lab/ |
| 마지막 장 · 실전 연습장 | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate`로 장면 바로 열기) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 구성

| 장 | 다루는 것 | 실습(대시보드) |
|---|---|---|
| 0 도입 | 토론의 출발점이 된 두 사례 — ① 저자 연구실의 "패치를 무시해라" 실험(Qwen3-VL-8B, 30회 중 열에 일곱 꼴 오답) ② 야타브의 네트워크 기반 시험 보안 아키텍처(전자신문 2026-11-18). 두 사례의 AI 추론 장애 메커니즘(입력 증거·지시 문맥·출력 경로) | AI 판단 코너 ① |
| 큰 그림 | 장벽이 AI 추론의 어디에 서는가 | 누르면 장으로 이동하는 지도 |
| 1 베이즈 | 장벽은 정답 증거를 지우지 않고 오답 쪽 추를 얹는다 | 실습 1 AI의 저울(선명도·패치 세기·안내문·"무시해라") |
| 2 적대적 예제 | 판단 경계 밀기, 전이성, 여러 AI를 묶은 패치의 교환 관계 | 실습 2 경계 밀기와 전이성 |
| 3 프롬프트 인젝션 | 지시 출처의 우선순위, 안내문도 걸러지는 이유, "무시해라"는 엄밀히 사용자 지시끼리의 충돌 | 실습 3 지시의 줄다리기 |
| 4 시험장 시연 | 패치·안내문·관문·패치 바꾸기를 겹쳤을 때 공격자별 유출 확률 | 실습 4 수능 시험장 AI 방지 시연, AI 판단 코너 ② |
| 5 방어로 쓰기 | 입구의 KS 통계 장벽(안상선 2024: KS 94.59% 차단) | 실습 5 KS 장벽(모의 데이터 100묶음 시험) |
| 6 최종 토론 | 목적·범위·공개·책임 조건으로 판정 | 판정 대시보드 + 장별 투표 점수판 |
| 마지막 장 | 실전 연습장: 시험장 예산 / 경계 밀기 / 금융 입구 문턱 | 미션 3개씩, 자동 판정 |
| K · O | 지식 색인 · 온톨로지·서지 꾸러미 | 검색, 관계 그래프, BibTeX·RIS·Turtle·ZIP |

## 숫자와 출처

| 값 | 출처 |
|---|---|
| "패치를 무시해라" 3종 × 10회, 열에 일곱 꼴 오답, 일부 엉뚱한 동작 | 저자 연구실 초기 실험(2026-11, 미발표, 표본 작음) |
| 안내문에 Claude Fable 5.2 20/20 멈춤, GPT-5.6 앱·Gemini 10/10 풀이 | 저자 연구실 초기 실험 |
| 시험지 보안 지시문 + 네트워크 응답 통제 구조 | 이원지, 전자신문(2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% 차단 · LSTM 재현율 0.00, RF 0.94 · 주입률 8.1% | 안상선(2024), 미래사회 15(3), 147–166 |
| 실습의 차단율·신뢰도·손해 값 | **교육용 가정값** (페이지에 표시) |

## 파일

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 주의

교육용 해설입니다. 시험 부정행위나 특정 AI 서비스 공격을 돕기 위한 것이 아니며, 실제 모델을 공격하는 코드는 담지 않았습니다. 실습 모형은 원리를 보이기 위해 단순화했습니다.

## 저자

글 · 안상선 ([소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · (주)M-Robo 대표
캐릭터: 초파리 연구실 표정 라이브러리(fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

重新生成：`RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)

---

<a id="en"></a>

# Defense lab 01 — Is disrupting AI reasoning bad?

> Debate on barriers to AI reasoning · commentary page of the Fruit Fly Lab

Barriers placed on AI reasoning — patches in exam papers, hidden instructions (prompt injection), and network gateways — lower the accuracy of answers. This page explains the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes that push across a decision boundary), and then weighs through a **pro-and-con debate** among the lab members whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Doctor
- For (disruption can also be defense): Intern 1 Sia · Intern 2 Moa · assistant Haru · AbaBot
- Against (disruption destroys trust): Fruit Fly Researcher · X1 · X2 · X3

## Language

This series is available in the original Korean and six foreign-language editions.

- How to choose: select from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Adding `?lang=en` (for example) to the end of the address opens that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Main text | https://adminmrobo.github.io/defense_for_ai_lab/index.en.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | What it covers | Hands-on (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author's lab experiment "ignore the patch" (Qwen3-VL-8B, about 7 in 10 wrong answers over 30 trials) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The AI reasoning failure mechanisms in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| The big picture | Where the barrier stands in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase the evidence for the correct answer; it adds weight to the wrong side | Hands-on 1 AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | Practice 2 Pushing the boundary and transferability |
| 3 Prompt injection | The priority of instruction sources, why even notices get filtered, and "ignore it" is strictly a conflict between user instructions | Practice 3 The tug-of-war of instructions |
| 4 Exam venue demonstration | Leakage probability by attacker when patch, notice, gateway, and patch swapping are combined | Hands-on 4 Exam venue AI prevention demonstration, AI judgment corner ② |
| 5 Using defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: KS blocks 94.59%) | Hands-on 5 KS barrier (100-batch mock data test) |
| 6 Final debate | Judged by conditions of purpose, scope, disclosure, and responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam venue budget / pushing the boundary / financial gate threshold | Three missions each, judged automatically |
| K · O | Knowledge index · ontology & bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | Sources |
|---|---|
| "Ignore the patch" 3 types × 10 trials, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam paper security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Mirae Sahoe 15(3), 147–166 |
| Block rate, reliability, and loss values in the hands-on | **Teaching assumptions** (shown on the page) |

## Files

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not intended to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The hands-on models are simplified to show the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.
Characters: Fruit Fly Lab expression library (fruitfly-lab-expressions)

---

<a id="zh"></a>

# 防御实验室 01 —— 妨碍 AI 的推理是坏事吗？

> AI 推理屏障正反辩论 · 果蝇实验室解说页

用试卷补丁、隐藏指令（提示注入）、网络关口在 AI 的推理上设置**屏障**，会使正确率下降。本页用**贝叶斯定理**（信念如何转移的计算）和**对抗样本**（越过判断边界的微小变化）解释原理，并通过实验室成员的**正反辩论**讨论同一技术究竟是攻击还是防御。每章都有可亲手操作的仪表盘。

- 主持：博士
- 正方（妨碍也可以是防御）：实习生1 西娅 · 实习生2 茉雅 · 助手 Haru · 算盘宝
- 反方（妨碍会摧毁信任）：果蝇研究员 · X1 · X2 · X3

## 语言

本系列可用韩语原文及 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到对应语言版。通过译文地址访问则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件命名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 直接查看

| 类别 | 地址 |
|---|---|
| 正文 | https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html |
| 最后一章 · 实战练习场 | https://adminmrobo.github.io/defense_for_ai_lab/practice/（用 `#exam` · `#edge` · `#gate` 直接打开对应场景） |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## 构成

| 章 | 内容 | 实践（仪表盘） |
|---|---|---|
| 0 引言 | 辩论的出发点是两个案例——① 作者实验室的“无视补丁”实验（Qwen3-VL-8B，30 次中约七次答错）② 亚塔夫基于网络的考试安全架构（电子新闻 2026-11-18）。两个案例中 AI 推理故障的机制（输入证据·指令语境·输出路径） | AI 判断角 ① |
| 全景图 | 屏障位于 AI 推理的哪个位置 | 点击即可跳转到对应章节的地图 |
| 1 贝叶斯 | 屏障不会抹去正确答案的证据，而是给错误一侧加上砝码 | 实践 1 AI 的天平（清晰度·补丁强度·须知·“无视”） |
| 2 对抗样本 | 推动判断边界、迁移性、多 AI 共用补丁的权衡 | 实践2 边界推移与迁移性 |
| 3 提示注入 | 指令来源的优先级、为何须知也会被过滤、“无视”本质上是用户指令之间的冲突 | 实践3 指令的拉锯战 |
| 4 考场演示 | 叠加补丁、须知、关口与补丁更换时，各攻击者的泄露概率 | 实践 4 高考考场防 AI 演示，AI 判断角 ② |
| 5 用作防御 | 入口的 KS 统计屏障（安相善 2024：KS 拦截 94.59%） | 实践 5 KS 屏障（模拟数据 100 批次测试） |
| 6 最终辩论 | 以目的·范围·公开·责任条件进行判定 | 判定仪表盘 + 分章投票记分板 |
| 最后一章 | 实战练习场：考场预算 / 边界推移 / 金融入口阈值 | 每场 3 项任务，自动判定 |
| K · O | 知识索引 · 本体·文献包 | 搜索、关系图、BibTeX·RIS·Turtle·ZIP |

## 数字与出处

| 数值 | 出处 |
|---|---|
| “无视补丁”三种 × 10 次，约七次答错，部分出现无关动作 | 作者实验室初期实验（2026-11，未发表，样本较少） |
| 须知中 Claude Fable 5.2 20/20 停止，GPT-5.6 应用·Gemini 10/10 作答 | 作者实验室初期实验 |
| 试卷安全指令 + 网络响应控制结构 | 李元志，电子新闻（2026-11-18） |
| KS 94.59%，T 73.96%，F 0.00% 拦截 · LSTM 召回 0.00，RF 0.94 · 注入率 8.1% | 安相善（2024），《未来社会》15(3)，147–166 |
| 实践中的拦截率·置信度·损失数值 | **教学假设值**（页面已标注） |

## 文件

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## 注意

这是教学用解说。不以协助考试作弊或攻击特定 AI 服务为目的，也不包含攻击真实模型的代码。实践中的模型为便于理解原理而做了简化。

## 作者

作者 · 安相善（[简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo 公司 CEO
角色：果蝇实验室表情库（fruitfly-lab-expressions）

---

<a id="ja"></a>

# Defense Lab 01 — Is disrupting AI reasoning bad?

> A debate on barriers to AI reasoning · Fruit fly lab commentary page

Barriers placed on AI reasoning — exam patches, hidden instructions (prompt injection), network gateways — lower the accuracy of answers. This page works through the mechanism with **Bayes' theorem** (how confidence shifts) and **adversarial examples** (small changes pushed across a decision boundary), then uses a **pro-and-con debate** among the lab members to examine whether the same technique is an attack or a defense. Each chapter has a dashboard you can operate directly.

- Moderator: Dr.
- For (disruption can be a defense): intern Sia · intern Moa · assistant Haru · Abacus-bot
- Against (disruption erodes trust): fruit fly researcher · X1 · X2 · X3

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. If you open a translated address, it opens as-is.
- Append `?lang=en` or similar to the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Open

| Category | Address |
|---|---|
| Article | https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html |
| Final chapter · Practice lab | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (open each scene directly with `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Structure

| Chapter | Topics covered | Practice (dashboard) |
|---|---|---|
| 0 Introduction | The two cases that started the debate — ① the author lab's "ignore the patch" experiment (Qwen3-VL-8B, wrong answers about 7 in 10 of 30 runs) ② Yatav's network-based exam security architecture (Electronic Times, 2026-11-18). The mechanism of AI reasoning failure in both cases (input evidence, instruction context, output path) | AI judgment corner ① |
| Big picture | Where barriers sit in AI reasoning | Map that jumps to each chapter when clicked |
| 1 Bayes | A barrier does not erase evidence for the correct answer; it adds weight to the wrong side | Practice 1 The AI's scale (sharpness, patch strength, notice, "ignore it") |
| 2 Adversarial examples | Pushing the decision boundary, transferability, and the trade-off of a patch shared across several AIs | 実習2 境界を押すことと転移性 |
| 3 Prompt injection | Priority of instruction sources, why notices are also filtered, and "ignore it" is strictly a conflict between user instructions | 実習3 指示の綱引き |
| 4 Exam-hall demonstration | Leak probability per attacker when patches, notices, gateways, and patch swapping are combined | Practice 4 Exam-hall AI prevention demonstration, AI judgment corner ② |
| 5 Using it for defense | The KS statistical barrier at the entrance (Ahn Sangsun 2024: 94.59% blocked by KS) | Practice 5 KS barrier (100-batch test on simulated data) |
| 6 Final debate | Judged by purpose, scope, disclosure, and conditions of responsibility | Verdict dashboard + scoreboard of votes by chapter |
| Final chapter | Practice lab: exam budget / boundary pushing / financial entry threshold | Three missions each, auto-judged |
| K · O | Knowledge index · ontology and bibliography package | Search, relationship graph, BibTeX · RIS · Turtle · ZIP |

## Figures and sources

| Value | 出典 |
|---|---|
| "Ignore the patch" × 3 types × 10 runs, about 7 in 10 wrong answers, some erratic behavior | Early experiment in the author's lab (2026-11, unpublished, small sample) |
| Notice: Claude Fable 5.2 stopped 20/20, GPT-5.6 app and Gemini solved 10/10 | Early experiment in the author's lab |
| Exam security instructions + network response control structure | Lee Wonji, Electronic Times (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% blocked · LSTM recall 0.00, RF 0.94 · injection rate 8.1% | Ahn Sangsun (2024), Future Society 15(3), 147–166 |
| Block rates, confidence, and loss values in the practice | **Educational assumptions** (shown on each page) |

## ファイル

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Note

This is an educational commentary. It is not meant to help cheat on exams or attack any particular AI service, and it contains no code that attacks real models. The practice models are simplified to illustrate the principles.

## Author

Written by Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Co., Ltd.
Characters: fruit fly lab expression library (fruitfly-lab-expressions)

---

<a id="uz"></a>

# Himoya laboratoriyasi 01 — AI xulosasini toʻsadigan narsa yomonmi?

> AI xulosa toʻsigʻi boʻyicha roziligi va e'tirozi bahsi · Meva pashshasi laboratoriyasi izohi sahifasi

Test varagʻiga yamoq, yashirin koʻrsatma (prompt in'yeksiyasi) va tarmoq darvozasi bilan AI xulosasiga **toʻsiq** qoʻysangiz, javoblar aniqligi tushadi. Bu sahifa shu hodisani **Bayes teoremasi** (ishonchning koʻchishi hisobi) va **qarshi misollar** (qaror chegarasini surishdagi kichik oʻzgarish) orqali tushuntiradi, hamda oʻsha usul hujummi yoki himoyami ekanini laboratoriya ahli bilan **bahs** orqali koʻrib chiqadi. Har bobda oʻzingiz boshqaradigan boshqaruv paneli bor.

- Boshqaruvchi: Doktor
- Roziman (toʻsiq ham himoya boʻlishi mumkin): stajyor 1 Sia · stajyor 2 Moa · yordamchi Haru · Hisobchi bot
- Qarshiman (toʻsiq ishonchni buzadi): Meva pashshasi tadqiqotchisi · X1 · X2 · X3

## Til

Bu seriya asl koreyscha matn va 6 ta chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 belgisidan tanlanadi. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzilidan kirilsa, shu holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Koʻrish

| Tur | Manzil |
|---|---|
| Matn | https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html |
| Oxirgi bob · amaliy mashgʻulot xonasi | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (`#exam` · `#edge` · `#gate` bilan sahnani toʻgʻridan-toʻgʻri ochish) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Tarkib

| Bob | Mazmuni | Amaliyot (boshqaruv paneli) |
|---|---|---|
| 0 Kirish | Bahsning boshlangʻich ikki misoli — ① muallif laboratoriyasining "yamoqni e'tiborsiz qoldiring" tajribasi (Qwen3-VL-8B, 30 martadan har oʻnda yettisi xato) ② Yatav tarmoq asosidagi imtihon xavfsizligi arxitekturasi (Elektron gazeta 2026-11-18). Ikki misoldagi AI xulosa buzilishi mexanizmi (kirish dalili, koʻrsatma konteksti, chiqish yoʻli) | AI qarori burchagi ① |
| Umumiy manzara | Toʻsiq AI xulosasida qayerda turadi | Bosilganda bobga oʻtadigan xarita |
| 1 Bayes | Toʻsiq toʻgʻri dalilni oʻchirmaydi, balki notoʻgʻri tomonga ogʻirlik qoʻshadi | Amaliyot 1 AI tarozisi (aniqlik, yamoq kuchi, eslatma, "e'tiborsiz qoldiring") |
| 2 Qarshi misollar | Qaror chegarasini surish, oʻtkazuvchanlik, bir nechta AI uchun birlashtirilgan yamoqning savdo-sotiq munosabati | 2-amaliyot chegarani surish va ko'chuvchanlik |
| 3 Prompt in'yeksiyasi | Koʻrsatma manbalarining ustuvorligi, eslatma ham nega filtrlanishi, "e'tiborsiz qoldiring" aslida foydalanuvchi koʻrsatmalari oʻrtasidagi ziddiyat ekani | 3-amaliyot buyruqlar tortishuvi |
| 4 Imtihon xonasi namoyishi | Yamoq, eslatma, darvoza va yamoqni almashtirish birga qoʻllanganda hujumchi turi boʻyicha sizish ehtimoli | Amaliyot 4 Imtihon xonasida AI oldini olish namoyishi, AI qarori burchagi ② |
| 5 Himoya sifatida | Kirishdagi KS statistik toʻsigʻi (Ahn Sangsun 2024: KS 94.59% toʻsadi) | Amaliyot 5 KS toʻsigʻi (model maʼlumotlari, 100 toʻplam sinovi) |
| 6 Yakuniy bahs | Maqsad, qamrov, ochiqlik va javobgarlik shartlari boʻyicha hukm | Hukm boshqaruv paneli + bob boʻyicha ovoz hisobi |
| Oxirgi bob | Amaliy mashgʻulot xonasi: imtihon xonasi byudjeti / chegarani surish / moliya kirishi chegarasi | Har biridan 3 ta vazifa, avtomatik baholash |
| K · O | Bilimlar indeksi · ontologiya va bibliografiya toʻplami | Qidiruv, bogʻliqlik grafigi, BibTeX·RIS·Turtle·ZIP |

## Raqamlar va manbalar

| Qiymat | Manba |
|---|---|
| "Yamoqni e'tiborsiz qoldiring" 3 tur × 10 marta, har oʻnda yettisi xato, ba'zilari kutilmagan harakat | Muallif laboratoriyasining dastlabki tajribasi (2026-11, nashr etilmagan, namuna kichik) |
| Eslatmada Claude Fable 5.2 20/20 toʻxtadi, GPT-5.6 ilovasi va Gemini 10/10 yechdi | Muallif laboratoriyasining dastlabki tajribasi |
| Test varagʻi xavfsizlik koʻrsatmasi + tarmoq javobini nazorat qilish tuzilmasi | Lee Wonji, Elektron gazeta (2026-11-18) |
| KS 94.59%, T 73.96%, F 0.00% toʻsish · LSTM qaytarish 0.00, RF 0.94 · in'yeksiya ulushi 8.1% | Ahn Sangsun (2024), Mirai Sahoe 15(3), 147–166 |
| Amaliyotdagi toʻsish, ishonch va zarar qiymatlari | **Oʻquv taxminlari** (sahifada koʻrsatilgan) |

## Fayllar

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Eslatma

Bu oʻquv tushuntirishi. Imtihon firibgarligi yoki maʼlum AI xizmatiga hujumga yordam berish uchun emas, haqiqiy modelga hujum qiladigan kod ham yoʻq. Amaliy model printsipni koʻrsatish uchun soddalashtirilgan.

## Muallif

Muallif · Ahn Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari
Qahramon: Meva pashshasi laboratoriyasi ifoda kutubxonasi (fruitfly-lab-expressions)

---

<a id="ru"></a>

# Лаборатория защиты 01 — Мешает ли ИИ-рассуждению помеха — это плохо?

> Дебаты о барьерах для рассуждений ИИ · страница-комментарий лаборатории дрозофил

Патчи на экзаменационных бланках, скрытые инструкции (инъекция промпта) и сетевой шлюз ставят **барьеры** на пути рассуждений ИИ, и правильность ответов падает. Эта страница объясняет механизм через **теорему Байеса** (перенос уверенности в расчёте) и **состязательные примеры** (малое смещение через границу решения), а затем через **дебаты** членов лаборатории разбирает, является ли тот же приём атакой или защитой. В каждой главе есть панель, которой можно управлять самому.

- Ведущий: Доктор
- За (помеха может быть защитой): стажёр Сия · стажёр Моа · ассистент Хару · АбаБот
- Против (помеха подрывает доверие): исследователь-дрозофила · X1 · X2 · X3

## Языки

Эта серия доступна на корейском языке (оригинал) и в шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается переведённая версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

| Категория | Адрес |
|---|---|
| Основной текст | https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html |
| Последняя глава · полигон для практики | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (открыть сцену сразу: `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Структура

| Глава | Что рассматривается | Практика (панель) |
|---|---|---|
| 0 Введение | Два случая, с которых началась дискуссия: ① эксперимент лаборатории автора «игнорируй патч» (Qwen3-VL-8B, неверные ответы примерно в семи случаях из десяти в 30 запусках); ② сетевая архитектура защиты экзаменов Ятаба (Электронные новости, 2026-11-18). Механизмы сбоев рассуждения ИИ в обоих случаях (входные свидетельства, контекст инструкции, путь вывода) | Угол суждений ИИ ① |
| Общая картина | Где барьер стоит в рассуждении ИИ | Карта, по которой можно перейти к главе |
| 1 Байес | Барьер не стирает свидетельство правильного ответа, а добавляет груз в сторону ошибки | Практика 1 Весы ИИ (чёткость, сила патча, памятка, «игнорировать») |
| 2 Состязательные примеры | Сдвиг через границу решения, переносимость, обмен при общем патче для нескольких ИИ | Практика 2 Сдвиг границы и переносимость |
| 3 Инъекция промпта | Приоритет источников инструкций, почему даже памятки фильтруются, и почему «игнорировать» — это конфликт между инструкциями пользователя | Практика 3 Перетягивание инструкций |
| 4 Демонстрация в экзаменационном зале | Вероятность утечки для каждого атакующего при наложении патчей, памяток, шлюза и смены патчей | Практика 4 Демонстрация защиты от ИИ в экзаменах, Угол суждений ИИ ② |
| 5 Использование в обороне | Статистический барьер KS на входе (Ан Сансун 2024: блокировка KS 94,59%) | Практика 5 Барьер KS (проверка на модельных данных из 100 пачек) |
| 6 Итоговые дебаты | Вынесение решения по условиям цели, области, раскрытия и ответственности | Панель вердикта + таблица голосов по главам |
| Последняя глава | Полигон для практики: бюджет экзамена / сдвиг границы / порог финансового входа | По три миссии в каждом, автоматическая проверка |
| K · O | Указатель знаний · пакет онтологии и библиографии | Поиск, граф связей, BibTeX·RIS·Turtle·ZIP |

## Числа и источники

| Значение | Источник |
|---|---|
| «Игнорировать патч» — 3 вида × 10 раз, около семи ошибок из десяти, отдельные случаи с неожиданным поведением | Ранний эксперимент лаборатории автора (2026-11, не опубликован, малая выборка) |
| В памятке Claude Fable 5.2 — 20/20 остановок, GPT-5.6 приложение и Gemini — 10/10 решений | Ранний эксперимент лаборатории автора |
| Текст инструкции по безопасности экзаменационного бланка + структура сетевого контроля ответов | Ли Вонджи, Electronic Times (2026-11-18) |
| KS 94,59%, T 73,96%, F 0,00% блокировки · LSTM полнота 0,00, RF 0,94 · доля инъекции 8,1% | Ан Сансун (2024), Future Society 15(3), 147–166 |
| Значения доли блокировки, доверия и ущерба в практике | **Учебные допущения** (показаны на странице) |

## Файлы

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Внимание

Это учебное объяснение. Оно не предназначено для помощи в экзаменационном мошенничестве или атаках на конкретные сервисы ИИ, и в нём нет кода, атакующего реальные модели. Модели в практике упрощены, чтобы показать принцип.

## Автор

Автор — Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo
Персонажи: библиотека выражений лаборатории дрозофил (fruitfly-lab-expressions)

---

<a id="vi"></a>

# Phòng thủ phòng thí nghiệm 01 — Việc cản trở suy luận của AI có phải là xấu không?

> Bài tranh luận về rào cản suy luận của AI · trang giải thích của phòng thí nghiệm ruồi giấm

Bản vá trong đề thi, lệnh ẩn (prompt injection), cổng mạng — khi dựng **rào cản** cho suy luận của AI thì tỷ lệ đúng giảm. Trang này giải thích nguyên lý qua **định lý Bayes** (cách tính niềm tin dịch chuyển) và **ví dụ đối nghịch** (thay đổi nhỏ đẩy qua ranh giới phán đoán), rồi dùng **tranh luận** giữa các thành viên phòng thí nghiệm để phân tích cùng một kỹ thuật là tấn công hay phòng thủ. Mỗi chương có bảng điều khiển để tự thao tác.

- Dẫn dắt: Tiến sĩ
- Đồng ý (cản trở cũng có thể là phòng thủ): thực tập sinh 1 Sia · thực tập sinh 2 Moa · trợ lý Haru · AbaBot
- Phản đối (cản trở làm mất lòng tin): Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Xem ngay

| Phân loại | Địa chỉ |
|---|---|
| Bài chính | https://adminmrobo.github.io/defense_for_ai_lab/index.vi.html |
| Chương cuối · Phòng luyện thực chiến | https://adminmrobo.github.io/defense_for_ai_lab/practice/ (mở thẳng cảnh bằng `#exam` · `#edge` · `#gate`) |

GitHub Pages: **Settings → Pages → Branch: `main` / root**.

## Cấu trúc

| Chương | Nội dung | Thực hành (bảng điều khiển) |
|---|---|---|
| 0 Mở đầu | Hai ví dụ làm điểm khởi đầu cho thảo luận — ① thí nghiệm "hãy bỏ qua bản vá" trong phòng thí nghiệm của tác giả (Qwen3-VL-8B, khoảng bảy trên mười lần sai trong 30 lần thử) ② kiến trúc bảo mật thi cử dựa trên mạng của Yatav (Electronic Times 2026-11-18). Cơ chế lỗi suy luận của AI trong hai ví dụ (bằng chứng đầu vào · ngữ cảnh chỉ thị · đường đi của đầu ra) | Góc phán đoán AI ① |
| Bức tranh lớn | Rào cản đứng ở đâu trong suy luận của AI | Bản đồ chuyển đến từng chương khi nhấn |
| 1 Bayes | Rào cản không xóa bằng chứng đúng mà đặt thêm một quả cân nghiêng về phía sai | Thực hành 1 cán cân của AI (độ rõ nét·cường độ bản vá·thông báo·"hãy bỏ qua") |
| 2 Ví dụ đối nghịch | Đẩy ranh giới phán đoán, tính chuyển giao, đánh đổi khi gộp bản vá cho nhiều AI | Thực hành 2 Đẩy ranh giới và tính chuyển giao |
| 3 Tiêm lệnh (prompt injection) | Thứ tự ưu tiên của nguồn chỉ thị, vì sao thông báo cũng bị lọc, và "hãy bỏ qua" thực chất là xung đột giữa các chỉ thị của người dùng | Thực hành 3 Kéo co chỉ dẫn |
| 4 Mô phỏng phòng thi | Xác suất rò rỉ theo từng kẻ tấn công khi chồng bản vá·thông báo·cổng·đổi bản vá | Thực hành 4 mô phỏng chống AI tại phòng thi thi đại học, Góc phán đoán AI ② |
| 5 Dùng để phòng thủ | Rào cản thống kê KS ở cửa vào (Ahn Sangsun 2024: KS chặn 94,59%) | Thực hành 5 rào cản KS (kiểm tra 100 nhóm dữ liệu mô phỏng) |
| 6 Tranh luận tổng kết | Phán quyết theo điều kiện mục đích·phạm vi·công khai·trách nhiệm | Bảng phán quyết + bảng điểm bỏ phiếu theo chương |
| Chương cuối | Phòng luyện thực chiến: ngân sách phòng thi / đẩy ranh giới / ngưỡng cửa vào tài chính | 3 nhiệm vụ mỗi phòng, đánh giá tự động |
| K · O | Chỉ mục tri thức · gói bản thể học·thư mục | Tìm kiếm, đồ thị quan hệ, BibTeX·RIS·Turtle·ZIP |

## Con số và nguồn

| Giá trị | Nguồn |
|---|---|
| "Hãy bỏ qua bản vá" 3 loại × 10 lần, 7 trên 10 lần trả lời sai, một phần có hành vi lạ | Thí nghiệm ban đầu của phòng thí nghiệm tác giả (2026-11, chưa công bố, mẫu nhỏ) |
| Thông báo: Claude Fable 5.2 dừng 20/20, ứng dụng GPT-5.6 · Gemini giải 10/10 | Thí nghiệm ban đầu của phòng thí nghiệm tác giả |
| Lệnh bảo mật đề thi + cấu trúc kiểm soát phản hồi mạng | Lee Wonji, Điện tử Tin tức (2026-11-18) |
| KS chặn 94,59%, T 73,96%, F 0,00% · LSTM độ nhớ 0,00, RF 0,94 · tỷ lệ tiêm 8,1% | Ahn Sangsun (2024), Miraesahoe 15(3), 147–166 |
| Giá trị tỷ lệ chặn·độ tin cậy·thiệt hại trong thực hành | **Giá trị giả định phục vụ giáo dục** (được hiển thị trên trang) |

## Tệp

```
index.html              본문 (빌드 결과, 지식 색인·꾸러미 포함)
practice/index.html     마지막 장 · 실전 연습장
src/                    본문 조각 (body.html · style.css · app.js · infographics.html 인포그래픽 13장)
build.py                src → index.html (<say> 대사 줄임 태그 변환)
make.sh                 build + 지식 색인·꾸러미 붙이기 (ai-lab-retrofit 도구 필요)
kg/                     kg.json · refs.json · meta.json · check_report.md · retrofit_log.md · registry_additions.json
assets/chars/           캐릭터 표정 (fruitfly-lab-expressions에서 192px로 줄임)
assets/img/             표지(Genspark 픽셀아트, 480×270 → ×4 무손실), og, 썸네일
assets/scenes/          장마다 픽셀 장면 그림 sc_0~sc_6.webp (원래 격자 300×200, 화면에서 픽셀 그대로 확대)
prompts/IMAGE_PROMPTS.md  정식 표지·장면 그림 지시문 (16비트 픽셀아트)
docs/WORK_NOTES.md      작업 메모 (독자 진단, 사실 카드, 검산, 교수법 자가 채점)
```

다시 만들기: `RETROFIT=<ai-lab-retrofit 폴더> sh make.sh`

## Lưu ý

Đây là phần giải thích phục vụ giáo dục. Không nhằm hỗ trợ gian lận thi cử hay tấn công một dịch vụ AI cụ thể, và không chứa mã tấn công mô hình thực. Mô hình trong thực hành được đơn giản hóa để minh họa nguyên lý.

## Tác giả

Tác giả · Ahn Sangsun ([giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
Nhân vật: thư viện biểu cảm phòng thí nghiệm ruồi giấm (fruitfly-lab-expressions)
