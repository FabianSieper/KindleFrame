# n8n/

Sanitized n8n workflow export for the image pipeline, plus the gold transform
code.

## Files

| File | Content |
|---|---|
| `rabbit-recognition-workflow.json` | Export of workflow "Rabbit Recognition (Discord)" (id `Y6YLPaL7w3XFX4-RlygeH`), sanitized |
| `code/t180-n8n.js` | Gold code for the t180 image transform (pure-JS PNG pipeline). Sandbox-test PASS; never live-deployed (401 API-key) |

## Placeholders to set after import

The export is sanitized; every occurrence of these tokens must be replaced
with your own values. Each token occurs **twice** in the JSON — once in
`nodes[]` and once in `activeVersion.nodes[]`; replace both (n8n re-syncs
them on the first editor save):

| Token | What to set |
|---|---|
| `REPLACE_WITH_WEBHOOK_UUID_1` / `REPLACE_WITH_WEBHOOK_UUID_2` | Your n8n webhook path UUIDs — the paths the Kindle polls |
| `REPLACE_WITH_DISCORD_GUILD_ID` | Your Discord server ID |
| `REPLACE_WITH_DISCORD_CHANNEL_ID` | Your Discord channel ID |
| `REPLACE_WITH_YOUR_CREDENTIAL_NAME` | Name of your Discord credential in n8n |
| `REPLACE_WITH_YOUR_DISCORD_CREDENTIAL_ID` | ID of that credential |
| `REPLACE_WITH_N8N_HOST` | Host of the recognition service (port 8011) |

The recognition service URL in the "RabbitRecognition anfragen" node holds
`http://REPLACE_WITH_N8N_HOST:8011/recognize` — point it at **your** service
host before importing — sanitize per `docs/04-n8n-integration.md`
§"Sanitizing (bei Workflow-Exports)".

## Pipeline

1. **Schedule** (every 5 min) → HTTP request to the recognition service
   (`/recognize`, port 8011).
2. **On "rabbit detected":** the frame is decoded (base64), processed
   (resize + grayscale → 1448×1072, 1 IDAT) and cached in a RAM file.
   If no rabbit: the cached frame is kept and a "Kein Hase" notification is
   sent.
3. **The Kindle polls** the webhook endpoint every 300 s (`refresh.sh` →
   `dash get`); the webhook serves the **cached** PNG, so each polled
   download is cheap and returns the same image until the next detection.
4. **Discord** notification on each detection.

The served PNG must follow the eips-safe output spec — grayscale, color type
0, exactly one IDAT; see `docs/03-eink-rendering.md`.