# Running the Bot on Google Colab Setup Page

Using Google Colab is a fast and easy way to test the bot or run it for short periods. This guide uses a powerful method that clones the latest code from GitHub while storing your persistent data (database and logs) on your Google Drive.

⚠️ **Important Limitation**: Colab notebooks are not designed for 24/7 hosting. They will automatically disconnect after a few hours of inactivity or if you close the browser tab. For permanent hosting, please see the **[Running the Bot Locally](Running-the-Bot-Locally)** guide.

### Prerequisites

*   You have followed the **[Discord Setup Guide](Discord-Setup-Guide)** and have your **Bot Token**, **Server ID**, and **Admin Role ID** ready.
*   You have a Google Account to use Google Colab and Google Drive.

### Step 1: Open and Copy the Colab Notebook

1.  Click the link below to open the official launcher notebook for this bot.

    **➡️ [Click Here to Open the Google Colab Launcher](https://colab.research.google.com/drive/1RCBP9v1jkejOItvYX15raB2DfPkYSUSp?usp=sharing)**

2.  You must create your own copy to save your changes. Go to **"File" -> "Save a copy in Drive"**. This will open a new tab with your personal copy of the notebook that you can now use.

*Screenshot placeholder showing the "Save a copy in Drive" menu item.*
`![Save a Copy](https://your-image-host.com/colab_save_copy.png)`

### Step 2: Fill Out the Form and Run

Your new notebook copy contains a single code cell with a user-friendly form at the top. You only need to fill out this form and run the cell.

1.  **Enter Your Core Secrets**: In the form fields, carefully paste your `BOT_TOKEN`, `GUILD_ID`, and `ADMIN_ROLE_ID`.
2.  **Verify GitHub URL**: The `GIT_REPO_URL` should already be filled out correctly.
3.  **Configure the `/task` Command**:
    *   `TASK_COMMAND_CHANNEL_ID`: Paste the Channel ID where you want to be able to *use* the `/task` command.
    *   `TASK_TARGET_CHANNEL_ID`: Paste the Channel ID where the bot should *post* the task message.
    *   `TASK_MESSAGE`: Edit the predefined message that the `/task` command will send. Use `\n` for new lines.
4.  **Configure Cogs (Optional)**: Use the checkboxes to enable or disable any command categories you wish. Ensure `ENABLE_COG_TASK` is checked if you want to use the `/task` command.
5.  **Run the cell**: Click the play button (▶️) on the left of the cell to start the bot.

*Screenshot placeholder showing the form in the Colab cell with all fields.*
`![Colab Form](https://your-image-host.com/colab_form.png)`

### Step 3: Authorize Google Drive Access

The first time you run the cell, it will need to connect to your Google Drive.

1.  A pop-up window from Google will appear asking for permission.
2.  Choose the Google account you want to use.
3.  Review the permissions and click **"Allow"** to grant access.

The pop-up window will close, and the script will continue automatically. You only need to do this once per notebook session.

*Screenshot placeholder showing the Google Drive authorization pop-up.*
`![Google Drive Auth](https://your-image-host.com/colab_auth.png)`

### Step 4: Customize the FAQ (Optional)

One of the bot's best features is the `/info` command, which gets its answers from a `faq.json` file. You can easily customize these questions and answers for your own community.

*   **[➡️ Learn How to Customize the FAQ](Customizing-the-FAQ-(-info-Command))**

### What Happens Next?

The script performs all setup steps in order:
1.  Mounts your Google Drive.
2.  Clones the latest version of the bot from GitHub.
3.  Installs all required Python libraries.
4.  Creates a special `discord_bot_data` folder in your Google Drive.
5.  **Links the bot's `logs` and `database` files to this persistent folder.**
6.  Securely creates the `.env` file from the form.
7.  Finally, it starts the bot.

The bot's console output will appear below the cell.

### How Data Persistence Works

By running this notebook, a new folder named **`discord_bot_data`** will be created at the root of your Google Drive.
