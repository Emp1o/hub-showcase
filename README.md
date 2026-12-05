# Hub

A local-first personal assistant: you chat in a browser on your Mac, the model runs on your own machines, and private history is never automatically sent to the cloud.

## What it does today

Hub is a working local chat, not a mockup.

- A clean chat page on your Mac: write a message, get a reply, stop a reply that is still being generated.
- One request at a time, so the model is not overloaded with a queue.
- A connection check that tells you whether the local proxy and the model backend are reachable, without sending any chat text.
- Clear the conversation, with a short window to undo.
- The page shows which model is in use and which local backend is selected.

The model runs in one of two places, chosen explicitly when you start Hub. There is no automatic switch and no automatic fallback to a cloud API.

- **Ollama on a home Windows PC** (the default). The Mac reaches it over a private network, typically Tailscale or a home LAN.
- **LM Studio on the same Mac**, if you turn that mode on yourself.

Chat history lives in the open page. The proxy does not save it to disk and does not upload it to a cloud service.

## Architecture

Only one backend is active at a time.

```mermaid
flowchart LR
  subgraph mac [This Mac]
    Browser[Browser]
    Proxy[Hub proxy]
    LMStudio[LM Studio]
  end
  subgraph win [Home Windows PC]
    Ollama[Ollama]
  end
  Browser -->|this computer only| Proxy
  Proxy -->|default, private network| Ollama
  Proxy -->|optional, explicit choice| LMStudio
```

The browser talks only to the proxy on this Mac. It cannot choose or change the upstream address.

## Tech stack

- Python 3, standard library only. No extra packages and no Docker.
- A small web UI in HTML, CSS, and JavaScript.
- [Ollama](https://ollama.com) as the default local model server.
- [LM Studio](https://lmstudio.ai) as an optional local model server on the Mac.
- [Tailscale](https://tailscale.com) (or a home LAN) to reach Ollama on the Windows PC.

## Privacy and local-first

- Local by default. Model calls stay on your machines.
- Private chat history is never automatically uploaded to a cloud AI. A manual cloud fallback is on the roadmap and would stay opt-in.
- The proxy accepts connections only from this computer, not from the local network or the internet.
- Answers are shown as plain text, not as HTML.
- Proxy logs record the request method and path, not the message text.
- Local settings stay in an environment or a file that is not committed to git.

One caveat: the current page loads fonts from Google Fonts. Chat messages themselves do not go there. Self-hosting the fonts is a natural next cleanup if you want the page to make no third-party requests at all.

## Roadmap

These are planned, not built yet:

- Maksim's own model as the core of Hub, including financial-market and investment analysis among other uses.
- An optional, manual cloud fallback. It will never send private history on its own.
- Web search and weather, with citations.
- Inspectable personal memory and a private knowledge base.
- A dedicated home server for larger local models.

## Demo

Screenshots and a short walkthrough will go here. Files can live in `docs/`.

- `docs/chat.png` — the chat page
- `docs/health.png` — the connection check
- `docs/demo.mp4` — a short video

## Source

The source is private. If you are a reviewer or collaborator, you can request access.

—
Maksim Salitov · [GitHub](https://github.com/Emp1o)
