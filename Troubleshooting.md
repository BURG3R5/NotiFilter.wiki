## Stuck on "Waiting for OS to initialize notification listener service"

NotiFilter requires a `NotificationListenerService` which needs to be initialized by the operating system. It asks for the relevant permissions on the onboarding screens. However, some OEMs (manufacturers/brands) have additional restrictions on permissions. If the app is stuck on the home screen with the above message, try the following:

### For Xiaomi/Redmi/POCO devices

1. Open the Settings app, search for "Device & app notifications", and turn on NotiFilter. If it's already on, turn it off and then on again.
2. Go to Accesibility settings > Downloaded apps and enable NotiFilter.
3. Go to the Security app > Settings > Boost speed > Locked apps and lock NotiFilter.
4. Go to the Settings app > Apps > Background autostart and turn on NotiFilter.
5. Restart NotiFilter.

These steps are apparently necessary to ensure that NotiFilter works in the background and never loses access to device notifications.

> [!NOTE]
> These steps are paraphrased from user reports [1](https://github.com/BURG3R5/NotiFilter/issues/108#issue-4770556648) and [2](https://github.com/BURG3R5/NotiFilter/issues/124#issue-5416467618). This solution has not been tested by the developer.