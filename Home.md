# Welcome to the Anonymous Moderator Bot Wiki!

Welcome to the official documentation for the Anonymous Discord Moderator Bot. This wiki provides all the information you need to set up, run, and understand this powerful moderation tool.

This bot is designed from the ground up for moderation teams who want to maintain a unified, official, and anonymous presence in their server. All public-facing actions—from warnings and kicks to announcements—are presented cleanly, without tying them to an individual moderator. This fosters an environment where moderation is perceived as a consistent action of the server itself.

***
*Screenshot placeholder for a general showcase image of the bot in action.*
`![Bot Showcase](https://your-image-host.com/showcase.png)`
***

### ✨ Core Features

*   **Anonymous Moderation**: All moderation commands (`/kick`, `/ban`, etc.) post clean, anonymous embeds, presenting a unified front from the moderation team.
*   **Internal Accountability**: Every action is logged in a private file with the responsible moderator's ID and a timestamp, ensuring a complete audit trail.
*   **Persistent Warning System**: A full-featured warning system using a local SQLite database with commands to warn, view private history, show public history, and clear records.
*   **Flexible Messaging**: Powerful `/announce` and `/say` commands for creating custom, anonymous embeds with title, description, and color support.
*   **Dynamic Help System**: An interactive, MEE6-style `/help` menu with a dropdown to browse commands by category.
*   **Interactive FAQ**: A self-updating `/info` command with autocomplete that pulls Q&A from an easy-to-edit `faq.json` file.
*   **Highly Configurable**: Easily enable or disable entire command categories (`Moderation`, `Help`, etc.) by editing the `.env` file.

### 🚀 Getting Started: The Setup Process

To get the bot up and running, please follow these steps in order.

#### Step 1: Discord Application Setup

Before you touch any code, you must first create the bot on Discord's Developer Portal. This process will give you the essential **Bot Token** and **IDs** that you will need to configure the project later.

*   **[➡️ Proceed to the Discord Setup Guide](Discord-Setup)**

#### Step 2: Get the Code by Cloning the Repository

Once you have completed the Discord setup and have your Bot Token and IDs ready, you can get the code for the bot.

##### Prerequisites
*   You must have Git installed on your system. You can download it from [git-scm.com](httpss://git-scm.com/).
*   You need Python 3.8 or newer. You can download it from [python.org](httpss://www.python.org/).

##### Cloning Instructions
Open your terminal or command prompt and run the following command to download the project files. **Remember to replace `your-username/your-repository-name` with the actual path from your repository.**

```sh
git clone https://github.com/your-username/your-repository-name.git
```

This will create a new folder on your computer with the same name as the repository. Navigate into this new folder to proceed:

```sh
cd your-repository-name
```

#### Step 3: Deployment

Now that you have the bot configured on Discord and have the code on your machine, you need to decide how you want to run it. Please choose one of the following hosting guides:

*   **[➡️ Running the Bot Locally](Running-the-Bot-Locally)** (Recommended for development and 24/7 self-hosting)
*   **[➡️ Running the Bot on Google Colab](Running-the-Bot-on-Google-Colab)** (Easy for testing and short-term use)
*   **[➡️ Running the Bot on Google Colab](Customizing-the-FAQ-(-info-Command))** (How to add, edit, or remove questions and answers for both local and Google Colab setups)


#### Step 4: Customizing the Bot's Knowledge

One of the most powerful features of this bot is the `/info` command. You can easily add your own questions and answers to make the bot a true information hub for your community. To learn how, see the guide below:

*   **[➡️ Customizing the FAQ (/info Command)](Customizing-the-FAQ-(-info-Command))**