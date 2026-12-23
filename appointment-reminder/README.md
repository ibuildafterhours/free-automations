# Appointment reminder: setup

You book someone in and fill in a short form. The day before, they get an email with two buttons: **I'll be there** and **I can't make it**. If they can't come, you're told straight away, so you can offer the time to someone else.

**Cost: nothing extra** beyond your n8n.

## 1. Import the workflow

Start n8n as in the [lead reply guide](../lead-reply/README.md). Create a workflow, open the **...** menu, choose **Import from file**, and pick `appointment-reminder.json`.

## 2. Add your details

Open **Your details (edit me)**:

- **businessName** and **businessEmail**.
- **timezone**: where your business is, such as `Europe/London`, `America/New_York` or `Asia/Kolkata`. Reminders go out at the wrong hour if this is wrong. [Find yours](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
- **hoursBefore**: how long before the appointment to send it. 24 is one day.

The form offers times from 6:00 am to 9:45 pm. Edit the list in **Booking form** if you need others.

## 3. Connect your email

Choose the same SMTP credential in **Remind customer**, **Tell owner the time is free** and **Tell owner it was not sent**. The lead reply guide shows how to make one for Gmail.

## 4. Try it

1. Publish the workflow.
2. Open http://localhost:5678/form/booking in Safari or Chrome. Enter a second email address of yours and a time later today. Bookings less than a day away are reminded at once.
3. In the reminder, click **I can't make it**. Your business inbox gets "can't make it".

## Before a real business uses it

- Run it on an always-on n8n, such as the client's own cloud account. On your own computer the buttons only work on that same computer, so a customer's phone can't use them.
- Only the first button they tap counts. After that, they reply to the email.
- No answer means no email to you. It doesn't mean they're coming.
- If you move or cancel a booking, stop its reminder: open **Executions**, find the waiting one and stop it.
- Keep the form link private. Anyone who has it can send reminders in your name.
- It stores names and emails while it waits. Tell customers why, and delete them when asked.
