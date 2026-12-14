# wa-bot 🤖💬

WhatsApp bot built with [Baileys](https://github.com/WhiskeySockets/Baileys) and AI replies powered by [OpenRouter](https://openrouter.ai/).

## Features

- Pairing-code login (no QR scanning)
- AI-generated replies via OpenRouter
- Deployable as a Render worker

## Requirements

- Node.js 18+
- An [OpenRouter API key](https://openrouter.ai/keys)

## Local setup

```bash
git clone https://github.com/Luiz00123/wa-bot.git
cd wa-bot
npm install
```

Create a `.env` file:

```env
PHONE=255XXXXXXXXX
OPENROUTER_KEY=your_openrouter_api_key
```

Then run:

```bash
npm start
```

## Deploy on Render

This repo ships with a `render.yaml` blueprint. Create a new **Worker** service from the repo and set the environment variables:

| Key | Description |
| --- | --- |
| `PHONE` | Your WhatsApp number with country code (e.g. `2557XXXXXXXX`) |
| `OPENROUTER_KEY` | Your OpenRouter API key (set as a Render secret) |

## Notes

- Never commit your `.env`, pairing credentials, or the `auth_wa/` session folder — they are already covered by `.gitignore`.
- WhatsApp automation can violate WhatsApp's Terms of Service; use at your own risk.

## License

MIT
