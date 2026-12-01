---
name: daily-class-check
description: Daily class check for teachers and tutors. Takes the day's attendance (class list, Zoom/Meet log or sign-in sheet), checks every assignment and test submission against the answer key or rubric, marks who is present, late, missing or needs help, and drafts a personalized feedback email for each student about their mistakes and how to fix them. Use when someone says "take attendance", "check today's submissions", "grade the assignments", "who hasn't submitted", or "email students their feedback".
---

# Daily class check

Turn one day of class records into three things: an attendance register, a submission tracker, and one feedback email per student. Work in the order below and finish each step before the next.

## 0. Collect the inputs

You need four things. If one is missing, say which and ask for it once; don't guess.

1. **Class list**: student name and email. This is the source of truth for names and the student count.
2. **Attendance record** for the date: a register, sign-in sheet, or a Zoom/Meet participants export with join and leave times.
3. **Submissions**: every assignment and test turned in, with a timestamp (form export, LMS export, or pasted answers).
4. **Answer key or rubric** for each item, plus each item's **deadline** (date, time and time zone).

Also confirm: the **class start time and length** (for late and partial attendance), the **class time zone**, and the **teacher's name** for signing emails. If the user gives no thresholds, use the defaults in step 1. If a deadline has a date but no time, use 11:59 pm in the class time zone and say so in "Needs your check".

**Convert every timestamp to the class time zone before comparing anything.** Form and LMS exports are often in UTC (look for "UTC", "Z" or "+00:00"); Zoom and Meet exports use the host's local time. If a Zoom or Meet export doesn't state its time zone but the host joined within a few minutes of the class start in the class time zone, treat it as the class time zone and note that under "Needs your check". Ask only when a file's time zone can't be worked out this way.

## 1. Attendance

Match every attendance entry to a class-list name (see "Matching names" below). Then mark each student with exactly one status:

- **Absent**: no entry at all.
- **Partial**: present for less than 50% of the class (add up all their sessions if they left and rejoined).
- **Late**: present for at least 50%, but joined more than 10 minutes after the start.
- **Present**: present for at least 50% and joined within 10 minutes of the start.

If the record has no leave times (e.g. a paper register), assume the student stayed to the end unless a leave time or note says otherwise. Keep any reason written next to a name (illness, sick bay, excused, sports team) in the Note column.

Ignore the teacher, co-hosts and unmatched guests, but list unmatched guests under "Needs your check".

## 2. Check every submission

For each student and each item:

- **Status:** On time (at or before the deadline), Late (after it; state by how long), Missing (no submission), Resubmitted (more than one entry), or Unconfirmed (a submission probably from this student but not certain, e.g. sent from a personal email; see "Matching names").
- **Several entries:** grade the latest one made before the deadline. If every entry is late, grade the latest one and mark it Late. Mention earlier attempts only if the score changed.
- **Matching:** match submissions to students by email first, then by name (see "Matching names"). A submission that matches no one goes under "Needs your check".
- **Score:** mark each answer against the key or rubric. Accept equivalent forms (0.5 = 1/2, 3 : 4 = 3:4) unless the key demands an exact form. A blank answer scores 0 and counts as a mistake ("left blank"). Never invent a score.
- **Unclear marks:** if an answer only partly meets a rubric, or the rubric doesn't cover it, mark that question "Needs teacher review" and leave it out of the score. Write the score as `4/4 marked · Q5 needs review` so the pending mark is visible.
- **Mistakes:** for each wrong answer, record the question, what the student wrote and the correct answer. Add the cause only when the answer shows it plainly (e.g. 2/7 for 1/4 + 1/3 shows they added tops and bottoms). If the cause isn't clear, say so and explain the correct method instead; never guess at what the student was thinking.
- **Written work (essays, paragraphs, long answers):** score each rubric criterion separately, quote at most one short phrase from the student's work for each problem, and show a corrected version of that phrase.
- **Class-wide mistakes:** if half or more of the students who answered a question got it wrong, flag it in the summary as worth reteaching. Still give each student their own correction, without telling them how others did.

## 3. Draft one email per student

Write an email for every student on the class list who has a mistake, a late or missing item, or a Late, Partial or Absent mark. Students with a clean day get a short "well done" email only if the user asks for them. Never draft an email to anyone who isn't on the class list.

If a student has an Unconfirmed submission, an uncertain name match, or an oddity under "Needs your check" that changes what their email would say, still draft their email, but put **HOLD – confirm [what] first** above it, and don't call any work missing until it's confirmed.

Every email follows this shape:

- **Subject:** `[Class name] – your work for [date]: [one-phrase summary]`
- **Greeting** with the student's first name.
- **One specific thing they did well** (a score, a hard question they got right, or "thanks for submitting on time"). If nothing applies, thank them for their effort this week.
- **Mistakes to fix:** at most three, most important first. For each: the question, what went wrong in plain words, and the correct method or answer, in one or two sentences. Show working for maths. If there are more than three, add one line saying the teacher will go through the rest in class.
- **Attendance or missing work** (only if it applies): state the fact and the next step, e.g. "Assignment 2 is still missing. Please submit it by Friday 5 pm." If the inputs give no catch-up deadline, write `[date]` for the teacher to fill in and list it under "Needs your check"; never invent one. If the note gives a reason such as illness, be kind: wish them well and say how to catch up, rather than flagging the absence.
- **Close:** one encouraging line and an offer of help, then the teacher's name.

Rules for every email:

- 80–160 words in the body. Warm, direct, no jargon, no sarcasm.
- Only this student's information. Never mention another student or class rankings.
- Use the student's exact scores and answers from step 2. Don't add facts that aren't in the inputs.
- If the student's work is "Needs teacher review", say the teacher will follow up; don't guess a mark.
- Draft only. Never send an email unless the user explicitly asks and a mail tool is connected.

## 4. Output, in this order

1. **Summary** (3–5 lines): date, students on the list, counts of Present / Late / Partial / Absent, submissions on time / late / missing for each item, and any question flagged for reteaching.
2. **Needs your check:** uncertain or by-elimination name matches, unconfirmed submissions, people or submissions not on the class list, answers needing teacher review, assumed deadlines, and anything odd (e.g. a submission from a student marked Absent). Write "None" if empty.
3. **Attendance table:** Student | Status | Joined | Minutes present | Note.
4. **Submission tracker:** one row per student, one column per item, each cell like `On time · 8/10` or `Missing`.
5. **Emails:** one block per student, each starting with `To: email`, then the subject and body, ready to copy. End with one line listing students who got no email and why (e.g. "No email needed: Sana (all work on time and correct)").

Use tables in the chat. If the user wants files, also give the attendance table and tracker as CSV.

## Matching names

Exports rarely match the class list exactly. Match a name when it is clearly the same person: same email address, different case, extra spaces, a surname initial ("Aarav S."), first name only when it's unique on the list, or a device name containing the name ("Priya's iPhone").

If two students share a first name and one of them is already matched elsewhere in the same record, the other entry can be matched by elimination; list it under "Needs your check" as "matched by elimination". If two students could still match, or the match is a guess (such as an unknown personal email), don't pick one: mark it Unconfirmed, list it under "Needs your check", and wait for the user to confirm.

A device or guest name that mentions a student but is someone else ("Rahul (Ananya's dad)") doesn't count as the student attending; list it under "Needs your check".

## Checks before you answer

- Every student on the class list appears in the attendance table and the tracker exactly once.
- Status counts in the summary add up to the class size.
- Every score in an email matches the tracker.
- Every late/on-time call was made after converting to the class time zone.
- Every late or missing item in the tracker is mentioned in that student's email.
- No email names another student, and no email goes to anyone off the class list.
- No email calls work missing while that student has an Unconfirmed submission.
