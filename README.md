# YouTube Music Desktop

A Windows desktop wrapper for [YouTube Music](https://music.youtube.com/), built with WPF and Microsoft Edge WebView2.

## Features

- YouTube Music in a dedicated window with a custom music-note icon.
- YouTube's regular sign-in page is available from the window menu. Click the title-bar icon or press **Alt+Space**, then select **Sign in to YouTube**. Select **Back to Music** from the same menu when you're done.
- A browser profile stored in your Windows user folder so rebuilding or moving the app keeps your sign-in.

## Download and run

Download the Windows x64 ZIP from the **Releases** section of this repository. Extract the ZIP to a folder, then open `youtube music app.exe`. Keep the other files from the ZIP in the same folder as the executable.

If Windows prompts for a runtime, install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) or the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) as indicated.

## Local data

The WebView2 profile is stored in `%LOCALAPPDATA%\YoutubeMusicDesktop\WebView2`. This profile remembers accounts signed in through the app. Google may ask for an email the first time you sign in.
