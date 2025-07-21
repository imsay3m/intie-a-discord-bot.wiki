# Welcome to the Running the Bot Locally Page

Running the bot on your own computer or a dedicated server (like a VPS or Raspberry Pi) gives you full control and is the best option for 24/7 hosting.

### Prerequisites

*   You have already followed the **[Discord Setup Guide](Discord-Setup)** and have your Bot Token, Server ID, and Admin Role ID.
*   You have already **[cloned the repository](Home)** to your local machine.
*   You have Python 3.8+ and Git installed.

### Step 1: Prepare Your Local Environment

It is a strong best practice to use a virtual environment. This isolates the bot's dependencies from other Python projects on your system.

1.  **Navigate to the project directory** in your terminal or command prompt:
    ```sh
    cd path/to/your-repository-name
    ```
2.  **Create a virtual environment:**
    ```sh
    python -m venv .venv
    ```
3.  **Activate the virtual environment:**
    *   On **Windows** (in Command Prompt): `.venv\Scripts\activate`
    *   On **Windows** (in PowerShell): `.\.venv\Scripts\Activate.ps1`
    *   On **macOS/Linux**: `source .venv/bin/activate`

    Your terminal prompt should now be prefixed with `(.venv)`, indicating the environment is active.

4.  **Install the required libraries** from the `requirements.txt` file:
    ```sh
    pip install -r requirements.txt
    ```

### Step 2: Configure the `.env` File

This crucial file stores your secrets and server-specific configuration, keeping them separate from the main codebase.

1.  In the root of your project folder, create a new file and name it exactly `.env`.
2.  Copy the following template into your new `.env` file.
3.  Replace the placeholder text with the actual Token and IDs you gathered during the Discord Setup.

    ```env
    # Do NOT share this file with anyone once it contains your bot token.

    # --- Core Bot Secrets (Required) ---
    # Get these from the Discord Developer Portal and your server.
    BOT_TOKEN=PASTE_YOUR_BOT_TOKEN_HERE
    GUILD_ID=PASTE_YOUR_SERVER_ID_HERE
    ADMIN_ROLE_ID=PASTE_YOUR_ADMIN_ROLE_ID_HERE


    # --- /task Command Configuration (Required if Task Cog is enabled) ---
    # The channel where admins can USE the /task command.
    TASK_COMMAND_CHANNEL_ID=PASTE_THE_COMMAND_CHANNEL_ID_HERE

    # The channel where the bot will POST the task message.
    TASK_TARGET_CHANNEL_ID=PASTE_THE_TARGET_CHANNEL_ID_HERE

    # The predefined message for the /task command. Use '\n' for new lines.
    TASK_MESSAGE="**Weekly Task Reminder**\nPlease remember to submit your weekly reports by Friday at 5 PM.\nThank you for your hard work!"


    # --- Cog Enable/Disable Switches (Optional) ---
    # Set a value to True to enable the command category, or False to disable it.
    # If a variable is left out, it will default to being enabled.
    ENABLE_COG_MODERATION=True
    ENABLE_COG_MESSAGING=True
    ENABLE_COG_INFO=True
    ENABLE_COG_HELP=True
    ENABLE_COG_TASK=True
    ```     

### Step 3: Customize the FAQ (Optional)

One of the bot's best features is the `/info` command, which gets its answers from a `faq.json` file. You can easily customize these questions and answers for your own community.

*   **[➡️ Learn How to Customize the FAQ](Customizing-the-FAQ-(-info-Command))**


### Step 4: Run the Bot!

With the virtual environment activated and the `.env` file configured, you are ready to launch the bot.

Run the following command in your terminal:

```sh
python main.py
```

You should see output in your terminal indicating that the database is initialized, the cogs are being loaded, and the commands have been synced.

```
Database: Initializing...
Database: 'warnings' table initialized successfully.
--- Loading Cogs ---
✅ Loaded cog: moderation.py
✅ Loaded cog: messaging.py
...
--- Registering and Syncing Commands ---
--- Synced 10 commands to the guild. ---
-----------------------------------------
✅ Logged in as YourBotName#1234
🤖 Bot is ready and online!
-----------------------------------------
```

Your bot is now running live in your Discord server! To stop the bot, simply go back to your terminal and press `Ctrl+C`.