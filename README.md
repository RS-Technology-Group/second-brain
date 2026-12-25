# Second Brain: installation and user guide

A daily method to centralize tasks and to-dos, organize everything with PARA (Projects, Areas, Resources, Archive) and close the day with a debrief.

## Start here: set up your Second Brain in conversation

You do not need Git knowledge, a local clone, or an existing Notion account. In a compatible assistant, send this message with the repository link:

> I want to set up my Second Brain using https://github.com/RS-Technology-Group/second-brain. Please guide me through onboarding step by step, including creating a Notion account if I do not have one.

**For assistants:** when a person explicitly asks to set up Second Brain from this repository, read [the skill](skill/SKILL.md), [the generic template](config/config.template.md), [the onboarding guide](docs/onboarding.md) and the relevant adapter instructions from the same repository/ref. Begin the interview in the person's language. Check for an explicitly configured private source before starting a new setup; never guess or reuse someone else's configuration. If any required source is inaccessible, explain how to provide it before proceeding. The user does not need to read these documents themselves.

The guided setup includes account creation, personal workspace selection, connector authorization, configuration, PARA setup and a first-use check. The person completes login, consent and any necessary account steps on the official service; the assistant never asks for passwords, verification codes or tokens. See [onboarding](docs/onboarding.md).

The package separates the shared engine, adapter instructions and private user configuration:

| Part | File | Role |
|---|---|---|
| Engine | `skill/SKILL.md` | The method and the steps. Same for everyone. |
| Config | Private Notion page or local `config/config.md` | Your data: who you are, areas, routines, IDs, tools. Yours only. |
| Adapters | `adapters/` | Storage-specific guidance. |
| Guide | `README.md` | This document. |

The repository contains no personal records. The assistant and connected services handle your data under their own permissions and privacy policies. The engine is designed to work with any compatible assistant that can read its instructions and use the required tools.

---

## 1. What you need

- An assistant that can load the skill or read it as instructions and access the required tools (for example, ChatGPT or Claude; capabilities vary by environment).
- **A Notion account** (required for the supported storage adapter). You can create one during onboarding; see section 1.2.
- Optional: a calendar (Google Calendar, Outlook or another) and email (Gmail or Outlook), in read mode. If you have more than one calendar, connect all of them: the daily plan reads every one.

### 1.1 Why you need a Notion account

Second Brain does not store anything of yours. Your Notion does, and the skill only reads and writes there through the connector. Without a Notion account there is nowhere for the Inbox, tasks, projects, areas, resources and the Journal (the history of each day) to live.

Your data also stays in your own workspace, and you can open, edit and export everything in Notion at any time, without depending on the skill.

Notion is the supported storage adapter today. [Obsidian](adapters/obsidian/ADAPTER.md) is planned, not yet implemented or tested. The [adapter contract](docs/architecture.md) separates logical PARA records from their storage. You do not need to migrate existing Notion data.

### 1.2 How to create and connect your Notion account

1. If you do not have an account, open [Notion](https://www.notion.com/) and follow its sign-up steps. Use your own eligible account and read any terms presented; complete authentication yourself. Choose the free option if suitable and offered, without starting an unrequested paid plan.
2. Select or create your personal workspace and a private root page, for example "Second Brain". See [Notion's workspace guide](https://www.notion.com/help/create-delete-and-switch-workspaces). Avoid a shared work or school workspace unless you explicitly intend to store your personal records there and understand its access rules.
3. In the assistant's app/connector settings, locate Notion, connect your own account and authorize the intended root page and necessary permissions only. Interfaces and connector availability vary. See [Notion's connections guide](https://www.notion.com/help/add-and-manage-connections-with-the-api).
4. Ask the assistant to read the exact private root page you selected. Confirm the account and scope, then authorize only the proposed setup writes. If a connector is unavailable or cannot access the root, the assistant must explain the blocker and pause, not use another account.
5. Follow the [onboarding guide](docs/onboarding.md). The assistant proposes any missing databases and views under the authorized root, verifies what was created and performs a first-use check.

Be careful: share only what Second Brain needs. What is not shared with the connection, the skill cannot see.

## 2. Installation (10 to 30 minutes)

Choose the installation path that matches your assistant and where you want to keep your configuration.

### Option A: let Claude install it from the downloaded folder

1. Download or clone this repository from GitHub to your computer.
2. Connect Notion to Claude (section 1.2).
3. Open a new conversation in the Claude desktop app and give it access to the downloaded `second-brain` folder.
4. Say: "install the second brain from this folder". Claude reads the `README.md` and `skill/SKILL.md`, shows you the skill to save, and when you accept it starts the onboarding (the first question is the language) and builds your `config.md`.
5. Approve the creation of the databases and of the **Start here** page in Notion when Claude proposes them, and run the test in step 7 of the manual method below.

Note: Claude only does what you approve, and the skill is only installed after you save it. Depending on your app version, folder access may not be available; in that case use Option B.

### Option B: manual installation

1. **Connect your tools** in your assistant: Notion (section 1.2) and, if you want, calendar and email.
2. **Install the skill**: load `skill/SKILL.md` as a skill named `second-brain`.
3. **Create your config**: copy `config/config.template.md` to `config/config.md`. There are two ways to fill it in:
   - Manual: edit the file.
   - Guided (recommended): say "run the second brain onboarding". The skill interviews you and builds the config. **The first question is the language** you want to use to record everything (task titles, Journal entries, notes, database names) and the language you want to talk in. They can be different.
4. **Create the databases in Notion**: Tasks, Projects, Areas, Resources and Journal, with the fields in section 5. If you ask, the skill proposes creating them, named in your recording language, and only creates them after your ok.
5. **Create the Inbox view** in the Tasks database: filter "Project is empty and Life area is empty".
6. **Create the Today page** with a view of today's tasks, the overdue ones, the Inbox and the day's Journal entry (a view filtered by Date is today).
   Onboarding also offers to create a **Start here** page in Notion, in your recording language, that explains PARA, the daily cycle and the phrases the skill understands, plus a short description on each database (see section 5).
7. **Test**: say "daily plan" and then "debrief". If both work, the installation is ready.

### Option C: use GitHub and Notion from a cloud-connected assistant

1. Connect GitHub and Notion to your assistant and verify access to this repository and your personal Notion workspace.
2. Keep the engine in `skill/SKILL.md` in this repository. In your private assistant or project instructions, tell the assistant to fetch that file and its referenced configuration/adapter docs from the same repository/ref, then read your private Notion configuration page before each Second Brain operation. Use a reviewed commit or release for predictable behavior; choose when to update.
3. Create the personal configuration page from `config/config.template.md`, or keep an existing configuration using the [compatibility aliases](docs/configuration.md). Keep its URL in your private instructions. Never commit personal data or the private page URL to this repository. Each person uses their own accounts, root page and connection scopes.
4. Test reading the skill and configuration, then run a read-only task query from the device you intend to use. Notion write access is needed for recording plans and debriefs. Connector and instruction availability varies by assistant and device.

Example private instruction: "For Second Brain requests, fetch `skill/SKILL.md` from `OWNER/REPO` using GitHub, then fetch my configuration from `<private Notion page URL>`. Follow the skill with that configuration." If either source is inaccessible, report the problem before proceeding.

## 3. The method in 5 minutes

### PARA

PARA is a method created by Tiago Forte (see his book *Building a Second Brain*). This project is an independent adaptation and is not affiliated with or endorsed by him.

- **Project**: an outcome with a **completion criterion** and a next action. You committed to do it now. Example: "Publish the POC on the portfolio".
- **Area**: an ongoing responsibility, with no end and a standard to maintain. Example: Finances, Faith, a product in operation.
- **Resource**: reference. Asks for no action now. Example: study notes, references.
- **Archive**: what went inactive or finished. Never delete, only archive.
- **Someday / maybe**: ideas with no commitment. They are kept without cluttering your projects (a Project with Status "Someday").

### Two different things

- **Entity**: where the work happens (company, client).
- **Life area**: which part of your life the item belongs to.

A task has both. Example: entity "Company A", life area "Career".

### The Project test

Ask: **"Did I commit to do this now? Can I say when it ends?"** If not, it is not a Project.

### The cycle

1. **Capture**: everything that comes up goes to the Inbox, unclassified.
2. **Daily plan**: in the morning, a short conversation, calendar, Top 3, routines and overdue items.
3. **Debrief**: at the end of the day (or the next day), what was done, what was left, classify the Inbox, Top 3 for tomorrow and an end-of-day conversation.
4. **Weekly review**: stalled projects, planned projects ready to start, unused areas, the week's learning and a check of your calendars.

## 4. Daily use

Phrases the skill understands (the ones in your config count; these are the defaults):

| You say | What happens |
|---|---|
| "daily plan", "good morning", "time to work" | a short opening conversation, calendar, Top 3, routines and overdue items |
| "note: call the bank" | creates the task in the Inbox, unclassified |
| "sort my inbox" | proposes Project, Area, Resource or Archive, with the reason, and applies what you confirm |
| "debrief", "time to debrief", "yesterday debrief" | done, left over, Inbox, Top 3 for tomorrow and the end-of-day conversation |
| "weekly review" | projects with no progress, planned ones ready, empty areas, the week's learning |

### Rules the skill follows

- **A suggestion is not a record.** What the skill proposes (Top 3, "what must have happened") is marked as a suggestion and is only saved after your ok. It never fills in "Done" or "Personal notes" by deduction.
- **It confirms the day before writing.** In the debrief it says the date out loud ("debrief for yesterday, Tuesday, 12/01"). If weekdays are missing a Journal entry, it tells you and offers to do them. Weekends are optional.
- **An item that does not move needs a decision.** If the same item sits in the Top 3 or in "Left over" for 3 days in a row, the skill asks: change the time, split it into parts, or drop it?
- **The end-of-day conversation is one block.** The questions come together; a "nothing" counts for all of them. You can answer little by little. The debrief only closes when you say "you can close it".
- **An unanswered plan does not disappear.** If the morning plan went unanswered, at the next debrief the skill creates the day's entry with the plan marked "proposed, unconfirmed" and asks what happened.

Tips:
- Set the **Top 3** in the debrief. In the morning, you only confirm.
- If a project has no completion criterion, write one before activating it. This avoids endless projects.
- Fixed routines enter the daily plan on their own, from the config.

## 5. Database schema

The names below are the English defaults. If you chose another recording language, the skill creates the equivalent names in that language and records the mapping in the config (`notion.property_map`).

**Tasks**: Name, Status (To do, Doing, Waiting, Done), Due date, Entity (optional), Life area (optional), Project (relation), Hours (optional), Notes.

**Areas**: Name, Status (Active, Paused, Archived), Standard to maintain, Entity, Life area, Notes, Projects and Resources (relations).

**Projects**: Name, Responsible area (relation to Areas), Status (Someday, Planned, Active, Paused, Completed, Archived), Completion criterion, Entity, Life area, Tasks (relation).

**Resources**: Name, Status (Active, Archived), Tags, Life area, Responsible area (relation), Project (relation), Link, Notes.

**Journal**: Name (YYYY-MM-DD), Date, Top 3 today, Top 3 tomorrow, Learning. One record per day, with the sections Daily plan and Daily wrap-up in the page body (personal notes go in the wrap-up). The Today page shows the day's entry through a linked view (filter: Date is today).

**Learning** is filled in when you state a lesson or decide to change a routine, and at the weekly review.

**Start here page and descriptions.** Onboarding offers to create, after your ok, a short "Start here" page in your recording language and a one or two line description on each database. The page explains what PARA is (Project, Area, Resource, Archive, Someday / maybe), the Project test, the difference between entity and life area, the daily cycle, the phrases the skill understands, and where each database is. It holds no personal data. The skill never rewrites it without asking; if you change the method, it offers to update the page.

If your Notion already has similar databases, you do not need to recreate them: tell the config which property matches which field (see the "notion" section of your `config.md`).

## 6. Tone and personality

- **Human check-in.** The `checkin` section of the config holds the questions that open the daily plan (how was the night, any worries, any task off the radar) and the end-of-day ones (a personal note, how you are, planning to keep). The skill picks up to 3 at a time, in a conversational tone. Whatever you want to keep goes to the Personal notes section of the Journal, in your own words.
- **Retro touch (optional).** With `catchphrases: true` in the `personality` section, before reading or writing the skill shows one short line in italics with a quote from an 80s or 90s movie or cartoon, ending with an emoji (for example: *Rewinding the tape before returning it to the video store... ⏪*), and repeats it in the status text while it works. Never in the final reply and never on delicate subjects. It is off by default.
- **Style.** `style_rules` in the config (for example, characters to avoid) applies to everything the skill writes.

## 7. A profile that learns

The config file has a `living_profile` section. In the debrief, the skill may ask up to two questions to improve the system.

Rules:
- Only what you **said or confirmed** goes into the profile.
- Nothing is deduced or inferred.
- You can ask to see, correct or delete any line.

## 8. Security and privacy

- The repository does not collect personal data; your assistant and connected providers may process data according to their policies. Limit their access to the personal workspace and authorized tools.
- **Read by default** for email and calendar. Sending email, accepting an invite and deleting only happen with your ok.
- Use `read_only` and `do_not_touch` in the config to protect areas (for example, your employer's workspace or personal finances).
- Do not publish your `config.md`, private URLs, task records or vault. Keep personal data outside the repository. The `.gitignore` is a safeguard against accidental additions, not an access-control mechanism. Review staged content and history before publishing.
- Repository read access protects upstream writes, not the ability to copy the code. Use separate accounts and least-privilege connectors. See [SECURITY.md](SECURITY.md).
- Never store passwords, card numbers or documents in the config.

## 9. Maintaining the skill

- **Single source.** This repository is the reference for the skill and template. Update the skill here first. Cloud-connected assistants can fetch it from GitHub; for installed copies, compare against the repository during the weekly review and update when it changes.
- **Your config** stays out of the repository. Keep it in a private Notion page or a private local file and use one as the authoritative copy.
- **History.** Use small commits with short messages (for example, "debrief: only closes on you can close it").

## 10. Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| The skill asks for onboarding again | config missing or a required field empty | fill in name, language, recording language, time zone and life areas |
| It cannot find the Tasks database | wrong ID in the config | paste the `collection://` of the database again |
| It creates a task with no Area | that is Inbox behavior | classify it in the debrief |
| The daily plan has no calendar | calendar not connected | connect Google Calendar or Outlook |
| An appointment does not show up | it is in another calendar | connect the missing calendar; the skill warns when something you mentioned does not appear |
| Too many projects in the list | items that are Areas marked as Projects | move the item to the Areas database or use Someday / maybe |
| A new command is not recognized | the phrase is not in the config `commands` section | add the phrase to the config and save the skill again |
| Records come out in the wrong language | `recording_language` empty or wrong | set `recording_language` in the config |

## 11. Roadmap

Version 0.2 is the existing Git baseline. The proposed 0.3.0 release adds adapter documentation and compatibility safeguards without changing PARA or migrating data.
- 0.3.0: public-release readiness, Notion documentation and configuration compatibility. Pending review and acceptance tests.
- 0.4.0: implement and validate Obsidian support in a separate change.
- 1.0.0: stable distribution after both adapters meet the same acceptance criteria.

See [release checklist](docs/release-checklist.md) and [acceptance tests](docs/acceptance-tests.md).
