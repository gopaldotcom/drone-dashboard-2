# Indoor Drone Dashboard

A ground-station dashboard for checking a drone indoors, where GPS is not available. The project splits the work between a Jetson companion computer on the vehicle and a browser dashboard on a Mac.

The Jetson side receives MAVLink telemetry through MAVROS, reads a compressed RealSense camera topic, and serves both through a small FastAPI service. The browser side shows the camera stream, flight state, attitude, compass, battery, height, and connection information.

## What is in the project

- Live MAVLink telemetry over a WebSocket connection
- MJPEG camera stream from the RealSense topic
- Attitude horizon, compass, armed state, flight mode, battery, height, and position UI
- A mock backend for working on the dashboard without the drone connected
- Reference-image matching and visual-odometry utilities for indoor experiments

## Project layout

```text
backend/            FastAPI and ROS 2 telemetry/video service for the Jetson
frontend/           React + TypeScript dashboard for a Mac browser
visual_odometry/    Small visual-odometry experiments and helpers
```

## Run the dashboard without hardware

Start the mock backend in one terminal:

```bash
cd backend
./run_mock.sh
```

Then start the frontend in another:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The mock backend runs on port `8000` and lets the UI be developed without the Jetson or flight controller.

## Run with the drone

The Jetson needs ROS 2, MAVROS connected to the flight controller, and the RealSense wrapper publishing `/camera/color/image_raw/compressed`.

```bash
cd backend
source /opt/ros/humble/setup.bash
source ~/your_ws/install/setup.bash
./run_jetson.sh
```

Start the frontend on the Mac, then set `JETSON_HOST` and `JETSON_PORT` in browser local storage to the Jetson's LAN address. The dashboard is intended for a closed local network; test connectivity, telemetry, camera feed, and flight-control safety separately before use.

## Current state

The telemetry, camera, mock server, and dashboard pieces are included. This is a ground-station and development tool, not autonomous flight software.
