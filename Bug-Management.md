# Summary
## WSU 4110 Organyze Bullet Bug Management
* _Email Verification Not Sending_ - When creating an account for Organyze Bullet it should automatically send an verification email. But occasionally not send the email.
> **PATCH**: When attempting to login it will send an email verification for insurance.
* _Heroku unable to be deployed_ - Heroku would give a white page of "Not Found". 
> **PATCH**: James added back the bin/main.dart file that was deleted by another teammate. 
* _Account login returning NULL_ - When trying to login it would not send back debugging messages and will not login the user.
> **PATCH**: Debugged by Ibrahim and Jordan that the try and catch block was being used incorrectly.

| Link of Bug Fix and Title of Issue     | Status |
| ------------- | ------------- | 
| [Email Verification Not Sending](https://github.com/WSU-4110/Organyze-Bullet/issues/39)  | Fixed/Closed  |
| [Heroku unable to be deployed](https://github.com/WSU-4110/Organyze-Bullet/issues/38)  | Fixed/Closed  |
| [Account login returning NULL](https://github.com/WSU-4110/Organyze-Bullet/issues/40) | Fixed/Closed |
| [Not able to tag multiple users](https://github.com/WSU-4110/Organyze-Bullet/issues/41) | Fixed/Closed |