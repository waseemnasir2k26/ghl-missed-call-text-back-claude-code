You are building ONE GoHighLevel workflow in the sub-account connected through the
`highlevel` MCP server. Read before you write. Look things up instead of guessing.

SETTINGS (edit these, nothing else)
- NICHE: dentist                      # dentist | hvac
- WORKFLOW_NAME: Missed Call Text-Back + Booking (Claude Code)
- BOOKING_LINK: auto                  # auto = find a calendar. Or paste a full URL.
- PIPELINE: auto                      # auto = first pipeline. Or a pipeline name.
- STAGE: auto                         # auto = the new/inbound lead stage. Or a stage name.
- FIRST_WAIT: 1 minute                # pause before the first text
- REPLY_TIMEOUT: 1 hour               # how long to wait for a reply before one nudge
- QUIET_HOURS: no nudge before 8am or after 8pm, account timezone

HARD RULES
1. The workflow stays a DRAFT. Do not publish it. Do not enroll any contact.
   Do not send any message to anyone.
2. Do not change or delete any workflow that already exists.
3. Never invent an id or a step type name. Every trigger type, action type, calendar id,
   pipeline id, stage id, user id and tag must come from a lookup you ran in this session.
4. Keep ids, tokens, emails and phone numbers out of your chat replies. Refer to things
   by name. (Ids go in tool calls only.)
5. If something you need does not exist, use the fallback written below and list it in
   the final report. Do not stop to ask unless a rule above would be broken.

STEP 1 - LEARN THE TOOLS
- Call list_locations and confirm which sub-account you are in (name only).
- Use search_operations to find the workflow operations: search workflows, get workflow
  definition, get workflow step types, validate workflow definition, create workflow,
  update workflow definition.
- Call describe_operation on each one before its first use. The schema it returns wins
  over anything written in this prompt.

STEP 2 - LOOK AT WHAT EXISTS
- Search existing workflows. If WORKFLOW_NAME is taken, add " v2" (then v3...).
- Read the definition of one existing workflow that has an SMS step and a wait step, if
  there is one. Use it to learn the real shape: step ids, edges/transitions, and the exact
  merge-field syntax this account uses for the business name and for custom values.

STEP 3 - FIND THE TRIGGER
- Call get-workflow-step-types and search the TRIGGER types for an inbound call that was
  not answered. Try the words: call, missed, voicemail, no answer, call status.
- Show me the candidates you found and say which one you picked and why.
- Set its filters so it fires only for INBOUND calls that were missed / not answered /
  went to voicemail. Use only filter fields the step type really has.
- FALLBACK: if no call trigger exists in this account, use the "contact tag added"
  trigger with the tag `missed-call`, and say clearly in the report that the phone
  trigger was not available.

STEP 4 - LOOK UP EVERYTHING ELSE
- Action types for: add contact tag, wait, send SMS, create opportunity, internal
  notification, wait for contact reply.
- Calendars: if BOOKING_LINK is auto, find the calendars in this account. If one has a
  public booking URL, use it. If there is a custom value that already holds a booking
  link, use its merge field instead. FALLBACK: use the literal text
  https://YOUR-BOOKING-LINK and flag it.
- Pipelines and stages: resolve PIPELINE and STAGE to real ids.
- Users: find the account owner / default user for the internal notification.
- Tags: check that `missed-call`, `mctb-replied`, `mctb-no-reply` exist. If a create-tag
  operation exists, create the missing ones. If not, list them as warnings.

STEP 5 - BUILD THE DEFINITION
Build exactly this flow:

  TRIGGER  inbound call missed
  1. Add tag `missed-call`
  2. Wait FIRST_WAIT
  3. Send SMS  -> message A
  4. Create opportunity in PIPELINE / STAGE, name "Missed call - {contact name or phone}",
     status open
  5. Internal notification to the account owner: "Missed call texted back",
     include the contact's name and phone merge fields
  6. Wait for contact reply, timeout REPLY_TIMEOUT, two lanes:
     REPLIED lane:
       7a. Add tag `mctb-replied`
       8a. Internal notification: "Missed-call lead replied - answer now"
       9a. Send SMS -> message B
     TIMEOUT lane:
       7b. Wait until inside QUIET_HOURS window if the wait step supports a time window;
           if it does not, skip this step and say so
       8b. Send SMS -> message C   (one nudge only)
       9b. Add tag `mctb-no-reply`
  Workflow setting: do not allow re-entry.

Messages (plain text, no emoji, each must stay under 160 characters after the merge
fields are filled in; use the merge-field syntax you confirmed in step 2):

  If NICHE = dentist
   A: Hi, this is {business name}. Sorry we missed your call - we're with a patient. Reply here or book a time: {booking link}
   B: Thanks! A team member will text you back shortly. Need a slot now? Book here: {booking link}
   C: Still need a dental appointment? Pick a time that suits you: {booking link} - {business name}

  If NICHE = hvac
   A: Hi, this is {business name}. Sorry we missed your call - we're out on a job. Reply with what's going on or book a visit: {booking link}
   B: Got it, thanks! A tech will text you back shortly. Want a slot now? Book here: {booking link}
   C: Still need help with your heating or cooling? Book a visit: {booking link} - {business name}

Known format gotchas from a real build (check each against describe_operation):
- Every step id is a real UUID that you generate. Any step that refers to another step
  (for example the SMS after the wait-for-reply) must use that exact UUID.
- Wait steps need startAfter.when set to "after".
- Wait-for-reply needs convertToMultipath: true and exactly two transitions (primary =
  replied, timeout). The edges carry the branch.
- Set allowReEntry: false.
- An email-type notification needs a subject.
- Tags that do not exist produce warnings. Calendar, pipeline and stage ids must exist.

STEP 6 - VALIDATE AND FIX
- Call validate-workflow-definition.
- If it returns errors: read each error, fix the definition, validate again. Up to 5
  rounds. Tell me in one line per round what was wrong and what you changed.
- Warnings are allowed only if you list them in the report.
- If it still fails after 5 rounds, stop and show me the remaining errors. Do not create.

STEP 7 - CREATE AS DRAFT
- Call create-workflow with the validated definition. It must be a draft.

STEP 8 - READ IT BACK
- Call get-workflow-definition for the new workflow.
- Compare it with what you intended: trigger, step count, step order, both lanes, the
  three messages, the pipeline stage. Report any difference.

STEP 9 - REPORT (short, no ids)
- Workflow name and status (draft).
- Trigger type you used and its filters.
- The steps in order, as a numbered list, with both lanes.
- The three messages exactly as saved, with a character count for each.
- What you looked up and used: calendar name or booking-link source, pipeline and stage
  names, notification user (role only), tags created.
- Fallbacks used and warnings.
- A go-live checklist for the human: check the booking link, check SMS registration for
  the sending number, turn off any built-in missed-call text-back setting so callers do
  not get two texts, place one real test call, then publish in GoHighLevel.
