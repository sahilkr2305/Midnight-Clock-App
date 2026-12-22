MIDNIGHT CLOCK - GRADLE COMPATIBILITY FIX

The project uses Android Gradle Plugin 8.7.3 and Kotlin 2.0.21.
Use Gradle 8.9 (NOT Gradle 9.6.0) for this project.

In Android Studio:
1. File > Settings > Build, Execution, Deployment > Build Tools > Gradle.
2. Under Gradle distribution, choose the option to use a local Gradle installation / specified Gradle location.
3. Download and extract https://services.gradle.org/distributions/gradle-8.9-bin.zip
4. Set the Gradle home/location to the extracted gradle-8.9 folder (the folder containing bin and lib).
5. Apply and OK, then File > Sync Project with Gradle Files.
6. Build > Build Bundle(s) / APK(s) > Build APK(s).

Do not change the Android Gradle Plugin to 9.x for this project.
