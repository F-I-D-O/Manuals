# Notepad++

## Configuration
Usually, it is a good idea to configure autosave. This functionality is available in a plugin called Autosave.


## Converting line endings
Notepad++ can be used to convert line endings in a file or folder. If the whole folder is selected, do not forget to exclude binary files and `.git`.  To do that, add the following `Filter`:

```text
*.* !/.git !*.png !*.jpg !*.pdf !*.gz !*.xdv !*.xlsx !*.gif !*.eps !*.ttf !*.aab !*.mp3 !*.ico !*.eps !*.shp !*.shx !\.venv
```


# WinSCP
WinSCP is a graphical tool for file manipulation. Ii can be used both for local and remote files, and it supports various protocols (FTP, SFTP, SCP, WebDAV, etc.).

## Adding a new connection
There is a simple `New Site` button on the left, which opens a straightforward dialog. The only complicated thing can be the SSH key. To add it, click on the `Advanced` button and go to the `SSH` -> `Authentication` tab. There, we can select the private key file.


## Configuration
By default, WinSCP does not show the hidden files. this may be confusing, as some of the files are only hidden on the server side (e.g., `.htaccess`). To show hidden files, go to `Options` -> `Preferences` -> `Panels` -> `Show Hidden Files`, or press `Ctrl` + `Alt` + `H`.


## Bookmarks
To add bookmarks, go to `Local`/`Remote` -> `Add Path to Bookmarks` or press `Ctrl` + `B`.

To open a bookmark, go to `Local`/`Remote` -> `Go To` -> `Open Drirectory/bookmark` or press `Ctrl` + `O`.


# OwnCloud Troubleshooting
If there is a problem, go to `Settings -> Advanced -> Log Settings` and enable the logging. 









# Sugarsync
Quick orientation in the desktop app:

- for file changes, check left menu -> `Activity`
- for deleted files, check left menu -> `Deleted Items`

## Solving sync problems

1. check if the file is updated in cloud using web browser
2. if not, check the activity log on the computer with the updated file
3. if the change is not in the log, a simple hack can help: copy the file outside SugarSync folder and back.

### SugarSync does not sync changes
Sometimes, the syncing stops without any error. What to do:

1. check [online](https://app.sugarsync.com/), if the files are there
1. If the files are not there, restart sugarsync:
    1. exit SugarSync
    1. in services, restart the SugarSync service
    1. start SugarSync again


# Google Drive
Google Drive app can do two things:

- back up local files to Google Drive
- sync Google Drive files to a computer

We will only cover the Google Drive syncing part.

The wole application can work with **multiple accounts**. To switch between accounts, click the account icon in the top right corner and select the desired account.

Google drive sync can work in two modes:

- **Stream files** (default): The files are synced to a virtual folder or drive.
    - Files are downloaded on-demand (when opened), unless the file/folder is set to be available offline.
    - Some applications (e.g., LLMs) may have trouble to access the files, eeven when downloaded. Therefore, this mode is not very useful.
- **Mirror files**: The files are synced normally.



## Configuration
The configuration is very confusing as:

- the *basic configuration* is under `Gear Icon` -> `Preferences`. You need to select the account you want to configure prior to opening the preferences.
- the *advanced configuration* is under `Gear Icon` -> `Preferences` `Google Drive` -> `Gear Icon`. All accounts can be configured here.


### Setting up the sync location
The sync location setting depends on the sync mode.

- for **Stream files**, the sync location setting is in the advanced configuration -> `Google Drive streaming location`.
- for **Mirror files**, the sync location can be configured only when setting up this mode. This means that if we want to chang the mirror location, we need to
    1. change the mode to `Stream files` and restart the application
    2. change the mode back to `Mirror files`, set up the new location and restart the application

In both cases, changing the location requires the folder to be empty. Note that the location set in the `Google Drive streaming location` makes the folder occupied, even if the active mode is `Mirror files`.