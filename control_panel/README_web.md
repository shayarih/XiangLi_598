# Robot Mirror: Browser Control Panel

A web page that lets anyone start, watch and stop the ROBOTIS MINI imitation system without typing commands. Stand in front of a camera and the robot (simulated or real) copies your arms and legs.

Put this folder at `ws_mini/web/` with `server.py` and `index.html` next to this README.

## How it works

```
Browser page  --HTTP / WebSocket-->  server.py (on the ROS PC)  -->  roslaunch final_project ...
```

- The page can't run ROS itself, so `server.py` runs on the same computer as ROS and starts or stops the launch files for you.
- With the browser camera, the page sends video frames to the server. The server republishes them at `http://127.0.0.1:8000/camera.mjpg`, and `pose_imitation.py` reads that stream as its `camera_source`.
- MediaPipe in the browser only draws the skeleton and gives coaching hints. The robot is still driven by the Python MediaPipe pipeline, retargeting and balance filter.

## Requirements

- The workspace is already installed and built (see the main README, sections 1 and 2).
- Python 3.8 and a modern browser (Chrome or Edge recommended).
- Internet access on first use: the browser loads the MediaPipe library and model from jsDelivr and Google.

## One-time setup

```bash
pip3 install --user fastapi "uvicorn[standard]"
```

## Start the control panel

```bash
cd ~/ws_mini
source /opt/ros/noetic/setup.bash
source devel/setup.bash
python3 web/server.py
```

Open **http://localhost:8000** in a browser on the same computer. Leave the terminal open while you use the page. Press Ctrl+C in it to shut the panel down.

## Using the page

1. **Where should the robot move?**
   - *On the computer screen*: MuJoCo simulation. Start here.
   - *Real robot, cable*: U2D2 plugged into this PC.
   - *Real robot, Wi-Fi*: enter the robot's IP address. `robot_receiver.py` must already be running on the robot (main README, section 8).
2. **Which camera?** This device's camera, a video file path, or a phone camera URL.
3. **Check yourself.** Click *Turn on camera preview* and allow camera access. Follow the coach line until it says "Perfect!". Your whole body, head to feet, must be in view.
4. **Start.** Press the green button. The status banner shows progress. Press the red button to stop.

Tip: for a real robot, turn off *Copy my legs too* on the first runs so only the arms move.

## Status messages

| Banner | Meaning |
|---|---|
| Starting up... | ROS and the simulator are loading. This can take a while. |
| I can't see you | No person detected. Step into view. |
| Getting ready | Waiting for a full standing body, then blending in. |
| Mirroring you / Robot is following you | Imitation is running. |
| Robot can't stand up | Knees can't lift the robot. Hold it and press Stop. |
| A safety stop was triggered | A protection fired. Check the technical details. |
| UNPLUG THE ROBOT'S POWER NOW | Do it immediately. |

The banner works by looking for keywords in the launch output. If the text in `pose_imitation.py` changes, update the `PHRASES` list in `server.py` and the `FRIENDLY` list in `index.html`.

## Safety

- Hold or suspend the real robot on first runs, and keep someone ready to unplug the power.
- **Stopping turns all torque off and the robot goes limp.** Hold it before pressing Stop. The page asks you to confirm.
- Real-robot modes refuse to start until *Someone is holding the robot* is checked.
- The server listens only on `127.0.0.1`. Do not expose it to a network without adding a login, because it controls physical hardware.

## Troubleshooting

| Problem | Fix |
|---|---|
| Camera preview does not open | Allow camera access in the browser. The page must be opened as `localhost`, not by IP address. |
| Page does not load | Check that `server.py` is running and nothing else uses port 8000. |
| Status stays on "Starting up..." | Open *Technical details*. Check that `source devel/setup.bash` was run in the same terminal as `server.py`. |
| Robot sees no video | Make sure you pressed *Turn on camera preview* before Start, and that the tab stays open. |
| Image upside down or sideways | Rotation is fixed at 0 in the page. Add a rotate option, or use the terminal with `rotate:=90/180/270`. |
| Wireless: `no reply from the robot` | Check the IP, that `robot_receiver.py` is running, and that port and key match. |
| Servos or USB not found (WSL) | Re-attach with `usbipd attach` (main README, section 2). |
| `Already running` error | Press Stop first. If the page was reloaded, Stop still works. |

## Known limits

- One robot and one person at a time.
- The browser camera adds a little delay, because frames go browser, server, ROS.
- The page was written against `mujoco_imitation.launch`. Confirm that `real_imitation.launch` and `remote_imitation.launch` accept `camera_source`, `rotate` and `imitate_legs` before using real-robot modes.
- Closing the server while a robot runs may stop it without the usual Ctrl+C handling. Always press Stop on the page first.
