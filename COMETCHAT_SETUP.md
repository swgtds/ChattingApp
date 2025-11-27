# CometChat Setup Guide

This React Native app is now configured with CometChat UI Kit for in-app messaging. Follow the steps below to complete the setup.

## Step 1: Configure CometChat Credentials

Open `App.tsx` and replace the placeholder values with your actual CometChat credentials:

```tsx
const APP_ID = "YOUR_APP_ID"; // Replace with your CometChat App ID
const AUTH_KEY = "YOUR_AUTH_KEY"; // Replace with your App Auth Key
const REGION = "YOUR_REGION"; // Replace with your App Region (us, eu, in)
const DEMO_UID = "YOUR_USER_UID"; // Replace with a test user ID
```

## Step 2: Get CometChat Credentials

1. **Register on CometChat**: Visit [CometChat Dashboard](https://app.cometchat.com/login) and sign up
2. **Create a new app** in the dashboard
3. **Get your credentials** from QuickStart or API & Auth Keys section:
   - App ID
   - Auth Key
   - Region

## Step 3: Create Test Users (Optional)

You can use the pre-generated test users:
- cometchat-uid-1
- cometchat-uid-2
- cometchat-uid-3
- cometchat-uid-4
- cometchat-uid-5

Or create your own users via the CometChat Dashboard.

## Step 4: Run the App

### Android
```bash
npx react-native run-android
```

### iOS
```bash
npx react-native run-ios
```

## Features Included

✅ **Conversations List**: View all your conversations
✅ **One-to-One Chat**: Send messages to individual users
✅ **Group Chat**: Participate in group conversations
✅ **Message Composer**: Send text, emojis, and attachments
✅ **Message History**: View previous messages
✅ **Calling Support**: Video and audio calling (optional)

## Permissions Configured

### Android Permissions
- Internet access
- Camera access
- Microphone access
- File storage access
- Network state access

### iOS Permissions
- Camera usage
- Microphone usage

## Project Structure

```
src/
├── components/
│   └── Messages.tsx    # Chat screen component
└── App.tsx            # Main app with conversation list
```

## Troubleshooting

1. **Build errors**: Make sure all dependencies are installed with `npm install`
2. **Android build issues**: Ensure ANDROID_HOME is set correctly
3. **iOS build issues**: Run `cd ios && pod install` if needed
4. **Runtime errors**: Check that your CometChat credentials are correct

## Next Steps

- Customize the UI theme and colors
- Add user authentication
- Implement push notifications
- Add more message types (location, polls, etc.)

For more information, visit the [CometChat Documentation](https://www.cometchat.com/docs/).