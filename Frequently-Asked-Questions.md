# Frequently Asked Questions

## Does NotiFilter require root access?

No, NotiFilter does not require root access to function.

## What permissions does NotiFilter need and why?

NotiFilter requires the following permissions:

- [BIND_NOTIFICATION_LISTENER_SERVICE](https://developer.android.com/reference/android/Manifest.permission#BIND_NOTIFICATION_LISTENER_SERVICE) - to listen and react to notifications
- [QUERY_ALL_PACKAGES](https://developer.android.com/reference/android/Manifest.permission#QUERY_ALL_PACKAGES) - to search through installed apps while adding filters

Additionally, the following optional permissions are requested for enhanced functionality:

- [REQUEST_IGNORE_BATTERY_OPTIMIZATIONS](https://developer.android.com/reference/android/Manifest.permission#REQUEST_IGNORE_BATTERY_OPTIMIZATIONS) - to prevent app from being killed in the background

## Isn't there notification management already built into Android? Why use NotiFilter?

Yes, Android does have some built-in notification management options. However...

1. Many apps do not correctly categorize their notifications, often sending ads through the same category as important security alerts.
2. Notifications from the system or about on-going events are exempt from Android's built-in notification management.
3. There is no ability to silence notifications based on keywords or specific content.

Hence, NotiFilter!

## What are some use-cases for NotiFilter?

Personally, I use NotiFilter to get rid of the following notifications:

1. "Upcoming alarm" notifications from the Clock app.
2. Daily notifications from the OEM that say "Software updates available".
3. System notifications like "Charging", "Tubular is displaying over other apps", "PingOff can view and control your screen".
4. Promotional notifications from e-commerce apps that don't allow disabling them directly.
