# HVAC message copy

Set `NICHE: hvac` in MASTER-PROMPT.md to build with this copy. `{business name}` and `{booking link}` are filled from the sub-account.

Keep each text under 160 characters after the merge fields are filled in. Text A is the tightest. If your business name plus booking link push it past 160, cut "with what's going on".

The recorded build used the dentist copy. The HVAC copy was not built or tested as a separate workflow.

## A: first text-back (sent 1 minute after the missed call)

```
Hi, this is {business name}. Sorry we missed your call - we're out on a job. Reply with what's going on or book a visit: {booking link}
```

## B: after the caller replies

```
Got it, thanks! A tech will text you back shortly. Want a slot now? Book here: {booking link}
```

## C: one nudge if there is no reply after 1 hour (8am to 8pm only)

```
Still need help with your heating or cooling? Book a visit: {booking link} - {business name}
```
