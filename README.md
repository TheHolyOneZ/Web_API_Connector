# Web_API_Connector
The Web API Connector is a powerful tool that allows you to connect your Discord server to almost any online data source or API
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# Web API Connector for Discord

## What this guide is

This guide is a **full, plain-language manual** for the Web API Connector cog for Discord bots. It is written for **server administrators and managers who may have no coding experience at all**. Instead of showing code snippets, this guide explains every button, menu, and function exactly as you will see them inside Discord.

## About the Web API Connector

No-Code API Integration for Your Discord Server
The Web API Connector is a powerful tool that allows you to connect your Discord server to almost any online data source or API 

without writing a single line of code. Created by TheHolyOneZ, this extension turns your server into a live information hub where you can create custom commands, automate tasks, and display real-time data in beautifully formatted messages. 



This guide explains every button and feature in simple terms, designed for server owners and managers with no programming experience.



## What the Web API Connector can do

The Web API Connector turns your Discord server into a **live information hub**. With only button clicks, you can:

* ⚡ **Create Custom Commands** — Make commands like `!weather Berlin` or `!joke` that fetch real-time data from the web.
* 🖼️ **Design Beautiful Embeds** — Display API results in styled embeds with titles, descriptions, images, and colors.
* 🔐 **Stay Secure** — All API keys and tokens you add are encrypted, so they’re safe.
* 🛠️ **Control Requests** — Choose the HTTP method (GET, POST, PUT, DELETE), add headers, send JSON data, and extract exactly the part of the response you need.
* 🔄 **Automate Tasks** — Schedule integrations to run automatically and post updates into a channel.
* 📊 **Process Data** — Validate responses, transform data (uppercase, number formatting, dates), or trigger special actions if certain conditions are met.
* 🎛️ **Set Permissions** — Restrict commands by role, user, or channel so only the right people can use them.
* 📅 **Track & Monitor** — See statistics about usage, errors, and caching so you know what’s happening at a glance.
* 🧪 **Test Easily** — Use the built-in Test buttons and Quick Test to check everything step by step before you go live.
* 🚀 **Learn Fast** — Deploy ready-made “Real World Test” integrations (like cat facts, random jokes, user generators) to see working examples instantly.

With these features, you can connect almost **any web API** directly into your Discord — from dashboards and databases to fun content like memes and trivia — **without writing a single line of code**.


> Tip: You can always open the in-bot **Help** button inside the control panel as a guided, interactive version of this README — but this document focuses on the main features and the real UI you will be clicking.

---

## Quick orientation — how to open the control panel

1. Run the slash command `/apiconnector` in your server. OR !apiconnector It's hybrid!
2. The bot will open a small control panel (an embedded message with buttons).
3. You need to be an Administrator or the server's configured **Manager Role** to use the panel. If you don't see controls, ask an admin to set the manager role in **Settings**.

The top-level panel is the **Main Menu**. From there you can view integrations, create new ones, run tests, and open settings.

---

## Main Menu — every button explained (exactly what happens when you click)

The Main Menu contains the primary action buttons. Each one opens a new view, a modal (a small form), or performs an immediate operation. Below is a plain-language description of what each button does and what you will see next.

### View Integrations

* **What it does:** Opens the Integrations list (a paginated list of the integrations already created for your server).
* **How it looks/behaves:** You will see a page that lists up to 10 integrations at a time and a dropdown selection box. The dropdown shows text like `ON Integration Name` or `OFF Integration Name` so you can quickly tell which are enabled.
* **Important details:**

  * If you have more than 10 integrations, use the **Previous** and **Next** buttons to move between pages. The page button shows `Page X/Y` so you always know where you are.
  * Clicking an item in the dropdown will open that integration in the edit screen (see **Edit / Configure Integration** below).
  * There is an **Export All** button that generates a single file named `integrations_export.json` containing all integration settings for your server. Treat that file as sensitive because it contains the saved values (encrypted tokens appear as stored).
  * There is a **Refresh** button to reload the list if you've changed things elsewhere.

### Create Integration

* **What it does:** Opens a simple form asking for three values: Integration Name, Trigger Command, and API URL.
* **How to use:** Fill in the name (e.g., "Weather"), the command users will type (e.g., `weather`), and the API URL (this can include placeholders like `{arg0}` — more about variables below). Then submit.
* **What happens after:** The integration is created and you are immediately taken to its edit screen so you can configure authentication, embed appearance, and advanced options.
* **Validation:** The system requires the Name, Command, and URL. If any are missing you'll see a short message telling you which one is required.

### Quick Test

* **What it does:** Helps you confirm that your own web server (or hosting place) can receive requests the bot sends. It creates a temporary "Test Endpoint" integration and provides two downloadable files (a `test.php` file and a small `test.html` documentation page).
* **How to use:** Enter the base URL where you will upload `test.php` (for example `https://example.com/test`) and follow the steps the bot sends.
* **What you’ll receive:** The bot will:

  * Create a test integration named `Test Endpoint` with the `testapi` trigger.
  * Attach `test.php` (server script) and `test.html` (short docs) to the Discord message for you to download.
  * Start a short 30‑second countdown and try to call your uploaded `test.php` endpoint automatically.
* **Results:** After the check the bot will show a clear pass/fail report describing which parts passed (authentication, method type, headers, JSON body parsing, variable substitution). Tip: follow the short troubleshooting steps included if something fails (check file upload, URL, PHP support).

### Real World Test

* **What it does:** Adds a set of pre-configured, ready-to-run example integrations to your server so you can try the features without building everything from scratch.
* **What you get:** Several sample commands (examples: `catfact`, `dadjoke`, `randomuser`, `agify`, image attachments, POST/PUT examples, and many more). These illustrate validation rules, transforms, attachments, and conditional actions.
* **Why use it:** This is the fastest way to learn how fields map to real-world APIs — after running this you can test the sample commands in chat to see outputs immediately.

### Help

* **What it does:** Opens the in-bot, multi-page help guide. This mirrors the content of this README but in smaller, clickable pages.
* **When to use:** If you prefer interactive help inside Discord, or if you want to step through examples one small page at a time.

### Statistics

* **What it does:** Shows a compact usage dashboard: number of integrations, enabled count, total calls, and per‑integration call statistics.
* **Extra options:** You can clear stats from this view.

### Settings

* **What it does:** Lets you set the server's **Manager Role** (a role that can use the control panel without full administrator permissions).
* **How to use:** Click the role selector and pick one role, or clear it to make the panel admin-only.

### Refresh

* **What it does:** Updates the main menu display and statistics. Use this if you changed something and the numbers look stale.

---

## Integration list & pagination — exactly how to find an integration

When you click **View Integrations** you'll move into a list view with:

* A **dropdown** at the top showing the integrations on the current page (10 per page).
* Each dropdown line shows `ON` or `OFF` followed by the integration name so you can instantly identify enabled ones.
* Below the dropdown you'll see **Previous ◀** and **Next ▶** buttons where applicable, and a disabled `Page X/Y` button letting you know where you are.

Important behavior:

* **Only the current page's integrations are in the dropdown.** Use Next/Previous to see other integrations. If you wanted an "All" option — there isn't a single dropdown that shows every integration at once; the UI intentionally pages to keep the dropdown responsive.
* **Export All** will create a single file containing *all* integrations if you need to view all configurations at once or edit/import elsewhere.

---

## Edit / Configure Integration view — the full breakdown of every button and control

When you select an integration you are taken to the **Edit Integration** screen. This is where you configure everything about a single integration. The top of the screen shows the integration status and basic summary. Below are several buttons — each opens a form or performs an action.

### Basic

* **What it opens:** A small form that lets you edit the most important fields: Integration Name, Trigger Command, API URL, and Timeout.
* **What to put here:**

  * *Integration Name:* Friendly name for humans (e.g., "Weather")
  * *Trigger Command:* The word users will type after the bot prefix (e.g., `weather`).
  * *API URL:* The endpoint the bot will call. This can include placeholders such as `{arg0}` (the first argument), `{user.name}`, `{channel.name}`, or `{timestamp}`.
  * *Timeout:* How many seconds to wait for the API before treating it like an error.
* **After saving:** The view refreshes to show the saved settings.

### Auth

* **What it opens:** A form to choose authentication type and save a token/key.
* **Auth types available:** none, bearer (Authorization: Bearer), apikey (X-API-Key header), basic (Authorization: Basic).
* **Token field behavior:** If a token is already saved it will appear as a short encrypted placeholder (for example `●●●... [Encrypted - Click to Change]`). To replace it, paste a new token into that field and save. The actual secret is encrypted on disk.
* **Custom headers:** A small field to add other headers the API needs. It expects header names and values (the UI stores them as a structure behind the scenes). Be careful: header names are case-sensitive for some APIs.

### Request

* **What it opens:** Choose HTTP Method (GET/POST/PUT/DELETE), enter a JSON body for POST/PUT requests (you can include placeholders like `{arg0}`), and specify a **Response Path** (dot-notation) if you only want the bot to use a portion of the returned JSON.
* **Example:** If the API returns `{ "results": [{ "name": "Alice" }] }` and you set Response Path to `results.0.name`, the bot will use just the value `Alice` in the embed variables.
* **Validation:** The body input must be valid JSON-like text if you want to send JSON. If it fails, the bot will show an error when trying to call the API.

### Embed

* **What it opens:** Lets you craft the Discord message (embed) that the bot will send to users when the integration runs.
* **Fields:** Title, Description (multi-line), Color (hex), Footer, and Attach URL (a URL the bot will download and attach as a file). All fields support placeholders such as `{response}`, `{user.name}`, or nested response fields like `{results.0.picture.large}`.
* **Attachment:** If you set the Attach URL to a field that resolves to an image URL (like `{message}`), the bot will try to download that file and send it as an attachment.

### Advanced

* **What it opens:** The gateway to the Reliability & Automation features (Cache, Rate Limit, Retry, Webhook, Schedule), as well as Data Processing workflows (Validation, Transformations, Conditional Actions). The Advanced view groups a number of buttons — each one opens a small form for its feature. Details follow in the Advanced Features section of this README.

### Perms

* **What it opens:** A permissions editor where you pick which Roles, Users, and Channels are allowed to use this command.
* **Selectors:** Use the role selector to pick up to 10 roles, user selector to pick up to 10 specific users, and channel selector to restrict which channels the command works in.
* **Rules summary (how the logic works):**

  * If you set any allowed **roles** or **users**, then only people with at least one allowed role OR a specifically allowed user entry can use the command.
  * If you set **allowed channels**, the command must be used in one of those channels (channel restrictions are applied in addition to role/user checks).
  * You can clear roles/users/channels using the Clear buttons.
* **Return:** Use **Back** on this view to return to the integration edit page.

### Test

* **What it does:** Runs the integration once immediately and shows the raw result.
* **How it behaves:** The test response is sent only to you (it is **ephemeral**). It runs the exact same steps the command would run for a user, calls the API, and shows the HTTP status and a truncated JSON (or plain) response.
* **Why use it:** To verify authentication, headers, body, timeout, and response parsing before making the integration public.

### Toggle

* **What it does:** Turns the integration on or off. This is the simplest way to temporarily disable an integration without deleting it.

### Delete

* **What it does:** Permanently removes the integration from the server.
* **Warning:** Deleting is immediate — export first if you think you might need it later.

### Back

* **What it does:** Returns you to the Integration List view.

---

## Advanced Features — what every sub-button means (plain language)

> These features are in the **Advanced** section of each integration. They give you control over reliability, automation and data processing.

### Cache

* **Purpose:** Save the API's last response for a short time so repeated calls return immediately instead of contacting the API every time.
* **Key setting:** Cache duration (seconds).
* **Use case:** Good for slow APIs or rate-limited APIs where the data doesn't change every second (e.g., weather every 5 minutes).

### Rate Limit

* **Purpose:** Prevent a command from being called too often.
* **Key settings:** Maximum calls and time window (for example: 5 calls per 60 seconds).
* **Behavior:** If the limit is exceeded users will get a friendly failure message (the system enforces limits per integration).

### Retry

* **Purpose:** If an API request fails due to a transient network issue, automatically try it again a small number of times.
* **Key settings:** Enable/disable and max retry attempts.

### Webhook

* **Purpose:** Make the bot notify a webhook URL every time this integration runs (useful for audit logs or cross-server forwarding).
* **Behavior:** The bot will try to POST a small JSON payload to the webhook when the integration is called.

### Schedule

* **Purpose:** Run the integration automatically on a repeating interval and post the result into a specific channel.
* **Key settings:** Enable/disable and the interval (seconds).
* **Important note:** Scheduling requires the integration to have a target channel configured to post into (some setups store this channel id in the integration settings). If you enable schedule but no channel is set the integration will not post.
* **Use case:** Automatic daily price updates, periodic status checks, or scheduled reports.

### Validation

* **Purpose:** Define checks that the API response must pass before the bot displays it. If a rule fails, the bot displays an error message instead of the embed.
* **Common rules you will use (human-friendly examples):**

  * *Field exists* — ensure a response field is present (for example, the price field).
  * *Value is not equal to X* — ensure a value is not blank or not equal to an invalid marker.
  * *Value is greater than X* — ensure numeric thresholds are met.
* **Why use it:** Keeps your bot from showing incomplete or wrong data.

### Transformations

* **Purpose:** Automatically change returned data before the bot uses it in the embed.
* **Common transforms:** uppercase (make text ALL CAPS), lowercase, convert to number/float, simple date reformatting, trimming long strings.
* **Use case:** Force names to capital letters, turn price strings into numbers for comparisons, or shorten long descriptions automatically.

### Conditional Actions

* **Purpose:** Define special behavior when a particular condition in the response is true.
* **Examples:**

  * If `stock` == 0, send a message "Out of stock!" instead of the usual embed.
  * If a joke contains the word "ROUNDHOUSE", post a special red embed shouting "ROUNDHOUSE KICK DETECTED!"
* **What actions are possible:** Send a plain message, or send a different embed. These let you handle important edge cases automatically.

---

## How variables and response paths work (easy examples)

The connector replaces placeholders in your URL, body, and embed with real values when the command runs.

### Common placeholders you can use everywhere

* `{user.name}` — the username of the person who ran the command.
* `{user.id}` — their Discord ID.
* `{user.mention}` — a mention to the user.
* `{channel.name}` — the channel where the command was run.
* `{arg0}`, `{arg1}`, etc. — arguments typed after the command. Example: `!weather London` → `{arg0}` = `London`.
* `{args}` — all arguments joined.
* `{timestamp}` — the current Unix timestamp.

### Nested response fields (dot-notation)

* When an API returns nested JSON like `{ "results": [ { "name": { "first": "Alice" } } ] }` you can use `{results.0.name.first}` in embeds to show `Alice`.
* If you only want a specific JSON path to be used everywhere, set **Response Path** in Request to that dot path — the bot will only use that nested portion as the data it substitutes.

### Examples (plain language)

* Show the forecast: Put `https://api.weather.com?city={arg0}` as your URL. Command: `!weather Berlin` will call the API with the city filled in.
* Use an image from the API in your message: set Attach URL to `{message}`, or set Attachment to a response field that contains an image URL.

---

## Permissions explained with plain examples

* **Scenario 1 — Role-restricted command:** You set Allowed Roles to a role called "Bot Managers". Only users who have that role can run the command.
* **Scenario 2 — Specific users:** You add two user accounts to Allowed Users. Those accounts can run the command even if they do not have a designated role.
* **Scenario 3 — Channel restriction:** You pick one or more channels in Allowed Channels. The command will only work when typed in those channels.
* **Combination:** If you set roles or users, the bot checks those first. If you also set Allowed Channels, then the command must be used in a permitted channel *and* the user must satisfy the role/user checks.

---

## Scheduling and automation — what to expect

* Use **Schedule** to turn an integration into an automatic feed. Set how often it should run.
* The bot runs scheduled tasks in the background. When the schedule runs:

  * It calls the API using the same settings as a manual command.
  * If the integration has a webhook configured, the bot will send a small POST to the webhook saying the integration ran.
  * The result is posted to the configured channel as an embed (if available).
* If scheduling does not post, check that the integration has a valid channel set, that the bot has permission to post there, and that scheduling is enabled.

---

## Security — tokens and encryption (simple)

* **Where tokens live:** If you enter an API token or key, the system encrypts it before it is stored on disk.
* **What you see in the UI:** When a token is present you will see an encrypted placeholder like `●●●... [Encrypted - Click to Change]`. This means the real value is not shown.
* **Export caution:** The Export All file contains the stored token values in the same encoded/encrypted form they are saved. Treat any export file as secret and delete it after use.
* **Master key:** The encryption uses a master key provided in the bot's `.env` file (this is handled by the person who runs the bot; you only need to know: tokens are encrypted at rest).

---

## Troubleshooting — quick checklist for common problems (non-technical steps)

If something doesn't work, go through this checklist first:

1. **Permissions:** Are you an Admin or Manager Role? If not, you will not be able to edit integrations.
2. **Command Typo:** Confirm the trigger command exactly matches what users type (no leading slash, just the word after your bot prefix).
3. **Enable / Toggle:** Is the integration enabled? Use the **Toggle** button on the edit screen.
4. **Test:** Use the **Test** button — it runs the integration and shows the API status and a short JSON preview only you can see.
5. **Quick Test:** If you're trying to test your own server, use **Quick Test** to get `test.php` and `test.html` — upload them and let the quick test run.
6. **Headers & Auth:** If the API requires a header or token, make sure the Auth settings and Custom Headers are set.
7. **Response Fields:** If the embed shows empty fields check your variable names. Use the Test button to see the raw response structure.
8. **Rate Limit / Cache:** If results seem stale, either cache is enabled or your API is rate-limited. Check Advanced → Cache / Rate Limit.
9. **Scheduled Posts Missing:** Confirm the integration has a target channel and the bot has post permission.

If none of this helps, use the **Export All** to save your configuration and then ask someone with the Manager Role or an Administrator to examine it.

---

## Practical examples — step‑by‑step (non-technical)

### Example 1 — Simple weather command

1. Click **Create Integration**.
2. Name: `Weather`.
3. Command: `weather`.
4. URL: `https://api.weather.example/current?city={arg0}`.
5. Save and click **Request** to set method to GET.
6. Click **Embed** and set Title to `Weather for {arg0}` and Description to `Temp: {temperature}\nHumidity: {humidity}`.
7. Click **Perms** to restrict who can run it if needed.
8. Click **Test** to run it yourself: type `!weather Berlin` and check output.

### Example 2 — Image attachment (random dog pic)

1. Create an integration named `Dog Pictures` with command `dogpic`.
2. URL: `https://dog.ceo/api/breeds/image/random` and method GET.
3. In Embed set Attach URL to `{message}` (or the appropriate response field used by the API that contains the image URL).
4. Save and Test — the bot will download the image URL and attach it to the Discord message.

---

## FAQs (quick answers)

**Q: Is there a way to view everything on one screen?**
A: The UI uses pages of 10 integrations for speed. Use **Export All** to get a single file with every integration.

**Q: My token is shown as encrypted — how do I change it?**
A: Open Auth, paste the new token into the token field and save. The old token is replaced and the new one will be encrypted for storage.

**Q: Can I schedule an integration to post in a channel automatically?**
A: Yes — enable **Schedule** and set an interval. Make sure a posting channel is configured and the bot has permission to post there.

**Q: What happens if the validation rules fail?**
A: The bot will show an error message (and will not post the normal embed) so your users don't see invalid or incomplete data.

---

## Best practices & tips (short list)

* **Start simple:** Create an integration with just URL + command + embed description using `{response}` to see raw output first.
* **Use Test frequently:** The Test button is ephemeral and safe to run — it’s the fastest way to see what the API returns.
* **Use Real World Test:** If you want working examples to learn from, run Real World Test — it deploys many sample commands.
* **Keep secrets safe:** Treat any exported file or downloaded test files as sensitive. Delete test files after use.
* **Document your integrations:** Put a short description in the embed footer so other admins know what an integration does.

---

## Want this turned into a printable PDF, a trimmed quick-start sheet, or translated into another language?

Tell me which format or language you want and I will create it next. I can also shorten this into a one-page quick-start checklist for new server staff.

---

_End of file — You can request any section expanded. Happy automating - TheZ!
