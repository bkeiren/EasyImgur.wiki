Like most software, EasyImgur records information that helps diagnose problems in a **log file**. You can open this file at any time, and it can help you or the EasyImgur developers track down the cause of an issue.

## Finding the log file

1. In the system tray, either **double-click** the EasyImgur icon, or **right-click** it and select **Settings...**:

   ![EasyImgur tray menu](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/tray_icon_context_menu.png)

2. Go to the **Log** tab:

   ![Log tab in the settings window](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/settings_log.png)

From the Log tab you can:

| Option | What it does |
|---|---|
| **View the log file** | Opens the log in a text editor. If Windows asks which program to use for `.log` files, Notepad or any other text editor will do. |
| **Open the log file's folder** | Opens the folder that contains the log file, `easyimgur.log`. |

## Sharing the log file

To share the log with someone, such as when reporting a bug, send them the `easyimgur.log` file from the log folder. See [Finding the log file](#finding-the-log-file) for how to open that folder.

> [!WARNING]
> **The log file may contain information you don't want to share with just anyone**, including:
> - Links, titles and descriptions of images you've uploaded with EasyImgur
> - Some of the information needed to delete those images from Imgur
> - Details about your system, such as your Windows version and language
>
> EasyImgur never shares the log file automatically. **You're in control of it: only share it with someone you trust.**