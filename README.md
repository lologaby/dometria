<p align="center">
  <img src="assets/hero.png" alt="dometria." width="100%">
</p>

# dometria.

An iPhone and iPad app for Home Assistant that puts your devices on a floor plan of your own home instead of in lists.

In development and in private testing. Not on the App Store yet. Website: [dometria.io](https://dometria.io)

<p align="center">
  <img src="assets/iphone-home.webp" alt="Home screen with the floor plan and lights" width="22%">
  &nbsp;
  <img src="assets/iphone-lights.webp" alt="Lights grouped by room" width="22%">
  &nbsp;
  <img src="assets/iphone-tv.webp" alt="TV remote" width="22%">
  &nbsp;
  <img src="assets/iphone-devices.webp" alt="Air conditioner controls" width="22%">
</p>

## How it works

1. **Scan.** Walk each room with an iPhone that has LiDAR. RoomPlan picks up the walls, doors and windows.
2. **Place.** Your devices come in from Home Assistant. Drag each one to the room it's in.
3. **Use it.** The plan shows what's happening: which lights are on and how bright, the AC running, the vacuum on its way back to the dock.

Supported so far: lights, scenes, climate, robot vacuums, media players and UniFi Network.

<p align="center">
  <img src="assets/plan.gif" alt="Turning lights off and on from the plan while the AC and the vacuum run" width="100%">
</p>

<p align="center">
  <img src="assets/screen-evening.png" alt="Living room at night with two lights on" width="320">
  &nbsp;&nbsp;
  <img src="assets/screen-light.png" alt="Color temperature and brightness for one light" width="380">
</p>

A few rules the UI follows:

- Color on the plan means something is on. Everything else stays dark.
- Animations follow real state, like airflow while the AC runs or the vacuum's position. Nothing moves just to look busy.
- One main task per screen.

## iPad

Same plan, more room. Built to work handheld or mounted on a wall.

<p align="center">
  <img src="assets/ipad-home.webp" alt="iPad home screen" width="45%">
  &nbsp;
  <img src="assets/ipad-clean.webp" alt="Choosing rooms for the robot vacuum on iPad" width="45%">
</p>

<p align="center">
  <img src="assets/clean.gif" alt="The robot vacuum moving across the plan in Clean" width="100%">
</p>

## dometria Studio

An optional desktop app for macOS and Windows. The iPhone sends it the scan and a few photos of each room. Claude builds the rooms in Blender, and Studio renders them by day, by night and with each lamp on its own. The renders go back to the phone and become your plan.

It runs on your own machine, uses your own Anthropic API key, and stops at a spending limit you set before you start.

<p align="center">
  <img src="assets/screen-studio.png" alt="dometria Studio on a Mac" width="100%">
</p>

<p align="center">
  <img src="assets/studio-ready.jpg" alt="A finished home in Studio" width="300">
</p>

## Privacy

- The app talks to Home Assistant directly on your network. There's no dometria server in between and no account.
- Your Home Assistant token and API key stay in the Keychain.
- AI features are optional. You use your own key and see the cost before anything runs.

## Requirements

- iOS or iPadOS 26
- A Home Assistant instance
- An iPhone with LiDAR, for scanning
- For Studio: a Mac or Windows PC with Blender

## Built with

Swift, SwiftUI, Swift Concurrency, RoomPlan and XCTest. The iOS app has no third-party dependencies.

## About this repository

This repository holds screenshots and notes, not the app. The source code is closed. See [NOTICE](NOTICE.md).

Built by **Alex Berrios Mangual** · [support@dometria.io](mailto:support@dometria.io)

<p align="center">
  <img src="assets/footer.jpg" alt="" width="100%">
</p>

<sub>Copyright © 2026 Alex Berrios Mangual. All rights reserved. Apple, iPhone, iPad, iPadOS, Swift, SwiftUI, RoomPlan and App Store are trademarks of Apple Inc. Home Assistant, UniFi, Blender, Claude and Anthropic belong to their respective owners. dometria. is not affiliated with or endorsed by any of them.</sub>
