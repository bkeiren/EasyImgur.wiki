## Using EasyImgur

### Downloading and running

1. [Download EasyImgur](https://github.com/bkeiren/EasyImgur/releases) (zip archive) and extract its contents to a folder.
2. Run **EasyImgur.exe**. The EasyImgur icon appears in your system tray:

   ![EasyImgur icon in the system tray](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/tray_icon.png)

> [!TIP]
> The first time you run EasyImgur, it registers itself to start automatically with Windows. You can turn this off with the **Launch EasyImgur at Windows start** setting.

### Uploading from the tray

Right-click the tray icon to open the EasyImgur menu:

![EasyImgur tray menu](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/tray_icon_context_menu.png)

| Menu option | What it uploads |
|---|---|
| **Upload from file...** | An image file you pick, uploaded anonymously. |
| **Upload from clipboard** | The image or image URL on your clipboard (a screenshot or a copied link, for example), uploaded anonymously. |
| **Upload from file... (to account)** | Same as above, but to your Imgur account. Requires [authorization](#uploading-to-your-imgur-account). |
| **Upload from clipboard (to account)** | Same as above, but to your Imgur account. Requires [authorization](#uploading-to-your-imgur-account). |

### Uploading from File Explorer

You can also upload images, or folders of images, straight from the File Explorer context menu.

> [!NOTE]
> These options only appear after you tick **Enable context menu** in the settings.

**To upload a file**, right-click it and select **Upload to Imgur** or **Upload to Imgur (anonymous)**:

![File context menu](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/file_context_menu.png)

**To upload a folder as an album**, right-click it and select **Upload to Imgur as album** or **Upload to Imgur as album (anonymous)**. All images directly inside the folder are uploaded into a single album. Images in subfolders are **not** included.

![Folder context menu](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/folder_context_menu.png)

## Uploading to your Imgur account

To upload images to your own Imgur account, you first need to authorize EasyImgur to access it.

1. Right-click the EasyImgur tray icon and select **Settings**. In the window that opens, go to the **Account** tab:

   ![Account tab in the settings window](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/settings_account.png)

2. Select **Authorize this app...**. Imgur's authorization page opens in your browser. If you're already logged in, you'll see this:

   ![Imgur authorization page](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/imgur_authorization_page.png)

3. Select **Allow**, then copy the code shown on the next page.

4. Switch back to EasyImgur, where a popup is now waiting for the code:

   ![Authorization code dialog](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/authorization_pin_dialog.png)

   Paste the code and select **OK**. EasyImgur may appear unresponsive for a moment while it receives authorization from Imgur.

5. A notification confirms that authorization succeeded, and the Account tab now shows **Status: Authorized**:

   ![Account tab showing Status: Authorized](https://raw.githubusercontent.com/bkeiren/EasyImgur/master/assets/guide/settings_account_authorized.png)

6. You can now use the **(to account)** upload options in the tray menu.

> [!WARNING]
> **Forget Tokens** in EasyImgur only discards the codes stored on your computer. It does not revoke EasyImgur's access. If you suspect someone has gained access to your tokens, revoke access on Imgur's [app settings page](https://imgur.com/account/settings/apps), where you can manage every app connected to your account.

> [!NOTE]
> EasyImgur periodically refreshes its authorization with Imgur and shows a notification each time it does (or if it fails). You can turn these notifications off with the **Show notification on token refresh** setting.

## Viewing uploaded images

The **History** tab lists everything you've uploaded, along with each image's URL and details. From there you can:

- Open an image's link in your browser.
- Delete an image from Imgur.
- Remove an image from your local history (it stays on Imgur).