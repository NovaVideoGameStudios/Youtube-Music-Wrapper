# YouTube Music Desktop

A Windows desktop wrapper for [YouTube Music](https://music.youtube.com/), built with WPF and Microsoft Edge WebView2.

## Features

- YouTube Music in a dedicated window with a custom music-note icon.
- A **Sign in to YouTube** shortcut that opens YouTube's regular sign-in page. Select **Back to Music** when you're done.
- A browser profile stored in your Windows user folder so rebuilding or moving the app keeps your sign-in.
- Discord Rich Presence with the current track, artist, thumbnail, playback timer, and a link to open the track in YouTube Music. Pausing playback clears the activity.

## Download and run

Download the Windows build from the **Releases** section of this repository. Extract the ZIP to a folder, then open `youtube music app.exe`. Keep the other files from the ZIP in the same folder as the executable.

If Windows prompts for a runtime, install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) as indicated.

## Set up Discord Rich Presence

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Copy the **Application ID** from **General Information**.
3. Create the local configuration file with PowerShell. Replace the placeholder with your own Application ID.

   ```powershell
   $musicAppSettings = Join-Path $env:LOCALAPPDATA 'YoutubeMusicDesktop'
   New-Item -ItemType Directory -Force -Path $musicAppSettings | Out-Null
   Set-Content -LiteralPath (Join-Path $musicAppSettings 'discord-application-id.txt') -Value 'YOUR_APPLICATION_ID'
   ```

4. Open Discord desktop, then launch the app. Rich Presence starts automatically once the ID is configured.

## Local data

The WebView2 profile is stored in `%LOCALAPPDATA%\YoutubeMusicDesktop\WebView2`. This profile remembers accounts signed in through the app. Google may ask for an email the first time you sign in.
