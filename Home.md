## Planned Future Features
* Optional ability to remember credentials.
* Expose more of the internal controls for use outside of the common dialogs.
* Create other controls such as folder tree or folder combo box.

## Version History
### v1.5.0 (25-October-2016)
* Upgraded to Dropbox API v3.6.

### v1.4.0 (7-June-2016)
* Search box to scan current and child folders. Additional Path column in detail view. 
* File transfer progress with estimated time remaining.
* Improved behavior when cancelling a file transfer.
* Performance improvement for filter matching.
* Dropbox account details on toolbar.

### v1.3.0 (25-April-2016)
* Filter combo box for limiting file list to a specific file type.
* Back button is now a split button to jump back several levels in one action.
* Fixed bug with file name when uploading a file.

### v1.2.0 (1-April-2016)
* Ability to retrieve share URL in Open Dialog instead of downloading the actual file.
* Create folder button in Save Dialog.
* New property allowing a choice of always overwriting, always generating a new unique name, or prompting for user confirmation if the file already exists in the File Save dialog.
* Improved toolbar to look more like the modern Windows alternatives.

### v1.1.1 (24-Mar-2016)
* Improved error handling if the connection drops. 
* Asynchronous issues with repeat clicks on toolbar buttons. 
* Windows scaling layout issues for high DPI screens. 
* High quality hand cursor from operating system instead of the .NET version. 
* The main FileBrowser control has been made public and can therefore be used directly in your own UI.

### v1.1.0 (21-Mar-2016)
* First stable version

### v1.0.0 (11-Mar-2016)
* First public release