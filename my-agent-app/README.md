# my-agent-app

A React frontend for the **my-agent** LiveKit voice AI assistant. Connects to the agent via LiveKit Cloud and provides a minimal voice interface.

## What it does

- Connects to a LiveKit room and pairs with the `my-agent` backend
- Renders a live audio bar visualizer showing the agent speaking
- Shows the current agent state (listening, thinking, speaking)
- Provides a microphone toggle to mute/unmute yourself

The agent itself (defined in `../src/`) is a voice AI assistant powered by:
- **STT**: Deepgram Nova-3 (multilingual)
- **LLM**: OpenAI GPT-4.1 Mini
- **TTS**: Cartesia Sonic-3

## Prerequisites

- macOS
- Node.js 18+
- The `my-agent` backend running (see `../README.md`)

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in Safari or Chrome. Allow microphone access when prompted, and you'll be connected to the agent.

## Build for production

```bash
npm run build
npm run preview
```
