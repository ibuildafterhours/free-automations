# Quote follow-up: setup

You send a quote and fill in a 3-box form. Three days later you get an email: has the customer answered? One click sends them a polite follow-up. Another click leaves them alone.

Nothing goes to a customer until you click.

**Cost: nothing** on your own computer, as long as n8n is running.

## 1. Import the workflow

Start n8n as in the [lead reply guide](../lead-reply/README.md). Create a workflow, open the **...** menu, choose **Import from file**, and pick `quote-follow-up.json`.

## 2. Add your details

- **Your details (edit me)**: your business name and email.
- **Wait 3 days (edit me)**: change the number if you'd rather wait longer.
- **Ask owner first** and **Send follow-up** both hold the wording. Change it in both, so the preview matches what is sent.

## 3. Connect your email

Choose the same SMTP credential in **Ask owner first**, **Send follow-up** and **Tell owner it failed**. The lead reply guide shows how to make one for Gmail.

## 4. Try it

1. Set the wait to 1 minute and publish.
2. Open http://localhost:5678/form/quote-sent and enter a second email address of yours.
3. Click **Send follow-up** in the email you get, and check the second inbox.
4. Set the wait back to 3 days and publish again.

## Before a real business uses it

- Run it on an always-on n8n, such as the client's own cloud account. On your own computer the email buttons only work on that same computer.
- Keep the form link private. Anyone who has it can add a quote, though nothing is sent without the owner's click.
- It stores names and emails while it waits. Tell customers why, and delete them when asked.
