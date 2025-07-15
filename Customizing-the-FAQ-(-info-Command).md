# Customizing the FAQ (/info Command)

One of the most powerful features of this bot is the `/info` command, which provides instant answers to frequently asked questions. This system is designed to be easily updated by editing a simple data file, without needing to change any Python code.

This guide explains how to add, edit, or remove questions and answers for both local and Google Colab setups.

### The `faq.json` File Structure

The bot loads its knowledge from a file named `faq.json`. This file is a simple list of question-and-answer pairs. The basic structure for a single entry is:

```json
{
    "question": "Your Question Here?",
    "answer": "Your detailed answer here."
}
```

You can add as many of these blocks as you need, separated by commas.

---

### Method 1: Editing Locally (Recommended for Permanent Changes)

If you are running the bot from your own computer or server, you should edit the `faq.json` file directly. This is the best way to make permanent changes that can be saved to your GitHub repository.

1.  **Locate the File**: In your project's root directory, find and open the `faq.json` file in a text editor (like VS Code, Notepad++, etc.).

2.  **Edit the Content**:
    *   **To change an entry**, simply modify the text in the `"question"` or `"answer"` fields.
    *   **To add a new entry**, copy an entire `{"question": ..., "answer": ...}` block, add a comma after the preceding entry, and paste the new block.
    *   **To remove an entry**, delete the entire block, including the curly braces `{}` and the trailing comma if there is one.

3.  **Using Multi-line Answers**: For longer, more detailed answers, you can use standard newline characters (`\n`). However, the most readable way to write multi-line answers in the JSON file is not directly supported. For multi-line content, it's recommended to use `\n` to signify a line break.

    **Example:**
    ```json
    {
        "question": "What are the server rules?",
        "answer": "Rule 1: Be respectful.\nRule 2: No spamming.\nRule 3: Follow Discord's Terms of Service."
    }
    ```

4.  **Save and Restart**: Save the `faq.json` file and restart your bot (`python main.py`). The `/info` command will automatically load your new questions and answers.

---

### Method 2: Editing on Google Colab (Easy & Temporary Customization)

The Google Colab notebook is designed for easy customization without needing to edit the repository files directly.

1.  **Open the Colab Notebook**: Open your copy of the bot launcher notebook.
2.  **Navigate to the First Cell**: Find the cell titled **"✍️ Step 1 (Optional): Override FAQs"**.
3.  **Edit the Python List**: Inside this cell, you will see a Python list variable named `faq_data`. This is where you make your changes. The structure is almost identical to the JSON file.

    *   **To add an entry**, copy a `{"question": ..., "answer": ...},` block and paste it within the list.
    *   **To edit an entry**, simply change the text within the quotes.

4.  **Using Multi-line Answers with Triple Quotes**: The Colab method makes multi-line answers incredibly easy. You can wrap your answer text in triple quotes (`"""`) to write it out exactly as you want it to appear, with natural line breaks.

    **Example:**
    ```python
    # Inside the faq_data list in Colab
    {
        "question": "What are the server rules?",
        "answer": """Rule 1: Be respectful.
    Rule 2: No spamming.
    Rule 3: Follow Discord's Terms of Service."""
    }
    ```

5.  **Run the Cell**: After you have finished editing the `faq_data` list, **you must run this cell**. You will see a confirmation message: `✅ Successfully configured X FAQ entries.`

6.  **Proceed as Normal**: Continue to the other cells to configure your secrets and launch the bot. When the bot starts, it will use the custom FAQ data you just defined instead of the default version from GitHub.

**Note**: Changes made in the Colab notebook are temporary for that session. If you want to make them permanent, it's best to edit the `faq.json` file in your GitHub repository.