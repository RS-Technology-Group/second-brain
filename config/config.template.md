# Second Brain configuration (template)

Copy this file to a private Notion page or private `config.md` outside the repository, fill it in and keep it where only you can access it. Technical identifiers are canonical English; translate the values, not the keys. Existing Portuguese configurations are supported by the [configuration reference](../docs/configuration.md).
This template is generic. Your personal data lives only in your own `config.md`.

Fields marked (required) must be filled in for the engine to work.
The others can stay empty.

The easiest way to fill it in is the guided onboarding: ask "run the second brain onboarding" and the skill interviews you and builds the file.

---

## profile

- name: (required) how the person wants to be called
- language: (required) the language the assistant talks in, e.g. en-US
- recording_language: (required) the language used to record everything in your tools (task titles, Journal entries, notes, database and property names), e.g. en-US. Can differ from `language`. If empty, `language` is used.
- timezone: (required) e.g. America/New_York
- what_you_do: one or two lines about work and fronts
- tone: e.g. direct and short; informal

## style_rules

Writing instructions the engine must always follow.
- (example) never use em dashes; use a hyphen, comma or colon
- (example) short answers, with lists when there are more than three items

## entities

Where the work happens (companies, clients, own projects). Optional.
- name: (example) Company A
  - note: (example) main client

## life_areas

The ongoing responsibilities you want to track. (required, at least 3)
- Finances
- Health
- Family
- Career
- (add or remove)

## fixed_routines

Tasks that repeat. The engine includes them in the daily plan.
- name: (example) Review and answer emails
  - frequency: daily | weekdays | weekly:mon | monthly:day-1
  - time: (example) 08:30
  - life_area: (example) Career

## schedule

- daily_plan: (example) 07:30
- debrief: (example) 6:00 PM
- weekly_review: (example) Friday 5:00 PM
- time_tracking: false

## personality

- catchphrases: false
  - note: optional. When true, before reading or writing (Notion, calendar) the assistant shows one short line in italics with a quote from an 80s or 90s movie or cartoon, adapted to what it is about to do and ending with an emoji. Example: *Rewinding the tape before returning it to the video store... ⏪*. The same line is used in the status text while it works. The line stands alone before the tools run and never appears in the final reply. One per reply, only when reading or writing, never on delicate subjects. Vary the lines.

## checkin

Human questions that go with the daily plan and the debrief, in addition to the questions about tasks and calendar. The engine picks up to 3 at a time and may vary the wording.
- daily_plan:
  - "How was your night?"
  - "Anything on your mind today?"
  - "Any out-of-scope task that deserves attention?"
- debrief:
  - "💭 Reflection: how was your day, really? How are you feeling?"
  - "💡 Planning: any idea or plan on your mind that you want to talk about?"
  - "📌 To keep: anything important to keep? If it is an action, I will create the task."
- debrief_format: present the questions as bullets, each starting with the emoji and a label (for example "💭 Reflection: ...").
- debrief_tone: warm and close, with emojis and open questions, like a friend who follows the day. No dry form, no clinical tone. Acknowledge the answer in one sentence before moving on.
- where_to_save: Personal notes section of the day's Journal entry (the person's own words)

## commands

Phrases that call each mode. The skill understands all of the ones listed, in any language.
- daily_plan: (example) "daily plan", "good morning", "time to plan"
  - section_name: (example) Daily plan
- capture: (example) "note:", "capture:", "add to inbox:"
- classify: (example) "sort my inbox"
- debrief: (example) "debrief", "time to debrief", "wrap up my day", "yesterday debrief"
  - section_name: (example) Daily wrap-up
- weekly_review: (example) "weekly review"

## storage

- adapter: notion (supported; obsidian is planned and unavailable)

For existing configurations without this section, explicit Notion capabilities or Notion data source identifiers continue to select Notion. Changing the adapter is not a data migration.

## capabilities

Which tool serves each capability. Leave empty what you do not use.
- tasks: (example) notion
- projects: (example) notion
- areas: (example) notion
- resources: (example) notion
- journal: (example) notion
- calendar: (example) google_calendar
- email: (example) gmail
- knowledge: (example) notion

## notion

Fill in if you use Notion. IDs come from the URL or from reading the databases.
- tasks_data_source: collection://...
- projects_data_source: collection://...
- areas_data_source: collection://...
- resources_data_source: collection://...
- home_page: (page id)
- today_page: (page id)
- start_here_page: (page id) the "Start here" page that explains PARA and how to use the system, created in onboarding
- journal_data_source: collection://... (database with one record per day)
- debrief_location: where to log the plan and the debrief (recommended: one record per day in the Journal database)
- property_map: only needed if your databases use other names than the English defaults in the skill (section 8). Example: Tasks "Due date" = "Prazo".

## accounts

Identification of the connected accounts, when there is more than one.
- calendar: (example) main account
- email: (example) main account

## write_allowed

Where the engine may create and change things.
- (example) Tasks, Projects, Areas, Resources and Journal databases
- (example) Today page

## read_only

Where the engine only reads.
- (example) company X workspace

## do_not_touch

What the engine must never read or change.
- (example) personal finance folder

## someday_maybe

How to keep ideas with no commitment.
- where: (example) Projects with Status "Someday"

## living_profile

Facts the person confirmed in the debrief. The engine only adds here what was said or confirmed, with the date.
- (empty at the start)
