# Architecture

### Key decisions

* Notifiers are stored locally on the device
* [FireBase](https://www.firebase.com/) service is used for exchanging messages 
* [SharedPreferences](https://developer.android.com/intl/ru/reference/android/content/SharedPreferences.html) is used for storing settings 
* [Prove](https://getprove.com) is used for phone number verification through SMS

### Registration

Phone number is used as a login, an unique identity of the phone (like mac address for example) is used as a password. At the first start we try to get phone number through [TelephonyManager](https://developer.android.com/intl/ru/reference/android/telephony/TelephonyManager.html) and if it sucks we ask user to enter the number. Then we try to login using these credentials and there are following cases:

1. We don't have such account - we create it without any checks
2. We have such account and password is correct (this means that we started an app on the same device), everything is fine
3. We have such account and password is incorrect (this means that we started an app on another device with the same SIM card), we send an SMS with a confirmation that this phone number belongs to the user and listen to incoming SMS. If it arrives, we change password of the account to the new one

Notice that in 3rd case we don't ask user to do anything, just to wait for some time. 
 


