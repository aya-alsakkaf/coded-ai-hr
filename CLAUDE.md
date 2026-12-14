# CLAUDE.md

AI Fundamentals for HR: a three-day CODED Professionals open workshop on Microsoft Copilot (and a Power Automate demo) for HR teams
(Cohort 2: Sun 13 to Tue 15 December 2026, 09:00-14:00, CODED, Alsharekh room, Frontend Campus). Cohort AIFHR-Dec/Dec-26.
Cohort 1 (AIFHR-Nov/Nov-26) ran 17 to 19 November 2026. See Decision 43.

## How this repo works

- Everything in `public/` is generated. Edit the kit in `_source/kit/`, then run `bash _source/build/build.sh`.
  The last step (`validate_site.py`) must print `PROBLEMS: 0`.
- `_source/build/` is the CODED workshop engine. Never edit an engine file. Kit-only changes.
- `_source/kit/data.py` holds every fact (names, numbers, planted errors). `content.py` and `content_demos.py` hold the words.
  `build_deck.py` orders the slides. `gen_files.py` writes the 41 sample files into `_source/files/` and copies the three
  Power Automate demo videos from `_source/kit/videos/` (44 files in all).
- Survey payloads: `build.sh` runs `surveys.py`, which overwrites them. Always run `python3 _source/surveys/patch.py` after a build
  (it is safe to run more than once), then push the patched payloads to the portal drafts.
- A push to `main` redeploys production on Vercel.

## Rules

- Plain English for Gulf ESL readers (CEFR B2), American spelling, no em or en dashes.
- Fictional data only. The company is "Mutla Oil Company". Never use a real client's name on practice data.
- Participant pages give hints, never answers. Answers live only under `/staff` (password protected) and in the portal descriptions.
- Public pages never link to `/staff`. The whole site is `noindex`.
- Never hand-edit `public/`. Never push staff answers anywhere else.
- Every Copilot task must work in Copilot Chat (free, with file upload). In-app steps (Word, Outlook, Teams, Excel, PowerPoint) are
  shown as demos for people with the Microsoft 365 Copilot license, with a Chat fallback for everyone else.
- The habit: "Copilot drafts. You check. Authorized HR staff decide."
- Never choose, store or print the staff password. It is set by hand in Vercel as `STAFF_PASSWORD`.

## Decisions

1. Approval: Aya approved the handoff on 9 Nov 2026 with "Approve and ship when every check passes". That approval is also the
   confirmation to create and update the three portal survey drafts.
2. Title "AI Fundamentals for HR" (the portal product name), not "AI Essentials for Modern HR" from the outline.
3. Brand: CODED only. An open workshop run because of KOC demand. No client logo, no client name on any page or file.
4. Cohort: AIFHR-Nov/Nov-26 (17 to 19 Nov). The earlier AIHR cohort (10 to 12 Nov) is on hold and not used.
   The portal lists another trainer on the cohort; Aya teaches it. Update the cohort in the portal if needed.
5. The practice company is Mutla Oil Company, an oil and gas company with five HR unit tracks: Job Evaluation and Salary Scaling,
   Compensation, Manpower, Personnel and Administration, Learning and Development.
6. (Replaced by Decision 24.) The four-point review: Accuracy, Confidentiality, Neutrality, Source alignment.
7. The portal model surveys from other teams could not be read (not_found_or_denied). The surveys were built from the
   builder's bundled standards and the engine payloads, then patched for an open workshop by `_source/surveys/patch.py`
   (company field, q_4/q_5 ids, q_ai, q_safe and the 0 to 10 recommend item).
8. Portal theme, intro and closing screens cannot be set by the tools. They keep the portal defaults until set by hand.
9. Excel analysis stays at "summarize and check every figure". Trends and dashboards belong to the separate HR data program.
10. Recruitment appears once, at a high level, on Day 2.
11. Agent Builder may be off on some accounts. The fallback is the same instructions pasted into Copilot Chat with the files uploaded.
12. QA round 1 fixes (9 Nov 2026): MAP q11 and q12 were re-stemmed as work moments, q1 and q11 got more believable wrong options,
    and the Arabic options were rebalanced. The approval to ship covers QA fixes; the answer key letters did not change.
13. Card sort timing is 8 minutes, set by the engine's sort slide; the lesson plan says 8 (the handoff said 7).
14. Task 3.3 runs 100 minutes in two parts: 25 before lunch (slide e3task) and 75 after (slide e4build).
15. Day 2 has 64 slides after adding Demo 2.1b (compare two versions) and Demo 2.3b (a timeline, not a verdict).
    Day 1 has 61 slides after adding Demo 1.2b (redact, then ask).
16. The capstone trainer names are labels (Trainer A to D), so the insult planted in the L&D file is not tied to a realistic name.
17. QA round 2 fixes: MAP q1, q4, q10 and q13 got fresh scenarios so no stem repeats a public slide (answer letters unchanged).
    The HR assistant's knowledge holds both allowance versions (v3 until 31 December 2026, v4 from 1 January 2027), five files in all.
18. After every build, run `python3 _source/surveys/patch.py`: the engine rewrites the payloads to the unpatched form.
    The patched counts are PRE 24, POST 24, final 25 questions, and they equal the portal drafts.
19. QA round 3 fixes: MAP q6, q7, q8 and q13 got fresh scenarios (same answer letters) so no stem or option repeats a Day 2 slide.
    The Task 3.3 card on the Day 3 page shows the 100-minute total; the deck runs it as 25 + 75 minutes (title "in two parts").
20. QA round 4 fixes: MAP q1 (option a), q7 (Safety Officer), q8 (the Eid holiday notice) and q11 (Personnel reminders) changed,
    same answer letters. The 2019 job description is for an HR Officer, matching its file name.
21. QA round 5 (the last allowed round) failed on MAP tests (7.0); overall 9.60, no Blocking finding. The build was not shipped.
    After round 5: MAP q8, q9 and q10 changed (same letters; q10 uses MAP_Q10 247 vs 239), b1chk1 and b2chk2 rewritten,
    b1t3 and b1lic name the M365 Copilot (Premium) label. These fixes are not yet audited.
22. After round 5, Aya chose "Ship now as it is" (9 Nov 2026): the three surveys are published and the site deployed with the
    round 5 fixes, without a sixth audit.
23. 16 Nov 2026: the outline is now the public program page (PDF "AI Fundamentals for HR: Using Copilot and Power Automate").
    Aya approved a plan with two changes from it: protecting employee data and the green, amber, red triage move to the
    start of Day 2; Day 3 builds agents in Agent Builder, and Power Automate is a trainer demo, not a build.
24. The prompt checklist replaces the five inputs: Role, Context, Task, Data, Constraints, Tone, Output format
    (the outline's own words). Microsoft's Goal, Context, Source, Expectations map onto it (data.py GCSE).
25. Aya's content rules (16 Nov 2026) apply to every change: live demos only (no prompt-player slides), speaker notes written
    as scripts with stage directions in brackets, two exercises per build block, tool comparisons at the end of a day,
    a welcome slide about CODED and the trainer, "DRAFT · Reviewed by: ___" on outputs, nothing printed.
26. Engine changes for three-layer hints, no "Your turn" on day pages and COPY on the project page wait for Aya's OK.
    The Day 1 lab already holds `hints` and `prompt` fields for that change; the engine shows the first hint today.
27. The MAP has 14 questions: Day 1 six, Day 2 four, Day 3 four (q11 moved to Day 3 on 16 Nov). Answer key in content.py (MAP_KEY). PRE and POST in the
    portal are updated only after Aya confirms the change.
28. 16 Nov 2026: Days 2 and 3 rebuilt (round B). Day 2: safe data first, meetings, follow-ups, Excel, summary and slides, then
    process maps (Tasks 2.1 to 2.12). Day 3: two agents in Agent Builder, a trainer-only Power Automate demo, the final project
    (Tasks 3.6 and 3.7) and Copilot, agent or flow. Slides: Day 1 64, Day 2 57, Day 3 40. The Day 3 lab is the Final project page.
    The engine changes in Decision 26 are approved and in place. The final project submission form in the portal is not created
    yet: until it exists, the page says the trainer shares the link (`PROJECT_SUBMIT` in content.py).
29. 16 Nov 2026 (round C, Aya): the prompt checklist has five parts (Context, Task, Data, Constraints, Format); `five()` in
    content_demos.py folds Role into Context and Tone plus Output format into Format, so the request words do not change.
    Day 2 is "Meetings, Reporting and Presentations" (PowerPoint gets Block 6); the workflow mapping moved to Day 3, Block 4
    ("HR Agents, Workflows and an Introduction to Power Automate"). The final project is optional (Task 3.8), agents only.
    Slides: Day 1 69, Day 2 55, Day 3 46. The Power Automate demo is a recorded video: a placeholder until Aya asks to build
    and film the flow, after Copilot access is fixed with the CODED admin team.
30. Survey access: yousif.d@, moudhi@, ahmadmaher@ and ghareeb@joincoded.com are invited to PRE, POST and the final survey.
31. 17 Nov 2026 (Aya: tasks for each app's features, realistic data, a description for every document): Day 2 adds four files
    (overtime export, overtime memo, Q3 HR report, a messy deck) and choices inside the second task of each app block:
    Task 2.7 payroll or clean and chart the overtime export; Task 2.9 three lines, rewrite the memo, or summarize the report;
    Task 2.10 from a prompt, then from a document (14 min); Task 2.11 fix the messy deck or your track's slides. Demo 2.6 adds a
    check chart, Demo 2.8 shows Rewrite in Word, Demo 2.10 compares a prompt-only deck with one from the brief. Slide counts unchanged.
    `FILE_ABOUT` describes every file; lab steps open with the description; working files from Day 2 and 3 open with an
    "About this file" box (Word) or sheet (Excel). Day 1 files and the agent knowledge files did not change, so Copilot does not
    read the box. This replaces Decision 9: Excel now includes one chart, checked against a control total.
32. 17 Nov 2026 (Aya, before Day 1): Demo 1.0 moved after the theory, before Demo 1.1; the "Fast, confident and wrong" slide
    removed; a real-cases slide (b1real) after "Fluent and wrong"; an animated slide (b1train) before the keycard on personal
    chatbots training on chats vs Copilot with a work account. Real public cases are allowed on slides; practice data stays
    fictional. Day 1 has 70 slides. The animation is a kit slide (`trainslide` in build_deck.py, CSS in content.EXTRA_CSS).
33. 17 Nov 2026, during Day 1 (Aya): Block 3 is Copilot Notebooks (Tasks 1.3 build, 1.4 answer three employees); the Word
    block and Demo 1.3b are removed; Block 4 uses Copilot in Word first, Copilot Chat as fallback. Day 1 has 66 slides.
34. 17 Nov 2026, during Day 1 (Aya): Block 4 has three Word exercises (draft from a prompt, summarize, rewrite; Tasks 1.5 to 1.7)
    using the L&D, performance and onboarding use cases from the "AI In HR" meeting, then the Outlook task (now 1.8), which may
    move to Day 2 if time runs out. All trainees are assumed to have Copilot in Word; Copilot Chat stays as the fallback.
    Day 1 has 70 slides.
35. 18 Nov 2026, morning of Day 2 (Aya): Day 2 order is meetings (Block 1, Tasks 2.1 and 2.2), Outlook (Block 2, 2.3 and 2.4), Excel (Block 3,
    2.5 and 2.6, now 35 minutes), Microsoft Forms (Block 4, 12:15-13:20: 2.7 requirements, 2.8 build the form with Copilot in Forms,
    2.9 analyze the answers in Excel or Forms), PowerPoint (Block 5, 45 minutes; Task 2.10 builds slides from the Task 2.9 findings),
    then protecting employee data last (Block 6, 14:20-14:50, Task 2.12). The Word block is removed; the overtime memo and the Q3
    report stay as extra practice files. Demo and task keys did not change (d21, t21 are now Demo and Task 2.12). Two new files:
    the training needs brief and a practice Forms export (planted: a test answer, a manager who answered twice, Excel written five
    ways, a comment with a name and a health detail, a comment asking for an approval). Day 2 has 61 slides, 38 sample files.
    MAP questions and survey payloads did not change.
36. 18 Nov 2026 (Aya): the demo runbook shows, for each Day 2 demo, what it must prove, a script with stage directions and questions
    for the room. Kit fields `prove`, `script`, `discuss` (content_demos.RUNGUIDE); the small engine change in staff.py renders them
    only when present. Aya's request is the approval for that engine change.
37. 18 Nov 2026, evening of Day 2 (Aya): Day 3 morning is rebuilt. Block 1 (09:10-09:40) uses agents Microsoft built: Demo and
    Task 3.1, Prompt Coach on a Prompt Bank request, and Researcher on a public HR question with two sources checked (Researcher and
    Analyst need the Microsoft 365 Copilot license; Copilot Chat is the fallback). Block 2 (09:40-10:45) builds and tests your own
    agent: Demo and Task 3.2 (write the instructions, then build; the old Tasks 3.1 and 3.2 are merged), Demo and Task 3.3 (three
    tests), Task 3.4 a second agent, now optional. Block 3 (11:00-11:35) is "Power Automate: when to automate": what automation
    means, four questions before you automate, the four parts (trigger, actions, connectors, output), then three recorded flows the
    trainer narrates (no sound): Demo 3.5 training request approval, 3.5b weekly training demand to a DRAFT vendor brief (an AI
    prompt step), 3.5c a vendor quotation email read and scored by AI into a Vendor Quotations row (fictional vendor). No exercise.
    The videos were recorded on the CODED training account and are sample files (hub, Day 3 page), played in the deck from
    `vidslide` (kit CSS and EXTRA_JS: the source works on the site and from a folder copy; Space plays a focused video).
    The runbook has a narration script for Demos 3.1, 3.5, 3.5b and 3.5c. Block 4 and the afternoon did not change. Day 3 has
    52 slides, 41 sample files. MAP questions, the OUTCOMES and the survey payloads did not change.
38. 19 Nov 2026, morning of Day 3 (Aya): Block 1 (09:10-09:45) opens with scheduled prompts before the built-in agents: a term
    slide, Demo 3.0 (a weekly request on training requests and quotations, run once, then Schedule this prompt, Sunday 8:00) and
    four facts (Microsoft 365 Copilot license, up to 10 per person, only you see it, it writes but does not send or approve).
    Task 3.1 is 10 minutes; Block 2 is 09:45-10:45 and the optional Task 3.4 is 7 minutes. Day 3 has 55 slides.
    MAP questions and survey payloads did not change.
39. 19 Nov 2026, morning of Day 3 (Aya): Block 3 has an "Automate it, or not?" slide after the four questions (e3aon, a kit slide
    `aonslide`; data.AUTO_OR_NOT): six HR tasks, the room votes thumbs up or down, a click on a card shows the answer and reason.
    Block 3 timings are 11:05 when to automate (3), 11:08 the vote (5), then the parts and the three videos (5, 4, 4).
    Day 3 has 56 slides. MAP questions and survey payloads did not change.
40. 19 Nov 2026, morning of Day 3 (Aya): Task 3.0 (t3s, 6 minutes) after the scheduled prompts facts: schedule one tested request
    from the Prompt Bank, or the weekly or monthly request on the prompt sheet; no license: test it in Copilot Chat and write the
    schedule in the Prompt Bank. Block 1 is 09:10-09:50 (Demo 3.1 7 minutes); Block 2 is 09:50-10:45 with Task 3.3 and the
    optional Task 3.4 in one 12-minute slot. The lab has a Task 3.0 step. Day 3 has 57 slides. MAP and surveys did not change.
41. 19 Nov 2026, morning of Day 3 (Aya): participants build the Mutla Onboarding Buddy, not the policy agent (the trainer still
    demos the HR Policy Helper in Demos 3.2 and 3.3). Task 3.2 builds it from three files: the onboarding checklist and two new
    ones, the IT setup guide and the first-week FAQ; Task 3.3 tests it (BUDDY_TESTS: sign-in steps, where to go on day 1, the
    housing allowance). The optional Task 3.4 is the JD and Interview Generator (HIRE, HIRE_TESTS) with a new hiring guide
    (tone, inclusive language rules, competency framework, structured interviews) and the 2026 template. This is Aya's call and
    widens Decision 10 (recruitment) for this one optional task. 41 sample files plus 3 videos. MAP and surveys did not change.
42. 19 Nov 2026, Day 3 (Aya): the final survey is merged into the POST form in the portal (id 310d6449, slug unchanged, still
    published): Parts 1 and 2 are the MAP test (ids unchanged), Part 3 is the final survey with ids prefixed fs_ (fs_intro to fs_8),
    without its company field and its 6 "I can" items, because Part 1 rates them. 42 questions, 9 sections. The separate final
    survey (b84d43f1) stays published but is no longer linked. Kit: content.FORMS is a `_Forms` dict that hides "survey" from `in`
    checks, so the slides, pages and validator show one QR code (the POST form, now "Post-MAP test and final survey"); REDIRECTS
    sends /survey to the POST form; MAP_LEDE explains the one form. The repo's payloads post.json and final.json are still the two
    separate forms: do not push them to the portal.
43. 9 Dec 2026 (Aya): cohort 2, AIFHR-Dec/Dec-26, Sun 13 to Tue 15 Dec 2026, 09:00-15:00, Alsharekh, same content. DATES, DAYDATE,
    the trainer checklist and SURVEY cohort changed; "On Thursday" in the Day 1 notes is now "On Tuesday". New portal forms, copied
    from cohort 1 with the same questions and published: PRE e31ee46f (slug coded-ai-fundamentals-for-hr-dec-2026-map-test-pre-day-1)
    and POST + final survey e5b0fc7e (slug coded-ai-fundamentals-for-hr-dec-2026-map-test-post-day-3), both tagged AIFHR-Dec/Dec-26,
    viewers as in Decision 30. FORMS points at them; /pre, /post and /survey redirect to them. Cohort 1 forms (57d00a52, 310d6449,
    b84d43f1) keep their results and are no longer linked. The fictional practice data keeps its November dates.
44. 13 Dec 2026, morning of Day 1 (Aya): cohort 2 runs 09:00-14:00. Only `HOURS` changed (headers, day pages, decks, lesson
    plan, class plan). The run of show, block times, segments and slide-note times still follow the 09:00-15:00 plan; Aya runs
    the clock live. Content, MAP and surveys did not change.
45. 14 Dec 2026, morning of Day 2 (Aya): cohort 2's Day 1 covered Word, not Notebooks, so the Copilot Notebooks block moved to
    the end of Day 2 as an optional extra (topic c9, "Extra · Copilot Notebooks", 15:00-16:05 after the wrap, if time allows).
    Keys d13, t13, t14 did not change; they are now Demo 2.13, Task 2.13 and Task 2.14 (BLOCK sec 17), and the two lab steps
    moved to the end of the Day 2 lab. On the Task 2.14 slide the Ramadan question is a step, not a prompt bubble, so the slide
    fits. Day 1: Word, then Outlook is Block 3 (12:15-13:20, topic key still b4), its tasks are 1.3 to 1.6, the break is 13:20 and
    the wrap 13:35-13:55. The Day 2 callback and the Day 1 Prompt Bank and wrap no longer mention a notebook. The Day 2 wrap slide
    (w2) uses topic c8, so the deck sections run Wrap, Extra, Close. Slides: Day 1 61, Day 2 70, Day 3 57. Sample files,
    MAP questions and survey payloads did not change.
46. 14 Dec 2026, 08:42, before Day 2 (Aya): "Remove Forms. Outlook, Excel and PowerPoint. Forms and Notebooks are extra."
    Day 2 core: callback, Block 1 meetings (2.1, 2.2), Block 2 Outlook (2.3, 2.4), Block 3 Excel (2.5, 2.6), lunch, Block 4 PowerPoint
    (12:15-13:00, Tasks 2.7 and 2.8), Block 5 protecting employee data (13:00-13:30, Task 2.9), wrap 13:30-13:40, so the day fits
    09:00-14:00. Extras after the wrap, if time allows: Microsoft Forms (13:40-14:45, Tasks 2.10 to 2.12) and Copilot Notebooks
    (14:45-15:50, Tasks 2.13 and 2.14). Day 2 numbers were remapped (old 2.7-2.9 = new 2.10-2.12, old 2.10-2.12 = new 2.7-2.9);
    demo keys did not change. Task 2.7 now builds slides from the Q3 HR report (data.Q3), not from the Forms findings. The safe data
    story, card sort script and debrief no longer point to the survey comment. The afternoon break is gone. The Day 3 callback
    no longer mentions a training needs form. The sample files' About boxes carry the new numbers. MAP questions (none on Forms)
    and survey payloads did not change. Slides: Day 1 61, Day 2 70, Day 3 57.
