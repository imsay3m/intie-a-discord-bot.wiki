# Welcome to the Running the Bot on Google Colab Setup Page

Using Google Colab is a fast and easy way to test the bot or run it for short periods. This guide uses a powerful method that clones the latest code from GitHub while storing your persistent data (database and logs) on your Google Drive.

⚠️ **Important Limitation**: Colab notebooks are not designed for 24/7 hosting. They will automatically disconnect after a few hours of inactivity or if you close the browser tab. For permanent hosting, please see the **[Running the Bot Locally](Running-the-Bot-Locally)** guide.

### Prerequisites

*   You have followed the **[Discord Setup Guide](Discord-Setup-Guide)** and have your **Bot Token**, **Server ID**, and **Admin Role ID** ready.
*   You have a Google Account to use Google Colab and Google Drive.

### Step 1: Open and Copy the Colab Notebook

1.  Click the link below to open the official launcher notebook for this bot.

    **➡️ [Click Here to Open the Google Colab Launcher](https://your-link-to-the-colab-notebook.com)**
    *(Replace this with the actual shareable link to your notebook)*

2.  You must create your own copy to save your changes. Go to **"File" -> "Save a copy in Drive"**. This will open a new tab with your personal copy of the notebook that you can now use.

*Screenshot placeholder showing the "Save a copy in Drive" menu item.*
`![Save a Copy](https://your-image-host.com/colab_save_copy.png)`

### Step 2: Fill Out the Form and Run

Your new notebook copy contains a single code cell with a user-friendly form at the top.

1.  **Enter Your Secrets**: In the form fields, carefully paste your `BOT_TOKEN`, `GUILD_ID`, and `ADMIN_ROLE_ID`.
2.  **Verify GitHub URL**: The `GIT_REPO_URL` should already be filled out correctly. There is no need to change it.
3.  **Configure Cogs (Optional)**: Use the checkboxes to enable or disable any command categories you wish.
4.  **Run the cell**: Click the play button (▶️) on the left of the cell.

*Screenshot placeholder showing the form in the Colab cell with fields to be filled.*
`![Colab Form](https://your-image-host.com/colab_form.png)`

### Step 3: Authorize Google Drive Access

The first time you run the cell, it will need to connect to your Google Drive to store the database and log files.

1.  A new pop-up window from Google will appear.
2.  Choose the Google account you want to use.
3.  Review the permissions. The notebook will ask for permission to **"see, edit, create, and delete all of your Google Drive files"**. This permission is necessary for it to create the `discord_bot_data` folder and manage the bot's database and log files inside it.
4.  Click **"Allow"** to grant access.

The pop-up window will close, and the script in your Colab notebook will continue automatically. You only need to do this once per notebook session.

*Screenshot placeholder showing the Google Drive authorization pop-up window.*
`![Google Drive Auth](https://your-image-host.com/colab_auth.png)`

### What Happens Next?

The script will perform all the necessary setup steps in order:
1.  Mount your Google Drive.
2.  Clone the latest version of the bot from GitHub.
3.  Install all required Python libraries.
4.  Create a special `discord_bot_data` folder in your Google Drive (if it doesn't already exist).
5.  **Link the bot's `logs` and `database` files to this persistent folder.**
6.  Securely create the `.env` file using the credentials you provided in the form.
7.  Finally, it will start the bot.

The bot's console output will appear below the cell.

### How Data Persistence Works

By running this notebook, a new folder named **`discord_bot_data`** will be created at the root of your Google Drive.

Inside this folder, you will find:
*   `moderation.db` (your warnings database)
*   `logs/` (your moderation logs folder)

Because these files are stored on your Google Drive, **your data will be safe and will be automatically reloaded** every time you run the notebook. You can stop the session and come back later, and your warning history will still be there.