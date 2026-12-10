# Lessons Widget — Android

Android Studio project for a home-screen timetable widget.

## Included
- Timetable transcribed from the supplied image (Monday–Friday, 8 periods).
- Bell schedule: 08:15–08:55, 09:05–09:45, 09:55–10:35, 10:45–11:25, 12:00–12:40, 12:50–13:30, 13:40–14:20, 14:30–15:10.
- Dark/light theme and 9 accent colors.
- Current lesson / break / lunch / next lesson display.
- Progress ring and lesson list.

## Build
1. Open this folder in Android Studio (Giraffe or newer).
2. Let Gradle sync and install the Android SDK Platform 35 if prompted.
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Install the generated APK.
5. Long-press the home screen → Widgets → Lessons Widget.

## Notes
Android launchers decide the final widget dimensions. The widget is resizable. Android may throttle periodic widget refreshes; this project uses the platform's 30-minute widget update interval and also refreshes on date/time/time-zone changes. For a live minute-by-minute countdown, a future version can add a user-controlled update service.
