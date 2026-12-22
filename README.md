# Android Sender and Receiver Form

A multi-screen Android form that collects a sender's and a receiver's details and shows them together for review. It was an assignment for my Software for Mobile Devices course (2024).

## Flow

1. Splash screen (3 seconds)
2. Sender details: name, email, contact number, country and address
3. Receiver details: the same fields
4. Review screen showing both sets of details in a table

Each form checks that every field is filled in and that the email address is valid. Details are passed between screens with intent extras and are not saved.

## Built with

Java, Android XML layouts, min SDK 30, target SDK 34.

## Run it

Open the project in Android Studio, let Gradle sync, and run the `app` configuration on a device or emulator with Android 11 or later.
