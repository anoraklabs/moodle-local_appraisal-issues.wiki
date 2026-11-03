# Appraisals (local_appraisal)

Staff appraisals for Moodle: an appraiser and the person being appraised each complete their own parts of a structured
form, and the appraiser signs it off with an optional overall grade.

Appraisals is a site-wide layer that sits outside courses and categories. Administrators build reusable appraisal
templates (annual review, probation review, mid-year check-in and so on) and the grading scales they use. An appraiser
opens a person's appraisal dashboard, assigns a template and starts a cycle. The person being appraised (the
*appraisee*) completes their fields and submits them; the appraiser completes theirs, reviews both sides and signs the
appraisal off. When the next appraisal is due, the appraiser starts a new cycle and the last one stays on record.

## Features

- **Versioned templates.** Templates are edited as drafts and published. Publishing a new version never changes
  appraisals already completed: each cycle stays pinned to the version it started on, appraisals already in progress
  finish on that version, and later cycles use the latest published version.
- **Seven field types**: short text, long text, single choice (radio buttons or a dropdown), multiple choice, graded
  rating, date and number (with optional limits and decimal places).
- **Optional sections**, each with a heading and description, and drag-and-drop ordering of fields and sections (with
  keyboard-accessible Move up / Move down buttons).
- **Both people, one form.** Each field is completed by the appraiser, the appraisee or both. A "both" field holds two
  separate answers, so a self-rating can sit next to the appraiser's rating and nobody ever edits the other person's
  answer. A field is required or optional; a required "both" field needs both people's answers.
- **Hidden until submitted.** Until the appraisee submits their part, each person sees only their own answers, so the
  self-assessment isn't influenced by the appraiser's ratings. After that, both see everything. This is enforced on the
  server, not just hidden in the page.
- **Grading scales you build yourself.** Ordered levels, each with a label, a numeric value and an optional
  description, used for graded-rating fields and for the overall grade. People choosing a level see its label and
  description, never its number. A scale is locked once a published template version uses it, so past grades keep
  their meaning.
- **Overall comments and overall grade**, each set per template version as Off, Optional or Required.
- **Autosaving form.** Every answer saves as it changes, so an appraisal can be paused and finished days later. Each
  person sees how many of their required fields are complete, and Submit and Sign off stay disabled, saying what is
  outstanding, until they are.
- **A clear lifecycle**: Not started, In progress, Submitted and Completed. The appraisee submits their part, which
  locks it. The appraiser can hand it back with a note, or sign it off with a completion date that can be backdated to
  when the appraisal meeting was actually held.
- **Due dates and reminders.** A cycle can have a due date, shown with an **Overdue** badge once it has passed, and an
  optional reminder a set number of days beforehand.
- **Dashboards.** Each person has an appraisal dashboard with their current cycles and history. Appraisees see their
  own under **My appraisals**; appraisers get a **People I appraise** worklist that puts overdue appraisals and those
  waiting for sign-off first.
- **Three ways to give appraisers access**: a profile field naming each person's appraiser, links between cohorts, and
  a site-wide role for HR and administrators.
- **Handover.** An open appraisal can be taken over by another appraiser who can reach the appraisee, and every
  transfer is logged.
- **Notifications** through Moodle messaging when an appraisal starts, is submitted, is handed back, is signed off,
  falls due or changes owner, each worded for the person receiving it.
- **Full audit trail**: every status change and ownership transfer is kept, and the plugin fires standard Moodle events
  that appear in the logs.
- **Privacy API** support for export and deletion of personal data.

## Requirements

- Moodle 5.2 or 5.3 (`$plugin->requires = 2026041000`). No other Moodle versions are supported at present; later
  releases will be added as they are tested.
- Any database your Moodle release supports. The plugin uses only XMLDB and the DML API and is tested on MySQL and
  PostgreSQL.
- No other plugins, no external services and no Composer or build step on the server: the release ZIP works as
  downloaded.
- Moodle cron must be running for due date reminders to be sent.

## Installation

### Installing via uploaded ZIP file

1. Log in to your Moodle site as an administrator and go to *Site administration > Plugins > Install plugins*.
2. Upload the ZIP file with the plugin code. If the plugin type is not detected automatically, choose *Local plugin
   (local)* under *Show more...*, and set the root directory name to `appraisal`.
3. Check the plugin validation report and finish the installation.

### Installing manually

Moodle 5.2 and 5.3 serve their web pages from the `public/` directory, so the plugin goes in:

    {your/moodle/dirroot}/public/local/appraisal

Then log in as an administrator and go to *Site administration > Notifications* to complete the installation, or run

    $ php admin/cli/upgrade.php

from the Moodle root.

### What installation creates

- Twelve database tables, all prefixed `local_appraisal_`.
- An **Appraisal administrator** role (shortname `appraisaladmin`), assignable at system level, which grants access to
  every user's appraisal dashboard. It is meant for HR and administrators, not for everyday appraisers. The role is left
  in place if the plugin is uninstalled, so existing role assignments are not silently lost; a reinstall reuses it.
- A daily scheduled task, *Send appraisal due date reminders* (`\local_appraisal\task\send_due_reminders`), which runs
  at 02:15 by default.

## Configuration

All the plugin's admin pages are under *Site administration > Plugins > Local plugins > Appraisals*: **Settings**,
**Grading scales**, **Manage templates** and **Appraiser cohorts**.

### 1. Decide who can appraise whom

Who can open a person's appraisal dashboard (and so appraise them) is decided by three independent gates. A person gets
in if any one of them allows it.

| Gate | Best for | Who it reaches |
| --- | --- | --- |
| **Profile field** (optional setting) | Line management, where each person has one appraiser. **Start here.** | The one appraiser named in the person's profile field |
| **Cohort links** | Appraisers who share a group of people, such as co-managers over a team or HR business partners over a department | Every member of the appraiser cohort reaches every member of the linked appraisee cohort |
| **Site-wide role** (`accessalldashboards`) | HR and administrators | Everyone |

Nobody can ever appraise themselves, whatever their roles or cohorts.

**Profile field (recommended for line management).** First create a custom profile field of type *Text input* under
*Site administration > Users > User profile fields*, for example *Appraiser*. Then go to the plugin's **Settings**, tick
**Enable profile-based access** and choose that field as the **Appraiser profile field**. Put the appraiser's
**username** in the field for each person, and the named appraiser can reach that person's dashboard. The field can be
filled by *Upload users* or by an HR sync, so it can stay up to date automatically (see *Tips*).

> **Important:** the appraiser profile field must be locked so users cannot edit it themselves, otherwise a user could
> name their own appraiser. The settings page shows a warning if the chosen field is not locked. Go to
> *Site administration > Users > User profile fields*, edit the field and set *Is this field locked?* to *Yes*.
> Administrators and *Upload users* can still fill in a locked field.

| Setting | Default | Purpose |
| --- | --- | --- |
| Enable profile-based access | Off | Lets the appraiser named in a profile field reach that person's dashboard |
| Appraiser profile field | Not chosen | The custom text profile field that holds each person's appraiser's username |

**Cohort links.** Go to **Appraiser cohorts** and click **Add link**, choosing an appraiser cohort and an appraisee
cohort. Members of the first can appraise members of the second. For example, linking *Sales managers* to *Sales team*
and *Directors* to *Sales managers* lets every sales manager appraise every member of the sales team, and the directors
appraise the managers. Cohorts and their members stay in Moodle's own cohort tools (*Site administration > Users >
Cohorts*, cohort upload, or an HR sync): add someone to *Sales team* and they are reachable at once; remove a manager
from *Sales managers* and their access ends at once, with nothing to change in the plugin. Deleting a cohort deletes
the links that name it, and a cohort can't be linked to itself.

Cohort links are all-to-all, so they are a poor fit for line management: it would need a one-person appraiser cohort and
a team cohort for every manager. Use the profile field for that.

**Site-wide role.** Assign the **Appraisal administrator** role at system level (*Site administration > Users >
Permissions > Assign system roles*) to HR staff and administrators. Managers hold the capability by default. Because
many people on a site are appraisers, don't give this role to everyday appraisers: it reaches everyone.

> **Losing access:** when an appraiser loses their gate (they leave a cohort, a link is deleted or the profile field
> names someone else), they can no longer work on the appraisals they own. Those appraisals are kept, frozen, until
> another appraiser who can reach the appraisee takes ownership.

### 2. Build a grading scale (optional)

You only need a grading scale for graded-rating fields or an overall grade. Go to **Grading scales** and click **New
grading scale**. Add levels from lowest to highest; each has a label, a numeric value that must rise from one level to
the next, and an optional description shown to the person choosing it (for example *Consistently exceeds
expectations*). The value orders the levels and is only shown in the scale editor, never on an appraisal. A scale needs
at least two levels to be usable. There is no N/A level: leave a non-required field blank instead.

Once a published template version uses a scale, it is locked and only wording can be corrected (the name, the
description, and each level's label and description). To change its levels or values, **Duplicate** it and use the copy
in a new template version. **Archive** a scale to stop it being chosen for new fields; templates already using it keep
working.

### 3. Build a template

Go to **Manage templates** and click **New template**. In the draft:

- **Version settings**: an optional overview shown at the top of every appraisal, **Overall comments** (Off, Optional
  or Required; Optional by default), **Overall grade** (Off, Optional or Required, with the grading scale to use; Off by
  default) and, if wanted, **Send a due date reminder** a number of days before the due date.
- **Add field**: a label, an optional description shown under it, the field type and its settings, **Completed by**
  (Appraiser, Appraisee or Both; Appraiser by default) and whether it is **Required**.
- **Add section** to group fields under headings, then drag fields and sections into order.

Click **Publish** when it is ready. A draft needs at least one field, and every section needs at least one field. Only
published templates can be assigned.

To change a template later, use **Create new draft**, edit the draft and publish it; the previous version is archived,
and appraisals already open on it can still be finished. Typos in the current version, including option labels and the
overview, can be fixed in place with **Correct wording** without creating a new version. **Duplicate** makes a separate
template with no assignments. **Archive** a template to stop new cycles starting on it.

### 4. Run an appraisal

Appraisers find the plugin on their own profile page, under the **Appraisals** section:

- **People I appraise** lists the people the appraiser reaches through a profile field or cohort link. Holders of
  `accessalldashboards` see the people they already have an appraisal with, and get a **Find a user** search to reach
  someone new.
- On a person's dashboard, **Assign template** creates the appraisal, with an optional cycle label (such as *2026
  annual review*) and due date. **Start new appraisal** begins the next cycle once the last one is complete.
- The appraisee opens **My appraisals** on their profile, completes their fields and clicks **Submit my part**.
- The appraiser completes their fields and reads the appraisee's answers, then either clicks **Hand back** (with an
  optional note, which reopens the appraisee's fields) or **Sign off**, choosing an overall grade where the template
  asks for one.

Each cycle moves through four statuses:

| Status | Meaning |
| --- | --- |
| Not started | Created, nothing saved yet |
| In progress | At least one answer saved by either person |
| Submitted | The appraisee has submitted their part, which is now locked; the appraiser's part is still open |
| Completed | Signed off by the appraiser; read-only for both people |

A template with no appraisee fields skips Submitted: the appraiser signs off from In progress.

The appraiser who owns an open cycle can also **Change due date and label**, **Reset** it (deleting every answer from
both people and returning it to Not started), or **Cancel appraisal** while it is still Not started. These are on the
appraisal page and in the row's menu on the dashboard.

## Tips

### Keep the appraiser profile field up to date by upload

Rather than editing each profile by hand, fill the appraiser profile field with *Site administration > Users > Upload
users*. Use a CSV file with the appraisee's username and a `profile_field_` column named after the field's short name.
For a field with the short name `appraiser`:

    username,profile_field_appraiser
    asmith,jbrown
    bjones,jbrown
    cpatel,mgreen

Set *Upload type* to *Update existing users only* and *Existing user details* to *Override with file*. Re-upload the
file whenever your line management changes, or have your HR sync write the same field.

### When an appraiser leaves or a team changes manager

1. Point each affected person's appraiser profile field at their new appraiser (or move the old appraiser out of the
   appraiser cohort).
2. The new appraiser opens the person's dashboard from **People I appraise**, opens the current cycle and clicks
   **Take ownership** at the foot of the appraisal page.

The previous appraiser is told by message that the appraisal has been taken over, and the transfer is kept in the
appraisal's history. Completed appraisals keep the name of the appraiser who signed them off. An HR member with the
**Appraisal administrator** role can take ownership too, for example to finish an appraisal while a new manager is
being appointed.

### Ask for a self-rating beside the appraiser's rating

Add a **Graded rating** field with **Completed by** set to **Both**. Each person picks a level on the same scale. The
appraiser can't see the appraisee's rating until the appraisee has submitted their part, and from then on the two
ratings appear side by side. Do the same with a **Long text** field for a self-assessment and the appraiser's response;
long text answers are shown one above the other at full width so they are easy to read.

### Run an annual review round

There is no bulk assignment, but a round is quick to run:

- Set **Send a due date reminder** in the template's version settings, so both people are reminded without anyone
  keeping a diary. The appraisee is reminded only while their part is still open.
- Give each cycle the same label, such as *2026 annual review*, so it is easy to recognise on dashboards and in the
  history.
- Appraisers use the **Needs attention** filter on **People I appraise** to see overdue appraisals and those waiting
  for their sign-off.
- Next year, **Start new appraisal** on each person's dashboard begins the new cycle on the latest published version
  of the template. Last year's appraisal stays on record, and a link to it appears at the top of the new one.

### Give template management to someone who isn't a manager

Managers can build templates and grading scales by default. To let someone else do it, such as an HR or learning and
development lead, without giving them the whole Manager role:

1. Go to *Site administration > Users > Permissions > Define roles* and click **Add a new role**.
2. Leave the archetype as *No role*, give the role a name such as *Appraisal template manager*, and tick *System* under
   *Context types where this role may be assigned*.
3. Allow `local/appraisal:managetemplates` and `moodle/site:configview`. The second capability makes *Site
   administration* appear in their navigation, so they can reach **Manage templates** and **Grading scales**. They only
   see the pages their capabilities allow.
4. Assign the role at system level under *Site administration > Users > Permissions > Assign system roles*.

The *Site administration* link appears after the user's next login. Template overviews and section descriptions can
contain HTML, so give this role to trusted staff only.

To let someone manage **Appraiser cohorts** in the same way, allow `local/appraisal:managecohortlinks` instead of (or as
well as) `managetemplates`. This capability decides who can reach whose appraisals, so it is kept separate from template
management. To let them create and fill the cohorts themselves, also allow `moodle/cohort:manage` and
`moodle/cohort:assign`.

## Capabilities

All capabilities are at system level.

| Capability | Allows | Default |
| --- | --- | --- |
| `local/appraisal:managetemplates` | Create, edit, publish, archive and delete templates and grading scales (deleting a template that has appraisals also needs `deleteappraisals`) | Manager |
| `local/appraisal:managecohortlinks` | Add and remove appraiser cohort links | Manager |
| `local/appraisal:appraise` | Act as an appraiser for anyone the user can reach through a gate | Authenticated user |
| `local/appraisal:completeown` | View one's own appraisals and complete and submit one's own fields | Authenticated user |
| `local/appraisal:accessalldashboards` | Reach any user's appraisal dashboard | Manager, Appraisal administrator |
| `local/appraisal:deleteappraisals` | Permanently delete a person's appraisal with all its cycles (never one's own) | Manager |
| `local/appraisal:viewreports` | Reserved for a future release; grants nothing yet | Manager |

`appraise` is granted to every authenticated user because it is dashboard access, not this capability, that controls who
can appraise whom.

## Notifications

The plugin adds six message providers. Users can change how they receive each one under their notification
preferences; all default to web and email. Where a message can reach both people, each gets wording written to them.

| Notification | Sent to |
| --- | --- |
| New appraisal started for you | The appraisee, when the template has fields for them to complete |
| Appraisal submitted for you to review | The appraiser, when the appraisee submits |
| Your appraisal handed back | The appraisee, with the appraiser's note if there is one |
| Your appraisal signed off | The appraisee |
| Appraisal due date reminder | The appraiser, and the appraisee while their part is still open |
| Appraisal ownership changed | The previous appraiser, when someone takes the appraisal over |

Reminders are set per template version as a number of days before the due date. A reminder is sent once per due date,
only while the due date has not passed; changing the due date gives the new date its own reminder. Overdue appraisals
are flagged on screen but get no repeating reminder.

## Privacy

The plugin stores personal data: which appraisal templates apply to each person, the answers, comments and grades
recorded about them, who recorded each answer and when, and the history of status changes and ownership transfers.
Message content is stored by Moodle's messaging system.

The plugin implements the Moodle Privacy API, so this data is included in data exports and handled by data deletion
requests:

- Exporting a person's data as the **appraisee** includes their appraisals. The appraiser's answers, overall comments
  and grade are included only once the appraisee could see them in the plugin (after they have submitted, or when the
  appraisal is complete).
- Deleting a person's data as the **appraisee** removes their assignments and appraisals entirely.
- Deleting a person's data as an **appraiser** or as the author of a template anonymises them (shown as *Deleted
  user*) rather than deleting what they recorded, because those records are other people's appraisals.
- Template, grading scale and cohort link definitions are site content and are kept; only the record of who last edited
  them is cleared.

Deleting a user account through the normal admin route does not remove their appraisal history; use a data deletion
request through *Site administration > Users > Privacy and policies* for that. The plugin stores its data in the system
context, and Moodle's data registry can protect system context data through a retention period, in which case an
erasure request appears to do nothing. Check the system context's retention period under *Site administration > Users >
Privacy and policies > Data registry* before relying on erasure.

## Known limitations

- One appraiser per appraisal. There is no second-line countersign and no appraisee acknowledgement after sign-off.
- Appraisals are assigned one person at a time, and cycles are started by hand: there are no appraisal rounds and no
  bulk assignment.
- Cohort links are all-to-all: every appraiser in the cohort reaches every member of the linked cohort.
- The profile field names one appraiser per person, so a line manager and a deputy can't both reach someone through it.
- Appraisees cannot choose their own appraiser.
- There is no calculated overall score: the overall grade is chosen by the appraiser.
- There are no attachments, and answers are plain text, not rich text.
- Overdue is shown on screen only: there is no repeating overdue reminder.

## Support

- Bug reports and feature requests: <https://github.com/anoraklabs/moodle-local_appraisal-issues/issues>

When reporting a bug, please include your Moodle version (*Site administration > Notifications* shows it), the plugin
version, your database type and the steps to reproduce it.

## License

2026 Anorak Labs

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see
<https://www.gnu.org/licenses/>.
