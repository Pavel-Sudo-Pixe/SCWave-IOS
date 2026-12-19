# SCWave iOS

Native iOS shell for SCWave. The original Android HTML player is reused inside WKWebView; iOS-specific behavior is implemented in Swift.

## Project layout

- SCWave-iOS/SCWaveApp.swift — SwiftUI app entry point.
- SCWave-iOS/WebPlayer/PlayerView.swift — WKWebView host, safe-area insets, and sign-in navigation.
- SCWave-iOS/WebPlayer/BridgeHandler.swift — JavaScript bridge matching the existing Android SCBridge contract.
- SCWave-iOS/WebPlayer/index.html — original 147 KB SCWave web interface, copied unchanged from the Android repository.
- SCWave-iOS/SoundCloud/SoundCloudAPI.swift — SoundCloud API HTTP requests and legacy client-id discovery.
- SCWave-iOS/SoundCloud/SoundCloudAuth.swift — SoundCloud WebKit cookie access.
- SCWave-iOS/Audio/AudioSession.swift — iOS playback audio session.
- SCWave-iOS/Audio/NowPlayingManager.swift — lock-screen metadata and remote transport commands.
- SCWave-iOS/Info.plist — app metadata and the audio background mode.

## Open in Xcode

1. Open SCWave.xcodeproj.
2. Select the SCWave scheme.
3. In Signing & Capabilities, select your Apple development team.
4. Connect an iPhone or choose an iOS Simulator.
5. Build and run.

The bundle identifier is com.scwave.ios. Change it if it is already used by another app in your Apple Developer account.

## Current limitations

- The SoundCloud client ID is discovered by inspecting SoundCloud's public web assets, matching the original Android bridge. This is brittle and should eventually be replaced with credentials and an OAuth flow supported for your registered SoundCloud application.
- The existing HTML player expects the legacy oauth_token cookie flow. Sign-in must be verified with a real SoundCloud account.
- iOS does not expose a general-purpose equivalent of Android's Visualizer for capturing audio rendered by a third-party iframe. The web visualizer remains animated, but real FFT capture is not implemented.
- Background playback, lock-screen controls, and remote commands require testing on a physical iPhone. A successful Xcode build alone does not prove SoundCloud audio continues after the app is backgrounded.
- The project has not yet been built with Xcode in this environment.

## Source

The bundled index.html is copied from the Pavel-Sudo-Pixe/scwave-android repository.
