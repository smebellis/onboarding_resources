# FIRST WEEK KICKOFF: Everything You Need to Know

This document ties everything together. Read this first.

---

## What You're About to Start

A **30-minute daily ritual** that compounds into real independence.

**Time invested per week:** 2.5 hours (5 days × 30 min)
**Expected outcome after 12 weeks:** 80%+ code independence

This works because:
- It's automatic (same time every day)
- It's visible (printed checklist on your monitor)
- It's physical (your hand checks boxes, builds habit)
- It compounds (each function teaches you patterns for the next)
- It's accountability (you can't hide from a checked box)

---

## The Stack (Simple)

| What | Where | Why |
|------|-------|-----|
| Daily interrupt | Google Calendar (8:00 AM) | Pops up, can't ignore |
| The walkthrough | HTML interactive file | Frictionless, auto-exports |
| Storage | Markdown files (~/learning-log/) | Fast, searchable, portable |
| Tracking | Printed weekly checklist | Visible, psychological win |
| Accountability | Calendar + printed checklist | Physical proof |

---

## SETUP (Do This Sunday or Monday Morning)

Total time: **20–30 minutes**

### Task 1: Create Folders (2 min)
Open terminal/command prompt. Paste this:

```bash
mkdir -p ~/learning-log/daily-walkthroughs
mkdir -p ~/learning-log/WEEKLY_CHECKLISTS
touch ~/learning-log/MONTHLY_TRACKER.txt
```

### Task 2: Bookmark the HTML File (1 min)
1. Open your browser
2. Go to: File → Open → Navigate to the HTML file location
   ```
   ~/learning-log/socratic_walkthrough_interactive.html
   ```
3. Bookmark this page (Cmd+D or Ctrl+D)
4. Rename bookmark to: "📚 Code Walkthrough"
5. Close the file (you'll open it fresh Monday morning)

### Task 3: Create Google Calendar Event (5 min)
Follow the guide: `GOOGLE_CALENDAR_SETUP_GUIDE.md`
Key points:
- Event: "📚 Code Walkthrough"
- Time: 8:00–8:35 AM
- Repeat: Mon–Thu, every week
- Notification: 15 min before (popup)

### Task 4: Print Your Weekly Checklist (3 min)
1. Open: `DAILY_EXECUTION_SYSTEM_PEN_AND_PAPER.md`
2. Find the section: "WHAT TO PRINT & TAPE TO YOUR MONITOR"
3. Print that page
4. Don't tape it yet (tape it Monday morning, after you do Monday's walkthrough)

### Task 5: Pick Your First Function (3 min)
Look at the code you need to understand this week for your current work.
Pick ONE function (~30 lines, not the most complex, not the simplest).

Write it down on a sticky note:
```
FIRST WALKTHROUGH:
File: ___________________
Function: ___________________
Why: I need to understand this for [current story]
```

Stick it on your monitor. You'll reference this Monday at 8:00 AM.

### Task 6: Set Your Phone Alarm (1 min)
Create a recurring alarm:
- **Name:** "Code Walkthrough 📚"
- **Time:** 7:55 AM (5 min before)
- **Repeat:** Mon–Thu
- **Notification:** "Time to understand code"
- **Sound:** Something you like (not annoying)

This alarm is your backup. Calendar is primary, alarm is secondary.

---

## MONDAY MORNING: First Walkthrough (Do This)

Time: **7:55–8:40 AM**

### 7:55 AM: Prep (5 min)

```
□ Alarm goes off
□ Read your sticky note (the function you picked)
□ Open the printed weekly checklist (temporary, you'll tape it after)
□ Open the HTML file in a browser tab (bookmarked as "📚 Code Walkthrough")
□ Put the sticky note in front of you
□ Get a pen (you'll fill in the checklist by hand)
```

### 8:00 AM: Calendar Event Pops Up

Don't dismiss it yet. Read it. It reminds you what to do.

Then dismiss it and start the walkthrough.

### 8:00–8:35 AM: The 5 Phases

You're doing this for the first time. It might take 35 minutes, or it might take 40.
That's okay. The phases are:

1. **Surface** (5 min) — What is this thing?
2. **Signature** (5 min) — What's the contract?
3. **English** (10 min) — Narrate the code
4. **What-If** (7 min) — Find edge cases
5. **Team Questions** (3 min) — What should I ask?

**Follow the checklist in the HTML form.** It guides you.

**If you get stuck:**
- Reread the code
- Look up a library/function
- Ask Claude a *specific* question ("What does X.method(Y) do?")
- Don't ask Claude to do the walkthrough for you

**Set timers on your second monitor** (or your phone) so you stay within budget.

### 8:33 AM: Export

Click "Save & Export as Markdown"

The file auto-saves to: `~/learning-log/daily-walkthroughs/[function_name].md`

### 8:34 AM: Record It

Open your printed weekly checklist.
Write down:
```
MONDAY
Code: [Function name]  ✓
Q1: [Your top question]
Q2: [Your second question]
```

Check the box.

### 8:35 AM: Done

You're done 5 minutes early (or on time).
You've:
- ✓ Understood one piece of code deeply
- ✓ Generated 2 good questions
- ✓ Created a markdown record of it
- ✓ Checked a box (habit building)

Walk into standup feeling smart.

---

## TUESDAY–THURSDAY: Same Ritual

**8:00 AM:** Calendar/alarm pops up
**8:03 AM:** Pick a new function (write it on your sticky note)
**8:05–8:35 AM:** Do the walkthrough (follow the phases)
**8:33 AM:** Export the markdown file
**8:34 AM:** Record on your printed checklist

By Thursday at 8:35 AM, you have:
- 4 markdown files (proof you did it)
- 8 good questions (you're thinking better)
- A printed checklist with 4 checkmarks (visible accountability)

---

## FRIDAY: Reflection (20 min)

**Time:** After standup (around 9:30 AM)

**Process:**

1. **Count your wins** (1 min)
   - Look at your printed checklist
   - You should have 4 checkmarks
   - If yes, great. If not, note why (for learning)

2. **Review your questions** (3 min)
   - Look at all your Q1/Q2 from the week
   - Which one is the *best*? (blocks progress most, teaches most)
   - Write it on a sticky note or new section

3. **Learn the concepts** (5 min)
   - Open your 4 markdown files
   - Skim them
   - What patterns did you see repeated?
   - Write down 2–3 concepts you noticed

4. **Plan next week** (3 min)
   - Pick a theme for next week's walkthroughs
   - Examples: "Error handling", "Data flow", "API integration"
   - Write it down: "Next week focus: ___________"

5. **Ask one question in Slack** (5 min, optional)
   - Post your top question to a team channel
   - Don't ask "how do I..." 
   - Ask "I read [function]. Why does it do [X] instead of [Y]?"
   - This gets you better answers + shows quality thinking

6. **Update monthly tracker** (2 min)
   - Open ~/learning-log/MONTHLY_TRACKER.txt
   - Add this week's row:
     ```
     Week 1 (May 5–9): 4 walkthroughs ✓ | 1 Q asked | 3 concepts
     ```

7. **Prep for next week** (1 min)
   - Print a fresh weekly checklist
   - Tape it over this week's (on your monitor)
   - You're ready for Monday

---

## By End of Week 1

You have:
- ✓ 4 markdown files (searchable learning log starts)
- ✓ 8 good questions (you're asking smarter questions)
- ✓ 1 printed checklist with all boxes checked (visual proof)
- ✓ A habit (8:00 AM is now automatic)
- ✓ Confidence (you understood 4 functions deeply)

---

## By End of Month 1 (Week 4)

You have:
- ✓ 16 markdown files (searchable knowledge base)
- ✓ 32 good questions (you're recognized for smart thinking)
- ✓ 4 printed checklists (wall of proof)
- ✓ A real habit (you'd feel weird *not* doing it)
- ✓ 20% code independence (you need Claude less)

---

## By End of Month 3 (Week 12)

You have:
- ✓ 48+ markdown files (you've studied ~50 functions)
- ✓ 80+ good questions (senior-level thinking)
- ✓ 12 printed checklists (proof on your wall)
- ✓ Unbreakable habit (8:00 AM is sacred)
- ✓ 80%+ code independence (you ship features without Claude)

---

## Common Questions

**Q: What if I miss Monday?**
A: You catch up Tuesday. Never miss two in a row. If you miss Mon+Tue, resume Wed. Don't break the habit long-term over one bad day.

**Q: What if the code is complex and I don't finish in 30 min?**
A: That's okay. Take the full 40 minutes on that function. But then do shorter functions the next day to catch up. Average ~30 min per day.

**Q: What if I don't understand even after the walkthrough?**
A: That's fine. Document it: "I don't understand why the function does X." That question IS valuable. Ask your team. Learning happens in the gap between understanding and confusion.

**Q: Should I share my walkthroughs with my team?**
A: Not yet. In week 2, ask one good question in Slack. In week 4, mention "I've been doing daily code walkthroughs" in standup. By week 8, your team will notice the quality of your thinking. That's all the proof you need.

**Q: Can I do this in the evening?**
A: No. You specified "first thing in the morning." Evening is when you're tired and you'll skip. Don't change it. Protect 8:00 AM like it's a meeting with your boss.

**Q: What if I travel or take vacation?**
A: Pause the system. Don't try to "catch up" on the weekend. When you come back, resume Monday. Consistency beats catching up.

---

## The Mindset Shift

**This week:** "I'm learning code"
**This month:** "I understand 20% of the codebase"
**Month 3:** "I can ship features independently"

The walkthrough isn't just learning. It's **proving to yourself** that you're getting better.

Every checkbox is evidence.
Every markdown file is proof.
Every question you ask shows progress.

---

## Your First Week Checklist

### Sunday Evening (30 min setup)
```
□ Create learning-log folders
□ Bookmark HTML file
□ Create Google Calendar event
□ Print weekly checklist
□ Pick first function (sticky note)
□ Set phone alarm
```

### Monday (35 min walkthrough)
```
□ 7:55: Alarm goes off, open HTML file
□ 8:00: Calendar event pops up (read it)
□ 8:00–8:35: Do the walkthrough
□ 8:33: Export markdown file
□ 8:34: Check off printed checklist
□ 8:35: Done. Walk into standup.
```

### Tuesday–Thursday (same as Monday)
```
□ Pick a function
□ Follow the 5 phases
□ Export markdown
□ Check off the box
```

### Friday (20 min reflection)
```
□ Review your 4 walkthroughs
□ Pick your best question
□ Ask it in Slack
□ Update monthly tracker
□ Print fresh checklist for next week
```

---

## Success Metrics

By end of week 1:
- ✓ 4 walkthroughs completed
- ✓ 4 checkboxes on printed checklist
- ✓ 4 markdown files in your folder
- ✓ 8 good questions generated

If you hit 4/4 on Monday–Thursday, you're in the system. You've proven it works.

---

## Files You Have

1. **SOCRATIC_CODE_WALKTHROUGH_FRAMEWORK.md**
   - The complete guide with examples
   - Reference this if you're confused on a phase

2. **socratic_walkthrough_interactive.html**
   - The tool you'll use every morning
   - Bookmark this, open at 8:00 AM

3. **QUICK_REFERENCE_AND_WEEKLY_TRACKER.md**
   - Cheat sheets and weekly log template
   - Print the quick reference, tape it to your monitor

4. **DAILY_EXECUTION_SYSTEM_PEN_AND_PAPER.md**
   - How to track with pen & paper
   - The weekly checklist to print
   - Friday reflection template

5. **GOOGLE_CALENDAR_SETUP_GUIDE.md**
   - Step-by-step calendar setup
   - Follow this Sunday evening

6. **This file** (FIRST_WEEK_KICKOFF.md)
   - Everything tied together
   - Your starting point

---

## You're Ready

Everything is built. All you need to do is start Monday at 8:00 AM.

**The system doesn't fail.** People do. But you've already decided to commit 30 min a day. That's the hard part.

The rest is just showing up.

---

## One More Thing

When you get stuck (and you will), come back to this:

> "I'm not building a learning system. I'm building a habit.
>
> The checklist makes the habit visible.
> The streak makes me want to continue.
> The exported files prove I did it.
>
> By week 3, I won't need the alarm. I'll just do it at 8:00 AM.
> By week 8, I'll ship a feature independently.
> By month 3, I'll be the person asking smart questions."

That's the promise.

Now go set up your folders, bookmark the HTML file, and create that calendar event.

Monday at 8:00 AM, we're starting.

🚀
