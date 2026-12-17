---
layout: page
title: Release Notes
hide:
  #- navigation
  #- toc
---

Updated on 10/08/2025

## What's in the Release Notes?

Workspace ONE SDK for Android Release Notes describe the new features and enhancements in each release. This page contains a summary of the new capabilities, issues that have been resolved, and known issues that have been reported in each release. The Workspace ONE SDK for Android allows you to enhance your enterprise applications with MDM capabilities. You can use Workspace ONE UEM powered by AirWatch features that add a layer of security and business logic to your application.

## Integration

!!! warning "Important Update Starting June 2024"

    Starting June 2024 version 24.06 onwards, Workspace ONE SDK for Android will be distributed via GitHub Maven repository. 
    
The SDK is accessible from a Maven repository. For integration documentation, please follow the instructions in the [GitHub Maven Repository Integration Note](https://developer.omnissa.com/ws1-sdk-for-android/guides/WorkspaceONE_Android_PublicMavenNote.pdf), and KB article [General Availability of Workspace ONE SDK Android (6000158)](https://kb.omnissa.com/s/article/6000158) to integrate the Workspace ONE SDK Android package into their applications.

Also when adding module dependencies, ensure the group and module names are in lowercase. Example: 
```c
dependencies {
    implementation("com.airwatch.android:airwatchsdk:${airwatchVersion}")
    implementation("com.airwatch.android:awframework:${airwatchVersion}")
    implementation("com.airwatch.android:awnetworklibrary:${airwatchVersion}")
}
```
## Workspace ONE SDK 26.11 for Android

### What's New
- Updated to target Android 17 (API level 37) for enhanced security and reliability.
- Updated OpenSSL to 3.5.9, Netty to 4.2.21 and Kotlin to 2.4.20 for improved security and platform compatibility.
- Improved memory safety, connectivity stability, and vulnerability management to enhance overall application reliability and security.

### Resolved Issues
- Resolved an app startup failure affecting apps targeting API 37 on Android 17 devices. See [KB 6001484](https://ikb.omnissa.com/s/article/6001484) for details.

### Compatibility
- Android 8.0+ (i.e., API 26)
- Workspace ONE UEM Console 2410+
- Android Studio Panda 3 | 2025.3.3 Patch 1 with Android Gradle Plugin (AGP) 9.1.1+
- JDK version 17

## Workspace ONE SDK 26.09 for Android

### What's New
- Added the ability to suppress the native Android "Save Password" prompt and hide keyboard credential autofill suggestions on sensitive entry fields.
- Upgraded native cryptographic libraries to OpenSSL 3.5.8 to incorporate the latest upstream security and vulnerability patches.
- Added official support for Android Gradle Plugin (AGP) 9.2.1 and Gradle 9.6.1, and updated core AndroidX dependencies to their latest stable releases.
- Bug fixes and stability improvements.

### Known Issues
- For apps targeting API 37, there is a known app crash issue. See [KB 6001484](https://ikb.omnissa.com/s/article/6001484) for details.

### Compatibility
- Android 8.0+ (i.e., API 26)
- Workspace ONE UEM Console 2410+
- Android Studio Panda 3 | 2025.3.3 Patch 1 with Android Gradle Plugin (AGP) 9.1.1+
- JDK version 17

## Workspace ONE SDK 26.06.1 for Android

### What's New
- Resolved certificate retrieval via SDKManager's application profile.
- Bug fixes and Stability improvements.

### Known Issues
- For apps targeting API 37, there is a known app crash issue. See [KB 6001484](https://ikb.omnissa.com/s/article/6001484) for details.

### Compatibility
- Android 8.0+ (i.e., API 26)
- Workspace ONE UEM Console 2402+
- Android Studio with the Gradle Android Build System (AGP) 8.9.1+
- JDK version 17

## Workspace ONE SDK 26.06 for Android

### What's New
- Upgraded OpenSSL to 3.5.7 LTS and OpenSSL FIPS to 3.1.2 LTS for enhanced security and compliance.
- Upgraded Android Gradle Plugin (AGP) to 8.13 and Kotlin to 2.3.21.
- Added support for Android API 36 and Edge-to-Edge display experiences.
- Added support for Custom Attributes processing.
- Introduced the SDK Diagnostic Module to simplify troubleshooting and speed up issue resolution.
- Improved log upload reliability for SDK Client Mode applications through multipart log uploads.
- Replaced the legacy QR code scanner with a CameraX-based implementation for improved reliability.

### Known Issues
- For apps targeting API 37, there is a known app crash issue. See [KB 6001484](https://ikb.omnissa.com/s/article/6001484) for details.
- Workspace ONE SDK 26.06 for Android contains a known failure in the certificate retrieval flow. Older SDK versions are not affected; upgrade to 26.06.1 or later to resolve.

### References
- [Edge-to-edge Information](https://developer.android.com/develop/ui/views/layout/edge-to-edge)

### Compatibility
- Android 8.0+ (i.e., API 26)
- Workspace ONE UEM Console 2402+
- Android Studio with the Gradle Android Build System (AGP) 8.9.1+
- JDK version 17

## Workspace ONE SDK 25.07.4 for Android

### What's new
- Integration of OpenSSL 3.4.4 with improved security and enhanced FIPS support.
- Security enhancements.
- Software currency upgrades.
- Bug fixes and Stability improvements.

### References
- [Netty Upgrade Information](https://developer.omnissa.com/ws1-sdk-for-android/guides/WS1AndroidDeveloperGuideNetworking.pdf#page=3)

### Compatibility
- Android 8.0+ (i.e., API 26)
- Workspace ONE UEM Console 2402+
- Android Studio with the Gradle Android Build System (AGP) 8.6.0+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 25.11

## Workspace ONE SDK 25.02.4 for Android

### What's new
- Upgraded to Android Gradle Plugin (AGP) 8.12.1 and Kotlin 2.2.0.
- **Support for Android 16 KB page size.**
- Security enhancements
- Troubleshooting enhancements

### References
- [Android Gradle Plugin 8.12.1 (July 2025)](https://developer.android.com/build/releases/past-releases/agp-8-12-0-release-notes#android-gradle-plugin-8.12.1)
- [What's new in Kotlin 2.2.0 | Kotlin](https://kotlinlang.org/docs/whatsnew22.html#)
- [Support 16 KB page sizes | Compatibility](https://developer.android.com/guide/practices/page-sizes)

### Compatibility
- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2402+
- Android Studio with the Gradle Android Build System (AGP) 8.2.2+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 25.08

## Workspace ONE SDK 25.02.3 for Android

### What's new
- Enhancements in sending logs via email.
- Security enhancements.
- Software currency upgrades.
- Log upload enhancements.

### Compatibility
- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2310+
- Android Studio with the Gradle Android Build System (AGP) 8.2.2+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 25.05

## Workspace ONE SDK 25.02.1 for Android

### What's new
- Updated web domain to align with Omnissa branding. Refer [Update Workspace ONE SDK for iOS and Android with new Workspace ONE domain](https://kb.omnissa.com/s/article/6000872)
- Bug fixes and stability improvements

### Compatibility
- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2306+
- Android Studio with the Gradle Android Build System (AGP) 8.2.2+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 25.02

## Workspace ONE SDK 25.02 for Android

### What's new
- Target Android API 35. Refer [Branding Guide for OptOutEdgeToEdgeEnforcement for apps targeting API 35 ](https://developer.omnissa.com/ws1-sdk-for-android/guides/WorkspaceONE_Android_Branding.pdf#page=12)
- Support for Dense QR Code
- Bug fixes and stability improvements

### Compatibility
- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2306+
- Android Studio with the Gradle Android Build System (AGP) 8.2.2+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 25.02

## Workspace ONE SDK 24.11 for Android

### What's new
- Branding Update: SDK now features a new logo and splash screens as part of our transition to Omnissa.
- As part of rebranding transition few packageID's are updated as mentioned in the [KB article](https://kb.omnissa.com/s/article/6000713)
- Enhancements in Multi part log improvements.
- Disabled Shift Based Access feature.

### Compatibility
- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2302+
- Android Studio with the Gradle Android Build System (Gradle) 7.4+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 24.10


## Workspace ONE SDK 24.10 for Android

### What's new
- Support for POST requests for sending SCEP (Simple Certificate Enrollment Protocol) requests
- Decommissioning of MAG and Standard Proxy
- Stability improvements and Bug fixes.

### Compatibility

- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2302+
- Android Studio with the Gradle Android Build System (Gradle) 7.4+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 24.07

## Workspace ONE SDK 24.07 for Android

### What's new
- Stability improvements and Bug fixes.
- Third party library updates.

### Compatibility

- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2302+
- Android Studio with the Gradle Android Build System (Gradle) 7.4+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 24.07

## Workspace ONE SDK 24.06.1 for Android

### What's new

- Migrated play core library to target Android API 34

## Workspace ONE SDK 24.06 for Android

### What’s new

- Stability improvements and Bug fixes.
- Third party library updates.

### Compatibility

- Android 7.0+ (i.e., API 24)
- Workspace ONE UEM Console 2212+
- Android Studio with the Gradle Android Build System (Gradle) 7.4+
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 24.04

## Workspace ONE SDK 24.04 for Android

### What’s new

- Compatibility updates for targeting Android 14 (i.e., API 34)
- Support for Android 5 and 6 has been discontinued.
- Bug fixes and stability improvements.
- Third party library updates.

### Compatibility

- Android 7.0 + (i.e., API 24)
- Workspace ONE UEM Console 2212+
- Android Studio with the Gradle Android Build System (Gradle) 7.4 +
- JDK version 17
- Workspace ONE Intelligent Hub for Android version 24.01

## Workspace ONE SDK 24.01 for Android - February 2024

### New Features

- We upgraded SQL Cipher from 4.5.4. to 4.5.6.  
  
  Workspace ONE SDK 24.01 for Android has upgraded the SQLCipher library (https://www.zetetic.net/sqlcipher/sqlcipher-for-android/) from 4.5.4 to 4.5.6 version. To consume SDK 24.01, upgrade the integrating application SQLCipher library version to a minimum of 4.5.5.

- Fixed minor bugs and improved stability.

### Minimum Requirements

Minimum requirements for Workspace ONE SDK 24.01 for Android:

- Android 5.0 and later
- API Level 21 and later
- Workspace ONE UEM Console 2206 and later
- Android Studio with the Gradle Android Build System (Gradle) 3.3.0 and later
- Workspace ONE Intelligent Hub for Android version 23.11

### Resolved Issues

We are always working to improve Workspace ONE SDK for Android with every release. There are no major bug fixes to report.

### Known Issues

We haven't identified any notable known issues in this release. If you have any problems, reach out to our support team.

## Workspace ONE SDK 23.12 for Android - December 2023

### New Features

- Updated third-party libraries.
- Fixed minor bugs and improved stability.

### Minimum Requirements

Minimum requirements for Workspace ONE SDK 23.12 for Android:

- Android 5.0 and later
- API Level 21 and later
- Workspace ONE UEM Console 2206 and later
- Android Studio with the Gradle Android Build System (Gradle) 3.3.0 and later
- Workspace ONE Intelligent Hub for Android version 23.11

### Resolved Issues

We are always working to improve Workspace ONE SDK for Android with every release. There are no major bug fixes to report.

### Known Issues

We haven't identified any notable known issues in this release. If you have any problems, reach out to our support team.

## Workspace ONE SDK 23.10 for Android - November 2023

### New Features

- Fixed minor bugs and improved stability.
- Updated third-party libraries.

### Minimum Requirements

Minimum requirements for Workspace ONE SDK 23.10 for Android:

- Android 5.0 or later
- API Level 21 or later
- Workspace ONE UEM Console 2206 or later
- Android Studio with the Gradle Android Build System (Gradle) 3.3.0 or later
- Workspace ONE Intelligent Hub for Android version 23.08 or later

### Resolved Issues

We are always working to improve Workspace ONE SDK for Android with every release. There are no major bug fixes to report.

### Known Issues

We haven't identified any notable known issues in this release. If you have any problems, reach out to our support team.
