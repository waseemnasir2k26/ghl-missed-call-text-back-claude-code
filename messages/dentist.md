# Dentist message copy

`{business name}` and `{booking link}` are filled from the sub-account. In the recorded build they were the custom values `{{custom_values.company_name}}` and `{{custom_values.calendar_page}}`.

Keep each text under 160 characters after the merge fields are filled in. Text A is the tightest: the business name plus the booking link together should be 69 characters or fewer.

## A: first text-back (sent 1 minute after the missed call)

```
Hi, this is {business name}. Sorry we missed your call - we're with a patient. Reply here or book a time: {booking link}
```

## B: after the caller replies

```
Thanks! A team member will text you back shortly. Need a slot now? Book here: {booking link}
```

## C: one nudge if there is no reply after 1 hour (8am to 8pm only)

```
Still need a dental appointment? Pick a time that suits you: {booking link} - {business name}
```

No first name is used, because a missed-call contact is usually just a phone number.
