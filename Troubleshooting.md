## Stuck on "Waiting for OS to initialize notification listener service…"

NotiFilter requires a `NotificationListenerService` which needs to be initialized by the operating system. It asks for the relevant permissions on the onboarding screens. However, some OEMs (manufacturers/brands) have additional restrictions on permissions. If the app is stuck on the home screen with the above message, try the following:

### For Xiaomi/Redmi/POCO devices

1. Open the Settings app, search for "Device & app notifications", and turn on NotiFilter. If it's already on, turn it off and then on again.
2. Go to Accesibility settings > Downloaded apps and enable NotiFilter.
3. Go to the Security app > Settings > Boost speed > Locked apps and lock NotiFilter.

These steps are apparently necessary to ensure that NotiFilter works in the background and never loses access to device notifications.

> [!NOTE]
> These steps are paraphrased from a [report](https://github.com/BURG3R5/NotiFilter/issues/108#issue-4770556648) by user CplShephard. This solution has not been tested by the developer.