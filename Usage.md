# Usage
---
[Encryption Key](#encryption-key)  
[Accounts](#accounts)  
[Settings](#settings)
[Password Generator](#password-generator)  
[Synchronization](#synchronization)  


### Encryption Key  
A password is prompted at startup. This password is used to generate an encryption key used for encrypting passwords stored on the device and when synchronized to other devices. The same password should be entered at each startup and used on all devices that will share the same accounts. See [[known issues|Known Issues]] when trying to sync accounts that used a different password/key then the device being synced to.  

### Accounts  
Accounts consists of an account name, username, and password. Once the account is created the username and password can be edited, the account name can't be. The previous password is also saved along with the current password and both can be retrieved and copied to the devices clipboard.  

### Settings  
The settings screen allows custom configuration of the Passvault application. The settings are as follows:  
* General Options
  * Clipboard entries to delete. Depending on your Android device the clipboard might hold a number of copied items. If you want to make sure all the items are removed when the clear clipboard button is pressed you can specify the number of items to overwrite.
* Password Generator Options
  * Override generator options. Allows to use non default generator constraints. When overriding generator options the current defaults are set and allows specific customization by specifying allowing lowercase/uppercase letters, digits, special characters, and password length.
* Database Options
  * Purge Account History. When accounts are deleted they are still present in the local database. Selecting to purge the account history option will remove deleted accounts from the database the next time the application starts. Note if you synchronize accounts to other devices if an account is deleted, but a synchronization is not done and the application is restarted, the deletion will not be synced to the other devices and the account will remain.
  * Number of revisions to keep. This specifies the number of previous versions of an account to keep each time the account is updated. Only the current version of the account is visible from the application and this is option can be left at its defaults for most situations.
* Sync Gateway Options
  * There are two ways to synchronize accounts to other devices or a desktop version, either through a free synchronization service that will require an account to be setup, or through your own sync gateway setup. Details of setting up synchronization options care outlined in the [synchronization section](#synchronization).  

### Password Generator  
The default password constraints are to allow all lowercase, uppercase, digits, and special characters ['?', '@', '\_', '$', '&', '!', '-', '*']. Passwords can be the length of 8, 16, 24, 32, and 64 with 32 being the default. When changing the default constraints from the settings menu these settings will be used as the default for all new accounts created, and updating passwords on existing accounts. From the 'Add account' and 'Update account' screen there is also an option to override the current default constraints for that one particular account only.  
  
Note the way passwords are generated is to use at least one instance of each configured constraint. So if the defaults are kept and password of length 32 will be created and will contain at least 1 lowercase, 1 uppercase, 1 digit, and 1 special character.


### Synchronization  


