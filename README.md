# PolyMind

One chat window for several AI providers: Groq, Gemini and Mistral. You use your own API keys, and chats stay in your browser.

**Status:** early stage. The working chat app is on the [`dev/phase-1-chat-ui`](https://github.com/princeraj2572/Polymind/tree/dev/phase-1-chat-ui) branch. `master` holds only the project scaffold.

## Features on that branch

- Replies that stream in as they are written
- Conversation list with delete
- Model picker, code highlighting and keyboard shortcuts
- Settings for API keys and the system prompt

## Built with

React, TypeScript, Vite, Zustand and Tailwind CSS.

## Run it

```bash
git checkout dev/phase-1-chat-ui
npm install
npm run dev
```

Add your API keys on the settings page. They are kept in browser storage, so use this on your own computer only. Some model names in the code are old and may need updating.

## How it works

Each provider has one adapter class in `src/adapters` with the same `chat()` method. To support another provider, add one more adapter.
