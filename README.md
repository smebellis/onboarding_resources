# Onboarding Resources

A practical, documentation-first toolkit for building engineering independence through daily code walkthroughs, deliberate code-writing practice, and consistent progress tracking.

This repository provides a complete personal operating system for:
- understanding unfamiliar code faster,
- writing production code with more confidence,
- creating visible accountability for weekly improvement.

## Who This Is For

This project is designed for early-career or onboarding engineers who want a repeatable process to move from:

"I need help on every ticket"

to:

"I can explore, plan, implement, and verify most tickets independently."

## What Is Included

The repo is organized around three integrated systems:

1. Learning System (morning): Socratic code walkthroughs
2. Execution System (afternoon): ticket delivery workflow
3. Accountability System (weekly/monthly): progress visibility and reporting

### Core Documents

- `FIRST_WEEK_KICKOFF.md` - onboarding checklist for starting the system
- `COMPLETE_SYSTEM_INTEGRATION.md` - how all systems connect day-to-day
- `SOCRATIC_CODE_WALKTHROUGH_FRAMEWORK.md` - 30-minute walkthrough method
- `CODE_WRITING_PLAYBOOK.md` - full implementation workflow for tickets
- `CODE_WRITING_QUICK_REFERENCE.md` - condensed checklist and decision flow
- `DAILY_EXECUTION_SYSTEM_PEN_AND_PAPER.md` - print-and-track ritual
- `GOOGLE_CALENDAR_SETUP_GUIDE.md` - recurring reminder setup
- `PROGRESS_TRACKING_AND_MANAGER_UPDATES.md` - weekly/monthly/quarterly reporting
- `QUICK_REFERENCE_AND_WEEKLY_TRACKER.md` - quick card + weekly log template
- `RANDOM_THOUGHTS_SYSTEM.md` - capture-and-sort question workflow
- `SYSTEM_SUMMARY.md` - top-level map and reading order

## Recommended Reading Order

If you are starting from zero, read in this order:

1. `FIRST_WEEK_KICKOFF.md`
2. `SYSTEM_SUMMARY.md`
3. `SOCRATIC_CODE_WALKTHROUGH_FRAMEWORK.md`
4. `CODE_WRITING_PLAYBOOK.md`
5. `PROGRESS_TRACKING_AND_MANAGER_UPDATES.md`

Then keep the quick references visible while working:
- `CODE_WRITING_QUICK_REFERENCE.md`
- `QUICK_REFERENCE_AND_WEEKLY_TRACKER.md`

## Daily Workflow (High Level)

1. Morning (30-35 min)
	- Run one Socratic walkthrough on a real function in your codebase.
2. During ticket work
	- Use Explore -> Plan -> Code -> Verify from the playbook.
3. End of week
	- Summarize shipped work, patterns learned, questions asked, and blockers.

## Quick Start

### 1) Prepare your folders

```bash
mkdir -p ~/learning-log/daily-walkthroughs
mkdir -p ~/learning-log/WEEKLY_CHECKLISTS
touch ~/learning-log/MONTHLY_TRACKER.txt
```

### 2) Set your recurring calendar event

Follow `GOOGLE_CALENDAR_SETUP_GUIDE.md` and create:
- Event name: "Code Walkthrough"
- Time: 8:00-8:35 AM
- Days: Monday-Thursday

### 3) Print your tracking sheet

Use the printable section in `DAILY_EXECUTION_SYSTEM_PEN_AND_PAPER.md` and keep it visible at your desk.

### 4) Start your first walkthrough

Pick one function from your active codebase and apply the 5 phases in `SOCRATIC_CODE_WALKTHROUGH_FRAMEWORK.md`.

## Repository Metadata

This repo also contains a small Python scaffold:
- `main.py` - minimal entry point
- `pyproject.toml` - project metadata (`onboarding-resources`, Python >= 3.12)

You can run it with:

```bash
python main.py
```

Expected output:

```text
Hello from onboarding-resources!
```

## Success Criteria

You are using this system effectively if, over time, you can show:
- more tickets completed without step-by-step handholding,
- faster code comprehension of unfamiliar modules,
- better questions in team discussions,
- clear, written weekly evidence of growth.

## Contributing / Customizing

This is a personal workflow toolkit. Customize freely:
- adjust times and cadence,
- adapt templates for your team,
- rename sections to fit your stack.

The key is consistency: keep the core daily and weekly loops intact.
