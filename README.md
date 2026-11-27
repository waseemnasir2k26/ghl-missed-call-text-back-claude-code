# GoHighLevel Missed-Call Text-Back + Booking, built by Claude Code

One prompt in Claude Code builds a complete missed-call text-back workflow in your GoHighLevel sub-account through the official HighLevel MCP server, and saves it as a draft for you to check.

![Workflow diagram](docs/workflow-diagram.png)

_The diagram is drawn from the definition GoHighLevel returned after Claude Code built the workflow (dentist copy)._

Watch the video: VIDEO_LINK_COMING_SOON

## What you get

One workflow, named "Missed Call Text-Back + Booking (Claude Code)":

1. Trigger: an inbound call that ends as no answer, voicemail or busy.
2. Add the tag `missed-call`.
3. Wait 1 minute, so a voicemail can finish.
4. Text A: a sorry-we-missed-you message with your booking link.
5. Create an opportunity in your pipeline at the inbound lead stage.
6. Notify the account owner: "Missed call texted back".
7. Wait up to 1 hour for a reply. Then one of two lanes:
   - Replied: tag `mctb-replied`, notify the owner "Missed-call lead replied - answer now", send text B (thanks + booking link).
   - No reply: wait until between 8am and 8pm (account timezone), send text C (one nudge), tag `mctb-no-reply`.

Re-entry is off. The first text goes out at any hour, because it answers a call the person just made. Only the nudge is held to daytime.

What it does not do: move the opportunity when someone books, handle no-shows, or ask for reviews. It is one workflow.

## Requirements

- A GoHighLevel sub-account with a phone number (LC Phone or Twilio). The call trigger and the texts only work with a number on the sub-account. The demo account used in the video had no phone number, so no real call or text was part of the test (see Step 5).
- Claude Code.
- Permission to authorise the HighLevel MCP connection for that sub-account.

## Step 1: Connect GoHighLevel to Claude Code

```
claude mcp add --transport http highlevel https://services.leadconnectorhq.com/mcp/anthropic/v2
```

Then start Claude Code, type `/mcp`, pick `highlevel` and choose Authenticate. Approve the connection in the browser window that opens.

One connection is one sub-account. Claude confirms the sub-account name at the start of the build.

## Step 2: Edit the settings block

Open [MASTER-PROMPT.md](MASTER-PROMPT.md). Change only the SETTINGS block at the top.

| Setting       | Default                                         | What it does                                                                                   |
| ------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| NICHE         | `dentist`                                       | Picks the message copy: `dentist` or `hvac`.                                                   |
| WORKFLOW_NAME | `Missed Call Text-Back + Booking (Claude Code)` | Name of the new workflow. If it is taken, Claude adds " v2".                                   |
| BOOKING_LINK  | `auto`                                          | `auto` looks for a calendar booking URL or a custom value that holds one. Or paste a full URL. |
| PIPELINE      | `auto`                                          | `auto` means the first pipeline. Or give a pipeline name.                                      |
| STAGE         | `auto`                                          | `auto` means the new or inbound lead stage. Or give a stage name.                              |
| FIRST_WAIT    | `1 minute`                                      | Pause before the first text.                                                                   |
| REPLY_TIMEOUT | `1 hour`                                        | How long to wait for a reply before the one nudge.                                             |
| QUIET_HOURS   | no nudge before 8am or after 8pm                | Window for the nudge, in the account timezone.                                                 |

## Step 3: Paste and run

Start Claude Code in an empty folder, paste the whole of MASTER-PROMPT.md, and let it work. In order, Claude:

1. Confirms which sub-account it is connected to.
2. Finds the workflow operations and reads each one's schema before using it.
3. Searches existing workflows and reads one that has an SMS step and a wait step, to learn the real format and merge-field syntax.
4. Searches the trigger types for a missed inbound call, shows you the candidates and says which one it picked.
5. Looks up the action types, calendars or booking-link custom value, pipeline and stage, the owner user, and the three tags (creating missing tags if it can).
6. Builds the definition, validates it, and fixes errors for up to 5 rounds.
7. Creates the workflow as a draft.
8. Reads the definition back and compares it with what it meant to build.
9. Reports the trigger, steps, saved messages with character counts, what it looked up, any fallbacks, and a go-live checklist.

What happened in the recorded run:

- It took about 2.8 minutes and 42 turns.
- Validation passed on the first round with 0 warnings, and the read-back matched what was sent.
- The trigger it picked was "Call details" (`call_status`), filtered to inbound calls with status no-answer, voicemail or busy.
- The calendars in the demo account were inactive, so it used the custom values `company_name` and `calendar_page` for the business name and booking link.
- It created the three tags, which did not exist yet.
- The opportunity goes to "Pipeline" / "Inbound Lead". The first pipeline had no inbound lead stage, so Claude chose the one that did and said so.
- "Stop on response" was left off on purpose. With it on, a reply would end the workflow before the replied lane could run.

## Step 4: Open the workflow in GoHighLevel

In your sub-account go to Automation, then Workflows. The new workflow is there in draft. Check that it matches the diagram above.

## Step 5: Test safely

Paste [TEST-PROMPT.md](TEST-PROMPT.md) into the same Claude Code session. Put your own email alias where it says TEST EMAIL. Claude publishes the workflow for a few minutes, enrolls one test contact (email only, no phone number), reads the workflow logs, and sets the workflow back to draft.

Results from the recorded test (the account has no phone number):

| Step               | Result                                |
| ------------------ | ------------------------------------- |
| Tag `missed-call`  | success                               |
| Wait 1 minute      | finished                              |
| SMS A              | skipped, log reason "No Phone number" |
| Create opportunity | success                               |
| Notify owner       | success                               |
| Wait for reply     | reached, contact waiting              |
| Status after test  | back to draft                         |

What this proved: GoHighLevel accepts, publishes and runs the workflow in order up to the wait-for-reply step, the pipeline and stage settings work, and a contact without a phone skips the text without stopping the rest.

What needs a phone number and was not tested: the call trigger firing on a real call, SMS delivery, the replied lane and the no-reply lane. Connect a number and test those with one real call before going live.

After the test, the test contact keeps its tag and an open opportunity, and its run is paused at the wait-for-reply step. Remove that contact from the workflow (or delete it) before you publish for real.

## Go-live checklist

1. Booking link: in Settings, Custom Values, check that the booking-link value holds a working `https://` URL and that the company name is set. Keep the business name plus link short enough that text A stays under 160 characters (in the recorded run, 69 characters or fewer together).
2. Calendar: make sure the calendar the link points to is active.
3. SMS registration: the sending number must be registered for business texting (A2P 10DLC in the US).
4. No double texts: turn off the built-in missed-call text-back setting and any other missed-call automation in the sub-account.
5. One real test: call the business number from a phone that is not a contact yet, let it ring out, and check the text, tag, opportunity, notification and both lanes.
6. Publish the workflow in GoHighLevel yourself.

## Message copy

Full copy with notes: [messages/dentist.md](messages/dentist.md) and [messages/hvac.md](messages/hvac.md).

Dentist

- A: `Hi, this is {business name}. Sorry we missed your call - we're with a patient. Reply here or book a time: {booking link}`
- B: `Thanks! A team member will text you back shortly. Need a slot now? Book here: {booking link}`
- C: `Still need a dental appointment? Pick a time that suits you: {booking link} - {business name}`

HVAC

- A: `Hi, this is {business name}. Sorry we missed your call - we're out on a job. Reply with what's going on or book a visit: {booking link}`
- B: `Got it, thanks! A tech will text you back shortly. Want a slot now? Book here: {booking link}`
- C: `Still need help with your heating or cooling? Book a visit: {booking link} - {business name}`

## Example workflow files

- [workflows/missed-call-text-back.dentist.example.json](workflows/missed-call-text-back.dentist.example.json) is the definition GoHighLevel returned after the build, with every account id replaced by a `YOUR_*_ID` placeholder and the step ids regenerated.
- [workflows/missed-call-text-back.hvac.example.json](workflows/missed-call-text-back.hvac.example.json) is the same definition with the three texts swapped to the HVAC copy. It was not built or tested as a separate workflow.

Both are references for reading and comparing, not one-click imports. Run the master prompt to build the workflow in your own account.

## Known limits

- Workflows are created as drafts through the MCP.
- Updates replace the full definition, and only work on drafts.
- Funnels and forms are read-only through the MCP.
- The GoHighLevel in-app Workflow AI Builder has no API, so Claude Code cannot drive it.
- The example JSON files contain placeholder ids. They are a reference, not a one-click import.

## Troubleshooting

These format rules come from an earlier real build of this workflow. They are written into the master prompt, which is why the recorded run passed validation on the first round.

- A wait step is rejected: wait steps need `startAfter.when` set to `"after"`.
- A step that points at another step fails: every step id must be a real UUID, and any cross-step reference (for example the wait-for-reply step pointing at text A) must use that exact UUID.
- The wait-for-reply step does not split into two lanes: it needs `convertToMultipath: true` and exactly two transitions (primary for replied, timeout). The edges carry the branch name.
- Contacts run the workflow more than once: set `allowReEntry: false`.
- An email-type notification fails: it needs a subject.
- Missing tags show as warnings. Calendar, pipeline and stage ids must exist in the account.

## Files

- [MASTER-PROMPT.md](MASTER-PROMPT.md): the build prompt, exactly as run in the video.
- [TEST-PROMPT.md](TEST-PROMPT.md): the test prompt, exactly as run in the video.
- [CLAUDE.md](CLAUDE.md): rules for managing GoHighLevel with Claude Code. Copy it into your project folder.
- [SAFETY.md](SAFETY.md): how to test without texting real people.

## About

Built by SkynetLabs. Want this built for your business or clients? Message us at https://skynetjoe.com/contact

MIT licensed. See [LICENSE](LICENSE).
