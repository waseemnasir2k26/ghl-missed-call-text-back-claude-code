# Safety

A missed-call workflow texts real people. Test it in a way that cannot reach a real caller by mistake.

## Testing

- Prefer testing on a copy of the workflow, or on a sub-account where the call trigger cannot fire, rather than publishing the live workflow on a number that takes real calls.
- If the sub-account has a phone number, every real missed call gets a real text while the workflow is published. Keep the published window short and set it back to draft when done.
- Use one test contact. Give it only an email address unless you want to receive a real text. With no phone number, the SMS steps are skipped and the rest of the workflow still runs.
- After the test, remove the test contact from the workflow or delete it, and delete its test opportunity. A run paused at the wait-for-reply step may continue if the workflow is published again.

## Texting rules

- SMS consent and number registration are the account owner's job. In the US, register the sending number for business texting (A2P 10DLC) before going live.
- Check for double texting. Turn off the built-in missed-call text-back setting and any other missed-call automation in the sub-account.
- The first text goes out at any hour. Only the nudge waits for the 8am to 8pm window.

## Access

- Claude Code acts with whatever access you grant the HighLevel connection. Keep the rules in [CLAUDE.md](CLAUDE.md) in your project folder.
- To remove the connection from Claude Code, run `claude mcp remove highlevel`. You can also revoke the app's access from your GoHighLevel account.
