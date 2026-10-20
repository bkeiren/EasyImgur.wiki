EasyImgur supports a number of command-line parameters which can be used to control EI. Switches are position-independent.

### Parameters

| Parameter | Description |
|---|---|
| `/portable` | Runs EI in portable mode, which saves history, logs, and settings to the local folder (the one where the executable resides) instead of other locations on your computer. Useful if you want to take EasyImgur with you on a USB drive and keep all of your history and account information! |
| `/anonymous` | Uploads any files and folders specified in the same command anonymously instead of to your Imgur account. |
| `/exit` | Causes EasyImgur to exit after the command is processed. |
| `/noinfo`, `/q` | Suppresses informational tooltip notifications. Error messages are still displayed. Only applies to files specified in the same command; if EasyImgur continues running, notifications will be re-enabled. |
| `/noerr`, `/qq` | Behaves like `/q`, but suppresses *all* notifications, including errors. Takes priority over `/q`. |
| `<file name>` | A file to upload to Imgur. Combine with `/anonymous` to upload anonymously. |
| `<folder>` | A folder to upload to Imgur. Image files in the folder are uploaded as an album. Combine with `/anonymous` to upload anonymously. |

### Examples

| Command | Result |
|---|---|
| `EasyImgur.exe /anonymous MyImage.jpg MyOtherImage.jpg` | Uploads MyImage.jpg and MyOtherImage.jpg anonymously to Imgur. |
| `EasyImgur.exe MyImage.jpg` | Uploads MyImage.jpg to your Imgur account. |
| `EasyImgur.exe "C:\MyFolder\"` | Uploads the image files in `C:\MyFolder\` to your Imgur account as an album. |
| `EasyImgur.exe MyImage.jpg C:\MyFolder /qq /exit` | Uploads MyImage.jpg to your Imgur account, and the images in `C:\MyFolder` as an album (also to your account). No notifications are displayed and EasyImgur exits afterward. |
| `EasyImgur.exe /exit` | Exits any running instances of EasyImgur. If this command also starts EasyImgur, it performs the usual startup maintenance (such as updating the registry) before exiting. |

### Notes

- Certain settings are disabled in portable mode, most notably context menu integration and running at startup.
- If EasyImgur is passed `/exit`, the clipboard will contain the URL of the last thing uploaded, but *only* if the setting to automatically copy URLs to the clipboard is enabled.
- In general, command-line uploads follow the application settings regardless of the combination of command-line parameters.