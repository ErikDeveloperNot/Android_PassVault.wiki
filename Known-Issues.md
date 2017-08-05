# Known Issues
---
[Different Encryption Keys](#different-encryption-keys)  
[Current/Previous Passwords](#current-previous-passwords)

### Different Encryption Keys  
Because accounts can be synced between devices it is possible that two devices use different Passvault passwords. The password used for the application is used to generate an encryption key which is used to encrypt passwords. If two devices use the same free service sync account to sync their passwords, but each device used a different password this will cause Passvault to fail at the login screen. Whether this can be worked around depends on the exact situation. If two devices plan to sync accounts they should use the same Passvault application password.

### Current Previous Passwords
Each account keeps track of the latest two passwords for that account. Every time a password is updated for an account the prior password is saved as the previous password. In situations where more then one device syncs the same accounts, the latest version of the account is based on the timestamp of the last account update. This can lead to a situation where the previous password for an account is not correct. For example, device1 and device2 sync accounts. They have an account named Github.  
1. device1 updates the password for Github.
2. device2 then updates the password for Github as well, but before syncing the changes from device1.
3. device1 again updates the password for Github, making its current previous password the password from step 1.
4. device1 and device2 sync using the free service. 
  
At this point the current Github account on each device will be the update from device1 at step 3 as should be. The previous password however will be set to the previous password from device1 (step 1) and not from device2 (step 2). This is because currently there is no merge done on account documents and all the attributes of the winning version of the account will become the current. This will be changed in a later release.