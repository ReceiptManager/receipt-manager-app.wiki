### Build guide for developers
First, import the project in **Android Studio**. After, you have to install the android-studio flutter plugins and add the flutter library path.

Now, you can build the flutter application using the android studio app.

**1.** Import project in android studio (and install the flutter plugin)

**2.** Edit `android/app/build.gradle` and change
```
 buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
```
To:
```
 buildTypes {
        release {
            signingConfig signingConfigs.debug
        }
    }
```
**3.** Go to Build/Flutter/Build APK

**4.** Install the application

### Note
I do not upload my signing keys since this would allow everyone to sign this application with my identity. If you want to compile a signed application, create your own signing keys or download the release _apk_.