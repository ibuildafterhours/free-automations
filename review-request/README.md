# Review request: setup

You finish a job and fill in a short form. A day later, the customer gets one email asking for an honest Google review, with your link. If it can't be sent, you're told.

**Cost: nothing extra** beyond your n8n.

## 1. Import the workflow

Start n8n as in the [lead reply guide](../lead-reply/README.md). Create a workflow, open the **...** menu, choose **Import from file**, and pick `review-request.json`.

## 2. Add your details

Open **Your details (edit me)**:

- **businessName** and **businessEmail**.
- **reviewLink**: in your Google Business Profile, choose **Read reviews**, then **Get more reviews**, and copy the link. [Google's guide](https://support.google.com/business/answer/16816815).
- **hoursAfter**: how long to wait after you save the form. 24 is one day.

## 3. Connect your email

Choose the same SMTP credential in **Ask for a review** and **Tell owner it was not sent**. The lead reply guide shows how to make one for Gmail.

## 4. Try it

1. Set **hoursAfter** to 0.02, which is just over a minute, and publish the workflow.
2. Open http://localhost:5678/form/job-done in Safari or Chrome. Enter a second email address of yours.
3. When the email arrives, click the link. It should open your own review page.
4. Set **hoursAfter** back to 24 and publish again.

## Google's rules

- Ask every customer, not only the happy ones.
- Never offer a discount, gift or payment for a review, or for changing one.
- Don't tell people what to write.

[Google's policy](https://support.google.com/contributionpolicy/answer/7400114)

## Before a real business uses it

- Run it on an always-on n8n, such as the client's own cloud account. If your computer is asleep, the email goes out late.
- Fill in the form once per job. Filling it in twice sends two emails.
- Check the rules on emailing customers in your country. If someone asks you not to email them, leave them out.
- To stop a request, open **Executions**, find the waiting one and stop it.
- Keep the form link private. Anyone who has it can send emails in your name.
- It stores names and emails while it waits. Tell customers why, and delete them when asked.
