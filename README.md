# n8n Low-Stock Alert

A small n8n automation that checks a product API every morning, finds products running low on stock, and posts one summary message to Discord. If anything fails, a separate error-handler workflow alerts Discord and logs the failure to a table.

Built as a learning project to practise n8n: triggers, JSON data flow, expressions, the Code node, credentials, retries and error handling.

## What it does

**Workflow 1: `stockAlert`**

1. **Schedule Trigger** starts the run daily at 09:00 (timezone `Asia/Bangkok`). A **Manual Trigger** is also connected for testing.
2. **HTTP Request** (GET) fetches 30 products from [DummyJSON](https://dummyjson.com/products), a free fake product API with a `stock` field. Retry On Fail is on (3 tries, 2 s apart).
3. **Split Out** turns the single `products` array into 30 separate items.
4. **Filter** keeps products where `stock <= 10`.
5. **Code (JavaScript)** collapses the kept items into one message, sorted by lowest stock first.
6. **Discord** posts that message to a channel through a webhook.

**Workflow 2: `Stock Alert - Error Handler`**

1. **Error Trigger** fires when `stockAlert` fails in an automatic (non-manual) run.
2. **Discord** posts the workflow name, failing node, error message and execution link.
3. **Data table (Insert row)** logs the failure in a table named `stockAlertFailLog` (columns: `workflow`, `node`, `error`, `execution_id`, all strings).

The two Discord and Data table branches run in parallel, so a logging problem does not block the alert.

## Files

```
workflows/stock-alert.json     main workflow
workflows/error-handler.json   error-handler workflow
```

No secrets are stored in these files. Credentials appear only as a name and ID.

## How to run it

Requirements: Node.js 20 or newer and a Discord server where you can create a webhook.

1. Install and start n8n:
   ```bash
   npm install -g n8n
   n8n
   ```
   Open http://localhost:5678 and create the local owner account.
2. Import both files from `workflows/` (workflow menu, **Import from file**).
3. In Discord, create a webhook (Server Settings > Integrations > Webhooks). In n8n, create a **Discord Webhook** credential with that URL and select it in every Discord node. Never commit the webhook URL.
4. Create a data table named `stockAlertFailLog` with four string columns: `workflow`, `node`, `error`, `execution_id`. Re-select it in the Data table node of the error handler.
5. In `stockAlert`, open workflow **Settings** and set **Error Workflow** to `Stock Alert - Error Handler`.
6. Run `stockAlert` manually to test, then **Publish** both workflows.

To change the alert threshold, edit the number in the **Filter** node (currently 10).

## How it was tested

- Manual runs: 30 items in, 6 items kept, one Discord message.
- Scheduled runs: set to every minute temporarily, confirmed in the Executions tab, then set back to daily.
- Failure path: the HTTP URL was broken on purpose. The node retried, the run failed, and both the Discord alert and the table row were created.

## Known limitations

- n8n only runs schedules while it is running. If the machine sleeps or is off at 09:00, that run is missed. For real use it needs an always-on host (for example Docker on a VPS), ideally with Postgres.
- The product data is fake (DummyJSON), and the 10-unit threshold is hard-coded.
- Discord limits a message to 2000 characters, so a very long product list would need splitting.
- The Error Trigger does not fire for manual test runs, only for automatic ones.
- Imported workflows need the credential, data table and Error Workflow setting re-linked, because those IDs are local to one n8n instance.

## Screenshots

<!-- Add screenshots to docs/screenshots/ and uncomment:
![Main workflow](docs/screenshots/stock-alert-workflow.png)
![Discord alert](docs/screenshots/discord-alert.png)
![Error handler](docs/screenshots/error-handler-workflow.png)
![Failure log table](docs/screenshots/failure-log-table.png)
-->
