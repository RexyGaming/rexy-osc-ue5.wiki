<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Rexy OSC UE5 — Setup Guide</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This wiki covers the complete setup for controlling a virtual camera in Unreal Engine 5 using Rexy Wheels via OSC.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The system works as a three-part chain:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Rexy Wheels</strong><span class="Apple-converted-space"> </span>— physical hand wheel controller connected via USB, outputs HID joystick signals</li><li><strong>Python Middleware</strong><span class="Apple-converted-space"> </span>— reads the HID input and converts it to OSC messages</li><li><strong>Unreal Engine 5</strong><span class="Apple-converted-space"> </span>— receives OSC and applies pan/tilt rotation to a CineCamera</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 1 — Python Middleware</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Install dependencies</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">pip3 install pygame python-osc
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Run the script</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">With Rexy Wheels plugged in via USB:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">python3 rexy_middleware.py
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The terminal will show live Pan and Tilt values as you turn the wheels. It sends OSC to<span class="Apple-converted-space"> </span><code>127.0.0.1</code><span class="Apple-converted-space"> </span>on port<span class="Apple-converted-space"> </span><code>8000</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 2 — Unreal Engine 5 Project</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Enable the OSC Plugin</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Go to<span class="Apple-converted-space"> </span><strong>Edit &gt; Plugins</strong>, search for<span class="Apple-converted-space"> </span><strong>OSC</strong>, enable it, and restart the editor.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open the project</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open<span class="Apple-converted-space"> </span><code>RexyOSC2.uproject</code>. If prompted to rebuild C++ modules, click<span class="Apple-converted-space"> </span><strong>Yes</strong><span class="Apple-converted-space"> </span>— this may take a few minutes the first time.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open the level</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">From the Content Drawer, open the level<span class="Apple-converted-space"> </span><strong>RexyMain2</strong>. It contains:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><code>CineCameraActor</code><span class="Apple-converted-space"> </span>— the virtual camera you will be controlling</li><li><code>RexyOSCActor</code><span class="Apple-converted-space"> </span>— the C++ actor that listens for OSC and drives the camera</li><li><code>PlayerStart</code><span class="Apple-converted-space"> </span>— where the game spawns your view</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Check the RexyOSCActor settings</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Click on<span class="Apple-converted-space"> </span><strong>RexyOSCActor</strong><span class="Apple-converted-space"> </span>in the Outliner. In the Details panel, under the<span class="Apple-converted-space"> </span><strong>Rexy</strong><span class="Apple-converted-space"> </span>section, make sure<span class="Apple-converted-space"> </span><strong>Target Camera</strong><span class="Apple-converted-space"> </span>is set to<span class="Apple-converted-space"> </span><code>CineCameraActor</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 3 — Running It</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Start the middleware in Terminal</li><li>Confirm you see Pan/Tilt values updating as you turn the wheels</li><li>Hit<span class="Apple-converted-space"> </span><strong>Play</strong><span class="Apple-converted-space"> </span>in Unreal Engine</li><li>You should see these messages on screen:<ul><li>🟡 RexyOSC: Camera reference is set!</li><li>🟢 RexyOSC: Server started on port 8000</li><li>🟡 RexyOSC: Camera view set</li></ul></li><li>Turn the wheels — the virtual camera will pan and tilt in real time</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">How It Works — Technical Detail</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Middleware</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The Python script uses<span class="Apple-converted-space"> </span><code>pygame</code><span class="Apple-converted-space"> </span>to read raw HID joystick axes from the Rexy Wheels device. Axis 3 = pan, Axis 4 = tilt. Values are normalised and sent as OSC float messages:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><code>/rexy/wheels/pan</code><span class="Apple-converted-space"> </span>— yaw value in degrees</li><li><code>/rexy/wheels/tilt</code><span class="Apple-converted-space"> </span>— pitch value in degrees</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">A deadband of ±0.03 filters out noise when the wheels are at rest.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">RexyOSCActor (C++)</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The<span class="Apple-converted-space"> </span><code>RexyOSCActor</code><span class="Apple-converted-space"> </span>is a C++ AActor that:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>On BeginPlay, starts a UOSCServer listening on UDP port 8000</li><li>Automatically finds the CineCameraActor in the scene</li><li>Sets the player view to look through the CineCameraActor</li><li>On each OSC message received, updates<span class="Apple-converted-space"> </span><code>CurrentPan</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>CurrentTilt</code><span class="Apple-converted-space"> </span>and applies them as a<span class="Apple-converted-space"> </span><code>FRotator</code><span class="Apple-converted-space"> </span>to the camera</li></ol><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Key files</h3>
File | Purpose
-- | --
Source/RexyOSC2/RexyOSCActor.h | Class declaration
Source/RexyOSC2/RexyOSCActor.cpp | OSC server, camera finding, rotation logic
rexy_middleware.py | Python HID to OSC bridge

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Modifying the Project</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Changing the OSC port</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">In<span class="Apple-converted-space"> </span><code>RexyOSCActor.cpp</code>, find this line in<span class="Apple-converted-space"> </span><code>BeginPlay</code>:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-cpp">OSCServer = UOSCManager::CreateOSCServer(TEXT("0.0.0.0"), 8000, ...
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Change<span class="Apple-converted-space"> </span><code>8000</code><span class="Apple-converted-space"> </span>to your preferred port, and update the middleware script to match.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Adding more axes</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">To add a third axis (e.g. zoom or roll), add a new address in<span class="Apple-converted-space"> </span><code>OnOSCMessageReceived</code><span class="Apple-converted-space"> </span>and a new float variable, then include it in the<span class="Apple-converted-space"> </span><code>FRotator</code><span class="Apple-converted-space"> </span>or use it to drive a camera property like focal length.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Credits</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Developed by Rob Portus /<span class="Apple-converted-space"> </span><a href="https://xn--realprear-0zh4j.miraheze.org/">Real Pro Gear</a></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Built with assistance from Claude (Anthropic) — iterative C++ development and debugging.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code></code></pre># Rexy OSC UE5 — Setup Guide

This wiki covers the complete setup for controlling a virtual camera in Unreal Engine 5 using Rexy Wheels via OSC.

---

## Overview

The system works as a three-part chain:

1. **Rexy Wheels** — physical hand wheel controller connected via USB, outputs HID joystick signals
2. **Python Middleware** — reads the HID input and converts it to OSC messages
3. **Unreal Engine 5** — receives OSC and applies pan/tilt rotation to a CineCamera

---

## Part 1 — Python Middleware

### Install dependencies

```bash
pip3 install pygame python-osc
```

### Run the script

With Rexy Wheels plugged in via USB:

```bash
python3 rexy_middleware.py
```

The terminal will show live Pan and Tilt values as you turn the wheels. It sends OSC to `127.0.0.1` on port `8000`.

---

## Part 2 — Unreal Engine 5 Project

### Enable the OSC Plugin

Go to **Edit > Plugins**, search for **OSC**, enable it, and restart the editor.

### Open the project

Open `RexyOSC2.uproject`. If prompted to rebuild C++ modules, click **Yes** — this may take a few minutes the first time.

### Open the level

From the Content Drawer, open the level **RexyMain2**. It contains:

- `CineCameraActor` — the virtual camera you will be controlling
- `RexyOSCActor` — the C++ actor that listens for OSC and drives the camera
- `PlayerStart` — where the game spawns your view

### Check the RexyOSCActor settings

Click on **RexyOSCActor** in the Outliner. In the Details panel, under the **Rexy** section, make sure **Target Camera** is set to `CineCameraActor`.

---

## Part 3 — Running It

1. Start the middleware in Terminal
2. Confirm you see Pan/Tilt values updating as you turn the wheels
3. Hit **Play** in Unreal Engine
4. You should see these messages on screen:
   - 🟡 RexyOSC: Camera reference is set!
   - 🟢 RexyOSC: Server started on port 8000
   - 🟡 RexyOSC: Camera view set
5. Turn the wheels — the virtual camera will pan and tilt in real time

---

## How It Works — Technical Detail

### Middleware

The Python script uses `pygame` to read raw HID joystick axes from the Rexy Wheels device. Axis 3 = pan, Axis 4 = tilt. Values are normalised and sent as OSC float messages:

- `/rexy/wheels/pan` — yaw value in degrees
- `/rexy/wheels/tilt` — pitch value in degrees

A deadband of ±0.03 filters out noise when the wheels are at rest.

### RexyOSCActor (C++)

The `RexyOSCActor` is a C++ AActor that:

1. On BeginPlay, starts a UOSCServer listening on UDP port 8000
2. Automatically finds the CineCameraActor in the scene
3. Sets the player view to look through the CineCameraActor
4. On each OSC message received, updates `CurrentPan` and `CurrentTilt` and applies them as a `FRotator` to the camera

### Key files

| File | Purpose |
|---|---|
| `Source/RexyOSC2/RexyOSCActor.h` | Class declaration |
| `Source/RexyOSC2/RexyOSCActor.cpp` | OSC server, camera finding, rotation logic |
| `rexy_middleware.py` | Python HID to OSC bridge |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Red "Could not find camera" on Play | Check CineCameraActor exists in level and Target Camera is set on RexyOSCActor |
| No messages appear on Play | OSC plugin may not be enabled — check Edit > Plugins |
| Middleware crashes immediately | Make sure Rexy Wheels is plugged in before running the script |
| Camera doesn't move | Check middleware is running and outputting values in terminal |
| Compile errors on first open | Make sure you have Xcode installed on Mac, or Visual Studio on PC |

---

## Modifying the Project

### Changing the OSC port

In `RexyOSCActor.cpp`, find this line in `BeginPlay`:

```cpp
OSCServer = UOSCManager::CreateOSCServer(TEXT("0.0.0.0"), 8000, ...
```

Change `8000` to your preferred port, and update the middleware script to match.

### Adding more axes

To add a third axis (e.g. zoom or roll), add a new address in `OnOSCMessageReceived` and a new float variable, then include it in the `FRotator` or use it to drive a camera property like focal length.

---

## Credits

Developed by Rob Portus / [[Real Pro Gear](https://xn--realprear-0zh4j.miraheze.org/)](https://realprогear.miraheze.org)

Built with assistance from Claude (Anthropic) — iterative C++ development and debugging.
```<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Rexy OSC UE5 — Setup Guide</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This wiki covers the complete setup for controlling a virtual camera in Unreal Engine 5 using Rexy Wheels via OSC.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The system works as a three-part chain:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Rexy Wheels</strong><span class="Apple-converted-space"> </span>— physical hand wheel controller connected via USB, outputs HID joystick signals</li><li><strong>Python Middleware</strong><span class="Apple-converted-space"> </span>— reads the HID input and converts it to OSC messages</li><li><strong>Unreal Engine 5</strong><span class="Apple-converted-space"> </span>— receives OSC and applies pan/tilt rotation to a CineCamera</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 1 — Python Middleware</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Install dependencies</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">pip3 install pygame python-osc
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Run the script</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">With Rexy Wheels plugged in via USB:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">python3 rexy_middleware.py
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The terminal will show live Pan and Tilt values as you turn the wheels. It sends OSC to<span class="Apple-converted-space"> </span><code>127.0.0.1</code><span class="Apple-converted-space"> </span>on port<span class="Apple-converted-space"> </span><code>8000</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 2 — Unreal Engine 5 Project</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Enable the OSC Plugin</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Go to<span class="Apple-converted-space"> </span><strong>Edit &gt; Plugins</strong>, search for<span class="Apple-converted-space"> </span><strong>OSC</strong>, enable it, and restart the editor.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open the project</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open<span class="Apple-converted-space"> </span><code>RexyOSC2.uproject</code>. If prompted to rebuild C++ modules, click<span class="Apple-converted-space"> </span><strong>Yes</strong><span class="Apple-converted-space"> </span>— this may take a few minutes the first time.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Open the level</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">From the Content Drawer, open the level<span class="Apple-converted-space"> </span><strong>RexyMain2</strong>. It contains:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><code>CineCameraActor</code><span class="Apple-converted-space"> </span>— the virtual camera you will be controlling</li><li><code>RexyOSCActor</code><span class="Apple-converted-space"> </span>— the C++ actor that listens for OSC and drives the camera</li><li><code>PlayerStart</code><span class="Apple-converted-space"> </span>— where the game spawns your view</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Check the RexyOSCActor settings</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Click on<span class="Apple-converted-space"> </span><strong>RexyOSCActor</strong><span class="Apple-converted-space"> </span>in the Outliner. In the Details panel, under the<span class="Apple-converted-space"> </span><strong>Rexy</strong><span class="Apple-converted-space"> </span>section, make sure<span class="Apple-converted-space"> </span><strong>Target Camera</strong><span class="Apple-converted-space"> </span>is set to<span class="Apple-converted-space"> </span><code>CineCameraActor</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Part 3 — Running It</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Start the middleware in Terminal</li><li>Confirm you see Pan/Tilt values updating as you turn the wheels</li><li>Hit<span class="Apple-converted-space"> </span><strong>Play</strong><span class="Apple-converted-space"> </span>in Unreal Engine</li><li>You should see these messages on screen:<ul><li>🟡 RexyOSC: Camera reference is set!</li><li>🟢 RexyOSC: Server started on port 8000</li><li>🟡 RexyOSC: Camera view set</li></ul></li><li>Turn the wheels — the virtual camera will pan and tilt in real time</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">How It Works — Technical Detail</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Middleware</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The Python script uses<span class="Apple-converted-space"> </span><code>pygame</code><span class="Apple-converted-space"> </span>to read raw HID joystick axes from the Rexy Wheels device. Axis 3 = pan, Axis 4 = tilt. Values are normalised and sent as OSC float messages:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><code>/rexy/wheels/pan</code><span class="Apple-converted-space"> </span>— yaw value in degrees</li><li><code>/rexy/wheels/tilt</code><span class="Apple-converted-space"> </span>— pitch value in degrees</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">A deadband of ±0.03 filters out noise when the wheels are at rest.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">RexyOSCActor (C++)</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The<span class="Apple-converted-space"> </span><code>RexyOSCActor</code><span class="Apple-converted-space"> </span>is a C++ AActor that:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>On BeginPlay, starts a UOSCServer listening on UDP port 8000</li><li>Automatically finds the CineCameraActor in the scene</li><li>Sets the player view to look through the CineCameraActor</li><li>On each OSC message received, updates<span class="Apple-converted-space"> </span><code>CurrentPan</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>CurrentTilt</code><span class="Apple-converted-space"> </span>and applies them as a<span class="Apple-converted-space"> </span><code>FRotator</code><span class="Apple-converted-space"> </span>to the camera</li></ol><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Key files</h3>
File | Purpose
-- | --
Source/RexyOSC2/RexyOSCActor.h | Class declaration
Source/RexyOSC2/RexyOSCActor.cpp | OSC server, camera finding, rotation logic
rexy_middleware.py | Python HID to OSC bridge

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Modifying the Project</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Changing the OSC port</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">In<span class="Apple-converted-space"> </span><code>RexyOSCActor.cpp</code>, find this line in<span class="Apple-converted-space"> </span><code>BeginPlay</code>:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-cpp">OSCServer = UOSCManager::CreateOSCServer(TEXT("0.0.0.0"), 8000, ...
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Change<span class="Apple-converted-space"> </span><code>8000</code><span class="Apple-converted-space"> </span>to your preferred port, and update the middleware script to match.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Adding more axes</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">To add a third axis (e.g. zoom or roll), add a new address in<span class="Apple-converted-space"> </span><code>OnOSCMessageReceived</code><span class="Apple-converted-space"> </span>and a new float variable, then include it in the<span class="Apple-converted-space"> </span><code>FRotator</code><span class="Apple-converted-space"> </span>or use it to drive a camera property like focal length.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Credits</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Developed by Rob Portus /<span class="Apple-converted-space"> </span><a href="https://xn--realprear-0zh4j.miraheze.org/">Real Pro Gear</a></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Built with assistance from Claude (Anthropic) — iterative C++ development and debugging.</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code></code></pre># Rexy OSC UE5 — Setup Guide

This wiki covers the complete setup for controlling a virtual camera in Unreal Engine 5 using Rexy Wheels via OSC.

---

## Overview

The system works as a three-part chain:

1. **Rexy Wheels** — physical hand wheel controller connected via USB, outputs HID joystick signals
2. **Python Middleware** — reads the HID input and converts it to OSC messages
3. **Unreal Engine 5** — receives OSC and applies pan/tilt rotation to a CineCamera

---

## Part 1 — Python Middleware

### Install dependencies

```bash
pip3 install pygame python-osc
```

### Run the script

With Rexy Wheels plugged in via USB:

```bash
python3 rexy_middleware.py
```

The terminal will show live Pan and Tilt values as you turn the wheels. It sends OSC to `127.0.0.1` on port `8000`.

---

## Part 2 — Unreal Engine 5 Project

### Enable the OSC Plugin

Go to **Edit > Plugins**, search for **OSC**, enable it, and restart the editor.

### Open the project

Open `RexyOSC2.uproject`. If prompted to rebuild C++ modules, click **Yes** — this may take a few minutes the first time.

### Open the level

From the Content Drawer, open the level **RexyMain2**. It contains:

- `CineCameraActor` — the virtual camera you will be controlling
- `RexyOSCActor` — the C++ actor that listens for OSC and drives the camera
- `PlayerStart` — where the game spawns your view

### Check the RexyOSCActor settings

Click on **RexyOSCActor** in the Outliner. In the Details panel, under the **Rexy** section, make sure **Target Camera** is set to `CineCameraActor`.

---

## Part 3 — Running It

1. Start the middleware in Terminal
2. Confirm you see Pan/Tilt values updating as you turn the wheels
3. Hit **Play** in Unreal Engine
4. You should see these messages on screen:
   - 🟡 RexyOSC: Camera reference is set!
   - 🟢 RexyOSC: Server started on port 8000
   - 🟡 RexyOSC: Camera view set
5. Turn the wheels — the virtual camera will pan and tilt in real time

---

## How It Works — Technical Detail

### Middleware

The Python script uses `pygame` to read raw HID joystick axes from the Rexy Wheels device. Axis 3 = pan, Axis 4 = tilt. Values are normalised and sent as OSC float messages:

- `/rexy/wheels/pan` — yaw value in degrees
- `/rexy/wheels/tilt` — pitch value in degrees

A deadband of ±0.03 filters out noise when the wheels are at rest.

### RexyOSCActor (C++)

The `RexyOSCActor` is a C++ AActor that:

1. On BeginPlay, starts a UOSCServer listening on UDP port 8000
2. Automatically finds the CineCameraActor in the scene
3. Sets the player view to look through the CineCameraActor
4. On each OSC message received, updates `CurrentPan` and `CurrentTilt` and applies them as a `FRotator` to the camera

### Key files

| File | Purpose |
|---|---|
| `Source/RexyOSC2/RexyOSCActor.h` | Class declaration |
| `Source/RexyOSC2/RexyOSCActor.cpp` | OSC server, camera finding, rotation logic |
| `rexy_middleware.py` | Python HID to OSC bridge |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Red "Could not find camera" on Play | Check CineCameraActor exists in level and Target Camera is set on RexyOSCActor |
| No messages appear on Play | OSC plugin may not be enabled — check Edit > Plugins |
| Middleware crashes immediately | Make sure Rexy Wheels is plugged in before running the script |
| Camera doesn't move | Check middleware is running and outputting values in terminal |
| Compile errors on first open | Make sure you have Xcode installed on Mac, or Visual Studio on PC |

---

## Modifying the Project

### Changing the OSC port

In `RexyOSCActor.cpp`, find this line in `BeginPlay`:

```cpp
OSCServer = UOSCManager::CreateOSCServer(TEXT("0.0.0.0"), 8000, ...
```

Change `8000` to your preferred port, and update the middleware script to match.

### Adding more axes

To add a third axis (e.g. zoom or roll), add a new address in `OnOSCMessageReceived` and a new float variable, then include it in the `FRotator` or use it to drive a camera property like focal length.

---

## Credits

Developed by Rob Portus / [[Real Pro Gear](https://xn--realprear-0zh4j.miraheze.org/)](https://realprогear.miraheze.org)

Built with assistance from Claude (Anthropic) — iterative C++ development and debugging.
```