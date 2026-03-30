# Calendar + Reminder (n8n Workflow)

AI assistant for managing Google Calendar via Telegram, with automatic reminders one hour before events.

---

## Functionality

* Telegram bot for calendar management
* AI (OpenAI) processes user requests:

  * create events
  * list events
  * update events
  * delete events
* Automatic reminders one hour before events
* Fully automated workflow using n8n

---

## How It Works

1. User sends a message in Telegram
2. AI processes the request
3. Google Calendar is queried or updated
4. Result is sent back to Telegram
5. A scheduler checks events every minute
6. If an event starts in ~1 hour, a reminder is sent

---

## Import Workflow

1. Open n8n
2. Go to **Menu → Import**
3. Paste the contents of `Calendar+Reminder.json`

---

## Credentials Setup

### Telegram

* Create a bot via @BotFather
* Add Telegram credentials in n8n

### OpenAI

* Create an API key
* Add OpenAI credentials in n8n

### Google Calendar

1. Create OAuth2 credentials in Google Cloud
2. Add them in n8n
3. Select your calendar

---

## Configuration

### chatId

In the node:

```
Send a text message1
```

Set:

```
chatId: YOUR_TELEGRAM_ID
```

---

## Reminder Logic

* Runs every minute
* Sends a message if an event starts within 55–65 minutes

---

## Example Queries

```
Create a meeting tomorrow at 15:00
```

```
What do I have today?
```

```
Move my meeting to 18:00
```

```
Delete my meeting tomorrow
```

---

## Notes

* The workflow does not include credentials for security reasons
* After import, you must manually connect all required APIs
* AI always uses tools and does not generate events from memory

---

## Structure

* `Telegram Trigger` — receives messages
* `AI Agent` — processes logic
* `Google Calendar` — event operations
* `Schedule Trigger` — reminder scheduler
* `Code` — filters events occurring in one hour

---

## License

MIT
