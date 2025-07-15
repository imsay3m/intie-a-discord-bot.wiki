# Welcome to the Discord Setup Guide

Before you can run the bot's code, you need to create a "Bot Application" on Discord and invite it to your server with the correct permissions. This guide will walk you through the entire process.

### Step 1: Create the Discord Bot Application

This step creates the bot user itself.

1.  Navigate to the [Discord Developer Portal](httpss://discord.com/developers/applications/) and log in.
2.  Click the **"New Application"** button in the top-right corner.
3.  Give your application a name (e.g., "Server Moderator") and agree to the Discord Developer Terms of Service. Click **"Create"**.

*Screenshot placeholder for the 'New Application' popup.*
`![New Application](https://your-image-host.com/new_app.png)`

### Step 2: Configure the Bot User

Now, let's turn this application into a bot and configure its required permissions.

1.  From your application's dashboard, click the **"Bot"** tab on the left-hand menu.
2.  **(Optional)** You can give your bot a custom icon here.
3.  **Reveal the Bot Token**: Under the bot's username, click the **"Reset Token"** button. Discord will show you a secret token.
    *   **⚠️ IMPORTANT**: This token is your bot's password. **Copy it immediately and save it somewhere safe.** Do not share it with anyone. You will need this for your `.env` file later.
4.  **Enable Privileged Gateway Intents**: Scroll down to the "Privileged Gateway Intents" section. These are crucial for the bot to see member information and function correctly.
    *   Enable **`SERVER MEMBERS INTENT`**.
    *   Enable **`MESSAGE CONTENT INTENT`**.

*Screenshot placeholder showing the Bot tab with the token and intents highlighted.*
`![Bot Tab Configuration](https://your-image-host.com/bot_tab.png)`

### Step 3: Invite the Bot to Your Server

You need to generate a special invitation link that grants the bot the necessary permissions to create slash commands and perform moderation actions.

1.  Navigate to the **"OAuth2"** tab, then click on the **"URL Generator"** sub-tab.
2.  In the **"Scopes"** section, check the following two boxes:
    *   `bot`
    *   `application.commands` (This is essential for slash commands to work)
3.  A **"Bot Permissions"** section will appear below. Check the **`Administrator`** box. This is the simplest way to grant all necessary permissions.
4.  Copy the **Generated URL** that appears at the bottom of the page.

*Screenshot placeholder showing the OAuth2 URL Generator with the correct scopes and permissions checked.*
`![OAuth2 URL Generator](https://your-image-host.com/oauth2_setup.png)`

5.  Paste the copied URL into your browser, select the server you want to add the bot to from the dropdown menu, and click "Continue" and then "Authorize".

The bot will now appear in your server's member list (though it will be offline).

### Step 4: Gather Required IDs from Your Server

The bot's `.env` file requires three unique IDs from your server. To get these, you must first enable **Developer Mode** in your Discord client.

*   **How to Enable Developer Mode**:
    1.  Open your Discord settings (the ⚙️ gear icon).
    2.  Go to the **"Advanced"** tab.
    3.  Toggle **`Developer Mode`** on.

Now you can gather the IDs:

1.  **Server ID (`GUILD_ID`)**:
    *   Right-click on your server's icon in the server list on the left.
    *   Click **"Copy Server ID"**.

2.  **Admin Role ID (`ADMIN_ROLE_ID`)**:
    *   This is the role that will have permission to use the bot's moderation commands.
    *   Go to your **Server Settings** -> **"Roles"**.
    *   Right-click on the role you want to designate as the admin role (e.g., "Admin", "Mod").
    *   Click **"Copy Role ID"**.

*Screenshot placeholder showing how to right-click and copy IDs.*
`![Copying IDs](https://your-image-host.com/copy_ids.png)`

### Next Steps

You now have everything you need from Discord to configure and run the bot.

*   **Your Bot Token**
*   **Your Server ID (`GUILD_ID`)**
*   **Your Admin Role ID (`ADMIN_ROLE_ID`)**

Proceed to one of the following guides to get the bot running:

*   **[➡️ Running the Bot Locally](Running-the-Bot-Locally)**
*   **[➡️ Running the Bot on Google Colab](Running-the-Bot-on-Google-Colab)**