EasyImgur supports a number of different command-line parameters which can be used to control EI.

- `/portable`: This option runs EI in portable mode, which will save history, logs, and settings to the local folder (the one where the executable resides) instead of other locations on your computer. This can be useful if you want to take EasyImgur with you on a USB drive and keep all of our history and account information!
- `/anonymous`: This option can control how to upload files from the command line. When used in conjunction with file and folder names it controls how these are uploaded.
- `<file name>`: This option dictates a file to upload to Imgur. When used in conjunction with `/anonymous' the file is uploaded anonymously instead of to an Imgur account.
- `<folder>`: This option dictates a folder to upload to Imgur. Image files in the folder will be uploaded as an album. When used in conjuction with `/anonymous' the folder is uploaded anonymously instead of to an Imgur account.

Some example command lines are as follows:

- `EasyImgur.exe /anonymous MyImage.jpg MyOtherImage.jpg`: Uploads MyImage.jpg and MyOtherImage.jpg anonymously to Imgur.
- `EasyImgur.exe MyImage.jpg`: Uploads MyImage.jpg to your Imgur account.
- `EasyImgur.exe "C:\MyFolder\"`: Uploads the image files in C:\MyFolder\ to your Imgur account as an album.
