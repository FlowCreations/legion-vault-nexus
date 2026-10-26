# Live Stream Chatbot

## What it does today
- **Where:** Merchant Dashboard > Live Stream tab > "Chatbot Message Manager".
- **5 message slots**, each with:
  - Message (up to 230 characters)
  - Optional link + link text (shows as a clickable link in chat)
  - How often to post (1-60 minutes)
  - Active on/off switch
- **"Save All Templates"** stores the messages.
- In the live chat, bot messages appear as **"Sons of Legion Bot"** with a robot icon and a gold-tinted bubble.

## What is missing
- Nothing actually sends the messages during a live stream. The sender exists, but no part of the app calls it, so saved messages never show up in chat.
- The "interval" setting is ignored; the sender picks a random message instead of following each slot's timing.
- Messages are not tied to a specific stream; one set applies to all.

## Proposed fix
1. When the artist clicks "Go Live", start the chatbot automatically; stop it when the stream ends.
2. Each active slot posts on its own timer (e.g. Slot 1 every 10 min, Slot 2 every 15 min).
3. Add a "Send now" button per slot so the artist can push a message instantly while live.
4. Show a small "Chatbot running" indicator on the broadcaster screen.
5. Restyle the manager to match the Onyx and Gold look.

## Technical details
- Broadcaster (`LiveBroadcaster.tsx`) runs per-slot timers while status is `live`, calling `send-chatbot-message` with `eventId` + `slotNumber`; cleared on end/unmount.
- Update `send-chatbot-message` to accept an optional `slotNumber` and post that template (random fallback kept).
- Add a `last_sent_at` column on `chatbot_templates` to avoid duplicate posts if the broadcaster reloads.
- Verify end-to-end: save a template, go live, confirm the bot message appears in viewer chat.
