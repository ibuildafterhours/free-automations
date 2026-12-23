# Lead reply: setup

Someone fills in your form. They get an email reply within seconds, the lead is saved, and you get an alert.

**Cost: nothing.** It runs while n8n is open on your computer.

## 1. Start n8n

```bash
npx -y n8n@2.50.18
```

The first start is slow (10+ minutes) and needs about 4 GB of disk space. Then open http://localhost:5678 and create your local account.

n8n now recommends Docker over this npm version, which only gets security fixes. It's fine for demos on your own computer.

## 2. Import the workflow

Create a workflow, open the **...** menu, choose **Import from file**, and pick `lead-reply.json`.

## 3. Add your details

Open **Your details (edit me)** and change the business name, email and reply time. Only promise a time you can keep.

## 4. Connect your email (Gmail)

1. Turn on 2-Step Verification for your Google account.
2. Create an app password at https://myaccount.google.com/apppasswords.
3. In n8n, open **Reply to lead**, create a new SMTP credential and enter:
   - User: your Gmail address
   - Password: the app password (not your normal password)
   - Host: `smtp.gmail.com`, Port: `465`, SSL/TLS: on
4. Open **Alert owner** and choose the same credential.

Your business email in step 3 must be this same Gmail address.

## 5. Try it

1. Publish the workflow.
2. Open http://localhost:5678/form/enquiry and send a message, using a second email address of yours.
3. Check both inboxes, and spam. Saved leads are under **Data tables > Leads**.

## Before a real business uses it

- It must run on an always-on n8n, such as the client's own n8n cloud account. The form link above only works on your computer.
- Anyone can submit the form, so a determined person could still trigger replies to an address that isn't theirs, one at a time. Add a CAPTCHA or limit if the form gets abused.
- It stores names, emails and phone numbers. Tell people why you collect them, and delete leads when asked.
