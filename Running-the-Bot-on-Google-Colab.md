# Welcome to the Running the Bot on Google Colab Setup Page

Using Google Colab is a fast and easy way to test the bot or run it for short periods without using your own computer's resources. This method uses a pre-configured notebook that handles the setup for you.

⚠️ **Important Limitation**: Colab notebooks are not designed for 24/7 hosting. They will automatically disconnect after a few hours of inactivity or if you close the browser tab. For permanent hosting, please see the **[Running the Bot Locally](Running-the-Bot-Locally)** guide.

### Prerequisites

*   You have already followed the **[Discord Setup Guide](Discord-Setup-Guide)** and have your **Bot Token**, **Server ID**, and **Admin Role ID** ready.
*   You have a Google Account to use Google Colab.

### Step 1: Open and Copy the Colab Notebook

1.  Click the link below to open the official launcher notebook for this bot.

    **➡️ [Click Here to Open the Google Colab Launcher](https://your-link-to-the-colab-notebook.com)**

2.  Because you cannot save changes to the original notebook, you must create your own copy. Go to **"File" -> "Save a copy in Drive"**. This will open a new tab with your personal copy of the notebook. You can close the original tab.

*Screenshot placeholder showing the "Save a copy in Drive" menu item.*
`![Save a Copy](https://your-image-host.com/colab_save_copy.png)`

### Step 2: Fill Out the Form and Run

Your new notebook copy contains a single code cell with a user-friendly form at the top.

1.  **Enter Your Secrets**: In the form fields, carefully paste your `BOT_TOKEN`, `GUILD_ID`, and `ADMIN_ROLE_ID`.
2.  **Verify GitHub URL**: The `GIT_REPO_URL` should already be filled out correctly. There is no need to change it.
3.  **Configure Cogs (Optional)**: Use the checkboxes to enable or disable any command categories you wish. By default, all are enabled.
4.  **Run the Cell**: Click the play button (▶️) on the left of the cell to start the bot.

*Screenshot placeholder showing the form in the Colab cell with fields to be filled.*
`![Colab Form](https://your-image-host.com/colab_form.png)`

### What Happens Next?

The script will automatically perform all the necessary setup steps:
1.  A loading animation will appear.
2.  It will clone the latest version of the bot from GitHub.
3.  It will install all required dependencies.
4.  It will securely create the `.env` file using the credentials you provided in the form.
5.  Finally, it will start the bot.

The bot's console output will appear below the cell, and you will see a confirmation message when it is online and ready.

⚠️ **Remember**: The bot will only stay online as long as the Colab notebook is running. You must keep the browser tab open.