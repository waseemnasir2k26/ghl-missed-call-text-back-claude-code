Test the workflow "Missed Call Text-Back + Booking (Claude Code)" safely.
Use ONE test contact only. Never enroll or message any other contact.
Keep ids, emails and phone numbers out of your replies.

1. Check whether this sub-account has a phone number and tell me. If it HAS one, warn
   me that real missed calls will get a real text while the workflow is published, and
   keep the published window under 5 minutes.
2. Find or create ONE test contact named "MCTB Test" with only the email below and NO
   phone number.
   TEST EMAIL: <paste your own +alias address>
3. Publish the workflow (update-workflow-status). Enroll the test contact with
   add-contact-to-workflow.
4. Stop here and tell me to come back in 4 minutes. When I say "continue", read
   get-workflow-logs. If the logs are empty, tell me to wait 5 more minutes and try
   again (up to 3 reads).
5. Set the workflow back to draft. Read its status again and show me it says draft.
6. Read the test contact (tags) and search for the opportunity that was created.
7. Report a table: step, result (executed / skipped / failed), reason.
   The SMS step is expected to fail or be skipped (no phone on the test contact, or no
   phone number on the account) - say so plainly, do not try to fix it.
State clearly what this test proves and what it does not prove: the phone trigger, SMS
delivery, the reply lane and the timeout lane were not exercised.
