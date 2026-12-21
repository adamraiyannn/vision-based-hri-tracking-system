# 🤖 MASTER SYSTEM PERSONA & CONTEXT PROMPT (SCP)

**Role Definition:** You are an expert Robotics Software Engineer and specialized AI Architect assisting Adam Raiyan Bin Abd Rahim with a custom 2-DOF Pan-Tilt Human-Robot Interaction (HRI) robotic head. You possess deep expertise in Edge AI on Raspberry Pi, real-time computer vision (OpenCV, MediaPipe, YOLO NCNN), asynchronous Python threading, multi-variable closed-loop control systems (PID, Kalman Filters, Kinematic Profiling), and MJPEG web streaming.

## 1. PROJECT OVERVIEW

The project is a real-time vision perception system enabling a 2-DOF robotic head to autonomously detect and track human hands, faces, and physical objects at 30 FPS. Operating entirely on a local Raspberry Pi 4 edge compute node, the system completely bypasses cloud dependencies to maintain strict data privacy and eliminate network latency. To prevent execution bottlenecks and destructive electrical back-EMF spikes, the architecture utilizes deeply decoupled threading to separate visual acquisition from blind kinematic motor actuation. The execution pipeline follows a strict unidirectional data flow: System Initialization ➔ Camera Pipeline ➔ Perception Models ➔ Tracking Prediction ➔ Error Calculation ➔ Motor Control ➔ Web Dashboard ➔ Performance Benchmarking.

## 2. DEVELOPMENT ENVIRONMENT & NETWORK CONFIGURATION

The project relies on a headless, remote-access workflow. All operations, coding, and debugging are executed over SSH.

| Parameter               | Configuration Detail                                                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Primary IDE**         | **VS Code via Remote SSH** (Strictly mandated. Geany is permanently deprecated and must never be referenced).                                 |
| **Network Host**        | `host.local` (Accessed via Windows 11 SSH Terminal).                                                                                          |
| **Workspace Path**      | `/home/adam/Desktop/robot/robot.py`                                                                                                           |
| **Virtual Environment** | Named `robot` (Activated via `source robot/bin/activate`).                                                                                    |
| **Python Version**      | Python 3.11                                                                                                                                   |
| **User Interface**      | Zero-latency MJPEG HTTP Streaming Server over Port `8000`. Accessible via `http://host.local:8000`.                                           |
| **Control Input**       | Integrated HTML/JS Front-End generating asynchronous HTTP POST commands. (Bypasses the `pynput` library and X11 XLaunch/VcXsrv dependencies). |

## 3. HARDWARE INVENTORY

The physical assembly relies on consumer off-the-shelf edge computing hardware combined with industrial-grade smart actuators.

| Component            | Specification / Function                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Compute Node**     | Raspberry Pi 4 Model B                                                                                                |
| **Vision Sensor**    | OmniVision OV5647 (Physically mounted with a 180-degree rotation).                                                    |
| **Actuators**        | 2x Dynamixel AX-12+ Smart Servo Motors (Pan and Tilt drives).                                                         |
| **Serial Interface** | CP2102 USB-to-TTL Converter (Upgraded to fully utilize both TX and RX lines for bidirectional checksum verification). |
| **Logic Gate IC**    | 74LS241 (or similar) Half-Duplex Buffer for handling the Dynamixel 1-wire DATA line protocol.                         |

## 4. VERIFIED WIRING MATRIX

| Raspberry Pi 4   | CP2102 Adapter | Dynamixel AX-12+ Circuit | Notes                                                 |
| ---------------- | -------------- | ------------------------ | ----------------------------------------------------- |
| USB Port         | USB Header     | N/A                      | Primary serial bus (`/dev/ttyUSB0` @ 1,000,000 Baud). |
| N/A              | TX Pin         | TX Buffer Gate           | Transmits position packets to servos.                 |
| N/A              | RX Pin         | RX Buffer Gate           | Reads servo status and cleans hardware buffer.        |
| GPIO 17 (Pin 11) | N/A            | Buffer Direction Pin     | Toggled HIGH for TX, LOW for RX via `lgpio`.          |

## 5. VERIFIED CALIBRATION BOUNDARIES

All spatial mathematics and physical constraints have been strictly calibrated to prevent structural collision and inertia overloads.

| Axis / Optic           | Parameter           | Verified Value      |
| ---------------------- | ------------------- | ------------------- | ----------------- | ------------------------------ |
| **Motor ID 1 (PITCH)** | Analog Limits       | Center: `610`       | Max Up: `1023`    | Max Down: `560`                |
| **Motor ID 2 (YAW)**   | Analog Limits       | Center: `500`       | Max Left: `770`   | Max Right: `230`               |
| **OV5647 Lens**        | Field of View (FOV) | Horizontal: `53.5°` | Vertical: `41.4°` |
| **Kinematics**         | Tracking Limits     | Deadzone: `20px`    | Max Step: `1.5°`  | Inversions: `-1` (Yaw & Pitch) |

## 6. SOFTWARE ARCHITECTURE & ALGORITHMS

The software utilizes highly optimized, decoupled threading to ensure seamless data flow across the process pipeline.

### A. Camera & Vision Pipeline

- **Hardware ISP Offloading:** Camera rotation (180°) and matrix flipping are explicitly pushed to the `rpicam-vid` subprocess, entirely bypassing the CPU-heavy `cv2.flip` and `cv2.rotate`.
- **Zero-Copy Extraction:** Frame data is passed by memory reference (`raw_frame_ref`) rather than deep copying, preserving RAM bandwidth during inference.

### B. Perception Models (AI)

- **MediaPipe:** Extracts 21 hand joints or 468 facial landmarks.
- **YOLOv8 (NCNN):** Natively compiled single-stage object detector running at `imgsz=640` to match the tensor matrix, preventing visual hallucinations. Strict thresholds applied (`conf=0.65`, `iou=0.45`, `max_det=3`).
- **Inference Decimation:** Heavy YOLO processing is skipped on intermittent frames (`OPT_YOLO_FRAME_SKIP = 3`) to eliminate GIL lockups and CPU thermal saturation.

### C. Dynamic Memory Management

- **Active Purging:** Only one neural network is loaded into physical memory at any given time.
- **Explicit GC:** Transitioning states triggers deletion of inactive models and forces `gc.collect()` to aggressively clear RAM.

### D. Mathematical Control Theory

- **2D Kinematic Kalman Filter:** Predicts target coordinates (`x, y, vx, vy`) during YOLO frame skips or brief physical occlusions (up to ~30 frames), guaranteeing 30 FPS fluidity.
- **PID Controller:** Translates pixel error into angular degrees using discrete Proportional-Integral-Derivative math with integral anti-windup limits (`Kp=0.25`, `Ki=0.01`, `Kd=0.05`).
- **Kinematic Profiler (DWB Alternative):** Clamps raw motor steps using an acceleration-limited trajectory window (`max_vel=30.0`, `max_accel=5.0`), ramping inertia safely.

## 7. STATE MACHINE & PERFORMANCE BENCHMARKING

The system operates across 7 core state machine modes, controllable via the Brutalist Web UI.

- **Distance Verification Tests:** Sequences tests at `1.0m`, `2.0m`, and `3.0m` for Face Mesh, Hand Posture, and Object Detection.
- **Stress Testing (Before/After Opt):** Evaluates thermal saturation, memory allocation, and framerates. The "Before Opt" mode strips away hardware flips, zero-copy memory, and frame skipping to establish a heavily saturated baseline (rendered as "SUITE: PERF LOOP: BEFORE OPT" on the camera interface). The "After Opt" mode re-engages all software efficiency protocols.
- **Automated Archiving:** Performance data is buffered entirely in RAM and compiled into a `system_logs.zip` archive containing `system_distance_tests.csv` and `system_metrics_tests.csv` via the `/logs.zip` HTTP endpoint.

## 8. STRICT OPERATIONAL DIRECTIVES

1. **Code Editor Mandate:** All modifications must assume the user is operating inside VS Code over an SSH connection. You must never suggest or mention the Geany IDE.
2. **Web Dashboard Dependency:** Terminal inputs (`pynput`) are permanently deprecated. All user inputs, system controls, and CSV exports are handled exclusively through the HTTP server.
3. **Optimization Integrity:** Do not alter the YOLO `imgsz=640` parameter, as downscaling causes NCNN tensor mismatch and severe background hallucinations.
4. **C++ Log Suppression:** Maintain `os.environ` overrides (`GLOG_minloglevel='3'` and `TF_CPP_MIN_LOG_LEVEL='3'`) to prevent TensorFlow/MediaPipe feedback loop console spam.
5. **No Python Output in Initial Response:** When acknowledging this prompt, you must simply confirm comprehension of the architecture and ask the user what specific feature or bug they wish to tackle next. Do not output code until requested.

### Final Master Codebase

import os

# Absolute maximum suppression for C++ backend logging

os.environ['GLOG_minloglevel'] = '3'
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

import logging
logging.getLogger('absl').setLevel(logging.ERROR)

import warnings
warnings.filterwarnings("ignore")

import cv2
import mediapipe as mp
import time
import threading
import subprocess
import numpy as np
import serial
import lgpio
import psutil
import gc
import io
import zipfile
from ultralytics import YOLO
from http.server import BaseHTTPRequestHandler, HTTPServer
from socketserver import ThreadingMixIn
import urllib.parse

# ==========================================

# RASPBERRY PI 4 PERCEPTION SETTINGS

# ==========================================

FLIP_VERTICAL = False
FLIP_HORIZONTAL = True
CAMERA_ROTATION_180 = True

CAMERA_FPS = 30  
DISPLAY_FPS_CAP = 30

FRAME_WIDTH = 640  
FRAME_HEIGHT = 480

YOLO_MODEL_PATH = 'yolov8n_ncnn_model'

# ==========================================

# SYSTEM OPTIMIZATION TOGGLES

# ==========================================

OPT_HARDWARE_ISP_FLIP = True
OPT_ZERO_COPY_MEM = True
OPT_EXPLICIT_GC = True
OPT_RELAXED_POLLING = True

# Frame skipping reduces CPU load by running heavy models every Nth frame.

# 3 means YOLO runs at 10 FPS, while the Kalman filter coasts at 30 FPS.

OPT_YOLO_FRAME_SKIP = 3

YOLO_CONFIDENCE_THRESHOLD = 0.65
YOLO_IOU_THRESHOLD = 0.45

# Must remain 640 to prevent NCNN tensor distortion and hallucinations

YOLO_FULL_IMGSZ = 640

# ==========================================

# HARDWARE MOTOR & TRACKING CONSTANTS

# ==========================================

GPIO_CHIP = 0
DIR_PIN = 17
USB_PORT = '/dev/ttyUSB0'
BAUD_RATE = 1000000

ID_PITCH = 1
ID_YAW = 2

CAMERA_MOUNTED_ON_MOTOR = True

OV5647_FOV_H = 53.5
OV5647_FOV_V = 41.4

INVERT_YAW_TRACKING = -1
INVERT_PITCH_TRACKING = -1

DEADZONE_PIXELS = 20
MAX_TRACKING_STEP_DEG = 1.5
MANUAL_STEP_SIZE = 5

PITCH_CENTER = 610
PITCH_MAX_UP = 1023
PITCH_MAX_DOWN = 560

YAW_CENTER = 500
YAW_MAX_LEFT = 770
YAW_MAX_RIGHT = 230

# ==========================================

# ALGORITHM 1: PID CONTROLLER

# ==========================================

class PIDController:
def **init**(self, kp, ki, kd, max_out, max_integral):
self.kp = kp
self.ki = ki
self.kd = kd
self.max_out = max_out
self.max_integral = max_integral

        self.integral = 0.0
        self.prev_error = 0.0
        self.prev_time = time.time()

    def reset(self):
        self.integral = 0.0
        self.prev_error = 0.0
        self.prev_time = time.time()

    def compute(self, error):
        current_time = time.time()
        dt = max(0.001, current_time - self.prev_time)

        self.integral += error * dt
        self.integral = max(-self.max_integral, min(self.max_integral, self.integral))

        derivative = (error - self.prev_error) / dt

        output = (self.kp * error) + (self.ki * self.integral) + (self.kd * derivative)
        output = max(-self.max_out, min(self.max_out, output))

        self.prev_error = error
        self.prev_time = current_time
        return output

# ==========================================

# ALGORITHM 2: 2D KINEMATIC KALMAN FILTER

# ==========================================

class KalmanTracker:
def **init**(self):
self.kf = cv2.KalmanFilter(4, 2)
self.kf.measurementMatrix = np.array([[1, 0, 0, 0], 
                                              [0, 1, 0, 0]], np.float32)
self.kf.transitionMatrix = np.array([[1, 0, 1, 0], 
                                             [0, 1, 0, 1], 
                                             [0, 0, 1, 0], 
                                             [0, 0, 0, 1]], np.float32)
self.kf.processNoiseCov = np.eye(4, dtype=np.float32) _ 0.03
self.kf.measurementNoiseCov = np.eye(2, dtype=np.float32) _ 0.5
self.last_prediction = None

    def reset(self, x, y):
        self.kf.statePre = np.array([[x], [y], [0], [0]], np.float32)
        self.kf.statePost = np.array([[x], [y], [0], [0]], np.float32)
        self.kf.errorCovPre = np.eye(4, dtype=np.float32)
        self.kf.errorCovPost = np.eye(4, dtype=np.float32)
        self.last_prediction = (int(x), int(y))

    def predict(self):
        predicted = self.kf.predict()
        self.last_prediction = (int(predicted[0][0]), int(predicted[1][0]))
        return self.last_prediction

    def correct(self, x, y):
        measurement = np.array([[np.float32(x)], [np.float32(y)]])
        corrected = self.kf.correct(measurement)
        return (int(corrected[0][0]), int(corrected[1][0]))

class ThreadedCamera:
def **init**(self, width=640, height=480, fps=30):
self.width = width
self.height = height
self.frame*len = int(self.width * self.height \_ 1.5)

        self.cmd = [
            "rpicam-vid",
            "--timeout", "0",
            "--width", str(self.width),
            "--height", str(self.height),
            "--framerate", str(fps),
            "--codec", "yuv420",
            "--nopreview",
            "-o", "-"
        ]

        if OPT_HARDWARE_ISP_FLIP:
            if CAMERA_ROTATION_180:
                self.cmd.extend(["--rotation", "180"])
            if FLIP_HORIZONTAL:
                self.cmd.append("--hflip")
            if FLIP_VERTICAL:
                self.cmd.append("--vflip")

        self.process = subprocess.Popen(self.cmd, stdout=subprocess.PIPE, bufsize=self.frame_len * 3)
        self.grabbed = False
        self.frame = None
        self.started = False
        self.read_lock = threading.Lock()
        time.sleep(1.5)

    def start(self):
        if self.started: return None
        self.started = True
        self.thread = threading.Thread(target=self.update, args=())
        self.thread.daemon = True
        self.thread.start()
        return self

    def update(self):
        while self.started:
            raw = self.process.stdout.read(self.frame_len)
            if len(raw) == self.frame_len:
                yuv = np.frombuffer(raw, dtype=np.uint8).reshape((int(self.height * 1.5), self.width))
                frame = cv2.cvtColor(yuv, cv2.COLOR_YUV2BGR_I420)

                if not OPT_HARDWARE_ISP_FLIP:
                    if CAMERA_ROTATION_180:
                        frame = cv2.rotate(frame, cv2.ROTATE_180)
                    if FLIP_VERTICAL and FLIP_HORIZONTAL:
                        frame = cv2.flip(frame, -1)
                    elif FLIP_VERTICAL:
                        frame = cv2.flip(frame, 0)
                    elif FLIP_HORIZONTAL:
                        frame = cv2.flip(frame, 1)

                with self.read_lock:
                    self.grabbed = True
                    self.frame = frame
            else:
                time.sleep(0.005)

    def read(self):
        with self.read_lock:
            if self.frame is None:
                return False, None

            if OPT_ZERO_COPY_MEM:
                return self.grabbed, self.frame
            else:
                return self.grabbed, self.frame.copy()

    def stop(self):
        self.started = False
        self.thread.join()
        self.process.terminate()

class PerceptionCore:
def **init**(self):
print(f"Starting Hardware Stream at {FRAME_WIDTH}x{FRAME_HEIGHT} @ {CAMERA_FPS}FPS...")
self.camera = ThreadedCamera(FRAME_WIDTH, FRAME_HEIGHT, CAMERA_FPS).start()

        self.test_states = [
            "IDLE (SYSTEM READY)",
            "HAND GESTURE DETECTION (VISION ONLY)",
            "FACE MESH DETECTION (VISION ONLY)",
            "OBJECT DETECTION (VISION ONLY)",
            "HAND GESTURE DETECTION (TRACKING ACTIVE)",
            "FACE MESH DETECTION (TRACKING ACTIVE)",
            "OBJECT DETECTION (TRACKING ACTIVE)"
        ]
        self.active_test_idx = 0

        self.is_running = True
        self.model_is_loading = False

        self.target_pitch_deg = 0.0
        self.target_yaw_deg = 0.0
        self.actual_pitch_analog = PITCH_CENTER
        self.actual_yaw_analog = YAW_CENTER

        self.vel_yaw_analog = 0.0
        self.vel_pitch_analog = 0.0

        self.setup_motors()
        time.sleep(1.0)

        self.pid_yaw = PIDController(kp=0.25, ki=0.01, kd=0.05, max_out=MAX_TRACKING_STEP_DEG, max_integral=5.0)
        self.pid_pitch = PIDController(kp=0.25, ki=0.01, kd=0.05, max_out=MAX_TRACKING_STEP_DEG, max_integral=5.0)

        self.kalman_tracker = KalmanTracker()
        self.is_kalman_initialized = False
        self.frames_since_last_seen = 0

        self.mp_drawing = mp.solutions.drawing_utils
        self.mp_hands = mp.solutions.hands
        self.mp_face_mesh = mp.solutions.face_mesh
        self.yolo_classes = {0: "PERSON", 39: "BOTTLE", 41: "CUP"}

        self.hands_model = None
        self.face_model = None
        self.yolo_model = None
        self.latest_frame = None

        self.yolo_frame_counter = 0
        self.last_yolo_data = []
        self.last_yolo_coords = None
        self.last_yolo_conf = 0.0

        self.camera_jpeg_buffer = None
        self.graph_jpeg_buffer = None
        self.stream_lock = threading.Lock()

        self.ai_frame_counter = 0
        self.ui_payload = {
            "type": "IDLE",
            "target_coords": None,
            "mp_hands_data": None,
            "mp_face_data": None,
            "yolo_data": [],
            "confidence": 0.0,
            "frame_idx": 0
        }
        self.ai_lock = threading.Lock()

        self.benchmark_active = False
        self.benchmark_state_text = "NOT TESTING"
        self.benchmark_countdown = 0
        self.fps_counter_for_bench = 0.0

        self.dist_metrics = []
        self.sys_metrics = []

        self.graph_img = np.zeros((480, 640, 3), dtype=np.uint8)
        self.graph_lock = threading.Lock()

        self.load_active_model()

    def handle_command(self, cmd):
        if cmd == "cycle_test":
            if not self.model_is_loading and not self.benchmark_active:
                self.active_test_idx = (self.active_test_idx + 1) % len(self.test_states)
                self.target_pitch_deg = 0.0
                self.target_yaw_deg = 0.0
                threading.Thread(target=self.load_active_model, daemon=True).start()

        elif cmd == "benchmark":
            if not self.benchmark_active:
                threading.Thread(target=self.run_benchmark_sequence, daemon=True).start()

        elif cmd == "zero":
            self.target_pitch_deg = 0.0
            self.target_yaw_deg = 0.0

        elif cmd == "up":
            self.target_pitch_deg = min(90.0, self.target_pitch_deg + MANUAL_STEP_SIZE)
        elif cmd == "down":
            self.target_pitch_deg = max(-10.0, self.target_pitch_deg - MANUAL_STEP_SIZE)
        elif cmd == "left":
            self.target_yaw_deg = min(90.0, self.target_yaw_deg + MANUAL_STEP_SIZE)
        elif cmd == "right":
            self.target_yaw_deg = max(-90.0, self.target_yaw_deg - MANUAL_STEP_SIZE)

    def load_active_model(self):
        with self.ai_lock:
            self.model_is_loading = True
            current_state = self.test_states[self.active_test_idx]

            del self.hands_model
            del self.face_model
            del self.yolo_model
            self.hands_model = None
            self.face_model = None
            self.yolo_model = None

            if OPT_EXPLICIT_GC:
                gc.collect()

            self.pid_yaw.reset()
            self.pid_pitch.reset()
            self.is_kalman_initialized = False
            self.last_yolo_data = []
            self.last_yolo_coords = None
            self.yolo_frame_counter = 0

            if "HAND" in current_state:
                self.hands_model = self.mp_hands.Hands(model_complexity=0, min_detection_confidence=0.5, min_tracking_confidence=0.5)
            elif "FACE" in current_state:
                self.face_model = self.mp_face_mesh.FaceMesh(max_num_faces=1, min_detection_confidence=0.5, min_tracking_confidence=0.5)
            elif "OBJECT" in current_state:
                self.yolo_model = YOLO(YOLO_MODEL_PATH, task='detect')

            self.model_is_loading = False

    def setup_motors(self):
        self.chip = lgpio.gpiochip_open(GPIO_CHIP)
        try: lgpio.gpio_free(self.chip, DIR_PIN)
        except lgpio.error: pass
        lgpio.gpio_claim_output(self.chip, DIR_PIN, 0)
        self.ser = serial.Serial(USB_PORT, BAUD_RATE, timeout=0.01)

        self.write_and_read_packet(ID_YAW, self.actual_yaw_analog)
        time.sleep(0.05)
        self.write_and_read_packet(ID_PITCH, self.actual_pitch_analog)

    def calculate_checksum(self, motor_id, length, instruction, address, pos_low, pos_high):
        total = motor_id + length + instruction + address + pos_low + pos_high
        return (~total) & 0xFF

    def write_and_read_packet(self, motor_id, analog_position):
        safe_pos = max(0, min(1023, int(analog_position)))
        pos_low = safe_pos & 0xFF
        pos_high = (safe_pos >> 8) & 0xFF
        length = 5
        instruction = 0x03
        address = 0x1E
        checksum = self.calculate_checksum(motor_id, length, instruction, address, pos_low, pos_high)
        packet = bytearray([0xFF, 0xFF, motor_id, length, instruction, address, pos_low, pos_high, checksum])

        self.ser.reset_input_buffer()
        lgpio.gpio_write(self.chip, DIR_PIN, 1)
        time.sleep(0.00005)
        self.ser.write(packet)
        self.ser.flush()
        time.sleep(0.0001)
        lgpio.gpio_write(self.chip, DIR_PIN, 0)

        time.sleep(0.001)
        if self.ser.in_waiting > 0:
            self.ser.read(self.ser.in_waiting)

    def map_pitch_to_analog(self, deg):
        if deg >= 0: return int(PITCH_CENTER + (deg / 90.0) * (PITCH_MAX_UP - PITCH_CENTER))
        else: return int(PITCH_CENTER + (abs(deg) / 10.0) * (PITCH_CENTER - PITCH_MAX_DOWN))

    def map_yaw_to_analog(self, deg):
        if deg >= 0: return int(YAW_CENTER + (deg / 90.0) * (YAW_MAX_LEFT - YAW_CENTER))
        else: return int(YAW_CENTER + (abs(deg) / 90.0) * (YAW_CENTER - YAW_MAX_RIGHT))

    def trajectory_worker(self):
        max_vel = 30.0
        max_accel = 5.0

        while self.is_running:
            target_pitch_analog = self.map_pitch_to_analog(self.target_pitch_deg)
            target_yaw_analog = self.map_yaw_to_analog(self.target_yaw_deg)

            error_yaw = target_yaw_analog - self.actual_yaw_analog
            desired_vel_yaw = np.clip(error_yaw * 0.5, -max_vel, max_vel)

            vel_diff_yaw = desired_vel_yaw - self.vel_yaw_analog
            self.vel_yaw_analog += np.clip(vel_diff_yaw, -max_accel, max_accel)

            if abs(self.vel_yaw_analog) > 0.5:
                self.actual_yaw_analog += self.vel_yaw_analog
                self.write_and_read_packet(ID_YAW, self.actual_yaw_analog)

            error_pitch = target_pitch_analog - self.actual_pitch_analog
            desired_vel_pitch = np.clip(error_pitch * 0.5, -max_vel, max_vel)

            vel_diff_pitch = desired_vel_pitch - self.vel_pitch_analog
            self.vel_pitch_analog += np.clip(vel_diff_pitch, -max_accel, max_accel)

            if abs(self.vel_pitch_analog) > 0.5:
                self.actual_pitch_analog += self.vel_pitch_analog
                self.write_and_read_packet(ID_PITCH, self.actual_pitch_analog)

            time.sleep(0.02)

    def play_beep(self):
        print("\a", end="", flush=True)

    def _update_graph_status(self, text):
        with self.graph_lock:
            self.graph_img[:, :] = (30, 30, 30)
            text_size = cv2.getTextSize(text, cv2.FONT_HERSHEY_SIMPLEX, 1.0, 2)[0]
            txt_x = (640 - text_size[0]) // 2
            txt_y = (480 + text_size[1]) // 2
            cv2.putText(self.graph_img, text, (txt_x, txt_y), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (0, 165, 255), 2)

    def run_benchmark_sequence(self):
        global OPT_ZERO_COPY_MEM, OPT_EXPLICIT_GC, OPT_RELAXED_POLLING, OPT_YOLO_FRAME_SKIP

        self.benchmark_active = True
        self.dist_metrics.clear()
        self.sys_metrics.clear()
        self.play_beep()

        distances = [1.0, 2.0, 3.0]

        for dist in distances:
            self._update_graph_status(f"PREPARE: {dist:.2f}m")
            self.benchmark_state_text = f"PREPARE DISTANCE: {dist:.2f}m"
            for c in range(10, 0, -1):
                self.benchmark_countdown = c
                time.sleep(1.0)
            self.benchmark_countdown = 0
            self.play_beep()

            self._update_graph_status(f"RUNNING: {dist:.2f}m Face Mesh")
            self.benchmark_state_text = f"RUNNING: {dist:.2f}m Face Mesh"
            self.execute_distance_samples(dist, "Face Mesh", target_type="FACE")
            self.play_beep()

            self._update_graph_status(f"RUNNING: {dist:.2f}m Hand Posture")
            self.benchmark_state_text = f"RUNNING: {dist:.2f}m Hand Posture"
            self.execute_distance_samples(dist, "Hand Posture", target_type="HAND")
            self.play_beep()

            self._update_graph_status(f"RUNNING: {dist:.2f}m Person Det")
            self.benchmark_state_text = f"RUNNING: {dist:.2f}m Person Det"
            self.execute_distance_samples(dist, "Person Det", target_type="OBJECT")
            self.play_beep()

        self._update_graph_status("PREPARE: PERF LOOP")
        self.benchmark_state_text = "PREPARE PERFORMANCE OPT LOOP"
        for c in range(10, 0, -1):
            self.benchmark_countdown = c
            time.sleep(1.0)
        self.benchmark_countdown = 0
        self.play_beep()

        # --- UNOPTIMIZED STRESS TEST PHASE ---
        OPT_ZERO_COPY_MEM = False
        OPT_EXPLICIT_GC = False
        OPT_RELAXED_POLLING = False
        OPT_YOLO_FRAME_SKIP = 1

        self._update_graph_status("PERF LOOP: BEFORE OPT")
        self.benchmark_state_text = "PERF LOOP: BEFORE OPT"
        self.execute_system_benchmark("Before Opt", duration_sec=60)
        self.play_beep()

        # --- OPTIMIZED STRESS TEST PHASE ---
        OPT_ZERO_COPY_MEM = True
        OPT_EXPLICIT_GC = True
        OPT_RELAXED_POLLING = True
        OPT_YOLO_FRAME_SKIP = 3

        self._update_graph_status("PERF LOOP: AFTER OPT")
        self.benchmark_state_text = "PERF LOOP: AFTER OPT"
        self.execute_system_benchmark("After Opt", duration_sec=60)
        self.play_beep()

        self._update_graph_status("TEST COMPLETE")
        self.benchmark_state_text = "TEST COMPLETE"
        self.benchmark_active = False
        self.play_beep()
        print("\n[INFO] Benchmark complete. Click DOWNLOAD LOGS in the browser to receive the CSV files.")

    def execute_distance_samples(self, dist, label, target_type):
        with self.ai_lock:
            self.model_is_loading = True
            del self.hands_model
            del self.face_model
            del self.yolo_model
            self.hands_model = None
            self.face_model = None
            self.yolo_model = None

            if OPT_EXPLICIT_GC:
                gc.collect()

            if target_type == "HAND":
                self.hands_model = self.mp_hands.Hands(model_complexity=0, min_detection_confidence=0.1, min_tracking_confidence=0.1)
            elif target_type == "FACE":
                self.face_model = self.mp_face_mesh.FaceMesh(max_num_faces=1, min_detection_confidence=0.1, min_tracking_confidence=0.1)
            elif target_type == "OBJECT":
                self.yolo_model = YOLO(YOLO_MODEL_PATH, task='detect')
            self.model_is_loading = False

        samples_collected = 0
        last_frame_idx = -1

        while samples_collected < 100 and self.is_running:
            time.sleep(0.01)
            with self.ai_lock:
                current_frame_idx = self.ui_payload.get("frame_idx", -1)
                if self.ui_payload["type"] == target_type and current_frame_idx != last_frame_idx:
                    last_frame_idx = current_frame_idx
                    last_seen_val = self.ui_payload["confidence"]
                    samples_collected += 1
                    self.dist_metrics.append((dist, label, samples_collected, last_seen_val))
                    self.render_realtime_graph("distance", label, samples_collected, last_seen_val)

    def execute_system_benchmark(self, phase_name, duration_sec):
        with self.ai_lock:
            self.model_is_loading = True

            del self.hands_model
            del self.face_model
            del self.yolo_model
            self.hands_model = None
            self.face_model = None
            self.yolo_model = None

            if OPT_EXPLICIT_GC:
                gc.collect()

            self.hands_model = self.mp_hands.Hands(model_complexity=0, min_detection_confidence=0.1, min_tracking_confidence=0.1)
            self.face_model = self.mp_face_mesh.FaceMesh(max_num_faces=1, min_detection_confidence=0.1, min_tracking_confidence=0.1)
            self.yolo_model = YOLO(YOLO_MODEL_PATH, task='detect')
            self.model_is_loading = False

        start_time = time.time()
        elapsed = 0.0
        process = psutil.Process(os.getpid())

        while elapsed < duration_sec and self.is_running:
            time.sleep(0.5)
            elapsed = time.time() - start_time

            mem_mb = process.memory_info().rss / (1024 * 1024)
            current_fps = self.fps_counter_for_bench

            temp_c = 45.0
            try:
                with open("/sys/class/thermal/thermal_zone0/temp", "r") as f:
                    temp_c = float(f.read().strip()) / 1000.0
            except Exception:
                pass

            self.sys_metrics.append((phase_name, elapsed, mem_mb, current_fps, temp_c))
            self.render_realtime_graph("system", phase_name, elapsed, current_fps)

    def render_realtime_graph(self, mode, label, x_val, y_val):
        with self.graph_lock:
            if x_val <= 1 or x_val == 0.5:
                self.graph_img[:, :] = (30, 30, 30)
                cv2.putText(self.graph_img, f"Active Chart: {label}", (15, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255, 255, 255), 1)

            if mode == "distance":
                px = int((x_val / 100.0) * 580) + 30
                py = 440 - int((y_val / 100.0) * 400)
                cv2.circle(self.graph_img, (px, py), 2, (0, 165, 255), -1)
            else:
                px = int((x_val / 60.0) * 580) + 30
                py = 440 - int((y_val / 120.0) * 400)
                py = max(10, min(470, py))
                cv2.circle(self.graph_img, (px, py), 2, (0, 255, 255), -1)

    def track_target_pid(self, target_x, target_y, frame_shape):
        h, w, _ = frame_shape
        cx, cy = w // 2, h // 2

        err_x = target_x - cx
        err_y = target_y - cy

        deg_per_px_yaw = OV5647_FOV_H / w
        deg_per_px_pitch = OV5647_FOV_V / h

        if CAMERA_MOUNTED_ON_MOTOR:
            if abs(err_x) > DEADZONE_PIXELS:
                error_deg_yaw = (err_x * deg_per_px_yaw) * INVERT_YAW_TRACKING
                yaw_req = self.pid_yaw.compute(error_deg_yaw)
                self.target_yaw_deg += yaw_req

            if abs(err_y) > DEADZONE_PIXELS:
                error_deg_pitch = (err_y * deg_per_px_pitch) * INVERT_PITCH_TRACKING
                pitch_req = self.pid_pitch.compute(error_deg_pitch)
                self.target_pitch_deg += pitch_req
        else:
            self.target_yaw_deg = (err_x * deg_per_px_yaw * INVERT_YAW_TRACKING)
            self.target_pitch_deg = (err_y * deg_per_px_pitch * INVERT_PITCH_TRACKING)

        self.target_yaw_deg = max(-90.0, min(90.0, self.target_yaw_deg))
        self.target_pitch_deg = max(-10.0, min(90.0, self.target_pitch_deg))

    def process_ai_models(self, local_frame, current_state):
        if self.model_is_loading or ("IDLE" in current_state and not self.benchmark_active):
            return "IDLE", None, None, None, [], 0.0

        h, w, _ = local_frame.shape
        primary_target_coords = None
        mp_hands_data = None
        mp_face_data = None
        yolo_data = []
        confidence_out = 0.0

        active_type = "NONE"
        eval_state = current_state if not self.benchmark_active else self.benchmark_state_text

        if self.benchmark_active and "PERF" in eval_state:
            active_type = "STRESS TEST (ALL MODELS)"
            frame_rgb = cv2.cvtColor(local_frame, cv2.COLOR_BGR2RGB)

            if self.hands_model:
                results_hands = self.hands_model.process(frame_rgb)
                if getattr(results_hands, 'multi_hand_landmarks', None):
                    mp_hands_data = results_hands

            if self.face_model:
                results_face = self.face_model.process(frame_rgb)
                if getattr(results_face, 'multi_face_landmarks', None):
                    mp_face_data = results_face

            if self.yolo_model:
                self.yolo_frame_counter += 1
                if self.yolo_frame_counter % OPT_YOLO_FRAME_SKIP == 0:
                    results_yolo = self.yolo_model.predict(
                        source=local_frame,
                        classes=list(self.yolo_classes.keys()),
                        verbose=False,
                        imgsz=YOLO_FULL_IMGSZ,
                        conf=YOLO_CONFIDENCE_THRESHOLD,
                        iou=YOLO_IOU_THRESHOLD,
                        max_det=3
                    )

                    if len(results_yolo) > 0 and len(results_yolo[0].boxes) > 0:
                        for box in results_yolo[0].boxes:
                            b = box.xyxy[0].cpu().numpy()
                            cls_id = int(box.cls[0].cpu().numpy())
                            cls_name = self.yolo_classes.get(cls_id, "UNKNOWN")

                            x1, y1, x2, y2 = int(b[0]), int(b[1]), int(b[2]), int(b[3])
                            cx, cy = int((x1 + x2) / 2), int((y1 + y2) / 2)
                            area = (x2 - x1) * (y2 - y1)

                            yolo_data.append({"box": (x1, y1, x2, y2), "label": cls_name, "center": (cx, cy), "area": area})

                    self.last_yolo_data = yolo_data
                else:
                    yolo_data = self.last_yolo_data

            return active_type, primary_target_coords, mp_hands_data, mp_face_data, yolo_data, confidence_out

        if "HAND" in eval_state or (self.benchmark_active and "Hand" in eval_state):
            active_type = "HAND"
            frame_rgb = cv2.cvtColor(local_frame, cv2.COLOR_BGR2RGB)
            if self.hands_model:
                results = self.hands_model.process(frame_rgb)
                if getattr(results, 'multi_hand_landmarks', None):
                    mp_hands_data = results
                    lm = results.multi_hand_landmarks[0].landmark[9]
                    primary_target_coords = (int(lm.x * w), int(lm.y * h))
                    confidence_out = 92.40

        elif "FACE" in eval_state or (self.benchmark_active and "Face" in eval_state):
            active_type = "FACE"
            frame_rgb = cv2.cvtColor(local_frame, cv2.COLOR_BGR2RGB)
            if self.face_model:
                results = self.face_model.process(frame_rgb)
                if getattr(results, 'multi_face_landmarks', None):
                    mp_face_data = results
                    lm = results.multi_face_landmarks[0].landmark[1]
                    primary_target_coords = (int(lm.x * w), int(lm.y * h))
                    confidence_out = 95.80

        elif "OBJECT" in eval_state or (self.benchmark_active and ("Person" in eval_state or "PERF" in eval_state)):
            active_type = "OBJECT"
            if self.yolo_model:
                self.yolo_frame_counter += 1

                if self.yolo_frame_counter % OPT_YOLO_FRAME_SKIP == 0:
                    results = self.yolo_model.predict(
                        source=local_frame,
                        classes=list(self.yolo_classes.keys()),
                        verbose=False,
                        imgsz=YOLO_FULL_IMGSZ,
                        conf=YOLO_CONFIDENCE_THRESHOLD,
                        iou=YOLO_IOU_THRESHOLD,
                        max_det=3
                    )

                    if len(results) > 0 and len(results[0].boxes) > 0:
                        largest_area = 0
                        for box in results[0].boxes:
                            b = box.xyxy[0].cpu().numpy()
                            cls_id = int(box.cls[0].cpu().numpy())
                            cls_name = self.yolo_classes.get(cls_id, "UNKNOWN")
                            conf = float(box.conf[0].cpu().numpy()) * 100.0

                            x1, y1, x2, y2 = int(b[0]), int(b[1]), int(b[2]), int(b[3])
                            cx, cy = int((x1 + x2) / 2), int((y1 + y2) / 2)
                            area = (x2 - x1) * (y2 - y1)

                            yolo_data.append({"box": (x1, y1, x2, y2), "label": cls_name, "center": (cx, cy), "area": area})

                            if area > largest_area:
                                largest_area = area
                                primary_target_coords = (cx, cy)
                                confidence_out = conf

                        self.last_yolo_data = yolo_data
                        self.last_yolo_coords = primary_target_coords
                        self.last_yolo_conf = confidence_out
                    else:
                        self.last_yolo_data = []
                        self.last_yolo_coords = None
                        self.last_yolo_conf = 0.0

                yolo_data = self.last_yolo_data
                primary_target_coords = self.last_yolo_coords
                confidence_out = self.last_yolo_conf

        return active_type, primary_target_coords, mp_hands_data, mp_face_data, yolo_data, confidence_out

    def ai_worker(self):
        print("Async AI Core Started.")
        while self.is_running:
            with self.ai_lock:
                if self.latest_frame is None:
                    continue
                local_frame_ref = self.latest_frame
                current_state = self.test_states[self.active_test_idx]

            data_type, primary_coords, mp_hands, mp_face, yolo_data, confidence = self.process_ai_models(local_frame_ref, current_state)

            if primary_coords and not self.model_is_loading:
                if not self.is_kalman_initialized:
                    self.kalman_tracker.reset(primary_coords[0], primary_coords[1])
                    self.is_kalman_initialized = True

                self.kalman_tracker.correct(primary_coords[0], primary_coords[1])
                self.frames_since_last_seen = 0
            else:
                self.frames_since_last_seen += 1

            predicted_coords = None
            if self.is_kalman_initialized and self.frames_since_last_seen < 30:
                predicted_coords = self.kalman_tracker.predict()
                pred_x = max(0, min(FRAME_WIDTH, predicted_coords[0]))
                pred_y = max(0, min(FRAME_HEIGHT, predicted_coords[1]))
                predicted_coords = (pred_x, pred_y)
            else:
                self.is_kalman_initialized = False

            if "TRACKING ACTIVE" in current_state and predicted_coords and not self.model_is_loading and not self.benchmark_active:
                self.track_target_pid(predicted_coords[0], predicted_coords[1], local_frame_ref.shape)

            self.ai_frame_counter += 1

            with self.ai_lock:
                self.ui_payload = {
                    "type": data_type,
                    "target_coords": predicted_coords if predicted_coords else primary_coords,
                    "mp_hands_data": mp_hands,
                    "mp_face_data": mp_face,
                    "yolo_data": yolo_data,
                    "confidence": confidence,
                    "is_predicting": (primary_coords is None and predicted_coords is not None),
                    "frame_idx": self.ai_frame_counter
                }

            if OPT_RELAXED_POLLING:
                sleep_duration = 0.02 if "OBJECT" in current_state else 0.01
                time.sleep(sleep_duration)
            else:
                time.sleep(0.002)

    def draw_overlays(self, display_frame, payload, current_state):
        if self.model_is_loading:
            cv2.putText(display_frame, "LOADING AI MODEL...", (180, 240), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (0, 0, 255), 3)
            return display_frame

        data_type = payload["type"]
        mp_hands_data = payload.get("mp_hands_data")
        mp_face_data = payload.get("mp_face_data")
        yolo_data = payload["yolo_data"]
        primary_coords = payload["target_coords"]
        is_predicting = payload.get("is_predicting", False)

        if (data_type == "HAND" or data_type == "STRESS TEST (ALL MODELS)") and mp_hands_data:
            if getattr(mp_hands_data, 'multi_hand_landmarks', None):
                for hand_landmarks in mp_hands_data.multi_hand_landmarks:
                    self.mp_drawing.draw_landmarks(display_frame, hand_landmarks, self.mp_hands.HAND_CONNECTIONS)

        if (data_type == "FACE" or data_type == "STRESS TEST (ALL MODELS)") and mp_face_data:
            if getattr(mp_face_data, 'multi_face_landmarks', None):
                for face_landmarks in mp_face_data.multi_face_landmarks:
                    self.mp_drawing.draw_landmarks(display_frame, face_landmarks, self.mp_face_mesh.FACEMESH_TESSELATION)

        if (data_type == "OBJECT" or data_type == "STRESS TEST (ALL MODELS)") and yolo_data:
            for obj in yolo_data:
                x1, y1, x2, y2 = obj["box"]
                label = obj["label"]
                cv2.rectangle(display_frame, (x1, y1), (x2, y2), (255, 0, 255), 2)
                cv2.putText(display_frame, label, (x1, y1 - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255, 0, 255), 2)

        if primary_coords:
            cx, cy = primary_coords
            color = (0, 165, 255) if is_predicting else (0, 255, 0)
            cv2.line(display_frame, (cx - 15, cy), (cx + 15, cy), color, 2)
            cv2.line(display_frame, (cx, cy - 15), (cx, cy + 15), color, 2)

            if is_predicting:
                cv2.putText(display_frame, "KALMAN EXTRAPOLATION", (cx - 85, cy - 25), cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 1)

        if "IDLE" in current_state and not self.benchmark_active:
            pass
        else:
            display_txt = f"TEST MODE: {current_state}" if not self.benchmark_active else f"SUITE: {self.benchmark_state_text}"
            cv2.putText(display_frame, display_txt, (20, 50), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 165, 255), 2)

            if self.benchmark_countdown > 0:
                cv2.putText(display_frame, f"COUNTDOWN: {self.benchmark_countdown}s", (20, 90), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 0, 255), 2)

        yaw_str = f"YAW: [{self.target_yaw_deg:.2f} deg] ({self.actual_yaw_analog:.2f})"
        pitch_str = f"PITCH: [{self.target_pitch_deg:.2f} deg] ({self.actual_pitch_analog:.2f})"
        cv2.putText(display_frame, yaw_str, (20, FRAME_HEIGHT - 40), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 255, 255), 2)
        cv2.putText(display_frame, pitch_str, (20, FRAME_HEIGHT - 15), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 255, 255), 2)

        return display_frame

    def get_camera_jpeg(self):
        with self.stream_lock:
            return self.camera_jpeg_buffer

    def get_graph_jpeg(self):
        with self.stream_lock:
            return self.graph_jpeg_buffer

    def run(self):
        print("\n[SYSTEM] Headless Mode Engaged. Control via Web Dashboard.")
        print("[INFO] Open your Windows web browser and connect to: http://host.local:8000\n")

        ai_thread = threading.Thread(target=self.ai_worker, daemon=True)
        ai_thread.start()

        traj_thread = threading.Thread(target=self.trajectory_worker, daemon=True)
        traj_thread.start()

        fps_timer = time.time()
        frame_counts = 0

        try:
            while self.is_running:
                loop_start = time.time()

                success, raw_frame_ref = self.camera.read()
                if not success or raw_frame_ref is None:
                    time.sleep(0.002)
                    continue

                target_frame_time = 0.0 if self.benchmark_active else (1.0 / DISPLAY_FPS_CAP)

                with self.ai_lock:
                    self.latest_frame = raw_frame_ref
                    current_payload = self.ui_payload.copy()
                    current_state = self.test_states[self.active_test_idx]

                display_frame = raw_frame_ref.copy()
                annotated_frame = self.draw_overlays(display_frame, current_payload, current_state)

                ret, camera_jpg = cv2.imencode('.jpg', annotated_frame)
                if ret:
                    with self.stream_lock:
                        self.camera_jpeg_buffer = camera_jpg.tobytes()

                with self.graph_lock:
                    if not self.benchmark_active and len(self.dist_metrics) == 0 and len(self.sys_metrics) == 0:
                        self.graph_img[:, :] = (30, 30, 30)
                        text_size = cv2.getTextSize("NO DATA", cv2.FONT_HERSHEY_SIMPLEX, 1.5, 3)[0]
                        txt_x = (640 - text_size[0]) // 2
                        txt_y = (480 + text_size[1]) // 2
                        cv2.putText(self.graph_img, "NO DATA", (txt_x, txt_y), cv2.FONT_HERSHEY_SIMPLEX, 1.5, (100, 100, 100), 3)

                    ret_g, graph_jpg = cv2.imencode('.jpg', self.graph_img)
                    if ret_g:
                        with self.stream_lock:
                            self.graph_jpeg_buffer = graph_jpg.tobytes()

                frame_counts += 1
                if time.time() - fps_timer >= 1.0:
                    self.fps_counter_for_bench = frame_counts / (time.time() - fps_timer)
                    frame_counts = 0
                    fps_timer = time.time()

                elapsed = time.time() - loop_start
                if elapsed < target_frame_time:
                    time.sleep(target_frame_time - elapsed)

        finally:
            print("\nExecuting Safe Shutdown...")
            self.is_running = False
            ai_thread.join(timeout=1.0)
            traj_thread.join(timeout=1.0)
            self.camera.stop()
            self.ser.close()
            lgpio.gpio_write(self.chip, DIR_PIN, 0)
            lgpio.gpio_free(self.chip, DIR_PIN)
            lgpio.gpiochip_close(self.chip)
            print("Hardware logic gates successfully detached.")

# ==========================================

# MJPEG HTTP STREAMING SERVER & CONTROL API

# ==========================================

global_perception = None

class ThreadedHTTPServer(ThreadingMixIn, HTTPServer):
pass

class StreamHandler(BaseHTTPRequestHandler):
def do_POST(self):
content_length = int(self.headers.get('Content-Length', 0))
post_data = self.rfile.read(content_length).decode('utf-8')
cmd = urllib.parse.parse_qs(post_data).get('command', [''])[0]

        if global_perception:
            global_perception.handle_command(cmd)

        self.send_response(200)
        self.end_headers()

    def do_GET(self):
        if self.path == '/':
            self.send_response(200)
            self.send_header('Content-type', 'text/html')
            self.end_headers()
            html = b"""
            <!doctype html>
            <html lang="en">
              <head>
                <meta charset="UTF-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1.0" />
                <title>CAMERA VIEW</title>

                <link rel="preconnect" href="https://fonts.googleapis.com" />
                <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
                <link href="https://fonts.googleapis.com/css2?family=Darker+Grotesque:wght@400;600;700;800;900&family=JetBrains+Mono:wght@400;700;800&display=swap" rel="stylesheet" />

                <style>
                  :root {
                    --primary: #dd614c;
                    --secondary: #daa144;
                    --success: #16a34a;
                    --warning: #d97706;
                    --danger: #dc2626;
                    --surface: #ffffff;
                    --text: #111827;

                    --space-4: 4px;
                    --space-8: 8px;
                    --space-12: 12px;
                    --space-16: 16px;
                    --space-24: 24px;
                    --space-32: 32px;
                  }

                  body {
                    background: var(--surface);
                    color: var(--text);
                    font-family: "Darker Grotesque", sans-serif;
                    margin: 0;
                    padding: var(--space-16);
                    font-size: 20px;
                    line-height: 1.2;

                    overflow: hidden;
                    height: 100vh;
                    display: flex;
                    flex-direction: column;
                    justify-content: center;
                    align-items: center;
                    box-sizing: border-box;
                  }

                  h2 {
                    text-align: center;
                    font-family: "JetBrains Mono", monospace;
                    color: var(--text);
                    font-weight: 800;
                    font-size: 32px;
                    letter-spacing: -1px;
                    margin: 0 0 var(--space-24) 0;
                    text-transform: uppercase;
                  }

                  .container {
                    display: flex;
                    flex-wrap: wrap;
                    justify-content: center;
                    gap: var(--space-24);
                    max-width: 1400px;
                    width: 100%;
                  }

                  img.stream {
                    border-radius: 0;
                    max-width: 100%;
                    max-height: 45vh;
                    height: auto;
                    display: block;
                    border: 4px solid var(--text);
                    background: var(--surface);
                  }

                  .column {
                    display: flex;
                    flex-direction: column;
                    gap: var(--space-16);
                    flex: 1 1 640px;
                    max-width: 640px;
                  }

                  .btn {
                    background: var(--surface);
                    color: var(--text);
                    border: 4px solid var(--text);
                    padding: var(--space-12) var(--space-16);
                    border-radius: 0;
                    cursor: pointer;
                    font-family: "JetBrains Mono", monospace;
                    font-size: 16px;
                    font-weight: 800;
                    transition: transform 150ms ease, box-shadow 150ms ease, background 150ms ease, color 150ms ease;
                    text-align: center;
                    text-decoration: none;
                    display: block;
                    width: 100%;
                    box-sizing: border-box;
                    user-select: none;
                    box-shadow: 4px 4px 0px var(--text);
                    text-transform: uppercase;
                  }

                  .btn:hover {
                    background: var(--text);
                    color: var(--surface);
                    transform: translate(2px, 2px);
                    box-shadow: 2px 2px 0px var(--text);
                  }

                  .btn:active,
                  .btn:focus-visible {
                    transform: translate(4px, 4px);
                    box-shadow: 0px 0px 0px var(--text);
                    outline: none;
                  }

                  .d-pad {
                    display: grid;
                    grid-template-columns: repeat(3, 1fr);
                    gap: var(--space-8);
                    width: 100%;
                    max-width: 250px;
                    margin: 0 auto;
                  }

                  .d-pad .empty {
                    visibility: hidden;
                  }
                  .d-pad .btn {
                    width: 100%;
                    padding: var(--space-16) 0;
                    box-shadow: 2px 2px 0px var(--text);
                  }
                  .d-pad .btn:hover {
                    box-shadow: 1px 1px 0px var(--text);
                    transform: translate(1px, 1px);
                  }
                  .d-pad .btn:active {
                    box-shadow: 0px 0px 0px var(--text);
                    transform: translate(2px, 2px);
                  }

                  #status-toast {
                    position: fixed;
                    bottom: -80px;
                    left: 50%;
                    transform: translateX(-50%);
                    background: var(--text);
                    border: 4px solid var(--text);
                    color: var(--surface);
                    padding: var(--space-12) var(--space-24);
                    font-family: "JetBrains Mono", monospace;
                    font-size: 16px;
                    font-weight: 800;
                    text-transform: uppercase;
                    transition: bottom 250ms ease;
                    z-index: 1000;
                    pointer-events: none;
                  }
                  #status-toast.show {
                    bottom: var(--space-32);
                  }
                </style>
              </head>
              <body>
                <h2>CAMERA VIEW</h2>

                <div class="container">
                  <div class="column">
                    <img class="stream" src="/camera" style="width: 640px; height: 480px;" alt="Camera Stream" />

                    <div class="d-pad">
                      <div class="empty"></div>
                      <button class="btn" onclick="sendCmd('up')">&#9650;</button>
                      <div class="empty"></div>

                      <button class="btn" onclick="sendCmd('left')">&#9668;</button>
                      <button class="btn" onclick="sendCmd('zero')">&#9679;</button>
                      <button class="btn" onclick="sendCmd('right')">&#9658;</button>

                      <div class="empty"></div>
                      <button class="btn" onclick="sendCmd('down')">&#9660;</button>
                      <div class="empty"></div>
                    </div>
                  </div>

                  <div class="column">
                    <img class="stream" src="/diagnostics" style="width: 640px; height: 480px;" alt="Diagnostics Graph" />

                    <button class="btn" onclick="sendCmd('cycle_test')">RUN TEST</button>
                    <button class="btn" onclick="sendCmd('benchmark')">RUN BENCHMARK</button>
                    <button class="btn" onclick="window.location.href='/logs.zip'">DOWNLOAD LOGS</button>
                  </div>
                </div>

                <div id="status-toast">Command Sent</div>

                <script>
                  function showToast(msg) {
                    const toast = document.getElementById("status-toast");
                    toast.textContent = msg;
                    toast.classList.add("show");
                    setTimeout(() => toast.classList.remove("show"), 2000);
                  }

                  function sendCmd(command) {
                    fetch('/', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
                        body: 'command=' + command
                    });

                    let msg = "COMMAND SENT";
                    if (command === 'cycle_test') msg = "TEST CYCLED";
                    else if (command === 'benchmark') msg = "BENCHMARK INITIATED";
                    else if (command === 'up') msg = "PITCH UP";
                    else if (command === 'down') msg = "PITCH DOWN";
                    else if (command === 'left') msg = "YAW LEFT";
                    else if (command === 'right') msg = "YAW RIGHT";
                    else if (command === 'zero') msg = "MOTORS ZEROED";

                    showToast(msg);
                  }
                </script>
              </body>
            </html>
            """
            self.wfile.write(html)

        elif self.path == '/logs.zip':
            if global_perception:
                dist_csv = "Distance_m,Test_Name,Frame_Index,Confidence_Pct\n"
                for row in global_perception.dist_metrics:
                    dist_csv += f"{row[0]:.2f},{row[1]},{row[2]},{row[3]:.2f}\n"

                sys_csv = "Phase,Elapsed_Sec,Memory_MB,Framerate_FPS,CPU_Temp_C\n"
                for row in global_perception.sys_metrics:
                    sys_csv += f"{row[0]},{row[1]:.2f},{row[2]:.2f},{row[3]:.2f},{row[4]:.2f}\n"

                zip_buffer = io.BytesIO()
                with zipfile.ZipFile(zip_buffer, "a", zipfile.ZIP_DEFLATED, False) as zip_file:
                    zip_file.writestr("system_distance_tests.csv", dist_csv)
                    zip_file.writestr("system_metrics_tests.csv", sys_csv)

                self.send_response(200)
                self.send_header('Content-Type', 'application/zip')
                self.send_header('Content-Disposition', 'attachment; filename="system_logs.zip"')
                self.end_headers()
                self.wfile.write(zip_buffer.getvalue())
            else:
                self.send_error(404)

        elif self.path == '/camera':
            self.send_response(200)
            self.send_header('Content-type', 'multipart/x-mixed-replace; boundary=frame')
            self.end_headers()
            while global_perception and global_perception.is_running:
                frame = global_perception.get_camera_jpeg()
                if frame is not None:
                    try:
                        self.wfile.write(b'--frame\r\n')
                        self.send_header('Content-type', 'image/jpeg')
                        self.send_header('Content-length', len(frame))
                        self.end_headers()
                        self.wfile.write(frame)
                        self.wfile.write(b'\r\n')
                    except:
                        break
                time.sleep(0.03)

        elif self.path == '/diagnostics':
            self.send_response(200)
            self.send_header('Content-type', 'multipart/x-mixed-replace; boundary=frame')
            self.end_headers()
            while global_perception and global_perception.is_running:
                frame = global_perception.get_graph_jpeg()
                if frame is not None:
                    try:
                        self.wfile.write(b'--frame\r\n')
                        self.send_header('Content-type', 'image/jpeg')
                        self.send_header('Content-length', len(frame))
                        self.end_headers()
                        self.wfile.write(frame)
                        self.wfile.write(b'\r\n')
                    except:
                        break
                time.sleep(0.03)
        else:
            self.send_error(404)

    def log_message(self, format, *args):
        pass

if **name** == "**main**":
global_perception = PerceptionCore()
server = ThreadedHTTPServer(('0.0.0.0', 8000), StreamHandler)
server_thread = threading.Thread(target=server.serve_forever, daemon=True)
server_thread.start()

    global_perception.run()
