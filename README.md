# daily-class-check

**A skill for teachers and tutors: it takes your attendance log, the day's assignment and test submissions and your answer key, then gives you an attendance register, a tracker of who submitted on time, late or not at all, and a personal feedback email for every student who needs one.**

Use it at the end of any day when students hand work in at different times and you'd otherwise check each one by hand and write every email yourself.

## What it does

1. **Attendance:** matches messy Zoom, Meet or paper-register names to your class list ("Aarav S.", "Priya's iPhone") and marks each student Present, Late, Partial or Absent.
2. **Submissions:** converts every timestamp to your time zone, marks each item On time, Late (with how late), Missing or Resubmitted, and scores it against your answer key or rubric.
3. **Feedback emails:** drafts one email per student (80–160 words): something they did well, up to three mistakes with the correct method, and any late or missing work. It never mentions other students.
4. **Flags for you:** uncertain name matches, answers that need your judgement, submissions that don't add up, and questions most of the class got wrong.

It only drafts emails. Nothing is sent unless you ask and a mail tool is connected.

## Example: a messy real-world day

**Input** (all names and emails are made up). The full files are in [`examples/grade8-maths`](examples/grade8-maths).

- **Class list:** 8 students with emails.
- **Zoom participants export:** host's local time, names like `Aarav S.`, `Priya's iPhone` (left and rejoined), `Sana`, and a guest `Rahul (Ananya's dad)`. Rohan Das has no entry.
- **Google Form export, timestamps in UTC:**
  ```
  2026-11-24 12:59:59 UTC,rohan.das@school.example,Assignment 3,2/7,1/2,3/4,5/6,"7/12 is bigger because 7 is bigger"
  2026-11-24 13:12:30 UTC,kabir.singh@school.example,Assignment 3,7/10,1/2,3/4,2/6,"2/3"
  2026-11-24 13:40:12 UTC,kabir.singh@school.example,Assignment 3,7/12,1/2,3/4,2/6,"2/3 because 8/12 vs 7/12"
  2026-11-24 12:44:59 UTC,rohan.das@school.example,Quiz 2,3:4,15,2:3,12,40
  ...
  ```
- **Answer key:** Assignment 3 due 6:00 pm IST, Quiz 2 closes 6:15 pm IST, class 5–6 pm IST.

**Prompt:** `/daily-class-check Here are today's files for Grade 8 Maths. I'm Ms. Verma.`

**Output** (excerpt; the full output is in [`examples/grade8-maths/output.md`](examples/grade8-maths/output.md)):

> **Summary**
> - 8 students on the list: **4 Present, 1 Late, 1 Partial, 2 Absent**.
> - Assignment 3: 3 on time, 3 late, 2 missing. Quiz 2: 6 on time, 2 missing.
> - **Reteach:** Quiz 2 Q4. 5 of 6 students gave the larger share (12) instead of the smaller one (8).
> - All form timestamps were in UTC and have been converted to IST before checking deadlines.
>
> **Needs your check**
> 1. **Rohan Das** has no Zoom entry, so he's marked Absent, but he submitted the in-class Quiz 2 at 6:14 pm. Did he join under another name? His email is on hold.
> 2. **"Rahul (Ananya's dad)"** joined 5:05–5:09 pm. Not counted as Ananya attending.
> 3. **Assignment 3 Q5 needs your review for Priya and Sana** (the rubric isn't clearly met either way).
> 4. **Kabir** submitted Assignment 3 twice, both late. Graded the later one (4/5; the earlier one scored 2/5).
>
> | Student | Assignment 3 (/5) | Quiz 2 (/5) |
> |---|---|---|
> | Kabir Singh | Late 1 h 10 min · 4/5 (resubmitted) | On time · 2/5 |
> | Rohan Das | Late 30 min · 3/5 | On time · 4/5 |
> | Priya Nair | On time · 4/4 marked · Q5 needs review | On time · 4/5 |
> | … | | |
>
> **HOLD – confirm whether Rohan attended class before sending**
> **To:** rohan.das@school.example
> **Subject:** Grade 8 Maths – your work for 24 Nov: fractions to fix
>
> Hi Rohan,
>
> Well done on Quiz 2: you scored 4/5.
>
> On Assignment 3 (3/5), there are two things to fix:
> - **Q1:** You wrote 2/7, which comes from adding the tops and the bottoms. Make the denominators the same first: 1/4 + 1/3 = 3/12 + 4/12 = 7/12.
> - **Q5:** You can't compare 2/3 and 7/12 just by the top numbers. Convert first: 2/3 = 8/12, which is bigger than 7/12, so 2/3 is bigger.
>
> On Quiz Q4, the smaller share of 20 in the ratio 3:2 is 8 (the shares are 12 and 8). Also, your assignment arrived 30 minutes after the 6 pm deadline.
>
> Keep going, you're close!
>
> Ms. Verma

Note what it caught: Rohan's 12:59 UTC submission looks on time but is 6:29 pm IST, so it's 30 minutes late. Kabir's "2/6" doesn't show *why* he went wrong, so his email explains the method instead of guessing.

## What you give it

| Input | Examples |
|---|---|
| Class list | Name and email (CSV, sheet or pasted list) |
| Attendance | Zoom or Google Meet participant export, typed paper register, sign-in sheet |
| Submissions | Google Form, LMS or spreadsheet export with timestamps, or pasted answers |
| Answer key or rubric | Answers per question, rubric criteria for written work, and each item's deadline |

Also tell it: class time and length, time zone, and the name to sign emails with. Defaults: **Late** means joining more than 10 minutes after the start, **Partial** means present for under 50% of the class, and a deadline with no time means 11:59 pm.

## Install

**Claude Code**
```bash
mkdir -p ~/.claude/skills/daily-class-check
curl -L https://raw.githubusercontent.com/msiwatch/daily-class-check-skill/main/daily-class-check/SKILL.md \
  -o ~/.claude/skills/daily-class-check/SKILL.md
```
Restart Claude Code if this is your first skill, then type `/daily-class-check` or just ask "check today's submissions and draft feedback emails".

**Claude (claude.ai)**: download the `daily-class-check` folder, zip it, and upload it where your account manages skills.

**Codex, Cursor, Copilot and other tools that read SKILL.md**: copy the `daily-class-check` folder into the skills folder your tool uses, then call it by name (for example `$daily-class-check` in Codex).

## Privacy

Student data stays in your own chat. Replace real names with made-up ones before sharing any output publicly, as this README does.
