# Email Notification Trigger

An n8n workflow that monitors Gmail messages, uses a local Ollama language model to identify important job and internship emails, and sends matching notifications to Telegram.

## How It Works

1. Gmail triggers check for new messages every minute.
2. The workflow extracts the subject, sender, and email snippet.
3. Ollama runs the message through an email-classification agent.
4. Messages classified as `IMPORTANT` are sent to Telegram.
5. Messages classified as `IGNORE` are discarded.

The classifier looks for interview invitations, technical tests, assessments, job offers, positive responses, action requests, and important deadlines. It ignores rejections, marketing, newsletters, spam, and unrelated messages.

## Requirements

- An n8n instance
- A Gmail OAuth2 credential
- A Telegram bot and destination chat ID
- Ollama running with the `llama3.2:latest` model
- n8n credentials configured for Gmail, Ollama, and Telegram

## Setup

1. Install or start Ollama and pull the model:

   ```bash
   ollama pull llama3.2:latest
   ```

2. Import `Email-notification-trigger.json` into n8n.
3. Open the Gmail, Ollama, and Telegram nodes and select your own n8n credentials.
4. Replace `REPLACE_WITH_TELEGRAM_CHAT_ID` with the destination Telegram chat ID.
5. Review the email source values and update them for your own mailbox.
6. Test the workflow with a sample email, then activate it.

## Security Notes

The published workflow uses placeholders instead of personal email addresses, chat IDs, credential IDs, webhook IDs, and n8n instance metadata. Configure these values inside n8n rather than committing personal information or secrets to GitHub.

Never commit OAuth tokens, Telegram bot tokens, API keys, passwords, execution data, or email contents. If a secret has already been committed, revoke or rotate it before publishing the repository.

## License

No license has been specified for this project.
