# Summary
## WSU 4110 Organyze Bullet Bug Management
* _Email Verification Not Sending_ - When creating an account for Organyze Bullet it should automatically send an verification email. But occasionally not send the email.
> **PATCH**: When attempting to login it will send an email verification for insurance.
* _Heroku unable to be deployed_ - Heroku would give a white page of "Not Found". 
> **PATCH**: James added back the bin/main.dart file that was deleted by another teammate. 
* _Account login returning NULL_ - When trying to login it would not send back debugging messages and will not login the user.
> **PATCH**: Debugged by Ibrahim and Jordan that the try and catch block was being used incorrectly.
* _Not able to tag multiple users_ - Discord bot function would only read the first member entered and ignore the rest
> **PATCH**: Debugged by Owace and new function was added to include all members in the function call
* _Adding Discord users to entries is broken_ - Discord bot function would fail to catch all members when the assigned flag was called
> **PATCH**: Bug was realized by James, fixed using a lambda function
* _No entries being listed in the view-entries page_ - The publisher implementation wasn't returning a valid snapshot for Streambuilder to use Lists
> **PATCH**: Bug was fixed by Ibrahim and Nicholas, The publisher was not used and now uses Map and json to list data

| Link of Bug Fix and Title of Issue     | Status |
| ------------- | ------------- | 
| [Email Verification Not Sending](https://github.com/WSU-4110/Organyze-Bullet/issues/39)  | Fixed/Closed  |
| [Heroku unable to be deployed](https://github.com/WSU-4110/Organyze-Bullet/issues/38)  | Fixed/Closed  |
| [Account login returning NULL](https://github.com/WSU-4110/Organyze-Bullet/issues/40) | Fixed/Closed |
| [Not able to tag multiple users](https://github.com/WSU-4110/Organyze-Bullet/issues/41) | Fixed/Closed |
| [Adding Discord users to entries is broken](https://github.com/WSU-4110/Organyze-Bullet/issues/42) | Fixed/Closed |
| [No entries being listed in the view-entries page](https://github.com/WSU-4110/Organyze-Bullet/issues/43) | Fixed/Closed |
| [calculate time difference was not functional](https://github.com/WSU-4110/Organyze-Bullet/issues/44) | Fixed/Closed |