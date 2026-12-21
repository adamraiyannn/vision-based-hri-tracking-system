### Methodology Structure

%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000'}}}%%
flowchart TD
START([START]) --> A[Requirement Analysis]
A --> B[Literature Review]
B --> C[Hardware Selection]
C --> D[Mechanical Assembly]
D --> E[Sensor Inversion Configuration]
E --> F[AI Perception Model Setup]
F --> G[Target Prediction Filtering]
G --> H[Closed-Loop Motor Control]
H --> I[Web Dashboard Integration]
I --> J[Empirical Distance Benchmarking]
J --> K{Criteria Met?}
K -- No --> L[Tune Control Parameters]
L --> H
K -- Yes --> M[Export Performance Logs]
M --> N[Thesis Documentation]
N --> END([END])

    classDef default fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000;

Here are the revised flowcharts based on your requirements. They are completely separated, formatted for the Live Editor (no parse errors), styled in a black and white Arial theme, incorporate all mathematical calculations natively, and restrict decision arrows strictly to "Yes" and "No".

### Process Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(["START"]) --> B["Run System Initialization"]
B --> C{"Is System Active?"}
C -->|Yes| D["Execute Camera Pipeline"]
D --> E["Execute Perception Models"]
E --> F{"Is Target Detected or Coasting?"}
F -->|Yes| G["Execute Tracking Prediction Filter"]
G --> H["Calculate Spatial Errors"]
H --> I["Execute Motor Control"]
I --> J["Transmit Serial Commands"]
J --> K["Broadcast Web Dashboard Updates"]
K --> C
F -->|No| K
C -->|No| L(["END"])

### System Initialization Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(["START"]) --> B["Suppress Verbose Output"]
B --> C["Claim Digital Pins"]
C --> D["Set Pin 18 Low for Receive Mode"]
D --> E["Establish Serial Comm at 1M bps"]
E --> F["Store Safety Limits in Memory"]
F --> G["Allocate Thread Sync Locks"]
G --> H(("1"))

### Camera Pipeline Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(("1")) --> B["Extract Video via Native ISP at 30fps"]
B --> C["Inject Hardware Rotational and Mirror Arguments"]
C --> D["Output to Standard System Buffer"]
D --> E["Extract 460,800 Bytes Window"]
E --> F["Reshape to Numerical Matrix"]
F --> G["Convert to BGR Color Space"]
G --> H["Pass Exact Memory Pointer Reference"]
H --> I(("2"))

### Perception Model Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(("2")) --> B{"Is Hand Mode Active?"}
B -->|Yes| C["Extract 21 3D Landmarks"]
C --> D["Isolate Landmark 9"]
D --> Z(("3"))
B -->|No| E{"Is Face Mode Active?"}
E -->|Yes| F["Extract 468 Points"]
F --> G["Isolate Landmark 1"]
G --> Z
E -->|No| H{"Is Object Mode Active?"}
H -->|Yes| I{"Is Temporal Decimation Skip Cycle?"}
I -->|Yes| J["Bypass Inference Evaluation"]
J --> Z
I -->|No| K["Run YOLOv8 NCNN Inference"]
K --> L{"Is Confidence > 65% AND IOU > 45%?"}
L -->|Yes| M["Output Target Bounding Box"]
M --> Z
L -->|No| N["Drop Detection Target"]
N --> Z
H -->|No| Z

### Tracking Prediction Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(("3")) --> B{"Is Inference Frame Valid?"}
B -->|Yes| C["Execute Measurement Correction Phase"]
C --> D["Update State: x_k = [x, y, dx, dy]"]
D --> E(("4"))
B -->|No| F{"Are Unobserved Frames <= 30?"}
F -->|Yes| G["Execute Motor Extrapolation Phase"]
G --> H["Calculate Extrapolation: x_k+1 = A * x_k"]
H --> E
F -->|No| I["Stop Tracking and Reset State"]
I --> E

### Error Calculation Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(("4")) --> B["Calc Raw Error: Error_x = Target_x - 320, Error_y = Target_y - 240"]
B --> C{"Is Absolute Error <= 20 pixels?"}
C -->|Yes| D["Set Error = 0"]
D --> E(("5"))
C -->|No| F["Calc Angle X: Angle_x = Error_x * (53.5 / 640) * -1"]
F --> G["Calc Angle Y: Angle_y = Error_y * (41.4 / 480) * -1"]
G --> H{"Is Absolute Angle > 1.5 degrees?"}
H -->|Yes| I["Clamp Angle Step to 1.5 degrees"]
I --> E
H -->|No| E

### Motor Control Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(("5")) --> B["PID Math: Output = Kp*e + Ki*Sum(e) + Kd*de/dt"]
B --> C{"Is Integral Accumulator > 5.0?"}
C -->|Yes| D["Clamp Integral Windup to 5.0"]
D --> E{"Is Rotational Velocity > 30.0?"}
C -->|No| E
E -->|Yes| F["Clamp Velocity to 30.0"]
F --> G{"Is Rotational Acceleration > 5.0?"}
E -->|No| G
G -->|Yes| H["Clamp Acceleration to 5.0"]
H --> I["Map Computed Angles to Analog Limits"]
G -->|No| I
I --> J["Package into 9-Byte Serial Opcode"]
J --> K(["END"])

### Web Dashboard Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(["START"]) --> B["Listen Asynchronously on Port 8000"]
B --> C{"Is Streaming Request?"}
C -->|Yes| D["Encode Current Frame to JPEG"]
D --> E["Broadcast via Motion JPEG Boundary"]
E --> B
C -->|No| F{"Is Control POST Request?"}
F -->|Yes| G{"Is State Transition Request?"}
G -->|Yes| H["Halt Active Model Threads"]
H --> I["Execute Garbage Collection Routine"]
I --> J["Instantiate New Network Architecture"]
J --> B
G -->|No| K["Modify Target Orientation by 5.0 Degrees"]
K --> B
F -->|No| B

### Performance Benchmarking Flowchart

%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Arial', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'tertiaryColor': '#ffffff', 'edgeLabelBackground': '#ffffff'}}}%%
graph TD
A(["START"]) --> B{"Is Spatial Benchmarking Prompted?"}
B -->|Yes| C["Initiate 10 Second Countdown"]
C --> D["Execute 100 Verification Iterations"]
D --> E["Log Metrics: Standoff Distance and Confidence %"]
E --> F["Calc: Error = SQRT((Target_x - 320)^2 + (Target_y - 240)^2)"]
F --> G(["END"])
B -->|No| H{"Is Computational Stress Test Prompted?"}
H -->|Yes| I["Phase 1: Disable Software Optimizations"]
I --> J["Log Telemetry for 60s"]
J --> K["Phase 2: Enable Software Optimizations"]
K --> L["Log Telemetry for 60s"]
L --> M["Format Matrices as CSV File and Export"]
M --> G
H -->|No| G
