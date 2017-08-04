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
Synchronization is a means to copy accounts between multiple Android devices and the passvault [[desktop application|https://github.com/ErikDeveloperNot/Passvault]]. When synchronization happens any accounts that have been added/deleted/modified since the last sync are copied up to the server, and any new changes on the server side are pulled down to the device. This will update the device with any other changes made on other devices. Synchronization is a manual process started from the main menu under the 'sync accounts' option. Each time an account is created or modified a timestamp field is updated with the current timestamp from the device it is running on. If two devices update the same account and each synchronize their changes with the server, when each device pulls down the other devices update it will compare the timestamp of when it made a change to the account with the timestamp of the other devices update. The update with the latest timestamp will become the current version and other version will be deleted. Password are stored and synced in encrypted form based of the encryption key created from the password entered at app startup. This secures the password content.  
  
Note the same password for passvault needs to be used on each device that syncs accounts between each other, see [[known issues|Known Issues]].  
  
There are two options for setting up synchronization from settings.  
* free service
* personal service  
  
**Personal Service** requires the setup of your own [[Couchbase Sync Gateway|https://developer.couchbase.com/documentation/mobile/current/guides/sync-gateway/index.html]]. Instructions for settings this up are beyond the scope of this document and the latest instructions from the Couchbase site should be used.  
  
Once a personal Sync Gateway is setup, click on the 'personal sync server' options tab in the Sync Gateway options menu. This allows to enter the needed connection information configured on the Sync Gateway.
  
**Free Service** requires setting up an account which is done from the Settings menu.  
1. click on the 'Sync Gateway Options' from the settings menu
2. verify the 'free sync service' tab is selected.
3. enter your an email address and password. _This password should be different then the one used when logging into the Passvault application._
4. if this is a new account click 'create'. Assuming no account with the same password exists and account will be created on the free service and Passvault will be configured to use it. If an account has already be configured from another device and the goal is to sync those accounts down to this device, then click 'configure' after entering the email/password of the existing free service account. This will configure this device to use that same account. Assuming the correct email/password for an existing account were entered when the device syncs it should pull down all the accounts that have already been synced up from the other device(s).  
  
Once an account is configured on the device the options on the 'free sync service' tab will change from create/configure to delete/remove. These options are used to remove the free service account from the device. The difference between the two is remove will simply remove the configuration from the device, but the free service account will remain on the server so other devices can continue to use it. If delete is clicked instead this will not only remove the configuration from the local device but will also delete the free service account on the server.  
  
Note, neither delete nor remove will actually delete accounts on the local device.  
  
What the free service is not. The free service is not a long term storage of your accounts. In fact accounts maybe deleted at any time and there is no guarantee of when the free service will be up as it runs on a free limited tier of a cloud provider.

