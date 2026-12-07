# beep · Tone-aware Translator

A chat translator for English, Chinese, Korean and Japanese that changes **how** a message sounds, not just what it says. Choose polite or casual speech, a style (cute, playful, natural, short, formal…) or describe a custom role, and every message is translated to fit the person you are talking to.

**Try it:** https://four-language-translator.vercel.app (designed for phones; open it on your phone or in a narrow browser window)

<p>
<img src="docs/screenshots/chat.png" width="260" alt="A Chinese to Korean chat: each message shows its translation with copy, expand, listen and save buttons">
&nbsp;&nbsp;
<img src="docs/screenshots/tone-settings.png" width="260" alt="Chat settings: a polite or casual switch, style chips and a custom role box">
</p>

## How to use it

1. **Sign up or log in** on the start page. To look around without an account, open [`/demo-chat`](https://four-language-translator.vercel.app/demo-chat) for a sample Chinese → Korean conversation, or [`/demo-settings`](https://four-language-translator.vercel.app/demo-settings) for its tone settings.
2. **Pick a language pair** and name the chat.
3. **Set the tone** in the chat's settings: polite or casual, one of the style chips, or your own role description ("a close friend", "my manager"…).
4. **Type in your language.** Each message comes back translated in that tone. Under every message you can copy it, see more detail, hear it read aloud, or save it.
5. **Review what you saved** in Collections and practise it as flashcards. The app's own menus can be set to English, Chinese, Korean or Japanese.

## What's inside

- Tone, style and custom-role settings per chat, with a voice that follows the tone (OpenAI `gpt-4o` for translation, `tts-1` for speech)
- Saved phrases, collections and a flashcard review mode
- Interface in four languages (`src/i18n.ts`)
- React, Vite, MUI, Tailwind; packaged for iOS with Capacitor
- UI built from a Figma design system: [Global Design System](https://www.figma.com/design/Xwt2ckyhTu0zbt9qXPqAXo/Global-Design-System)

## Run it locally

Requires Node.js 20+, an OpenAI API key and a MongoDB connection string (for accounts and chat history).

```sh
npm install
printf "OPENAI_API_KEY=your-key\nMONGODB_URI=your-mongodb-uri\n" > .env
node server.js   # API on http://localhost:3001
npm run dev      # app on http://localhost:5173, in a second terminal
```

## Author

Designed and built by [Gaode Gao](https://github.com/gaodegao35) as an independent product project.
