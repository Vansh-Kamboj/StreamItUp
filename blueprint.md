# News Sharing App Blueprint

## Overview

A Flutter application that allows users to share news by posting images or videos with a description and their current location.

## Features

- **Firebase Integration:** Uses Firebase for backend services.
  - **Cloud Firestore:** Stores posts with descriptions, media URLs, and location data.
  - **Firebase Storage:** Stores images and videos uploaded by users.
- **News Feed:** Displays a real-time feed of posts from all users.
- **Create Post:** Allows users to:
  - Pick an image or video from their camera or gallery.
  - Add a description to their post.
  - Automatically capture their current location (latitude and longitude).
  - Upload the post to Firebase.

## Project Structure

- `lib/main.dart`: The main entry point of the application, containing the home screen and news feed.
- `lib/create_post_screen.dart`: The screen for creating and uploading new posts.
- `lib/firebase_options.dart`: Firebase configuration for the project.
- `pubspec.yaml`: Contains all the project dependencies.
- `android/app/src/main/AndroidManifest.xml`: Android configuration file with necessary permissions for camera and location.

## Current Plan

- The application is now fully functional for Android and web. The user can test the app by running it on an emulator or a web browser.
