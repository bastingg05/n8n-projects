# My n8n Automation Projects

Workflows I built while learning [n8n](https://n8n.io), a tool for building automations by connecting blocks ("nodes").

## Projects

### 1. Weather Message Robot ☀️ — `workflows/weather-message-robot.json`
Every morning at 7 AM it checks the weather and emails me a message.

![Weather Message Robot in n8n](images/weather-message-robot.png)

```
Every day at 7 AM → HTTP Request (get weather) → Edit Fields (write message) → Send Email
```

- **Weather:** [Open-Meteo](https://open-meteo.com) (free, no API key). The example location is Kochi (lat 9.93, lon 76.27); change it in the HTTP Request node.
- **Email:** Gmail through SMTP (`smtp.gmail.com`, port 465, SSL) with a Gmail *app password*.
- **Example email:** "Good morning! It is 27.5°C and the wind is 7.6 km/h."

### 2. News Digest Robot 📰 — `workflows/news-digest-robot.json`
Every evening at 7 PM (India time) it emails me the top 5 Kerala and top 5 India headlines.

![News Digest Robot in n8n](images/news-digest-robot.png)

```
                    ┌→ Kerala news (RSS) → Top 5 Kerala ┐
Test button / 7 PM ─┤                                   ├→ Combine (Merge) → Join into one list (Aggregate) → Write the message → Email me the news
                    └→ India news (RSS)  → Top 5 India  ┘
```

- **News:** The Hindu's free RSS feeds (Kerala and National), no API key needed.
- **New ideas learned:** branching (one trigger → two paths), Limit, Merge (Append), Aggregate (many items → one), and JavaScript in expressions (`slice`, `map`, `join`).
- **Next:** send to WhatsApp through CallMeBot instead of email by swapping only the last node.

### 3. Smart Lead Catcher 🎯 — `workflows/smart-lead-catcher.json`
A website contact form sends a lead to n8n. n8n scores the lead and replies "hot" or "normal".

![Smart Lead Catcher in n8n](images/smart-lead-catcher.png)

```
Webhook (POST /lead) → Clean Data → Score Lead (Code) → Is Hot? (IF) → Reply HOT / Reply Normal
```

Scoring:
- Budget ≥ 1000: +50
- Message says urgent, asap or today: +30
- Company email (not gmail/yahoo/hotmail/outlook): +20

A lead scoring 50 or more is **hot**. `form.html` is a demo form for testing it.

### 4. Practice workflow — `workflows/practice-workflow.json`
My first workflow: Manual Trigger → Edit Fields.

## How to use these workflows
1. Open n8n, then go to **Workflows → Import from File** and pick a `.json` file.
2. Add your own credentials (for example, an SMTP account for the email). **Passwords are not stored in this repo.**
3. Replace `you@example.com` with your own email address.
4. Click **Execute workflow** to test it, then **Publish**.

## Running n8n locally
n8n 2.x needs Node.js 24:
```
npx n8n start
```
Then open http://localhost:5678.
