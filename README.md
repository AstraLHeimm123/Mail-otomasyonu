# Personalized Bulk Email with n8n

A simple n8n workflow that extracts a name from the username in an email address (`mehmet0@gmail.com` → **Mehmet**), fills in the `[person's name]` field in an email template, and sends each email individually.

```text
Manual Trigger → Email List → Extract Name and Fill Template → Send Email (SMTP)
```

## Setup

1. Start n8n (`npx n8n`) and open `[http://localhost:5678](http://localhost:5678)`.
2. Create a new workflow → **⋯ → Import from File** and select the `workflow.json` file.
3. Replace the sample addresses in the **Email List** node with your own list.
4. Customize the email body, logo link, and signature in the **Extract Name and Fill Template** node.
   Leave the `[person's name]` placeholder unchanged.
5. Configure an SMTP connection in the **Send Email** node:
   - Host: `smtp.gmail.com`, Port: `465`, SSL/TLS: Enabled
   - User: Your Gmail address
   - Password: Your Gmail **App Password** (2-Step Verification must be enabled: [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords))
6. Fill in the From Email and Subject fields.
7. Test first using **only your own email addresses**.

## How Is the Name Extracted?

The username before `@` is extracted, numbers are removed, and the first part is selected using `.`, `_`, and `-` as separators. The first letter is then capitalized (with Turkish language support).

For addresses such as `info@`, the extracted name may be incorrect, so check the `name` column before sending.

## Important Notes

- Never commit real email lists, passwords, or personal information to your repository.
- Recipients must have given their consent before receiving bulk emails. A regular Gmail account can send approximately 500 emails per day. For longer lists, add a **Wait** node between sends.
- The logo must be a publicly accessible direct image URL to appear correctly in emails.
