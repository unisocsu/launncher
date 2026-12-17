# Launcher – גרסת ביניים של KeyLauncher

גרסת ביניים של הלאנצ'ר למכשירי אנדרואיד עם מקלדת פיזית (חבילה `com.example.keylauncher`), דומה ל-`launchervv` אך בגרסה מוקדמת יותר וללא מסך העכבר הווירטואלי.

## מה יש כאן

- מסך בית עם גריד אפליקציות, תיקיות, וידג'טים וחיפוש אפליקציות.
- מערכת הגדרות מודולרית (`SettingsActivity`, `SettingsManager` ושכבת `*Settings`: תצוגה, מקשים, תיקיות, וידג'טים, גיבוי, אפליקציות).
- שמירה מתמשכת של פריסת השולחן באמצעות `DesktopLayoutManger` ו-`DesktopSerialiser` (בכתיב המקורי של הגרסה הזו).

## בנייה

פרויקט Android/Gradle סטנדרטי – פתחו ב-Android Studio ובנו APK.
