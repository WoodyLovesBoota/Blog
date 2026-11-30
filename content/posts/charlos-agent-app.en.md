---
title: "An AI agent app that builds its own screens, with chat synced to Telegram"
description: I gave my Telegram-based personal AI agent a web app. Hand-built screens per skill became one schema-driven renderer, the agent now picks the layout too, and the web chat shares one session with Telegram.
translatedFrom: ko
keywords: [AI agent dashboard, Hermes agent, Telegram bot web sync, generic collections API, schema-driven rendering, generative UI, Server-Sent Events, EventSource proxy, Next.js Route Handler, NestJS SSE, chat sync]
draft: true
aiDraft: true
---

Charlos is a personal AI agent running on a Mac mini (skills on top of [Hermes agent](https://github.com/NousResearch/hermes-agent)). I only talked to it through Telegram, and I wanted a screen for the data it collects (places to visit, a shopping list, news briefings, recipes), so I built a web app. The frontend is Next.js 16 (App Router, React 19.2) and the backend is NestJS + Prisma + Supabase.

This post covers how the structure changed three times, from the first screen to now, with a focus on what ended up working.

1. Each skill got a hand-built screen and API.
2. The agent registers a data structure and the web draws it.
3. A web chat was added, and it is the same conversation as Telegram.

![Overall structure: Telegram, the Hermes gateway, the NestJS backend and the Next.js web app](/images/charlos/arch.webp)

App screenshots in this post are the real app running on English demo data.

## Stage 1: a hand-built screen per skill

I started in early June (backend 6/7, frontend 6/9). The design came as an HTML handoff from a separate tool, and the frontend repo's `AGENTS.md` set the rules: match the handoff pixel for pixel, one `*.module.scss` per component, colors and spacing only through tokens, and all Hermes calls inside `src/lib/hermes/`.

The backend had a module per domain. `places`, `food`, `cart`, `fridge` and `briefing` each had their own controller, service, DTOs and table, and the agent had one skill per domain too (`shopping-list`, `food-tracker`, `saved-places` …). The frontend had one screen each: `/places`, `/diet`, `/groceries`, `/fridge`, `/briefing`.

It worked, but every new skill meant changes in three places: the agent skill, a backend module and a frontend screen. The agent can create a new skill mid-conversation, yet seeing the result needed me to write code every time.

## Stage 2: one API that accepts a data structure

On July 8 I changed direction. The agent registers "I'm going to store data shaped like this", the backend stores it as is, and the web reads that structure to draw the screen.

### Collections and items

There are two tables. `collections` holds the name, display name, icon and schema (a field list plus a default layout), and `collection_items` holds item data as JSON. The API is just `/api/collections` CRUD and `/api/collections/:name/items`. It went in as one backend commit (+1,075 lines).

The web has to be able to draw any schema the agent comes up with, so field types are limited to seven.

```ts title="Hermes_BE/src/collections/schema.util.ts" {1,6-10}
export const FIELD_TYPES = ['text', 'link', 'image', 'tag', 'date', 'number', 'boolean'] as const;

if (typeof type !== 'string' || !(FIELD_TYPES as readonly string[]).includes(type)) {
  bad(
    `필드 "${key}" 의 type "${String(type)}" 은 허용되지 않습니다. ` +
      `허용 type: ${FIELD_TYPES.join(', ')}. 이 목록 중 하나로 수정해 재시도하세요.`,
    { allowed_types: [...FIELD_TYPES] },
  );
}
```

- Every 400 response carries the list of allowed values, so the agent can read the error, fix the request and retry. The agent's skill doc says the same thing: on a 400, read `details.allowed_types` and retry.
- An item with a key that isn't in the schema gets a 400 with `allowed_keys` the same way. Missing keys are fine.
- Schema changes can only add fields. Removing a field or changing its type is a 400, because items already stored must keep rendering.

### SSE to push changes to the web

When the agent saves something from Telegram, an open web tab should change right away. There is one user and one process, so the backend writes straight to the set of connected `Response`s with no external pub/sub.

```ts title="Hermes_BE/src/events/events.service.ts"
emit(event: ChangeEvent): void {
  const frame = `event: change\ndata: ${JSON.stringify(event)}\n\n`;
  for (const client of this.clients) {
    client.write(frame);
  }
}
```

- Each service method that changes a collection or item emits one event at the end: `collection_created`, `items_created`, `item_updated` and so on.
- A `: ping` comment goes out every 15 seconds so idle timeouts in between don't close the stream.

The browser's `EventSource` can't send custom headers, so it can't attach `x-api-key`. The backend does accept a `?key=` query parameter, but the web doesn't use it. A Next Route Handler subscribes on the server with the key and passes the stream through. The key lives only in server env, never in the client bundle.

```ts title="Hermes/src/lib/hermes/backend.ts"
export async function proxyBackendStream(request: Request): Promise<Response> {
  const res = await fetch(`${BACKEND_URL}/api/events`, {
    headers: { 'x-api-key': apiKey(), accept: 'text/event-stream' },
    cache: 'no-store',
    // 브라우저가 EventSource 를 닫으면 업스트림 연결도 함께 끊는다.
    signal: request.signal,
  });
  return new Response(res.body, {
    status: res.status,
    headers: { 'content-type': 'text/event-stream; charset=utf-8', 'cache-control': 'no-cache, no-transform' },
  });
}
```

### Seven screens out, one route in

The frontend changed the same day. The per-domain screens were deleted and a single `/c/[name]` route draws from the schema. The commit was +1,134 / −4,220 lines.

- An app-wide `CollectionsProvider` holds the collection list and subscribes to SSE. On a `collection_*` event it refetches the tab list, and item events go to the open tab, which reloads its items. When the connection drops it reconnects with exponential backoff from 1 to 30 seconds.
- A single `FieldValue` draws each field by type. Unknown types and broken values render as plain text, because the frontend can lag behind the backend even when the backend enforces the whitelist.
- On the agent side, seven skills went into an archive folder and were replaced by two: `collection-api` (the storage contract) and `skill-factory` (how to make a new skill).

Since then, a new skill needs no frontend or backend code. Tell the agent on Telegram "make me a skill to save places" and it creates a collection, and a tab appears on the web.

## Stage 3: the agent picks the layout too

At first every collection showed as a table. A shopping list should be a list you tick off, and a recipe should be ordered steps. So the schema got a `default_view`, and the layouts grew to nine: `table`, `card`, `bento`, `checklist`, `feed`, `dashboard`, `board`, `steps`, `adaptive`.

![Four screens the same renderer drew from different schemas: checklist, bento, steps, adaptive](/images/charlos/views.webp)

### Roles from field type and order

Field names in agent-made schemas differ every time. So each layout assigns roles by type and order, not by key name.

```ts title="Hermes/src/features/collections/views/roles.ts"
/** 체크리스트: boolean=완료 토글, 첫 text=라벨, number(없으면 둘째 text)=수량 배지, tag=그룹. */
export function checklistRoles(collection: Collection) {
  const fields = collection.schema.fields;
  const done = firstOf(fields, 'boolean');
  const label = firstOf(fields, 'text') ?? fields[0];
  const badge =
    firstOf(fields, 'number') ?? fields.find((f) => f.type === 'text' && f !== label);
  const group = firstOf(fields, 'tag');
  return { done, label, badge, group };
}
```

- In a board, the first tag is the status column. In a dashboard, numbers are the main content. Key names are read only where they have to be, such as treating a number whose key contains `goal`, `target` or `limit` as the goal value.
- Steps splits a text field whose key contains `step`, `instruction` and similar into lines and draws a numbered timeline. Tapping an item in the list opens a `/c/[name]/[id]` detail page, which needed a single-item endpoint on the backend.

This convention pairs with a table in the agent's `skill-factory` skill doc, along the lines of "a list you tick off → `checklist`, needs one boolean field". The agent picks the layout and puts the fields that layout needs into the schema.

### Fall back to cards when the schema doesn't fit

Nothing guarantees the agent's output follows the convention. If it picks `dashboard` and leaves out a number field, there is nothing to draw, so the screen falls back to the card view instead of showing nothing.

```ts title="Hermes/src/features/collections/CollectionScreen.tsx"
const requested = asView(collection.schema.default_view);
const view: ViewType =
  (requested === 'dashboard' && !dashboardRoles(collection).hero) ||
  (requested === 'board' && !boardRoles(collection).status) ||
  (requested === 'steps' && !stepsRoles(collection).steps)
    ? 'card'
    : requested;
```

`asView` returns `table` for any value it doesn't know, so an unfamiliar layout name still produces a screen.

### adaptive

At the end of July I added `adaptive`. It reads the whole schema and combines a hero card, number summaries, an image gallery and a timeline: images become a gallery, numbers become summary metrics, dates become a timeline and tags become chips. New skills default to `adaptive`, and the agent picks a fixed layout only when the interaction is clear (ticking off, kanban, steps).

## Stage 4: a web chat that is the same conversation as Telegram

The web app had a chat screen, but it was a mockup that returned canned answers by keyword. When I connected it to the real Hermes, I set two requirements.

- A message sent from the web shows up in Telegram too.
- It is the same session, so the answer is the same. A conversation started on Telegram can continue on the web.

### Into the Telegram adapter, not a separate API

Hermes ships an OpenAI-compatible `api_server` platform that exposes session chat over HTTP. But that path runs the agent outside the Telegram session lock and doesn't send the reply to Telegram, so the conversation would split in two.

Instead, a small aiohttp server (`web_bridge.py`, `127.0.0.1:8650`, bearer token) runs inside the gateway process. It turns a web message into "a message from Telegram" and hands it to the Telegram adapter that is already running.

```py title="hermes-agent/web_bridge.py" {1,4-6,13}
echo = await adapter.send(chat_id, ECHO_PREFIX + text)  # "🖥 웹: …"
echo_id = echo.message_id if getattr(echo, "success", False) else None

source = adapter.build_source(
    chat_id=chat_id, chat_type="dm", user_id=chat_id, message_id=echo_id,
)
event = MessageEvent(
    text=text,
    message_type=MessageType.TEXT,
    source=source,
    message_id=echo_id,
)
await adapter.handle_message(event)
return web.json_response({"ok": True, "echo_message_id": echo_id}, status=202)
```

- A Telegram bot can't post as the user. So the bot first sends an echo, `🖥 웹: …`, and that message's id becomes the event's `message_id`.
- `handle_message` is the same path a Telegram message takes. Allowed-user checks, the session lock, handling of messages that arrive mid-reply, commands like `/new`, memory and skills all apply as is, and the reply streams to Telegram as usual.
- The gateway core only got two lines in `start_gateway()` in `gateway/run.py` to start and stop the bridge. Everything else is one file outside the core.

### Replies come from the transcript

The gateway writes the conversation to the `messages` table in `state.db` (SQLite). The web reads from there.

- `GET /web/history` merges the user and assistant messages across the Telegram DM sessions and returns the latest 50. After `/new` starts a new session, the earlier conversation still shows above it.
- `GET /web/events` checks for new rows every second and sends them as SSE `message` events. It also sends `status` (`idle`/`thinking`/`blocked`) based on `runner._running_agents`. While an approval or a clarifying question is pending the status is `blocked`, and the web shows "answer with the buttons in Telegram".
- Messages sent directly on Telegram land in the same table, so they show up on the web as they are. Messages sent from the web only get an origin label.

![One web chat round trip, from the browser to state.db](/images/charlos/seq.webp)

The web side follows the same pattern as the stage 2 SSE. Three Route Handlers (`/api/hermes/chat`, `history`, `stream`) relay with the token added on the server. The client shows a sent message right away and swaps it out when the same text arrives from the transcript. On reconnect it resumes after the last id it received.

![The moment a skill is created from the web chat: send, thinking, reply, new tab](/images/charlos/chat.webp)

### Sending `/new` left the web waiting forever

This was the first problem after connecting it. Sending `/new` from the web brought "Session reset!" to Telegram, but the web kept spinning.

The gateway answers slash commands itself, without the agent. That reply goes only to Telegram and is never written to `state.db`. The same goes for messages sent straight through the adapter, like cron notices. The web was watching only the transcript, so it had no way to receive them.

So the bridge wraps the adapter's `send` and `handle_message`, for this chat only.

```py title="hermes-agent/web_bridge.py"
async def send(*args, **kwargs):
    result = await orig_send(*args, **kwargs)
    target = kwargs.get("chat_id", args[0] if args else None)
    content = kwargs.get("content", args[1] if len(args) > 1 else "")
    if (
        str(target) == chat_id
        and isinstance(content, str)
        and not content.startswith(ECHO_PREFIX)
        and getattr(result, "success", True)
        # Streamed agent replies land in state.db; capture only what doesn't.
        and (time.monotonic() < command_window["until"] or not agent_running())
    ):
        _add_side("assistant", content, "telegram")
    return result
```

- On the way in, it records any message starting with `/` and opens a 15-second "command reply window".
- On the way out, it records only while the agent isn't running or while the command window is open, because agent replies already reach `state.db` while they stream.
- What it collects goes into a side log (`s1`, `s2` …) and out through the same SSE. The side log has its own sequence, so reconnects resume from two positions, `after` and `after_side`.
- Side entries wait two seconds before they go out. If the transcript has the same text within 180 seconds by then, the entry is dropped as a duplicate, since some messages, like cron results, also reach the transcript.
- The adapter object can be replaced on reconnect, so the bridge re-wraps it every five seconds and skips it if it's already wrapped.

### On mobile, the last reply hid behind the input

Using it on a phone, the last reply was cut off. The input was `position: fixed` above the bottom nav, and with the quick-question chips above it, it took about 220px. The thread's bottom padding was 160px, so the last bubble was covered, and scrolling was document-based, so new messages didn't scroll to the bottom.

The chat screen now uses the desktop structure. Inside a `height: 100dvh` column, only the thread scrolls with `overflow-y: auto` and the input sits below it. When messages or status change, the thread's `scrollTop` goes to the end, and it is pinned again on `visualViewport` `resize` (when the keyboard opens). The chips are gone.

## Results

- A new skill needs zero lines of code. The agent creates a collection and picks a layout, and a tab appears on the web. Nine collections are running now across checklist, bento, steps and adaptive.
- Seven hand-built screens and the per-domain modules are gone, about 3,100 lines net in a single frontend commit.
- The web chat and Telegram share one session. A message from the web brings an echo and a reply to Telegram, and a message from Telegram appears on the web right away. Replies to commands like `/new` show on both sides too.
- The web app runs on the Mac mini, and I reach it from my phone over Tailscale.

## What's left

- Web replies appear all at once. Streaming them token by token, as Telegram does, needs the gateway's stream callbacks exposed to the bridge.
- Approvals and clarifying questions can still only be answered with Telegram buttons.
- `adaptive` still has dedicated screens that branch on the collection name (places, research, crypto prices and others). It doesn't yet draw that much from the schema alone.
- The bridge polls `state.db` every second. That's enough for one user, but emitting an event when the gateway writes would be the right way.
- The web app itself has no login. Anyone who can reach port 3001 can talk to the agent, so before making the repos public I plan to narrow the bind address and add minimal auth.
- The two lines added to the gateway core have to be re-added after a hermes-agent update.
