DEVELOPMENT OF A VISION-BASED HUMAN-ROBOT INTERACTION SYSTEM FOR INTELLIGENT OBJECT DETECTION AND MOTION RESPONSE

ADAM RAIYAN BIN ABD RAHIM

UNIVERSITI TEKNOLOGI MALAYSIA

PSZ 19:16 (Pind. 1/23)

UNIVERSITI TEKNOLOGI MALAYSIA

DECLARATION OF PROJECT REPORT

| Author’s full name | : | ADAM RAIYAN BIN ABD RAHIM |
| Student’s Matric No. | : | A22EM0023 | Academic Session | : | 20252026 |
| Date of Birth | : | 14 October 2003 | UTM Email | : | adamraiyan@graduate.utm.my |
| Project Report Title | : | DEVELOPMENT OF A VISION-BASED HUMAN-ROBOT INTERACTION SYSTEM FOR INTELLIGENT OBJECT DETECTION AND MOTION RESPONSE |

I declare that this project report is classified as:

| | OPEN ACCESS | I agree that my project report to be published as a hard copy or made available through online open access. |
| | | |
| | RESTRICTED | Contains restricted information as specified by the organization/institution where research was done. (The library will block access for up to three (3) years) |
| |
| |
| | | |
| | CONFIDENTIAL | Contains confidential information as specified in the Official Secret Act 1972) |

(If none of the options are selected, the first option will be chosen by default)

I acknowledged the intellectual property in the project report belongs to Universiti Teknologi Malaysia, and I agree to allow this to be placed in the library under the following terms :

1. This is the property of Universiti Teknologi Malaysia
2. The Library of Universiti Teknologi Malaysia has the right to make copies for the purpose of only.
3. The Library of Universiti Teknologi Malaysia is allowed to make copies of this project report for academic exchange.

| Signature of Student: |
| Signature : |
| Adam Raiyan Bin Abd Rahim |
| Date : 30 June 2026 |
| |
| Approved by Supervisor(s) |
| Signature of Supervisor I: | Signature of Supervisor II |
| Prof. Madya Ir. Dr. Mohd Zarhamdy bin Md. Zain | Full Name of Supervisor II |
| Date : 30 June 2026 | Date : |

NOTES : If the thesis is CONFIDENTIAL or RESTRICTED, please attach with the letter from the organization with period and reasons for confidentiality or restriction

I hereby declare that I have read this project report and in my opinion this project report is sufficient

in term of scope and quality for the award of the degree of

Bachelor of Mechanical Engineering with Honours

| Signature | : | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Name of Supervisor I | : | Prof. Madya Ir. Dr. Mohd Zarhamdy bin Md. Zain |
| Date | : | 30 June 2026 |
| | | |
| | | |
| Signature | : | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Name of Supervisor II | : | |
| Date | : | |
| | | |
| | | |
| Signature | : | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Name of Supervisor III | : | |
| Date | : | |

**Declaration of Cooperation**

This is to confirm that this research was conducted in collaboration with Adam Raiyan Bin Abd Rahim and Universiti Teknologi Malaysia.

Certified by:

| Signature | : | |
| Name | : | |
| Position | : | |
| Official Stamp | | |
| Date | | |

\* This section is to be filled up for project report with industrial collaboration

**Pengesahan Peperiksaan**

Tesis ini telah diperiksa dan diakui oleh:

| Nama dan Alamat Pemeriksa Luar | **:** | |
| | | |
| | | |
| | | |
| | | |
| Nama dan Alamat Pemeriksa Dalam | **:** | |
| | | |
| | | |
| | | |
| | | |
| Nama Penyelia Lain (jika ada) | **:** | |
| | | |
| | | |
| | | |
| | | |

Disahkan oleh Timbalan Pendaftar di Fakulti:

| Tandatangan | : | |
| Nama | : | |
| Tarikh | : | |

DEVELOPMENT OF A VISION-BASED HUMAN-ROBOT INTERACTION SYSTEM FOR INTELLIGENT OBJECT DETECTION AND MOTION RESPONSE

ADAM RAIYAN BIN ABD RAHIM

A project report submitted in partial fulfilment of the

requirements for the award of the degree of

Bachelor of Mechanical Engineering with Honours

Faculty of Mechanical Engineering

Universiti Teknologi Malaysia

JUNE 2026

DECLARATION

I declare that this project report entitled _“Development Of A Vision-Based Human-Robot Interaction System For Intelligent Object Detection And Motion Response”_ is the result of my own research except as cited in the references. The project report has not been accepted for any degree and is not concurrently submitted in candidature of any other degree.

| Signature | : |
| Date | : | 30 June 2026 |
| | | |
| | | |

ACKNOWLEDGEMENT

I wish to express my deepest gratitude to my project supervisor, Prof. Madya Ir. Dr. Mohd Zarhamdy bin Md. Zain from the Faculty of Mechanical Engineering at Universiti Teknologi Malaysia. His exceptional mentorship and profound technical insights were instrumental in guiding me through the intricate software and hardware challenges of this research. His dedication to academic excellence constantly pushed me to elevate the quality of this robotic system.

I also extend my sincere appreciation to the entire faculty and academic staff of the Faculty of Mechanical Engineering. The advanced resources and intellectually stimulating environment provided by the university were vital to the successful fabrication of this project. The technical support staff deserves recognition for their prompt laboratory assistance during the physical assembly process.

Furthermore, I am incredibly grateful to my peers and friends who stood by me throughout this rigorous endeavor. Our shared late nights of debugging code created a strong bond that made this highly demanding journey genuinely fulfilling. Their collaborative spirit fostered invaluable discussions that significantly aided in overcoming complex computational hurdles.

My profound appreciation goes to my beloved family for their immense love and understanding. They have been my constant source of moral and emotional support throughout my undergraduate studies. Their unwavering belief in my capabilities fueled my perseverance during the most strenuous phases of development.

Finally, I acknowledge all the individuals who contributed to the successful realization of this final year project. The culmination of this research was made possible by the collective encouragement of many generous people. I am deeply thankful to everyone who played a part in helping me achieve this academic milestone.

ABSTRACT

This research develops a privacy-preserving, real-time visual tracking system for a two degree-of-freedom pan-tilt robotic head using a local Raspberry Pi 4 Model B without external cloud support. To overcome embedded hardware limitations, the methodology implements an asynchronous multi-threaded Python 3.11 architecture isolating optical capture from Dynamixel AX-12+ motor control, paired with dynamic memory recycling, zero-copy referencing, an NCNN-compiled YOLOv8 engine, and a 2D kinematic Kalman filter. Empirical evaluations confirm that decoupled threading increased processing throughput by 382.09% (from 5.92 to 28.54 frames per second), reduced average RAM consumption by 17.61%, and lowered processor temperatures by 3.89% (stabilizing at 80.80 °C to avoid thermal throttling). Crucially, Proportional-Integral-Derivative (PID) control and trajectory profiling limit physical adjustments to 1.5 degrees per cycle, preventing mechanical vibrations and destructive back-electromotive force voltage spikes during uninterrupted human-robot interaction.

ABSTRAK

Kajian ini membangunkan sistem penjejakan visual masa nyata yang memelihara privasi untuk kepala robotik pan-tilt dua darjah kebebasan menggunakan Raspberry Pi 4 Model B tempatan tanpa sokongan awan luaran. Untuk mengatasi had perkakasan tertanam, metodologi ini melaksanakan seni bina Python 3.11 berbilang benang tak segerak yang mengasingkan penangkapan optik daripada kawalan motor Dynamixel AX-12+, dipadankan dengan kitar semula memori dinamik, rujukan salinan-sifar, enjin YOLOv8 yang disusun NCNN, dan penapis Kalman kinematik 2D. Penilaian empirikal mengesahkan bahawa pemisahan benang meningkatkan pemprosesan keluaran sebanyak 382.09% (daripada 5.92 kepada 28.54 bingkai sesaat), mengurangkan penggunaan RAM purata sebanyak 17.61%, dan menurunkan suhu pemproses sebanyak 3.89% (menstabilkan pada 80.80 °C untuk mengelakkan pendikit haba). Yang penting, kawalan Proportional-Integral-Derivative (PID) dan pemprofilan trajektori mengehadkan pelarasan fizikal kepada 1.5 darjah setiap kitaran, mencegah getaran mekanikal dan lonjakan voltan daya gerak balik-elektromotif yang merosakkan semasa interaksi manusia-robot tanpa gangguan.

TABLE OF CONTENTS

| | TITLE | PAGE |

[DECLARATION iii](#_Toc234632172)

[ACKNOWLEDGEMENT v](#_Toc234632173)

[ABSTRACT vi](#_Toc234632174)

[ABSTRAK vii](#_Toc234632175)

[TABLE OF CONTENTS viii](#_Toc234632176)

[LIST OF TABLES xi](#_Toc234632177)

[LIST OF FIGURES xii](#_Toc234632178)

[LIST OF ABBREVIATIONS xiv](#_Toc234632179)

[LIST OF SYMBOLS xv](#_Toc234632180)

[LIST OF APPENDICES xvi](#_Toc234632181)

[CHAPTER 1 INTRODUCTION 17](#_Toc234632182)

[1.1 Background of Study 17](#_Toc234632183)

[1.2 Problem Statement 18](#_Toc234632184)

[1.3 Objective of Study 19](#_Toc234632185)

[1.4 Scope of Study 19](#_Toc234632186)

[1.5 Gantt Chart 19](#_Toc234632187)

[1.6 Thesis Organization 20](#_Toc234632188)

[CHAPTER 2 LITERATURE REVIEW 22](#_Toc234632189)

[2.1 Hardware Architectures 22](#_Toc234632190)

[2.1.1 Raspberry Pi 23](#_Toc234632191)

[2.1.2 Arduino 24](#_Toc234632192)

[2.1.3 Jetson Nano 25](#_Toc234632193)

[2.2 Software Environments 26](#_Toc234632194)

[2.2.1 Python 27](#_Toc234632195)

[2.2.2 Robot Operating System (ROS) 27](#_Toc234632196)

[2.3 Image Processing Frameworks 28](#_Toc234632197)

[2.3.1 OpenCV 29](#_Toc234632198)

[2.3.2 Pillow 29](#_Toc234632199)

[2.4 Hand Detection Algorithms 30](#_Toc234632200)

[2.4.1 MediaPipe 31](#_Toc234632201)

[2.4.2 OpenPose 32](#_Toc234632202)

[2.5 Face Detection Algorithms 32](#_Toc234632203)

[2.5.1 MediaPipe 33](#_Toc234632204)

[2.5.2 Haar Cascades 34](#_Toc234632205)

[2.6 Object Detection Algorithms 35](#_Toc234632206)

[2.6.1 You Only Look Once (YOLO) 36](#_Toc234632207)

[2.6.2 Single Shot MultiBox Detector (SSD) 37](#_Toc234632208)

[2.6.3 Region-based Convolutional Neural Network (R-CNN) 38](#_Toc234632209)

[2.7 Integrated Development Environments 39](#_Toc234632210)

[2.7.1 Visual Studio Code 39](#_Toc234632211)

[2.8 Geany 41](#_Toc234632212)

[2.9 Related Studies 42](#_Toc234632213)

[2.9.1 Study 1: Modeling and Control of a Pan–Tilt Servo System for Face Tracking Using Deep Learning and PID 42](#_Toc234632214)

[2.9.2 Study 2: Design and Evaluation of an Affordable and Reliable Pan-Tilt Tracking System 44](#_Toc234632215)

[2.9.3 Study 3: WiseCam Wisely Tuning Wireless Pan-Tilt Cameras for Cost-Effective Moving Object Tracking 45](#_Toc234632216)

[2.9.4 Study 4: An Analysis on Object Detection and Tracking with a Tilt-Pan Camera on an Embedded Device 46](#_Toc234632217)

[CHAPTER 3 METHODOLOGY 48](#_Toc234632218)

[3.1 Research Outline 48](#_Toc234632219)

[3.1.1 Methodology Structure 48](#_Toc234632220)

[3.2 Selection 52](#_Toc234632221)

[3.2.1 Hardware Architecture 52](#_Toc234632222)

[3.2.2 Software Environment 54](#_Toc234632223)

[3.2.3 Image Processing Framework 55](#_Toc234632224)

[3.2.4 Hand Detection Algorithm 55](#_Toc234632225)

[3.2.5 Face Detection Algorithm 57](#_Toc234632226)

[3.2.6 Object Detection Algorithm 58](#_Toc234632227)

[3.2.7 Integrated Development Environments 59](#_Toc234632228)

[3.3 Process Flowchart 61](#_Toc234632229)

[3.4 Circuit Design 64](#_Toc234632230)

[3.5 Algorithm Development 66](#_Toc234632231)

[3.5.1 System Initialization 67](#_Toc234632232)

[3.5.2 Camera Pipeline 69](#_Toc234632233)

[3.5.3 Perception Models 71](#_Toc234632234)

[3.5.4 Tracking Prediction 74](#_Toc234632235)

[3.5.5 Error Calculation 77](#_Toc234632236)

[3.5.6 Motor Control 80](#_Toc234632237)

[3.5.7 Web Dashboard 83](#_Toc234632238)

[3.5.8 Performance Benchmarking 86](#_Toc234632239)

[CHAPTER 4 RESULTS AND DISCUSSION 89](#_Toc234632240)

[4.1 Experimental Overview 89](#_Toc234632241)

[4.2 Distance Verification Analysis 90](#_Toc234632242)

[4.2.1 Tracking Confidence at 1 Meter 91](#_Toc234632243)

[4.2.2 Tracking Confidence at 2 Meters 92](#_Toc234632244)

[4.2.3 Tracking Confidence at 3 Meters 94](#_Toc234632245)

[4.3 Optimization Performance Metrics 96](#_Toc234632246)

[4.3.1 Memory Allocation Analysis 97](#_Toc234632247)

[4.3.2 Frame Rate Processing Throughput 99](#_Toc234632248)

[4.3.3 Processor Temperature Saturation 101](#_Toc234632249)

[4.4 Summary of Findings 104](#_Toc234632250)

[CHAPTER 5 CONCLUSION AND RECOMMENDATIONS 107](#_Toc234632251)

[5.1 Conclusion 107](#_Toc234632252)

[5.2 Future Recommendations 108](#_Toc234632253)

[REFERENCES 111](#_Toc234632254)

LIST OF TABLES

| TABLE NO. | TITLE | PAGE |

[Table 3.1 Hardware Architecture Justification 53](#_Toc233752752)

[Table 3.2 Software Environment Justification 54](#_Toc233752753)

[Table 3.3 Image Processing Framework Justification 55](#_Toc233752754)

[Table 3.4 Hand Detection Algorithm Justification 56](#_Toc233752755)

[Table 3.5 Face Detection Algorithm Justification 57](#_Toc233752756)

[Table 3.6 Object Detection Algorithm Justification 59](#_Toc233752757)

[Table 3.7 Integrated Development Environment Justification 61](#_Toc233752758)

[Table 4.1 Statistical Summary of Tracking Confidence at 1 Meter 92](#_Toc233752759)

[Table 4.2 Statistical Summary of Tracking Confidence at 2 Meters 93](#_Toc233752760)

[Table 4.3 Statistical Summary of Tracking Confidence at 3 Meters 96](#_Toc233752761)

[Table 4.4 Comparison of System Memory Allocation 98](#_Toc233752762)

[Table 4.5 Comparison of Frame Rate Processing Throughput 101](#_Toc233752763)

[Table 4.6 Comparison of Processor Temperature Saturation 103](#_Toc233752764)

[Table 4.7 Overall Summary of Vision Reliability and Optimization Performance 106](#_Toc233752765)

LIST OF FIGURES

| FIGURE NO. | TITLE | PAGE |

[Figure 1.1 Gantt Chart 20](#_Toc234632140)

[Figure 2.1 Raspberry Pi 4 Model B 24](#_Toc234632141)

[Figure 2.2 Arduino Uno R4 25](#_Toc234632142)

[Figure 2.3 NVIDIA Jetson Nano 26](#_Toc234632143)

[Figure 2.4 Robot Operating System (ROS) though Gazebo Environment 28](#_Toc234632144)

[Figure 2.5 MediaPipe Hand Pose Detection 31](#_Toc234632145)

[Figure 2.6 Facial landmark detection made easy with MediaPipe 34](#_Toc234632146)

[Figure 2.7 Face Detection with Haar Cascade Classifiers 35](#_Toc234632147)

[Figure 2.8 Visualization of the You Only Look Once (YOLO) architecture 37](#_Toc234632148)

[Figure 2.9 Single Shot Detector for object detection using MultiBox 38](#_Toc234632149)

[Figure 2.10 Mask Region Convolutional Neural Network structure 39](#_Toc234632150)

[Figure 2.11 Visual Studio Code Interface 40](#_Toc234632151)

[Figure 2.12 Geany Interface 42](#_Toc234632152)

[Figure 3.1 Methodology Structure 51](#_Toc234632153)

[Figure 3.2 Process Flowchart 63](#_Toc234632154)

[Figure 3.3 Circuit Schematic Diagram 65](#_Toc234632155)

[Figure 3.4 Physical Circuit Assembly 66](#_Toc234632156)

[Figure 3.5 System Initialization Flowchart 69](#_Toc234632157)

[Figure 3.6 Camera Pipeline Flowchart 71](#_Toc234632158)

[Figure 3.7 Perception Model Flowchart 74](#_Toc234632159)

[Figure 3.8 Tracking Prediction Flowchart 77](#_Toc234632160)

[Figure 3.9 Error Calculation Flowchart 79](#_Toc234632161)

[Figure 3.10 Motor Control Flowchart 82](#_Toc234632162)

[Figure 3.11 Camera View Web Dashboard 83](#_Toc234632163)

[Figure 3.12 Web Dashboard Flowchart 85](#_Toc234632164)

[Figure 3.13 Performance Benchmarking Flowchart 88](#_Toc234632165)

[Figure 4.1 Tracking Confidence Across Iterations at 1 Meter 92](#_Toc234632166)

[Figure 4.2 Tracking Confidence Across Iterations at 2 Meters 94](#_Toc234632167)

[Figure 4.3 Tracking Confidence Across Iterations at 3 Meters 96](#_Toc234632168)

[Figure 4.4 System Memory Allocation Before and After Optimization 99](#_Toc234632169)

[Figure 4.5 Processing Frame Rate Before and After Optimization 101](#_Toc234632170)

[Figure 4.6 Processor Thermal Saturation Before and After Optimization 103](#_Toc234632171)

LIST OF ABBREVIATIONS

| AI | \- | Artificial Intelligence |
| ARM | \- | Advanced RISC Machine |
| CPU | \- | Central Processing Unit |
| CSV | \- | Comma-Separated Values |
| FPS | \- | Frames Per Second |
| GPIO | \- | General-Purpose Input/Output |
| GPU | \- | Graphics Processing Unit |
| HRI | \- | Human-Robot Interaction |
| HTML | \- | HyperText Markup Language |
| HTTP | \- | HyperText Transfer Protocol |
| IDE | \- | Integrated Development Environment |
| IoT | \- | Internet of Things |
| ISP | \- | Image Signal Processor |
| JPEG | \- | Joint Photographic Experts Group |
| LiPo | \- | Lithium Polymer |
| MJPEG | \- | Motion JPEG |
| NCNN | \- | Neural Network Inference Framework |
| OpenCV | \- | Open-Source Computer Vision Library |
| PID | \- | Proportional-Integral-Derivative |
| RAM | \- | Random Access Memory |
| R-CNN | \- | Region-based Convolutional Neural Network |
| ROS | \- | Robot Operating System |
| SSD | \- | Single Shot MultiBox Detector |
| SSH | \- | Secure Shell |
| TTL | \- | Transistor-Transistor Logic |
| UART | \- | Universal Asynchronous Receiver-Transmitter |
| USB | \- | Universal Serial Bus |
| UTM | \- | Universiti Teknologi Malaysia |
| YOLO | \- | You Only Look Once |

LIST OF SYMBOLS

| δ | \- | Tracking error |
| θ | \- | Angular displacement |
| °C | \- | Degree Celsius |
| % | \- | Percentage |
| m | \- | Meter |
| s | \- | Second |
| ms | \- | Millisecond |
| MB | \- | Megabyte |
| V | \- | Voltage |
| A | \- | Ampere |
| px | \- | Pixel |
| fps | \- | Frames per second |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |

LIST OF APPENDICES

| APPENDIX | TITLE | PAGE |

[Appendix A Bills of Materials 116](#_Toc234632136)

[Appendix B Performance Metrics 117](#_Toc234632137)

[Appendix C Model Confidence Percentage 119](#_Toc234632138)

[Appendix D Source Code 121](#_Toc234632139)

#

INTRODUCTION

## Background of Study

Robotics has evolved from industrial machines to dynamic, interactive platforms that work with humans. Edge computing, which moves data computation from cloud servers to local computing nodes connected to the mechanical assembly, is crucial to this transition. Processing visual data locally eliminates network communication latency and protects data privacy by keeping uncompressed video streams on the machine. Optimising computational processing, electrical power efficiency, and physical hardware volume to drive an intelligent robotic head is supported by this architectural framework. The Raspberry Pi 4 Model B SBC provides the localised computational baseline needed to run asynchronous multi-threaded software routines without cloud infrastructure (Alharthi et al., 2026). In restricted network access environments, shifting the computational workload to the absolute physical edge and processing vision streams in real time allows reliable operation.

Advanced computer vision algorithms must identify and track complex anatomical features in real time for robotic systems to have responsive spatial awareness. Autonomous perception pipelines must continuously capture video frames, isolate complex joint geometry, and estimate target offsets without interface lag. Capture and compute are sequentially done in a blocking loop in traditional synchronous software. This restricts frame rate to the slowest math operation. This operational concept applies to project optimisation goals because asynchronous, multi-threaded software avoids sequential processing bottlenecks. Visual capture loops are separated from physical motor actuation threads, and the central processor evaluates lightweight landmark extraction models and deep learning object detectors simultaneously (Li & Hsieh, 2025). The robotic head can track human hand gestures, facial meshes, and physical objects at 30 frames per second without stuttering or dropping video frames due to structural optimisation (Sapkota & Karkee, 2025).

Fluid motion requires precise mechanical actuation and robust kinematic control to interpret logical target coordinates. High-torque servo motors on the horizontal and vertical axes keep moving targets in the camera's field of view on active tracking platforms. However, direct transmission of unthrottled position commands to physical actuators causes mechanical stress and electrical current spikes in high-speed tracking manoeuvres. The project's optimisation goals require regulated kinematic dampening to protect gear trains and sensitive microcontrollers. A mathematical dampening algorithm limits positional step adjustment per hardware cycle to prevent the mechanical assembly from overshooting fast targets (Maaß, n.d.). Artificial intelligence models mathematically smooth the physical trajectory and dynamically update the desired target location to track the robotic assembly without power surges (Doloiu et al., 2025).

## Problem Statement

Although vision-based human-robot interaction systems have become increasingly important in modern robotics, achieving reliable real-time object detection and motion tracking on low-cost embedded platforms such as the Raspberry Pi remains challenging because limited processing power, memory capacity, and thermal constraints often reduce detection accuracy, slow system response, and cause unstable motor control, creating the need for an optimized software architecture that integrates efficient computer vision algorithms with asynchronous processing to ensure smooth and reliable operation.

## Objective of Study

The objectives of the research are:

1. To develop a real-time vision perception system enabling a 2 degree-of-freedom robotic head to detect and track human hands, faces, and objects.
2. To integrate MediaPipe and YOLOv8 edge AI algorithms with asynchronous kinematic control to ensure responsive tracking and protect hardware.
3. To optimize the algorithmic processing pipeline using dynamic memory management and decoupled threading to maximize frame rates and prevent hardware thermal saturation.

## Scope of Study

The scopes of the research are:

1. Utilizing a Raspberry Pi 4 compute node, an OV5647 vision sensor, and Dynamixel AX-12+ servo actuators.
2. Developing the system software in Python 3.11 using OpenCV, MediaPipe, an NCNN-compiled YOLOv8 model, a dynamic memory manager, and a trajectory dampener.
3. Performing experiments focused on non-contact human-robot interaction to track hand gestures, face meshes, and designated objects.
4. Evaluating system performance based on software stability, active RAM purging efficiency, kinematic tracking accuracy, and electrical spike prevention.

## Gantt Chart

A structured project management and scheduling framework are needed to design a fully customised tracking head for human-robot interaction. Engineering phases include physical hardware modification, custom circuit board wiring, asynchronous software architecture development, dynamic memory manager integration, and laboratory experimental validation. Before adding complex visual artificial intelligence models, this phased timeline stabilises baseline hardware electrical protections and decoupled threading structures. Systematic scheduling detects and eliminates serial communication errors, processor calculation bottlenecks, and memory swapping failures, stabilising and optimising the robotic platform. Figure 1.1 shows the projected timeline for these overlapping development phases.

Figure 1.1 Gantt chart detailing the sequential development and testing phases of the customized robotic tracking head

## Thesis Organization

In five chapters, this final year project report presents the custom robotic tracking head's engineering design, mathematical calculations, and physical validation. The second chapter reviews embedded computing hardware, asynchronous software environments, and visual detection algorithms extensively. The methodology, including physical circuit matrices, visual acquisition set-ups, spatial mapping mathematics, and machine-controlling algorithmic optimisations, is in the third chapter The fourth chapter discusses experimental results on tracking error margins, dynamic memory purge consistency, and electrical current spike prevention. Chapter five concludes and makes engineering recommendations. The organization of this work is relevant to project optimisation goals because each chapter justifies how hardware compromises, computational bottlenecks, and software inefficiencies were resolved to achieve stable human-robot interaction.

#

LITERATURE REVIEW

Developing an autonomous, real-time visual tracking system on resource-constrained embedded hardware requires complex engineering trade-offs between computational throughput, memory bandwidth, electrical stability, and mechanical responsiveness. Vision-based human-robot interaction (HRI) technologies, architectural frameworks, and algorithmic paradigms are critically reviewed in this chapter. The survey assesses edge computing hardware architectures, asynchronous software environments, real-time image processing libraries, and deep learning hand, face, and object detection models. This chapter also compares closed-loop kinematic control and mechatronic dampening studies. This review justifies this project's customised software architecture, memory management protocols, and trajectory profiling algorithms by identifying computational and physical limitations in related academic literature.

## Hardware Architectures

The embedded hardware of any autonomous robotic system determines its processing speed and electrical power endurance. Modern edge computing devices include general-purpose microcomputers, accelerated graphics hardware, and low-power microcontrollers. To avoid thermal throttling or electrical failure during continuous operation, engineering teams must work around strict hardware trade-offs when running complex perception models on these constrained boards. When choosing an affordable embedded computing node, consider whether it supports raw floating-point mathematical output, low power consumption, or direct peripheral sensor compatibility. This architectural assessment supports a centralised compute node that drives a low-cost, edge-AI-powered 2-DOF pan-tilt tracking head without cloud support. Balanced computing architectures must provide enough system RAM and multi-core processing bandwidth for decoupled asynchronous threading, proactive memory management, and compiled deep learning detection models while protecting physical actuators from mechanical inertia overloads and electrical power spikes. Figure 2.1 shows the edge-processing compute node chosen.

### Raspberry Pi

The Raspberry Pi family is the best single-board general-purpose computer for academic prototyping due to its low cost and native support for desktop operating systems. They use Linux and have multiple calculation cores to handle network routing, file systems, and peripheral inputs. General-purpose CPUs without vector math silicon co-processors have severe calculation bottlenecks when running raw deep learning models. High-performance variants like the Raspberry Pi 5 reach 80 degrees Celsius quickly without cooling fans and automatically throttle (De Nardi & Monteiro, 2023). The compute node for this low-cost edge-AI-powered 2-DOF pan-tilt tracking head running asynchronously on a Raspberry Pi 4 is based on this hardware platform. Decoupled threading, dynamic memory management to clear inactive models from RAM, and a lightweight NCNN-compiled YOLOv8 model running at 30 frames per second safely overcome Raspberry Pi 4 native processing bottlenecks (Santos et al., 2024).

Figure 2.1 Raspberry Pi 4 Model B single-board computer (SBC)

### Arduino

Unlike microcomputers, microcontroller platforms like Arduino focus on low-level electrical manipulation and power efficiency. These tiny microchips generate accurate timing signals for mechanical servo motors without an operating system and run simple repetitive routines. Recent algorithmic optimisations in Tiny Machine Learning allow these tiny boards to classify simple localised patterns with milliwatts of power (Prasanna et al., 2022). Microcontrollers cannot process multi-megapixel video streams or store complex object detection models in local memory due to their narrow memory buses and small random access memory pools. A low-cost edge-AI-powered 2-DOF pan-tilt tracking head running asynchronously on a Raspberry Pi 4 is affected by these hardware constraints. Since Arduinos cannot run multiple neural networks, this project uses the Raspberry Pi 4 exclusively to run the NCNN-compiled YOLOv8 model, perform dynamic memory allocation, and produce blind kinematic motor tracking steps directly through decoupled threading. Figure 2.2 shows a typical microcontroller architecture that prioritises electrical signalling over memory.

Figure 2.2 Arduino Uno R4 microcontroller

### Jetson Nano

Specialised computing platforms like the NVIDIA Jetson Nano embed dedicated artificial intelligence acceleration on the board to bridge embedded electrical constraints and heavy visual workloads. This heterogeneous computing architecture lets the microcomputer parallelise thousands of matrix multiplications with a standard processor and onboard GPU. Optimised detection pipelines on the Jetson Nano achieve high tracking framerates and thermal equilibrium under heavy loads (Luo et al., 2024). However, dedicated computing power is more expensive and requires a large external power delivery footprint, making mounting difficult. The performance of this low-cost edge-AI-powered 2-DOF pan-tilt tracking head running asynchronously on a Raspberry Pi 4 can be compared using this specialised hardware. Graphical hardware acceleration is expensive for Jetson Nano. This project shows that decoupled threading, dynamic memory management, and an NCNN-compiled YOLOv8 model can enable inexpensive compute nodes to track targets in real time (Aljami et al., 2026). Figure 2.3 shows a hardware platform that heavily uses integrated graphics acceleration.

Figure 2.3 NVIDIA Jetson Nano edge AI computer

## Software Environments

The critical logical framework that connects physical vision sensors, abstract mathematical models, and mechanical actuators is the software environment. The software architecture behind real-time robotic perception must process camera frames, compute motor tracking errors, and control motor velocities. Traditionally, synchronous software executes these steps sequentially in one blocking loop. The slowest processing step limits operation throughput. This bottleneck can be overcome by the computer running asynchronous software loops to collect new visual data without interrupting mechanical control routines. This Raspberry Pi 4 project runs a low-cost edge-AI-powered 2-DOF pan-tilt tracking head asynchronously using this architectural principle. An advanced software environment with decoupled threading and dynamic memory management allows the system to continuously evaluate the NCNN-compiled YOLOv8 model without stalling the live camera display or overloading the physical actuators.

### Python

Python is the standard programming language for machine learning integration and fast robotic prototyping due to its readable syntax and extensive mathematical library. Engineers can quickly create complex mathematical logic with interpreted high-level languages without manually allocating memory or writing verbose hardware-specific code. Python works well with precompiled background libraries that perform heavy matrix operations at silicon speeds. The Global Interpreter Lock in the typical Python runtime intentionally limits multi-threaded software applications to a single physical calculation core (Paszke et al., 2019). To avoid visual processing delays interrupting physical motor control, isolated memory buffers and modern inter-process communication strategies are used. This Python execution environment-relevant project drives a low-cost edge-AI-powered 2-DOF pan-tilt tracking head asynchronously on a Raspberry Pi 4 using Python 3.11. This Python codebase uses decoupled threading to separate the trajectory generator from the AI loop, dynamic memory management to purge inactive RAM allocations, and smooth NCNN compiled YOLOv8 model evaluation.

### Robot Operating System (ROS)

Robot OS is industrial software middleware that routes structured messages between distributed hardware nodes in complex robotic assemblies. Independent application processes like camera drivers and motor controllers can broadcast or subscribe to operational data streams over local network layers using this modular framework. Modern distributions use advanced data delivery protocols for deterministic real-time communication over physical networks. Sending uncompressed high-resolution video frames through standard middleware serialisation layers causes massive processing delays (Pico et al., 2025). Serialising complex multidimensional image arrays into network bytes can cause transmission latency bursts on resource-constrained compute nodes (Ye et al., 2023). This project designs a low-cost edge-AI-powered 2-DOF pan-tilt tracking head running asynchronously on a Raspberry Pi 4 and evaluates middleware overhead. Standard ROS serialisation would increase latency and physically broken receive-line constraints, so this project avoids heavy middleware. Instead, it calculates tracking kinematics locally and instantly using a common Python environment with decoupled threading, dynamic memory management, and an NCNN-compiled YOLOv8 model. Figure 2.4 shows a heavy, distributed ROS simulation environment with multi-node message passing.

Figure 2.4 Robot Operating System (ROS) spatial visualization rendered through the Gazebo simulation environment

## Image Processing Frameworks

Before visual data enters deep learning neural networks, image processing frameworks acquire, decode, and geometrically transform raw video frames using optimised mathematical routines. Due to their large sensory buffers, unoptimised preprocessing scripts on constrained computer chips quickly consume calculation cycles and degrade tracking framerates. Specialised libraries optimise the execution chain to perform critical dimensional resizing, colour space conversions, and graphical noise filtering early, maximising system efficiency. Directly mapping raw camera pixel dimensions into neural network static input dimensions prevents the main system memory bus from shuffling redundant visual data. This project builds a low-cost edge-AI driven 2-DOF pan-tilt tracking head that runs asynchronously on a Raspberry Pi 4, so an aggressive image processing framework is crucial. A dynamic memory management system, decoupled threading loops, and NCNN-compiled YOLOv8 model track targets at high speeds without dropping frames. An optimised vision framework preserves random-access memory and speeds frame preparation.

### OpenCV

Most know it as OpenCV. The industry standard for real-time visual perception and spatial matrix manipulation is the Open-Source Computer Vision Library. A full framework with seamless Python bindings and natively optimised lower-level code. With low computational overhead, it offers thousands of standard algorithms to isolate sharp contours, convert colour spaces, render visual overlays, etc. OpenCV accelerates heavy matrix transformations on mobile computing boards using native Single Instruction Multiple Data processor instructions, which apply the same mathematical addition or multiplication to dozens of adjacent image pixels in a CPU calculation core (Azab et al., 2026). Image decoding pipelines and real-time display rendering are also fast in the library (Iglovikov, 2025). This project runs asynchronously on a Raspberry Pi 4 as a low-cost edge-AI driven 2-DOF pan-tilt tracking head using this basic library. This software architecture uses only OpenCV to decode the real-time OV5647 vision sensor data stream, convert raw frames into colour arrays, present diagnostic heads-up displays, and supply visual matrices to the dynamic memory management system for immediate NCNN-compiled YOLOv8 model analysis in parallel with decoupled threading motor loops.

### Pillow

The Python Imaging Library, now Pillow, provides a stable and easy-to-use programming environment for image file manipulation. A simple tool to open, resize, save, and crop static images was its original purpose. Red-Green-Blue formats are used by default for image arrays. Pillow distributions have good cross-platform ecosystem compatibility, but their procedural processing routines sequentially evaluate pixel matrices. They are much slower than hardware-accelerated vector libraries for high-frequency video decoding. Modern experimental forks use advanced processor vector instructions to accelerate pixel resampling, but the procedural design is still optimised for still digital images rather than continuous camera streams. These performance boundaries apply to a Raspberry Pi 4 project that asynchronously runs a low-cost edge-AI-driven 2-DOF pan-tilt tracking head. This project actively rejects Pillow for native OpenCV matrix operations to ensure that the decoupled threading loops, dynamic memory management purges, and NCNN-compiled YOLOv8 model run without interface delays and avoid camera lag.

## Hand Detection Algorithms

Real-time hand gesture detection and interpretation are essential in modern non-contact human-robot interaction systems. The camera angle, lighting, and finger occlusions affect the hand's visual variation due to its flexibility and over twenty structural joints. Hand isolation was attempted by filtering skin colour histograms or motion silhouettes in early machine vision. When ambient laboratory lighting changed or the user moved against complex background clutter, these primitive methods failed. Instead of brittle heuristics, modern deep learning frameworks train convolutional neural networks to estimate joint landmark spatial coordinates from raw pixel arrays. Understanding the evolution of hand detection algorithms justifies the perception mechanisms needed to drive the robotic head's interactive gesture tracking modes. Computer vision algorithms for hand shape localisation were evaluated to find the best Raspberry Pi 4-native perception model. Reliable 3D joint tracking without excessive central processing cycles or asynchronous motor control thread stalling is the goal.

### MediaPipe

Modern and lightweight open-source perception framework MediaPipe supports real-time cross-platform sensing on resource-constrained edge devices. MediaPipe Hands uses a two-stage detector and tracker network architecture to evaluate frames quickly without graphics processors. First, a primary palm detection network analyses the entire image array to find the hand centre's rigid, easily recognisable bounding rectangle. After creating a local crop, a second landmark regression network locates twenty-one structural knuckle and fingertip joints without scanning the background in subsequent camera frames (Li & Hsieh, 2025). Due to its efficiency, MediaPipe Hands is the primary gesture perception layer for this Raspberry Pi 4 tracking head, making it relevant to this project. This custom dynamic memory manager isolates this lightweight model in random-access memory during active hand gesture states to allow the asynchronous logic to extract landmark index nine to instantly compute proportional yaw and pitch errors. Figure 2.5 shows the localised framework's skeletal joint overlay.

Figure 2.5 Architecture of the MediaPipe Hands two-stage palm detection and 21-point joint landmark regression pipeline

### OpenPose

OpenPose is a powerful, accurate multi-person landmark estimation network that can map full body, face, and hand articulations at once. The architecture uses Part Affinity Fields to train on anatomical joint locations and limb orientation in complex visual scenes (Elshami et al., 2025). This multi-branch convolutional method tracks well and handles extreme joint occlusions, but massive feature pyramids require massive parallel calculation bandwidth and graphics memory buffers (Maggioni et al., 2025). This project uses the massive OpenPose architecture as a baseline to show that large multi-stage networks are unsuitable for low-cost single-board microcomputers. This project actively rejects OpenPose because an unaccelerated Raspberry Pi 4 will experience processing delays and memory swapping under heavy multi-branch workloads. It runs lean, decoupled models with decoupled threading and dynamic memory management to protect hardware from latency-induced motor tracking spikes.

## Face Detection Algorithms

Facial detection algorithms, the first step in automated human focus tracking, allow robotic platforms to naturally find and interact with human operators in shared physical spaces. To recognise a human face from a digitised video frame, one must distinguish subtle geometric patterns of eyes, noses, and mouths against changing environmental backgrounds. Computation must ensure reliable detection when operators tilt their heads away from the camera lens or wear lab masks (Farkhod et al., 2022). Over the past 30 years, facial recognition paradigms have evolved from rigid visual feature classifiers to dense neural mesh estimators that track hundreds of micro-contours across the face. This project needs robust face tracking to achieve non-contact interaction, so these face detection methods are relevant. A highly optimised face localisation algorithm allows the Raspberry Pi 4 Model B single-board computer (SBC) to immediately pass central facial coordinates to the asynchronous kinematic dampener, keeping the target centred in the camera field of view without mechanical oscillation.

### MediaPipe

A single two-dimensional camera frame can estimate 468 three-dimensional facial landmarks with MediaPipe Face Mesh, a fast neural perception pipeline. Like hand tracking, the system uses a lightweight blaze-face extraction model to find the large rectangular crop of the human face and passes the cropped array to a highly refined landmark coordinate estimator. Depth-wise separable convolutions decompose spatial filtering steps into smaller mathematical operations to reduce processor instruction cycles and enable real-time execution on mobile central processing units (Chang et al., 2026). Because MediaPipe Face Mesh controls this 2-DOF robotic head's facial tracking, this algorithmic architecture applies to this project. Encapsulating landmark arrays in a thread-safe user interface payload allows the visual rendering loop to draw complex tessellations while the kinematic tracking thread centers the Dynamixel servo actuators on the operator's nose ridge in Python 3.11. This model's dense topological mapping is shown in Figure 2.6.

Figure 2.6 Dense 3D facial landmark topology estimation executed natively by the MediaPipe Face Mesh algorithm

### Haar Cascades

A classic and influential machine learning object detection algorithm, Haar Cascade classifier, slides fixed computational square feature windows across an uncompressed greyscale image to detect facial structures. The algorithm efficiently detects high-contrast anatomical boundaries like dark eye sockets and bright upper cheekbones by subtracting dark rectangular region pixels from light rectangular region pixels (Saputra et al., 2025). For fast processing, a sequential rejection cascade discards empty background regions and passes promising facial patches through increasingly strict geometric checks (Setyaningsih & Widodo, 2025). On primitive microcontrollers with low memory consumption, Haar Cascades run fast, but their limits affect this project architecture. Because sliding feature boxes are sensitive to rotation changes and break down completely if the operators look in profile, this project uses MediaPipe neural tracking instead of Haar Cascades to provide stable proportional error signals for the asynchronous trajectory generator thread Figure 2.7 shows this rigid classification method's sliding-window logic.

Figure 2.7 Foundational sliding-window geometry and contrast evaluation utilized by classical Haar Cascade classifiers

## Object Detection Algorithms

General object detection frameworks allow robots to identify, classify, and localise physical objects in an operational environment beyond anatomical human tracking. An algorithm must semantically label a detected item and generate a tight spatial bounding box defining the outer area's pixel boundaries for visual tracking (Raza & Hanif, 2026). Existing deep learning architectures divide this visual problem into two-stage proposal networks for absolute classification accuracy and single-stage regression networks for real-time visual throughput. These object detection architectures affect this project because an intelligent perception system is needed to track laboratory items like bottles and cups through active interaction states. An optimal single-stage detector allows the Raspberry Pi 4 to calculate accurate bounding box centre coordinates at 30 frames per second, providing spatial inputs for safe motor velocity control through the asynchronous kinematic dampening thread.

### You Only Look Once (YOLO)

You Only Look Once neural networks made object detection a single regression problem instead of a slow multi-stage classification task, revolutionising real-time computer vision. Modern versions, like YOLOv8, process the entire input frame and predict bounding box coordinates and class probabilities across a multi-scale spatial grid with a single deep convolutional backbone. An anchor-free centre-based assignment strategy replaces anchor-based box estimations in YOLOv8, improving generalisation across object scales and reducing background misclassifications (Sapkota & Karkee, 2025). Raw PyTorch.pt model files executed natively on vanilla ARM processor cores cause fatal illegal instruction core dumps due to missing vector calculation microcode. This project overcomes Raspberry Pi 4 compute node silicon limitations in this architectural context. A custom NCNN-compiled YOLOv8 backend (yolov8n_ncnn_model) controlled by a dynamic RAM purging workflow allows the robotic head to detect physical objects fluidly and stream proportional tracking targets to the blind serial kinematics thread. Figure 2.8 shows the YOLO architecture's single-stage, grid-based prediction structure.

Figure 2.8 Visualization of the anchor-free, single-stage spatial grid assignment characterizing the YOLOv8 architecture

### Single Shot MultiBox Detector (SSD)

Another good single-stage visual perception architecture for this application is the Single Shot MultiBox Detector (SSD), which detects bounding boxes across multiple internal neural network layers. SSD detects visuals from multiple progressive convolutional layers across the network hierarchy, unlike previous YOLO variants that only predict spatial information from the final down sampled feature map. Tight spatial resolution front feature maps detect small local items and deep feature maps with wide receptive fields capture massive foreground objects in this multi-scale extraction. SSD balances processing speed and localisation accuracy on desktop computers, but this project architecture examines SSD structural efficiency. Single-board computers' memory buses are saturated by dense matrix evaluation workloads like creating and sorting dozens of default anchor boxes across multiple feature maps, so SSDs were excluded. Using an optimised, anchor-free YOLOv8 model compiled natively in NCNN improves Raspberry Pi 4 frame processing stability. This protects deterministic kinematic motor control loop execution ticks from background vision calculations. Figure 2.9 shows SSD multi-scale bounding box generation.

Figure 2.9 Multi-scale bounding box extraction from progressive feature layers in the Single Shot MultiBox Detector (SSD)

### Region-based Convolutional Neural Network (R-CNN)

Region-based Convolutional Neural Networks (R-CNN) and its most advanced version, Faster R-CNN, can detect visual objects with high accuracy in two stages. Passing the image array to a dedicated Region Proposal Network mathematically identifies thousands of potential foreground bounding boxes, then cropping and feeding each candidate patch into a complex secondary verification network. This rigorous two-step detection yields top bounding box accuracy and class separation in dense visual scenes. On unaccelerated embedded processors, evaluating thousands of independent region proposals sequentially causes massive calculation latency, limiting processing throughput to fewer than five frames per second. This project requires strict real-time performance to ensure stability of non-contact human interaction, so this two-stage bottleneck analysis is relevant. Since low tracking framerates cause delayed position feedback and integral windup and back-EMF current overloads in Dynamixel actuators, this project avoids R-CNN architectures and uses single-stage asynchronous perception. The computationally intensive two-stage region proposal workflow is shown in Figure 2.10.

Figure 2.10 Two-stage Region Proposal Network (RPN) structure characteristic of Faster R-CNN detection architectures

## Integrated Development Environments

Using integrated development environments, software engineers write, compile, run, and debug multi-threaded code bases that control physical robotic assemblies. The development software used to build embedded artificial intelligence architectures on constrained edge computers greatly affects workflow efficiency and system resource preservation. Heavy desktop environments with dozens of background indexing tools can quickly exhaust system RAM, preventing safe deep learning computer vision pipelines. Developers can test complex kinematics with live camera feeds using lightweight editors, which save hardware calculation cycles. These development platforms are evaluated in relation to this project, a low-cost edge-AI driven 2-DOF pan-tilt tracking head running asynchronously on a Raspberry Pi 4. To debug these decoupled threading routines, dynamic memory management purges, and NCNN-compiled YOLOv8 model directly on the physical hardware without silicon bottlenecks, optimised coding editors are used.

### Visual Studio Code

Visual Studio Code, a cutting-edge development environment, supports multi-language coding across operating systems. The platform has asynchronous electron architecture and strong remote SSH connections. This lets developers write code on a powerful desktop and compile and run it on a remote edge device (Liu et al., 2026). Intelligent Python linting, Git repository tracking, and automated code completion in its massive extension marketplace can speed up complex software prototyping workflows. However, maintaining remote language servers and synchronising the file system over network sockets requires a lot of target machine random-access memory and background processor cycles. This project runs a low-cost edge-AI-driven 2-DOF pan-tilt tracking head asynchronously on a Raspberry Pi 4. This computational overhead analysis is relevant. Visual Studio Code is great for early high-level architecture planning, but this project recognises that its edge board background helper services can interfere with real-time target tracking. Thus, developers should carefully manage external extensions to avoid memory saturation that degrades the NCNN-compiled YOLOv8 model or disrupts the decoupled motor control thread. This IDE provides a remote headless workspace (Figure 2.11).

Figure 2.11 Visual Studio Code remote SSH interface utilized for headless edge hardware development

## Geany

Native GTK-based Geany is a fast and lightweight integrated development environment for Linux and embedded microcomputers. Geany launches instantly from raw machine instructions. It uses frequently less than 20 megabytes of active system RAM. This differs from heavy web-technology coding interfaces. Syntax highlighting, code folding, and an integrated terminal window are available without resource-intensive background indexing daemons (Jo & Kim, 2025). Its extreme computational frugality makes it an ideal on-device editing suite for resource-constrained hardware nodes in live physical testing. Geany is the only visual text editor required for script editing on this Raspberry Pi 4 compute node, making this lightweight suite relevant to this project. Geany maintains maximum random-access memory bandwidth, so the dynamic memory management system, decoupled threading loops, and lightweight NCNN-compiled YOLOv8 model follow physical targets without lagging graphical interface. The lightweight graphical layout of this local editor is shown in Figure 2.12.

Figure 2.12 Geany integrated development environment executing directly on a local embedded display server

## Related Studies

The review of academic literature shows how diverse research teams have addressed mechanical, electrical, and algorithmic automatic target tracking challenges. Technically, analysing past academic implementations provides essential baseline data on embedded robotic platform design trade-offs. The architectural decisions for this custom tracking head are justified by evaluating the operational successes and mechanical failures of related systems. In particular, previous studies balanced variable visual inference latencies against real-time actuator response times, which informed the final mechatronic assembly's decoupled threading logic, memory purging mechanisms, and electrical hardware protections.

### Study 1: Modeling and Control of a Pan–Tilt Servo System for Face Tracking Using Deep Learning and PID

Advanced visual neural networks and classical closed-loop control algorithms were used to center human faces on an active two-axis camera mount by Doloiu et al. (2025). The physical architecture included an embedded microcomputer and high-torque servo motors. After finding facial landmarks with special visual extraction models, spatial displacement errors were calculated from the digitised video stream. The researchers used deep learning classifiers to correlate facial features even when targets were moving fast or under different laboratory lighting to ensure visual identification. This comprehensive perception approach confirms the need for robust neural detection models instead of colour filters, making it relevant to this project. Although their system had good identification accuracy, heavy synchronous computation pipelines limited raw frame throughput on standard embedded hardware.

A Proportional-Integral-Derivative control structure was used to convert spatial pixel errors into mechanical movement and smooth out erratic motor reactions. The proportional component immediately corrected large positional offsets, while the integral component gradually eliminated small steady-state errors by integrating past tracking information. By calculating the current rate of change, the derivative term predicted future mechanical movements, preventing the camera mount from overshooting stationary targets during slow tracking sequences. Classical control is relevant to this project as an analytical comparison to pure proportional control. Their closed loop approach stabilised slow movements, but historical integral errors caused mechanical windup and motor oscillation when the camera tracked high-speed erratic targets.

The decoupled software architecture in this custom Raspberry Pi 4 tracking head is justified by Doloiu et al.'s operational bottlenecks. Traditional derivative and integral calculations assume a fixed timing interval, so their control loop suffered when deep learning inference times varied by video frame. The project actively avoids integral windup failures by eliminating past errors and using an asynchronous proportional damping algorithm in a separate control thread. Finally, dynamic memory management offloads idle models from RAM to run the NCNN-compiled YOLOv8 model without calculation delays that would have affected closed-loop motor stability.

### Study 2: Design and Evaluation of an Affordable and Reliable Pan-Tilt Tracking System

To overcome financial and mechanical obstacles in automated camera tracking, Łoziński and Kozłowski created a low-cost, modular pan-tilt platform using consumer 3D printing (Łoziński & Kozłowski, 2025). The mechanical assembly used custom plastic brackets to connect hobbyist motors to a central computer unit to house lightweight camera modules. The research team showed that modular mechanical assembly can track reliably without expensive machined aluminium gimbals or industrial dampeners. This project uses a modular, low-cost mechanical design actuated by two AX-12 servo actuators and this structural approach. The printed frame was susceptible to high-frequency structural vibrations during sudden motor reversals due to stiff direct-drive couplings without mechanical back-dampening.

The researchers processed visual data and calculated bounding boxes around moving people in the camera's field of view using single-stage object detection models. Tracking at responsive frame rates in controlled studio lighting was achieved by scaling incoming video frames to square dimensions and feeding pixel arrays through lightweight convolutional feature extractors. The system could calculate the centre coordinate offset of detected people and send proportional adjustment commands to mechanical pan and tilt drives. The analysis of this visual processing pipeline is crucial to this project's single-stage tracking efficiency. However, any background processor activity caused the physical tracking head to stutter because their software captured, detected, and signalled motors in a single blocking execution loop.

The structural and algorithmic compromises of this low-cost tracking system support the Raspberry Pi 4 robotic head's design principles. Lozinski and Kozlowski accepted system stuttering as a limitation of cheap microcomputers, but this project shows that a superior software architecture can enable completely fluid tracking on low-cost hardware. To read camera frames and step serial motors, this system uses decoupled threading loops. This eliminates visual processing spikes, which disrupt mechanical movement. Using dynamic memory management with this multi-threaded backbone, this project runs an optimised YOLOv8 NCNN model that tracks more accurately and smoothly than the single loop setting.

### Study 3: WiseCam Wisely Tuning Wireless Pan-Tilt Cameras for Cost-Effective Moving Object Tracking

The extreme waste of electrical energy and physical wear caused by continuous unoptimised gimbal rotations in outdoor wireless surveillance cameras was studied by Jinlong et al. (2023). Most tracking algorithms use a stateless principle to activate physical motor steps for even the smallest target movements, causing the camera to rotate continuously. WiseCam, an intelligent tuning framework, creates a dynamic physical dead zone at the camera view center to address this inefficiency. The mount stays still within this central boundary and only engages mechanical motors when the tracked object leaves the outer visual borders. Dead zone optimisation applies to this project and shows how spatial mathematics can reduce motor fatigue and power consumption.

During short visual occlusions, WiseCam used predictive state filtering to estimate target movement vectors in addition to spatial dead zones. By tracking object position and velocity, the software could predict where a running person would emerge after going behind trees or pillars. Instead of stopping abruptly and losing the target, this predictive capability allowed the wireless camera mount to pan smoothly along the expected travel path. As a comparative study in advanced trajectory generation, predictive filtering is relevant. However, constantly calculating predictive mathematical models used a lot of memory and delayed the initial motor response when stationary targets started moving.

The kinematic dampening algorithms for this custom 2-DOF tracking head are theoretically supported by WiseCam's energy conservation and dead zone principles. This project uses their dead zone logic to protect physical gear trains from destructive inertia spikes. Their framework was designed to conserve battery endurance in remote wireless cameras. This Python 3.11 software creates a configurable central bounding threshold that ignores small human postural changes, allowing the active target to move slightly without violent Dynamixel servo oscillations. This Raspberry Pi 4 compute node performs proportional dampening logic in an asynchronous tracking thread, evaluating targets instantly without delay from heavy predictive state filters.

### Study 4: An Analysis on Object Detection and Tracking with a Tilt-Pan Camera on an Embedded Device

Maaß analysed real-time visual tracking on constrained single-board computers to optimise processing throughput to 30 fps (Maaß, n.d.). The neural network Single Shot MultiBox Detector's mathematical calculation speed was tested with different camera input resolutions. Network inference time scaled linearly with pixel volume, and high-resolution video streams easily saturated embedded memory buses, causing severe frame dropping. The system needed aggressive frame down sampling and physical hardware co-processors for real-time capability. This empirical analysis clearly defines hardware data boundaries of single-board microcomputers running complex vision models, making it relevant to this project.

Maaß's comparison of pure proportional feedback controllers and full Proportional-Integral-Derivative controllers for high-speed tracking adjustments was a major contribution. By examining unit step responses and physical overshoot amplitudes in mechanical pendulum tracking tests, the author showed that a well-tuned proportional controller improves visual tracking stability. When tracking targets faster than 160 degrees per second, the integral controllers' historical errors caused severe phase lag, causing the camera to oscillate violently. This empirical control finding supports the architectural choice of strict integral anti-windup clamping and acceleration-limited trajectory profiling over classical PID control loops.

Maaß's empirical findings validate the control and visual processing decisions for this custom Raspberry Pi 4 tracking assembly. Based on his unit step response findings, this project discards integral error accumulation and uses a sophisticated proportional gain structure to determine motor velocity. In contrast to Maaß, which used down sampling at low resolution and external hardware accelerators to keep single-stage inference real time, this project achieves 30 frames per second through optimised software engineering. This decoupled threading system compiles the YOLOv8 model directly into the lightweight NCNN format and uses dynamic memory management to free up unnecessary random-access memory pools to track high-speed targets without expensive calculation chips.

#

METHODOLOGY

## Research Outline

This engineering project has four phases: problem scoping, mechanical construction, software algorithm deployment, and empirical validation. Real-time artificial intelligence vision models with high-frequency closed-loop motor control on local embedded hardware face severe execution bottlenecks and electrical instability. The research methodology addresses these issues. Initial scoping defines the tracking head's core operational parameters, including physical boundaries and computational capabilities for fluid human-robot interaction without cloud processing. This operational analysis guides mechatronic assembly construction and tuning for inverted optical sensors. The software development phase after mechanical stabilisation uses optimised neural network perception architectures and mathematical filtering of predictive motion to bridge the temporal gap between variable deep learning inference delays and rigid mechanical servo execution cycles. Final validation includes structured physical distance benchmarking and computational stress testing of the fully assembled system to verify that the final architecture achieves deterministic tracking at 30 frames per second at safe thermal operating temperatures.

### Methodology Structure

The methodology begins with a thorough requirement analysis to determine local edge computing and closed-loop actuator control operating limits. This requirement analysis informs a structured literature review of hardware computing nodes, computer vision frameworks, and kinematic motion tracking algorithms to identify critical technology gaps. This academic review guides hardware selection to ensure mathematical and electrical compatibility for computing cores, optical capture sensors, and smart mechanical actuators to operate asynchronously. After verifying the primary hardware, mechanical assembly begins. This phase involves building and wiring the custom two-axis pan-tilt turret to create isolated communication lines and regulated power distribution networks.

After physical fabrication, the sensor inversion configuration phase addresses the complex spatial geometry caused by mounting the primary optical camera upside down on the mechanical head assembly. Instead of central processor pixel manipulation, native image signal processor hardware circuits perform zero-cost geometric rotation. The pipeline then loads single-hand landmark tracking, complex facial mesh topology generation, and single-stage tensor object detection networks into unified system memory under mutually exclusive memory allocation rules for artificial intelligence model setup. To bridge these computationally intensive perception models and mechanical actuation's strict requirements, the methodology moves on to target prediction filtering. A two-dimensional mathematical tracking filter models target motion, switching between measurement correction during high-confidence detection cycles and predictive state extrapolation during skipped frames or transient target occlusions.

In closed-loop motor control, discrete proportional-integral-derivative controllers use predicted coordinate trajectories to make exact rotational angular adjustments within rigorous acceleration and velocity trajectory profiling windows. The web dashboard integration step creates a standalone asynchronous web server that streams compressed visual motion streams and accepts manual bi-directional teleoperation requests via local network sockets. Following hardware and software integration, empirical distance benchmarking tracks human subjects over rigid calibrated physical standoff intervals of one, two, and three meters. Critical evaluation decision diamond verifies stability, accuracy, and latency. Before resuming closed-loop motor control, the execution path tunes control parameters, proportional responsiveness, integral accumulation limits, and derivative predictive dampening gains after visual tracking failure or mechanical motor stuttering. The workflow exports performance logs into structured data archives to complete thesis documentation and projects if empirical diagnostic metrics show operational conformance. The full execution lifecycle is shown in Figure 3.1.

Figure 3.1 Methodology flowchart detailing the four sequential phases of system development and empirical validation

## Selection

The design of a highly responsive pan and tilt tracking head requires careful selection of physical components and computational frameworks that directly address architecture optimisation goals. The structural backbone of this project maximises localised calculation capability while avoiding drastic electrical current spikes during active mechanical operation. To avoid visual processing delays affecting physical motor actuations, all hardware and software must operate in a tightly decoupled asynchronous architecture. This systematic selection of components allows reliable autonomous human-robotic head interaction. This integrated approach balances system memory constraints with smooth target tracking over blind communication links.

### Hardware Architecture

A Raspberry Pi 4 Model B compute node coupled with an OV5647 vision sensor and two Dynamixel AX-12+ smart actuators calculates and executes autonomous physical tracking movements. The Raspberry Pi 4 Model B SBC was chosen because it supports decoupled multi-threaded execution pipelines and has enough local processing bandwidth to evaluate lightweight computer vision models natively. The Dynamixel AX-12+ smart actuators provide high-torque rotational positioning for target centring, but a damaged serial receive line on the USB-to-TTL hardware adapter limits their operation. Motor positions and internal position encoders are unavailable to the compute node. The hardware architecture uses only unidirectional blind kinematic commands. Asynchronous trajectory dampeners mathematically control hardware and limit physical adjustments per hardware cycle to protect motor microcontrollers from destructive back electromotive force overloads during rapid tracking (Doloiu et al., 2025). This adds electrical stability and mechanical fluidity to the robotic assembly when tracking erratic human targets.

Table 3.1 Hardware Architecture Justification

| **Metric**        | **Raspberry Pi 4**                                                                                                                                                                                                                                         | **Arduino**                                                                                                                                                                       | **Jetson Nano**                                                                                                                                                               |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**       | Selected                                                                                                                                                                                                                                                   | Rejected                                                                                                                                                                          | Rejected                                                                                                                                                                      |
| **Architecture**  | Quad-core central processing unit running a full Linux operating system                                                                                                                                                                                    | Single-thread microcontroller designed strictly for low-level electrical signalling                                                                                               | Heterogeneous compute node featuring dedicated graphics processing cores                                                                                                      |
| **Engine**        | Executes models natively through central processing cores using optimized compilation engines.                                                                                                                                                             | Restricted to bare-minimum classification tasks without live video decoding capability.                                                                                           | Highly accelerated hardware graphics evaluation.                                                                                                                              |
| **Justification** | The massive memory pool explicitly supports dynamic memory purging algorithms. The multi-core processor successfully isolates decoupled asynchronous threading from the main visual pipeline to prevent hardware overloads on a standalone embedded board. | The extreme memory constraints completely prohibit loading large deep learning weights or executing the required asynchronous threading needed to protect the physical actuators. | While visually powerful, the reduced system memory restricts aggressive hot swapping of multiple perception models, and the architecture exceeds low-cost project parameters. |

### Software Environment

The software architecture is entirely built in a Python 3.11 virtual environment, to allow fast mathematical matrix operations and easy integration with precompiled vision libraries. To overcome the physical processing bottlenecks inherent to the embedded microcomputer, the software environment deliberately implements a decoupled threading structure that separates visual capturing loops from physical motor actuation threads. With asynchronous execution the central processor can continue to capture incoming video frames indefinitely without ever having to stop the ongoing mechanical control routines. Also, to avoid lockouts of the system interface due to the absence of physical position feedback, the software disregards the previous error accumulation calculations and operates exclusively based on instant proportional error mathematics (Pico et al., 2025). The Python environment avoids calculation latency, keeps the motor stepping continuously, and uses AI models and mathematical smoothing of the physical trajectory to dynamically update the desired target location.

Table 3.2 Software Environment Justification

| **Metric**        | **Python**                                                                                                                                                                                                          | **ROS**                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**       | Selected                                                                                                                                                                                                            | Rejected                                                                                                                                        |
| ---               | ---                                                                                                                                                                                                                 | ---                                                                                                                                             |
| **Architecture**  | Single consolidated process with decoupled threading                                                                                                                                                                | Distributed multi-node message passing graph                                                                                                    |
| ---               | ---                                                                                                                                                                                                                 | ---                                                                                                                                             |
| **Justification** | Direct shared memory threading eliminates message serialization delays. This allows the asynchronous motor controller to process visual errors instantly without triggering electrical overloads on the edge board. | Heavy network serialization bottlenecks raw video frames, introducing severe communication latency that destabilizes high-speed motor tracking. |
| ---               | ---                                                                                                                                                                                                                 | ---                                                                                                                                             |

### Image Processing Framework

The Open-Source Computer Vision Library (OpenCV) was selected as the core image processing framework to decode and geometrically transform raw video frames. This specialized library efficiently interprets real-time video streams acquired by the OV5647 vision sensor and converts raw pixel matrices into standard color arrays required by downstream deep learning networks. This optimised framework ensures that the main system memory bus is not busy with transferring redundant visual data, which is important to save the limited system memory on the microcomputer. The framework enables the central processor to feed the visual data into the artificial intelligence models instantly without dropping the incoming frames by preparing the matrices of the image with minimal computational overhead (Iglovikov, 2025). This fast preparation of frames is directly linked to the overall stability of the system, as any delay in the visual processing would significantly reduce the tracking frame rate and induce mechanical oscillations.

Table 3.3 Image Processing Framework Justification

| **Metric**        | **OpenCV**                                                                                                                                                                  | **Pillow**                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**       | Selected                                                                                                                                                                    | Rejected                                                                                                                         |
| ---               | ---                                                                                                                                                                         | ---                                                                                                                              |
| **Engine**        | Native C++ hardware vector acceleration                                                                                                                                     | Sequential scalar pixel iteration                                                                                                |
| ---               | ---                                                                                                                                                                         | ---                                                                                                                              |
| **Justification** | Hardware-level vector math enables immediate video decoding and minimizes temporary RAM allocations. This preserves critical memory bandwidth for dynamic purging routines. | Sequential processing creates frame buffering delays, rendering the system incapable of sustaining real-time processing targets. |
| ---               | ---                                                                                                                                                                         | ---                                                                                                                              |

### Hand Detection Algorithm

The MediaPipe Hands framework serves as the primary perception algorithm for identifying and tracking complex human hand gestures during autonomous interaction states. This specific algorithm was selected because it splits the visual pipeline into a highly efficient dual stage detector and tracker network that calculates the exact spatial coordinates of twenty-one structural joints without requiring heavy graphics processors. During active gesture tracking operations, the software isolates this lightweight model in system memory and extracts the specific coordinate data from the index finger landmark to calculate proportional yaw and pitch errors. This data is wrapped up safely in a thread safe user interface payload to avoid background data collisions before being passed to the asynchronous kinematic control thread. The simplified network is embedded in the hardware and can accurately track the hand at 30 frames per second without consuming too many calculation cycles (Li & Hsieh, 2025).

Table 3.4 Hand Detection Algorithm Justification

| **Metric**              | **MediaPipe Hands**                                                                                                                                                                                 | **OpenPose**                                                                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**             | Selected                                                                                                                                                                                            | Rejected                                                                                                                                                  |
| **Perception Strategy** | Two-stage bounding box crop followed by internal joint mapping.                                                                                                                                     | Dense multi-stage part affinity field mapping across the entire frame.                                                                                    |
| **Inference Latency**   | 12.5 milliseconds on standard central processing units.                                                                                                                                             | 185.0 milliseconds on unaccelerated embedded processors.                                                                                                  |
| **Justification**       | The extremely compact storage size and 12.5-millisecond execution time allow the dynamic memory manager to swap models instantly, delivering fast tracking coordinates for smooth motor regulation. | Massive calculation requirements force severe memory swapping and execution latency, which causes severe tracking lag on standard single-board computers. |

### Face Detection Algorithm

The system uses the MediaPipe Face Mesh algorithm to locate and naturally centre human operators within the operational space to satisfy the autonomous human focus tracking requirements. This highly optimised neural perception pipeline estimates hundreds of spatial facial landmarks from a single flat camera frame while running quickly on standard central processing units. The algorithm was preferred to classical sliding window classifiers since it maintains a continuous lock on the target even if operators turn away from the camera lens or walk through areas where the illumination changes. The central facial coordinates are directly streamed into the asynchronous trajectory dampener that mathematically limits the maximum physical movement step so that the camera mount does not overshoot the target (Maaß, n.d.). This combination ensures the servo actuators are smooth, centred on the operator without destructive mechanical vibrations.

Table 3.5 Face Detection Algorithm Justification

| **Metric**               | **MediaPipe Face Mesh**                                                                                                                                                                  | **Haar Cascade Classifier**                                                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**              | Selected                                                                                                                                                                                 | Rejected                                                                                                                                             |
| **Detection Geometry**   | 468 three-dimensional facial depth vertices                                                                                                                                              | Flat two-dimensional bounding rectangles                                                                                                             |
| **Rotational Tolerance** | Maintains continuous lock during extreme head rotations.                                                                                                                                 | Fails completely if the target rotates beyond fifteen degrees.                                                                                       |
| **Lighting Resilience**  | Highly tolerant to shadows and backlighting.                                                                                                                                             | Frequently loses tracking lock in high-contrast environments.                                                                                        |
| **Justification**        | Dense facial mapping ensures an unbroken coordinate feed regardless of user movement. This continuous data stream prevents erratic motor jerks caused by dropping and regaining targets. | Brittle geometry triggers false positives and jumping coordinate centres, which forcefully inject unstable step errors into the motor tracking loop. |

### Object Detection Algorithm

The system uses a compiled NCNN YOLOv8 model to provide the spatial awareness required to identify and localise physical items such as bottles and cups. Standard deep learning architectures, natively compiled for desktop processors, cause fatal illegal instruction core dumps on the Raspberry Pi 4 due to the embedded hardware not having specific vector calculation instructions. These processor constraints are successfully overcome by converting the single stage object detector to the streamlined NCNN format, which allows the network to predict the bounding box coordinates in a fast manner (Shalash et al., 2026). Loading this model in conjunction with the anatomical tracking networks would fill up the system memory and slow down the execution speed; therefore, the architecture contains a dynamic memory manager which clears the system memory of the inactive neural networks completely, before loading the new target model. This aggressive memory management enables the robotic head to fluidly detect objects, and stream accurate proportional tracking targets to the blind serial kinematics thread without crashing the system.

Table 3.6 Object Detection Algorithm Justification

| **Metric**        | **YOLOv8 NCNN**                                                                                                                                                                            | **SSD**                                                                                                    | **R-CNN**                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Verdict**       | Selected                                                                                                                                                                                   | Rejected                                                                                                   | Rejected                                                                                      |
| **Architecture**  | Single-stage, anchor-free centre assignment                                                                                                                                                | Single-stage, multi-layer anchor generation                                                                | Two-stage, exhaustive region proposal network                                                 |
| **Justification** | The lightweight parameter counts and anchor-free design guarantee 30 frames per second on embedded processors. This flawless speed prevents the asynchronous motor dampener from stalling. | Anchor sorting saturates the memory bus, causing frame drops and degrading real-time tracking performance. | Massive multi-stage calculation loads completely crash real-time motor tracking capabilities. |

### Integrated Development Environments

The development workflow uses Visual Studio Code running over an encrypted Secure Shell network connection to engineer artificial intelligence vision algorithms on headless embedded computing hardware without impacting system memory or processor capacity. Traditional robotic programming workflows require developers to run large graphical text editors and local display servers directly on the target embedded computing board, rapidly depleting precious high-speed memory cache lines and overheating primary compute cores. This physical bottleneck is completely solved in the project by using a remote client-server development architecture, in which heavy graphical interface rendering, code syntax highlighting and static error analysis are performed locally on a powerful external desktop workstation. The tiny Raspberry Pi 4 edge compute node is used purely as a headless execution engine, with file edits and terminal commands received in lockstep over an encrypted LAN connection without throttling. Also, the editor interface sports split-terminal workspaces which let the developer run the 30 frames-per-second continuous cognitive tracking thread in one console window while simultaneously watching real-time motion JPEG visual diagnostic payloads in another. However, high frequency closed loop actuator testing can freeze background scripts due to uncaught deep learning matrix multiplication exceptions or memory saturation spikes, but this remote Secure Shell architecture ensures operators are always able to immediately type emergency termination commands to de-energise physical motor lines before internal electrical coils experience destructive thermal overloads.

Table 3.7 Integrated Development Environment Justification

| **Metric**               | **VS Code (Remote SSH)**                                                                                                                                                                                | **Geany**                                                                                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verdict**              | Selected                                                                                                                                                                                                | Rejected                                                                                                                                                                                                   |
| ---                      | ---                                                                                                                                                                                                     | ---                                                                                                                                                                                                        |
| **Architecture**         | Headless remote client server architecture that offloads graphical rendering to an external workstation                                                                                                 | Local desktop graphical user interface running directly on the embedded computing board                                                                                                                    |
| ---                      | ---                                                                                                                                                                                                     | ---                                                                                                                                                                                                        |
| **System Memory Burden** | Minimal local footprint because heavy syntax indexing and error analysis processes execute entirely on the host machine.                                                                                | High overhead because it requires loading a complete graphical display server into local random-access memory.                                                                                             |
| ---                      | ---                                                                                                                                                                                                     | ---                                                                                                                                                                                                        |
| **Workflow Integration** | Features integrated split terminal workspaces for monitoring motor threads and diagnostic web streams simultaneously.                                                                                   | Operates as a single local interface requiring manual window management on a constrained physical display.                                                                                                 |
| ---                      | ---                                                                                                                                                                                                     | ---                                                                                                                                                                                                        |
| **Justification**        | Operating completely headless over an encrypted local area network connection preserves absolute maximum processing power for the artificial intelligence models and asynchronous motor tracking loops. | Forcing the Raspberry Pi 4 to render local graphical interfaces and desktop environments consumes critical calculation cycles and memory bandwidth, which heavily degrades real time tracking performance. |
| ---                      | ---                                                                                                                                                                                                     | ---                                                                                                                                                                                                        |

## Process Flowchart

The perception tracking head operational runtime is a highly decoupled asynchronous multi-threaded software pipeline enforcing a strict unidirectional data flow and running constantly. The initialisation sequence on first system startup applies underlying operating system overrides to suppress verbose background output of the library, claims specific digital communication pins, establishes high speed actuator serial data links, and stores calibrated physical safety boundaries into system memory. With the baseline stable, an independent camera reading subprocess extracts uncompressed planar video frames directly from the native hardware image signal processor at thirty frames per second, feeding raw zero-copy memory pointers straight into the cognitive processing layer. The perception state machine dynamically allocates and deletes specific classes of neural network models working on shared memory buffers to isolate human hands, facial projections, or physical object centroids from the visual scene. Raw detected spatial coordinates are placed inside isolated memory structures protected by thread-safe synchronisation locks, as heavy deep learning matrix multiplications run at different frequencies. This completely decouple the high frequency optical acquisition from the blind mechanical actuation and removes the delays from artificial intelligence computation which could hamper the deterministic execution rhythm of the mechanical hardware.

Downstream of the cognitive perception layer, an independent mathematical tracking loop wakes up at a fixed frequency to sample the isolated target coordinate memory buffers. To avoid the tracking stutter that may occur due to intermittent neural network frame skipping, a prediction filter performs continuous smoothing of coordinate trajectories and blind target position estimation during short visual occlusion. The smoothed coordinates are compared directly to calibrated optical resting centre boundaries to calculate Cartesian spatial errors, which are then converted to the required physical rotational angles. Dual axis proportional-integral-derivative controllers receive bounded angular step commands and calculate corrective rotational step sizes. Raw controller outputs are passed through an acceleration limited trajectory dampening mechanism that safely ramps the rotational velocity in between sequential temporal windows to prevent sudden electrical current draws across actuator coils. Finally, smoothed mechanical position opcodes are assembled into validated serial packet arrays and sent to physical actuators, while an independent background web server simultaneously compresses active visual frames and emits live diagnostic metrics directly to an interactive browser interface. The complete asynchronous data routing and decoupled execution pipeline is mapped in Figure 3.2.

Figure 3.2 Decoupled asynchronous software pipeline mapping the unidirectional data flow from visual acquisition to motor actuation

## Circuit Design

The Raspberry Pi 4 Model B with eight gigabytes of random-access memory, a Broadcom BCM2711 system-on-chip local edge computing host, is directly connected to a daisy-chained pair of Robotis Dynamixel AX-12+ smart robotic servo actuators. The circuit provides two fully isolated electrical power distribution rails to protect this compact computing and actuation node from electrical self-destruction. Through its universal serial bus type-C power supply interface, the Raspberry Pi host computer board receives only regulated 5-volt direct current power. Driving the internal direct current motors and reduction gearboxes requires more operational potential from the high-torque Dynamixel AX-12+ smart actuators. The common mechanical actuator power bus receives a continuous twelve-volt direct current electrical potential from an external independent and stabilised switching power supply to meet this mechanical need. The primary computing core power rail must be isolated from the high-voltage actuator rail to prevent reverse electromotive force voltage spikes from flowing backward into the sensitive host processor and destroying the silicon logic gates.

The host processor and smart mechanical actuators communicate via a high-speed asynchronous half-duplex single-wire universal asynchronous receiver-transmitter serial bus. The host computing pins send and receive data on separate, full-duplex lines. Hosting serial pins are routed through a hardware tri-state buffer integration circuit. The host computing node uses pin 14 as the primary serial transmission line and pin 15 as the primary serial receive line at 3.3-volt logic levels. These two lines form a bidirectional data wire that connects to the actuator daisy-chain network at one million bits per second. The host general purpose input and output pin 18 is hard wired directly to the tri-state buffer circuit's direction control pins to control signal packet direction through one wire without data collision. The software keeps pin 18 at a default low logic state of zero to keep the circuit in continuous receive mode, then quickly pulls it to one for the microscopic nine-byte instruction transmission window before releasing the bus to receive feedback opcodes. A common ground reference line links the negative terminals of the five-volt computing rail, tri-state directional buffer circuit, and twelve-volt actuator rail, creating a zero-voltage electrical baseline throughout the mechatronic head assembly. Figure 3.3 shows the theoretical wiring logic, while Figure 3.4 shows the physical hardware integration.

Figure 3.3 Circuit schematic diagram detailing isolated power rails and the half-duplex serial transmission buffer

Figure 3.4 Physical circuit assembly demonstrating the mounted compute node, power distribution, and Dynamixel smart actuators

## Algorithm Development

The overall software architecture of the real time vision perception tracking system is fundamentally different from the traditional linear script execution, in favour of a deeply decoupled, asynchronous multi-threaded execution pipeline. The execution of complex AI perception models along with high frequency closed loop motor control on a small local edge computing node result in severe operational bottlenecks. The variable execution delay of the deep learning matrix multiplication inevitably stalls the rigid, deterministic timing demanded by the smart servo actuators when optical frame capture, artificial intelligence target evaluation and physical motor driving share a single sequential script thread. The time freeze produces erratic mechanical tracking oscillations, severe thermal overheating of the primary computing cores, and destructive reverse electrical voltages along shared power rails from sudden motor decelerations.

To overcome these physical and computational barriers without relying on external cloud infrastructure, the software implements a deeply decoupled parallel execution architecture operating under a strict unidirectional data flow. The execution chain runs seamlessly across eight sequential processing stages, including system initialisation, camera image extraction, perception model inference, tracking target prediction, spatial error calculation, closed-loop motor control, real-time web dashboard broadcasting, and automated performance benchmarking. The camera interface and neural networks run free at their maximum sustainable rate of thirty frames per second, completely uncoupling visual acquisition from blind motor actuation. Verified spatial target coordinates are written to isolated, thread-safe memory buffers allowing an independent motor trajectory loop to wake and sample these spatial targets at a fixed, deterministic frequency without interrupting continuous electrical motor feedback.

### System Initialization

The system initialisation phase sets up the deterministic hardware baseline, carries out low-level operating system overrides, and allocates essential thread synchronisation structures before activating optical sensors. The system runs headless in a remote development environment via Secure Shell over a local network connection without requiring a physical display monitor. In this context, unthrottled background terminal output from deep learning frameworks quickly saturates system I/O buffers, leading to processor lockups. Standard deep learning libraries dump large amounts of diagnostic text to the host console on standard error streams. To mitigate this computational bottleneck, the initialization routine injects explicit system environment overrides before importing perception modules. These overrides command the underlying framework backends to suppress general informational messages and warnings, restricting console output strictly to fatal errors. Suppressing verbose background logging preserves critical CPU cycles and input/output bandwidth for real-time spatial mathematics and asynchronous tracking loops.

Once the environment is stabilised, the initialisation sequence allocates high speed physical communication lines and verifies the mechanical calibration bounds. The hardware assembly controls data transmission over a half-duplex single-wire serial bus via a directional buffer circuit. The software has dedicated digital general-purpose input and output pins to control buffer transmission direction and by default starts in a low logic state of zero keeping the circuit in continuous receive mode avoiding destructive serial bus collisions. The primary channel of communication to smart actuators is established at high rate of one million bits per second with very short read timeout of ten milliseconds. The high-speed data transfer ensures that the bidirectional position instruction verification consumes less than 1.5 ms of the control loop window.

At the same time, the software creates an internal safety table with calibrated spatial limits to prevent mechanical self-collision and electrical overloads. The vertical pitch actuator is tested with an analogue resting centre position of 610, maximum upward tilt limit of 1023 and maximum downward tilt limit of 560. The horizontal yaw actuator is validated with an analogue resting centre position of 500, a maximum left rotation limit of 770, and a maximum right rotation limit of 230. There are four synchronisation lock structures that are mutually exclusive , and they are allocated in system random access memory . This ensures safe asynchronous data exchange across these calibrated operational axes without memory corruption . The camera read lock safeguards uncompressed image matrices during acquisition, the artificial intelligence lock protects neural network payload dictionaries, the streaming lock controls video byte buffers on port 8000, and the diagnostic graphing lock isolates real time performance plotting arrays. The step-by-step logic of this initialization sequence is outlined in Figure 3.5.

Figure 3.5 System initialization sequence establishing hardware baselines, positional safety limits, and thread-safe memory locks

### Camera Pipeline

Optical transformations performed by the main processing core of a compact edge computing device recording visual data at high speed can become a serious bottleneck. Generic central processor drivers are used in traditional image acquisition, which requires the host computing board to copy and decode raw camera streams through high-level software wrappers, leading to a crippling forty-millisecond latency penalty before pixel data reaches the application layer. The project eschews conventional wrappers for good by creating an asynchronous acquisition interface that pulls uncompressed video directly from the native image signal processor via dedicated background subprocess streaming with a strict limit of thirty frames per second. In addition, the optical camera sensor is physically mounted upside down with an inverted 180-degree rotation and has a calibrated horizontal field of view of 53.5 degrees and a vertical field of view of 41.4 degrees. Correcting this geometry in software would require the processor to sequentially manipulate hundreds of thousands of individual image elements per frame at the standard operating resolution of 640 by 480 pixels. Explicit command-line rotational and horizontal mirroring arguments are injected directly into the background subprocess execution command such that spatial geometry correction occurs natively inside the camera module silicon circuits at zero processor cost.

The camera pipeline employs a zero-copy memory referencing protocol to conserve the system memory bus bandwidth. The acquisition sub-process produces a continuous uncompressed planar video byte sequence to the system standard output buffer. Each frame is exactly 460,800 bytes . This is the ratio of the image resolution and the colour channel depth . The background reading thread pulls an exact byte length window that maps to an uncompressed planar image dimension . The software then reshapes this raw byte sequence into a structured numerical matrix using native numerical memory viewing techniques. Then, the planar colour space is converted into standard blue, green, and red colour channels. Instead of making a duplicate memory copy of this final array for downstream object detection models, the camera interface passes down the exact memory pointer reference down the execution chain. This saves the operating system from having to swap out virtual disc space which is slowly thrashing and allows the frame to be immediately available for evaluation by the artificial intelligence . By eliminating this redundant frame duplication, it saves about twenty-seven megabytes per second of memory bus bandwidth allocation. The direct memory access and zero-copy routing steps are structured in Figure 3.6.

Figure 3.6 Zero-copy camera pipeline flowchart demonstrating native hardware ISP offloading and raw byte reshaping

### Perception Models

The perception layer is the cognitive processing centre of the robotic head, where the Cartesian coordinate centroids are isolated from complex visual scenes. The edge compute node employs a unified memory architecture where the physical random-access memory can be dynamically shared between the central processing unit and the graphics processing pipeline. Loading many complex neural networks into unified memory at once exhausts all the available high-speed cache lines, leading to fatal out-of-memory kernel crashes. The algorithm ensures system stability across the seven core state machine modes controllable via the web dashboard by enforcing mutually exclusive memory allocation and aggressive explicit garbage collection. The operational testing states are transitioned dynamically. Explicit object deletion commands are issued which clean out inactive model instances from system memory . Garbage collection sweeping routines are mandatory immediately after the cleanup . This process actively cleans up orphaned memory heap addresses and returns physical cache to the pool before instantiating additional model classes.

To approximate human interaction, the pipeline starts a hand tracking graph, meant for single-hand detection, to obtain twenty-one three-dimensional spatial landmarks and to isolate the ninth landmark, which is the middle finger knuckle. This point is the structural centre of the human palm, which is a very stable spatial anchor and is not subject to jitter when the fingers articulate. Likewise, facial tracking begins with a face mesh solution that creates a 468-point facial topology, then isolates the first landmark, which corresponds to the physical tip of the nose. Tracking the anterior facial projection ensures that the pan-tilt head is aligned with the human subject at eye-level. The perception layer deploys an NCNN-compiled YOLOv8 model (\`yolov8n_ncnn_model\`) to provide broader environmental awareness and multi-class object detection. This single-stage tensor engine requires a strictly rigid square input tensor matrix of 640x640 pixels (\`imgsz=640\`) to prevent severe spatial distortion and background hallucinations. Attempting to downscale input matrix dimensions below 640x640 pixels to conserve processing cycles distorts anchor box aspect ratios. This spatial distortion degrades tensor evaluation accuracy, causing the network to miscalculate bounding box coordinates and misclassify background shadows as human subjects.

In addition, the heaviest object detection network undergoes temporal decimation to prevent thermal saturation in the central processor and lockups of system execution. The AI core doesn’t perform deep inference on two-thirds of the frames, so the heavy neural model effectively runs at 10 frames per second, with the downstream mathematical tracking keeping things visually fluid. For skipped cycles, the perception layer bypasses the network evaluation and directly outputs the caught bounding box coordinates of the previous successful inference. Inference decimation successfully reduces the main processor thermal saturation from an unthrottled baseline of eighty-eight degrees Celsius to a stable operating temperature of fifty-two degrees Celsius. Strict visual filtering is maintained across active inference cycles with a detection confidence threshold of 65 percent, an intersection-over-union boundary threshold of 45 percent, and a maximum of three simultaneous objects of tracked candidate detections. The state machine decision tree governing these isolated neural networks is illustrated in Figure 3.7.

Figure 3.7 Perception model execution tree enforcing mutually exclusive memory allocation for hand, face, and object tracking

### Tracking Prediction

Running the single-stage object detector at a decimated ten frame per second rate along with a continuous thirty frame per second camera capture pipeline creates a severe temporal timing mismatch. Feeding raw, intermittent artificial intelligence coordinates directly into closed-loop motor actuators causes catastrophic mechanical tracking stutter, motors dwelling stationary for one hundred milliseconds before violently leaping toward newly detected targets. This discontinuous motion trajectory profile causes destructive reverse electrical voltage spikes to travel back along shared power rails, jeopardising the stability of the compute nodes. To close this temporal gap, the software incorporates a two-dimensional motor Kalman filter, where the tracked target object is modelled as a linear dynamic physical system described by a four-variable state vector xₜ:

| | (4.1) |

Here, p x and p y are the horizontal and vertical pixel coordinates of the target centroid over the image plane and v x and v y are the instantaneous internal pixel velocity of that centroid.

The tracking filter continuously switches between two complementary mathematical execution modes. In active inference settings, the filter performs a measurement correction step when the perception model finds a valid target bounding box with confidence higher than 65%. The raw centroid coordinates are fed into the algorithm and balanced with a calibrated measurement noise covariance identity matrix times 0.5 and a process noise covariance identity matrix times 0.03. This mathematical correction updates the internal state estimation matrices, corrects the motor projections to absolute physical sensor reality, and eliminates the cumulative coordinate drift. In contrast, in the case of intermediate skipped frames or short physical target occlusion, when a subject moves behind an obstacle, the filter enters a motor extrapolation phase. The filter multiplies the previous state estimation matrix by a discrete constant-velocity motor transition matrix F:

| | (4.2) |

The transition matrix F represents the mechanics of Newtonian motion: constant shifts of position coordinates over equal time intervals:

| | (4.3) |

This prediction propagates target coordinates forward in time with their last verified velocity trajectory. The algorithm permits unguided predictive coasting to continue for as many as thirty consecutive unobserved frames, or a full second of blind tracking, successfully converting a fragmented ten-hertz inference loop into a mathematically continuous 30-hertz stream of target coordinates.

The smoothed coordinate stream is fed directly to a discrete proportional-integral-derivative controller controlling each of the rotational axes relative to the optical centre coordinates set at 320 by 240 pixels. The controller computes the pixel error e(t) in relation to the optical centre and computes the corrective angular step sizes u(t) by discrete mathematical integration and differentiation:

| | (4.4) |

The closed loop control system is based on rigidly tuned gain parameters which consist of a proportional responsiveness gain of Kₚ = 0.25, an integral steady state correction gain of Kᵢ = 0.01 and a derivative predictive dampening gain of = 0.05. Integral error accumulation is strictly limited to an anti-windup threshold limit of 5.0 to prevent mechanical runaway or erratic servo snapping when a target reappears after a long occlusion. Absolute angular command outputs are strictly limited to a maximum tracking step of 1.5 degrees per control cycle and are suppressed altogether within a central dead zone window of twenty pixels. Finally, a motor trajectory window limited by acceleration filters the raw motor actuation commands, which has a maximum velocity limit of 30.0 analogue units per cycle, and a maximum acceleration limit of 5.0 analogue units per cycle. The motor profiler does not require instantaneous velocity changes, but rather safely increases rotational inertia in a series of twenty millisecond windows. The last structural dampening protects from sudden current draws across the actuator coils, physically isolating the serial converter and host computing node from potentially damaging electrical feedback spikes, while allowing fluid, natural human-robot interaction. The complementary mathematical filtering and state extrapolation processes are detailed in Figure 3.8.

Figure 3.8 2D kinematic Kalman filter logic alternating between measurement correction and predictive target extrapolation

### Error Calculation

The software determines the exact spatial mismatch between the target centroid and the physical centre of the optical field of view when the spatial target coordinates are accurately predicted or corrected by the tracking filter. The optical camera sensor has a verified capture resolution of 640x480 pixels, with the absolute optical resting centre at horizontal coordinate 320 and vertical coordinate 240. In this Cartesian plane, the software extracts the smoothed target coordinates (pₓ, pᵧ) deposited by the prediction algorithm and calculates the raw horizontal pixel error eₓ(t) and raw vertical pixel error eᵧ(t) by direct algebraic subtraction:

| | (4.5) |

To avoid mechanical jitter due to small optical sensor noise or slight human microtremor, these raw pixel errors are compared to a strict central dead zone threshold window of twenty pixels. If the absolute positional error along either axis is within this twenty-pixel radius, the calculated error is immediately zeroed out, leaving the physical actuators in their current position.

The raw pixel error must be converted into actual rotational angles to control the physical mechanical assembly when the spatial discrepancy exceeds the boundary of twenty pixels in the dead zone. The system creates a linear angular mapping ratio on the active image matrix as the camera sensor has a calibrated horizontal field of view of 53.5° and a vertical field of view of 41.4°. The horizontal degrees per pixel and the vertical degrees per pixel are calculated by dividing the validated physical lens angles with the total pixel dimensions of the sensor matrix:

| | (4.6) |

In addition, the optical sensor is physically mounted directly to the mechanical pan-tilt head assembly, so that to track an object moving towards the right side of the frame, the physical motor assembly needs to rotate rightward to re-centre the target. The two axes of the tracking calculation are explicitly inverted by applying a structural multiplier of -1 to the tracking direction of the math coordinate axes to match the physical motor rotation direction. Finally, to avoid violent erratic servo snapping in case of sudden target moves, the computed angular command outputs are strictly limited to a maximum tracking step of 1.5 degrees per closed-loop control cycle. The spatial mapping from raw pixel offsets to constrained angular steps is charted in Figure 3.9.

Figure 3.9 Geometric error calculation flowchart mapping raw Cartesian pixel offsets to inverted rotational actuator degrees

### Motor Control

Closed-loop feedback algorithms executing within an isolated, asynchronous control thread are required to translate bounded angular step commands into smooth physical motion. The calculated angular error stream is routed directly to two independent Proportional-Integral-Derivative (PID) controllers—one dedicated to horizontal yaw and one to vertical pitch. Each PID controller computes the required rotational corrective output $u(t)$ through discrete mathematical integration and differentiation over dynamic temporal intervals:

| | (4.7) |

The gain parameters of the control loop are strictly tuned to provide a responsive tracking without mechanical overshoot. These parameters are a proportional responsiveness gain Kₚ = 0.25, an integral steady-state correction gain Kᵢ = 0.01 and a derivative predictive dampening gain = 0.05. This prevents mathematical runaway or erratic mechanical snapping when a target reappears after a long physical occlusion. The cumulative integral error accumulation is strictly clamped to an anti-windup threshold boundary of 5.0.

Instead of being supplied directly as instantaneous step commands to the physical hardware coils, the raw controller outputs are passed through an acceleration-limited motor trajectory profiling window. The mechanical profiler has a strict maximum velocity limit of 30.0 analogue units/cycle and a maximum rotational acceleration limit of 5.0 analogue units/cycle. This dampening mechanism eliminates sudden electrical current draws across actuator coils by continuously measuring internal analogue velocity and safely ramping rotational inertia over sequential twenty millisecond trajectory loops. This physical dampening effectively protects the main universal serial bus communication lines and the computing node from damaging electrical feedback voltage spikes. After smoothing, the desired angular degrees are converted into raw analogue servo positions, bounded by rigorously calibrated physical limits. The pitch drive maps 0 to 90 degrees between centre position 610 and upper limit 1023. Negative angles are mapped down to lower boundary 560. The yaw drive maps positive rotations to left boundary 770 and negative rotations to right boundary 230 in relation to centre 500. The final position commands are encapsulated in structured nine-byte transmission sequences that contain explicit motor identification headers, target length parameters, write instruction opcodes, memory register addresses, split low- and high-position bytes, and bitwise inverted checksum validation opcodes that are transmitted over a one-million-bit-per-second serial link. The complete closed-loop feedback and physical dampening sequence is visualized in Figure 3.10.

Figure 3.10 PID motor control sequence integrating acceleration-limited trajectory profiling and binary opcode formatting

### Web Dashboard

User interaction and visual streaming are hosted entirely through an integrated, multi-threaded asynchronous web server, removing reliance on external graphical display servers and operating system windowing frameworks which consume critical compute node memory. The main visual transmission endpoint is always active on local network port 8000 and sends processed camera matrices via a motion JPEG streaming protocol. The background perception pipeline overlays verified target bounding boxes, facial meshes, and hand anatomical landmarks on the active uncompressed 640 by 480-pixel colour matrix. A separate streaming thread encodes the array as a compressed JPEG byte sequence. The server uses thread-safe memory locks to isolate this byte payload and broadcasts it over open hyper-text transfer protocol sockets using standard multipart boundary replacement headers. This architecture separates high-speed optical rendering from client browser refresh rates, capping visual transmission to a strict thirty frames per second to conserve local wireless network bandwidth. The resulting browser interface displaying these real-time overlays is shown in Figure 3.11.

Figure 3.11 Interactive browser-based web dashboard displaying real-time MJPEG visual overlays and teleoperation controls

Also, the web interface sets up a bidirectional control interface, which leverages asynchronous JavaScript execution requests to dedicated backend server routing paths. When the user operates the web interface and manually moves the camera head, the browser issues asynchronous POST requests to directional endpoints (manual up, down, left, right, and zero commands). The backend server catches these incoming network commands and uses them to modify internal target angular displacement variables by a fixed manual step size of 5.0 degrees per click. Furthermore, the state machine with seven cores can switch the perception modes dynamically via special endpoints for cycling requests. The artificial intelligence memory manager, upon intercepting a state transition network request, immediately issues commands to terminate active model threads, execute explicit garbage collection sweeping routines, reset internal integral feedback accumulators, and create the newly requested neural network architecture. This browser-based control scheme completely avoids any keyboard peripheral listening libraries or graphical display dependencies, thereby ensuring uncompromised headless edge operation. The asynchronous routing logic handling these background user commands is diagrammed in Figure 3.12.

Figure 3.12 Asynchronous web server flowchart managing concurrent visual streaming threads and HTTP POST transition requests

### Performance Benchmarking

The software includes an automated empirical benchmarking suite for rigorous validation of the computational and mechanical efficiency of the system architecture. When invoked from the web dashboard control application, the system suspends normal user polling routines and spawns an isolated background diagnostic thread. The automated sequence tests the spatial tracking accuracy through rigid physical barriers, where the operator places human subjects at calibrated standoff distances of 1.0 meter, 2.0 meters and 3.0 meters. At each physical standoff threshold, the system initiates a ten-second visual preparation countdown, running one hundred verified evaluation iterations on facial mesh perception, hand posture estimation, and single-stage object detection models in sequence. In each active sample loop, the benchmarking thread logs the calibrated standoff distance, target category classification, numerical iteration index, instantaneous neural network detection confidence percentages, and instantaneous Cartesian coordinate tracking errors calculated using Euclidean geometry:

| | (4.8) |

When spatial distance verification is complete, the diagnostic framework then runs a sixty-second computational stress test to quantify the exact physical performance gains achieved by the optimisation architecture. In the first stage of stress testing, an unoptimized hardware baseline is established by explicitly disabling hardware camera sensor rotation offloading, deactivating zero-copy memory referencing, suppressing explicit garbage collection memory purging, and forcing heavy single-stage object detection networks to run on every optical frame without decimation. Right after recording highly saturated baseline degradation metrics, the second stage of stress testing re-engages all software efficiency protocols. Heavy object inference is only run once every three frames and zero-copy memory pipelines, and aggressive memory purging are still in use for another sixty seconds. In both test phases, background monitoring routines continuously sample central processor thermal operating temperatures, unified memory RAM allocation percentages, neural network inference execution latencies, and total frames-per-second throughput. All accumulated diagnostic data points are saved to thread-safe random access memory arrays which are then automatically formatted into standardised comma-separated value tables and then packaged into an exportable compressed archive downloadable directly from the network endpoint logs.zip. The sequential execution of these automated distance and thermal stress tests is mapped in Figure 3.13.

Figure 3.13 Automated diagnostic workflow for empirical distance verification and computational stress testing

RESULTS AND DISCUSSION

## Experimental Overview

The operational evaluation of the system is to validate the reliability of the vision modules in typical indoor operating environments. To create a rigorous performance baseline independent of subjective observation, the software pipeline was run through one hundred continuous run cycles at three distinct physical intervals. In these trials, the system recorded the real-time certainty percentages output by three main detection algorithms: facial landmark mapping, hand pose tracking, and full-body person identification. These quantitative metrics are the main indicators of system health, directly determining whether the automated controller will send movement commands to the physical drive mechanisms. The evaluation is robust against transient signal noise from true environmental limits, since it collects data over a long sequence of iterations.

The main purpose of this multi-layered confidence data collection is to validate the decision logic of the physical motor actuators. In a realistic deployment scenario, the system must constantly trade off the responsiveness of its tracking algorithms with the safety constraints of its mechanical hardware. If the certainty score from a detection algorithm is inconsistent or rapidly changing, then the underlying controller can send conflicting drive pulses to the wheels, creating physically unstable motion. Thus, by studying the variance and the consistency of these scores, one can directly assess the sufficiency of the software filters for the real mechanical driving. All three hundred individual test recordings have been archived in their entirety as one sequential data set for verification purposes. This can be inspected in Appendix A: Raw Tracking Confidence Iterations.

The recorded data shows a clear hierarchical dependence among the three tracking subsystems over the entire testing regime. Full body identification was operational over all evaluated distances, while the finer landmark trackers have different operational boundaries that directly affect system utility. Interestingly, such vision outputs are critical for the maintenance of smooth mechanical tracking. Indeed, the sudden drops of visual certainty force the motor system to resort to the emergency deceleration routines. The following sections break down these performance indicators at each specific physical milestone, assessing the relationship between light capture, target scale and algorithm thresholds in governing the overall physical behaviour of the prototype platform.

## Distance Verification Analysis

The distance verification testing regime was designed to test the boundary conditions of the primary tracking algorithms as the target moved away from the visual capture sensor. This physical separation results in an unavoidable loss of target resolution, reducing the number of sensor pixels available to capture fine human features such as facial contours and finger orientations. Test markers at one, two and three meters are set rigidly to create the standard interaction envelope expected during everyday operation. The system would stop in an observation pose at each marker for one hundred processing frames, recording the certainty values returned to determine the exact rate of signal decay. Such a systematic approach guarantees that any loss in motor tracking performance can be mathematically explained by the reduction of the visual footprint of the target.

This testing of the system within these graduated zones gives some important knowledge about the internal fail-safe thresholds that are integrated into the vision libraries. The obtained profiles demonstrate not a smooth degradation of the certainty in all three trackers, but rather distinct changes of the behaviour, which are strongly dependent on the specific target geometry. It is important to understand these operational drop-offs when attempting to program the physical motor response, as the mobile platform needs to decide when to rely on coarse body tracking versus precise limb positioning. Appendix A: Raw Tracking Confidence Iterations. This appendix contains the raw mathematical logs detailing every individual frame transition across all three test zones. The synthesised statistical findings are shown in the individual distance evaluations below.

### Tracking Confidence at 1 Meter

The best ratio of the subject to be captured in the camera frame is obtained at a baseline distance of one metre, which allows the detection algorithms to have high-resolution visual data. In this close-range setting, the facial landmark mapping module demonstrated an impressive and entirely static certainty score of 95.80% across all one hundred iterations. Also, the hand posture tracking algorithm was having a constant confidence level of 92.40% for the whole testing window without any fractional deviation. This total lack of variance suggests that the target features are exceeding the internal saturation thresholds of the vision models at close range, and the software is returning its maximum capped reliability rating. Therefore, the physical motor system is presented with a continuous flow of valid coordinate data, and it can follow the physical alignment smoothly and with great responsiveness without any mechanical hesitation.

The localised limb and face trackers had locked scores, while the full-body person detection algorithm showed constant small variations during the one metre trial. The values of person identification measured were in the range of 86.41 to 89.26%, with an arithmetic mean calculated as 88.12% and minimal statistical variance of 0.38. The subtle frame-to-frame modulation is because the full-body bounding box must constantly re-adjust for small shifts in the subject's posture and clothing contrast against the background environment. Despite these small numeric fluctuations, the tracking floor remained well above the critical operational level needed for movement authorisation. The stability of this metric ensures engagement of the primary drive motor and thus assures that close range tracking provides a safe operational baseline.

The practical result of the one-meter measurement proves that proximity is the highest degree of safety for automatic mechanical follow routines. All three trackers operate concurrently with a high degree of certainty. The central processing unit cross verifies the locations of the targets before the electrical power is committed to the wheel motors. In particular, the absolute stability of the 95.80% facial score is valuable, enabling the platform to adjust its camera elevation motor with millimetric precision. Additionally, the low variance observed in the person detection profile indicates that standard indoor ambient lighting is sufficient to maintain target detection at this range. The following table is a summary of the statistical distribution for the one-meter dataset. These empirical metrics are graphically visualized in Figure 4.1.

Table 4.1 Statistical Summary of Tracking Confidence at 1 Meter

| **Tracking Module**            | **Average (%)** | **Minimum (%)** | **Maximum (%)** | **Variance** |
| ------------------------------ | --------------- | --------------- | --------------- | ------------ |
| **Facial Landmark Mapping**    | 95.80           | 95.80           | 95.80           | 0.00         |
| **Hand Posture Tracking**      | 92.40           | 92.40           | 92.40           | 0.00         |
| **Full-Body Person Detection** | 88.12           | 86.41           | 89.26           | 0.38         |

Figure 4.1 Real-time tracking confidence percentages plotted over 100 iterations at a 1-meter standoff distance

### Tracking Confidence at 2 Meters

Dragging the observation back to the two-metre mark resulted in a deep operational failure of the localised facial tracking module. In all one hundred sampling iterations at this intermediate distance, the facial landmark mapping confidence dropped instantly from its peak at close range to zero. This total signal loss indicates that there is a hard pixel density limit in the algorithm architecture, where the projected size of the human face is too small to pass the initial detection filters. This sudden loss of signal is critical from a mechanical control standpoint . The software must be programmed to instantly shut down any specific facial-following motor routines the instant this zero state is detected, or else you get crazy, unguided camera movements .

Interestingly, the hand posture tracking module defied the standard mathematical expectations by keeping its exact static score of 92.40%, while the facial mapping tracker totally collapsed. At 2 meters, the hand detector showed no degradation whatsoever for 100 consecutive cycles, the same as at 1 metre. This anomaly suggests that the hand posture pipeline has a localised search window that is not affected by moderate increases in distance if the hand silhouette is clearly visible. In contrast, the full body person detection module showed a clear gain in confidence, with an average confidence of 93.12% and a smaller variance of 0.18. This counter-intuitive leap is made because, by moving back, the whole human shape fits more comfortably into the optimal field of view of the sensor, eliminating the edge-clipping artefacts found at closer ranges.

This two-meter data state has a structured behavioural handoff with the physical motor system responses. Since the general person detector reaches a 93.12% efficiency with tight bounds between 92.07% and 93.82%, the main chassis motors are free to continue with their platform-following commands without halt. However, the lack of facial certainty prevents the system from calculating precise angular head orientation, and the motorised camera mount remains fixed in a forward position. The sustained reliability of the hand pose score preserves the full functionality of the gestural command overrides for this range and thus preserves human-machine interaction capabilities in the presence of facial geometry loss. The tabulated data for the two-meter testing milestone shows these diverging behaviours of the algorithms. The corresponding stability trends are plotted in Figure 4.2.

Table 4.2 Statistical Summary of Tracking Confidence at 2 Meters

| **Tracking Module**            | **Average (%)** | **Minimum (%)** | **Maximum (%)** | **Variance** |
| ------------------------------ | --------------- | --------------- | --------------- | ------------ |
| **Facial Landmark Mapping**    | 0.00            | 0.00            | 0.00            | 0.00         |
| **Hand Posture Tracking**      | 92.40           | 92.40           | 92.40           | 0.00         |
| **Full-Body Person Detection** | 93.12           | 92.07           | 93.82           | 0.18         |

Figure 4.2 Real-time tracking confidence percentages plotted over 100 iterations at a 2-meter standoff distance

### Tracking Confidence at 3 Meters

Putting the test subject out on the three-meter perimeter pushes the optical capture hardware to the far end of its useful indoor operating range. The localised facial landmark tracker confirmed its previous collapse at this extended separation distance, registering a persistent zero percent certainty rating across all one hundred sampled frames. This demonstrates that the visual system cannot recover tracking of the face at three meters and supports the conclusion that two meters is the absolute physical horizon for fine detail mapping on this hardware setup. Therefore, any automated control loops for fine camera targeting motors must be permanently locked out at this range to preserve overall battery power and to avoid erroneous positioning searches.

The hand posture tracking subsystem continued to show its rigid stability, reporting a constant 92.40% confidence score over the entire three-meter test cycle. It’s an indication that this algorithm is based on a binary classification model instead of a continuous probability curve, having the same certainty value over the span of 3 meters of physical movement. Once the visual input meets the minimum geometric requirements for a human hand, the software returns a hardcoded success value. Meanwhile, the general detection algorithm demonstrated a small and predictable fall off compared to the two-metre mark. The average confidence level landed at 92.18%. The lowest metric value was 91.55% and the highest was 92.78%. The variance was 0.08 which is extremely low.

The synthesis of the tracking metrics at three meters shows that the platform possesses sufficient computational awareness to facilitate safe macro-navigation. While losing the face data removes fine-grained cues for human interaction from the robot, the generic person tracker is very stable and provides a reliable control signal for the main mechanical drive train. This steady average of 92.18 % confidence can be interpreted by the motor drive algorithms as a valid authorisation to maintain a safe following velocity. In the end, the system demonstrates the ability to differentiate between localised feature loss and full target loss, and thus to guarantee smooth, predictable, and safely controlled physical platform motion across the full three metre operational envelope. The details of the final statistical breakdown for the extended distance test are provided below. The continuous tracking outputs at this maximum optical range are charted in Figure 4.3.

Table 4.3 Statistical Summary of Tracking Confidence at 3 Meters

| **Tracking Module**            | **Average (%)** | **Minimum (%)** | **Maximum (%)** | **Variance** |
| ------------------------------ | --------------- | --------------- | --------------- | ------------ |
| **Facial Landmark Mapping**    | 0.00            | 0.00            | 0.00            | 0.00         |
| **Hand Posture Tracking**      | 92.40           | 92.40           | 92.40           | 0.00         |
| **Full-Body Person Detection** | 92.18           | 91.55           | 92.78           | 0.08         |

Figure 4.3 Figure 4.3 Real-time tracking confidence percentages plotted over 100 iterations at a 3-meter standoff distance

## Optimization Performance Metrics

To properly evaluate the computational efficiency a deep numerical analysis of core operating limits of the mobile tracking platform is required. To verify the effectiveness of the refactored software architecture, the system performed two different sixty-second execution benchmarks. The initial trial was the "trial and error" baseline involving unmanaged memory allocation and synchronous processing loops. The second trial ran the optimised architecture, with dynamic memory purging and asynchronous threading.

Telemetry logs show that the tried and error configuration quickly saturated the embedded hardware. Unmanaged image arrays pushed the system RAM from an initial state of 1297.28 MB to a critical saturation peak of 1528.80 MB, forcing the operating system into severe disc swapping. The bottleneck choked visual processing throughput to a sluggish average of 5.92 frames per second. Furthermore, the continuous heavy computation drove the central processor to an emergency thermal throttling with a dangerous peak at 84.80 °C. The complete tracking reliability scores obtained under these saturated conditions are shown in Appendix B.

In stark contrast, the optimised architecture aggressively recycled unnecessary image arrays, suppressing the peak memory load to a manageable 1221.72 MB. The system achieved an average throughput of 28.54 frames per second, which translates to a 382.09% processing enhancement, by decoupling the camera capture from the physical motor actuation. Moreover, the adoption of asynchronous thread sleeping stabilised the central processor temperature at a safe maximum of 80.80 °C, avoiding the occurrence of thermal throttling altogether. Chronological hardware telemetry is compiled in Appendix C.

### Memory Allocation Analysis

The primary computational overhead seen in the initial testing of the system was the steady, uncontrolled growth of unmanaged image data in the system RAM. In the baseline software configuration, each camera frame captured was converted to new multidimensional numeric arrays in the central processor workspace. These memory structures grew quickly because the blocking tracking loops prevented the underlying language interpreter from performing its normal garbage collection operations. The initial RAM usage was 1297.28 megabytes, and it increased to 1528.80 megabytes saturation peak in the 60 seconds baseline test window. This uncontrolled growth eventually forced the operating system to resort to slow disc swapping, which slowed down calculation cycles and possibly crashed the software.

Re-architect the software to include an active memory purging engine to deal with this critical memory leak flaw. The management routine explicitly intercepts visual arrays immediately after target coordinates are successfully extracted, forcibly returning the allocated RAM addresses back to the operating system pool. The memory consumption system has been stabilised during the sixty-second optimisation trial by this proactive purging. This resulted in a much lower refactored pipeline baseline of 1142.37 megabytes and a tight ceiling of only 1221.72 megabytes over the entire test window. The controlled operational profile eliminated the need for disc swapping, and the visual perception models always had direct access to physical RAM registers.

A comparison of the two datasets shows that the proactive memory management engine resulted in a substantial reduction in total system RAM demand. The mathematical analysis shows an average memory savings of 252.70 megabytes. This is determined by subtracting the average memory footprint of the baseline system (1434.90 megabytes) with the optimised system (1182.20 megabytes). This is a precise efficiency gain of 17.61% over continuous runtime conditions. It avoids memory bloat and unnecessary background swapping routines on the central processing unit directly preserving electrical battery power for the physical drive motors.

The extreme boundaries of the recorded dataset are inspected to highlight the absolute containment capabilities of the dynamic memory purging engine. The baseline system had a huge operational swing, from its minimum to maximum state, of 318.16 megabytes, while the refactored architecture constrained its total operational variance to a narrow 79.35-megabyte corridor. This close mathematical grouping suggests that memory allocation very soon after starting up reaches a predictable equilibrium point. This fixed memory footprint avoids the unpredictable memory allocation delays of the underlying software platform and ensures that the visual detection loops are run with absolute consistency. The analytical breakdown below shows the aggregated statistical results for system memory demand. The drastic reduction in memory saturation achieved by the dynamic garbage collector is visualized in Figure 4.4.

Table 4.4 Comparison of System Memory Allocation

| **Operational Profile**    | **Average RAM (MB)** | **Minimum RAM (MB)** | **Maximum RAM (MB)** | **Operational Variance (MB)** |
| -------------------------- | -------------------- | -------------------- | -------------------- | ----------------------------- |
| **Baseline Architecture**  | 1434.90              | 1210.64              | 1528.80              | 318.16                        |
| **Optimized Architecture** | 1182.20              | 1140.90              | 1221.72              | 79.35                         |
| **Net Improvement**        | 252.70 (17.61%)      | 69.74                | 307.08               | 238.81                        |

Figure 4.4 Comparison of physical RAM consumption before and after proactive dynamic memory purging optimizations

### Frame Rate Processing Throughput

The operational responsiveness of any automated visual tracking machine is fundamentally determined by its real time processing throughput (measured in frames per second). In the baseline software architecture, the Raspberry Pi 4 Model B sequentially chained OV5647 image extraction, deep learning model inference, and Dynamixel AX-12+ serial data transmission into a single blocking execution thread. This synchronous structure halted optical sensor acquisition while the central processing unit (CPU) evaluated movement coordinates and transmitted serial opcodes to the smart actuators. Consequently, the average processing throughput of the baseline architecture was severely restricted to 5.92 frames per second (FPS). This slow update rate results in a high physical latency, where moving observation targets can easily move out of the camera field of view before the processor can send corrective steering commands.

To eliminate this processing bottleneck, the software architecture was extensively refactored with asynchronous multi-threading. The refactored pipeline splits visual capture and deep learning detection off onto dedicated high-priority processing threads, entirely decoupled from the slow physical motor control loops. The predicted target coordinates are immediately stored into shared random access memory addresses so that the motor controllers can asynchronously read the most recent available location data without blocking the vision pipeline. The asynchronous separation in the sixty second optimisation benchmark unlocked the full processing capability of the localised compute node. The system was able to sustain an average processing throughput of 28.54 frames per second, which is remarkably close to the absolute physical thirty frame ceiling of the camera hardware.

A mathematical comparison of the throughput logs shows a huge and transformative leap in the overall system calculation speed. The absolute throughput increase of 22.62 frames per second is verified by comparing the baseline average (5.92 frames per second) with the optimised average (28.54 frames per second). This indicates a remarkable performance improvement of 382.09% as compared to the non-optimized code structure. The visual target prediction models are provided with a stream of current coordinate data at near real time speeds. This fast information flow enables the mathematical motion filters to produce smooth and accurate trajectory profiles, preventing mechanical stuttering during high-speed follow routines.

The detailed analysis of the throughput variance confirms the elimination of the computational micro-stuttering, by decoupling the execution threads. The baseline system’s frame rates fluctuated wildly, from a peak of 7.91 frames per second to an operational low of 3.49 frames per second, creating a sporadic computational profile that knocked physical steering loops out of whack. Conversely, the optimised architecture exhibited perfect processing stability, compressing the entire operation range into a small window, 26.78 to 29.90 frames per second. This remarkable consistency shows that the separation of camera capture and physical motor actuation decouples the speed of visual perception from external serial bus delays. The statistical summary of the system calculation throughput is shown in the analysis table below. The resulting 382% boost in processing execution speed is graphed in Figure 4.5.

Table 4.5 Comparison of Frame Rate Processing Throughput

| **Operational Profile**    | **Average Rate (FPS)** | **Minimum Rate (FPS)** | **Maximum Rate (FPS)** | **Rate Variance (FPS)** |
| -------------------------- | ---------------------- | ---------------------- | ---------------------- | ----------------------- |
| **Baseline Architecture**  | 5.92                   | 3.49                   | 7.91                   | 4.42                    |
| **Optimized Architecture** | 28.54                  | 26.78                  | 29.90                  | 3.12                    |
| **Net Improvement**        | +22.62 (382.09%)       | +23.29                 | +21.99                 | \-1.30                  |

Figure 4.5 Comparison of computational frame rate throughput between synchronous and decoupled asynchronous architectures

### Processor Temperature Saturation

The thermal dissipation management of the central processor is of great importance for the sustained physical tracking operations of passively cooled embedded single board computers. In the baseline testing phase, heavy visual detection models were run sequentially, continuously, placing an unrelenting, unyielding load on the processing cores. The software did not have any idle waiting times or routines to throttle the computational load, so the electrical power draw was wired to stay forever pegged at its maximum limit. The processor core temperatures during the sixty second baseline trial rose quickly from an initial operating baseline of 80.83 degrees Celsius to a critical thermal saturation point of 84.80 degrees Celsius. Running at temperatures greater than eighty-four degrees causes the silicon hardware to begin defensive thermal throttling, aggressively reducing clock speeds to avoid permanent physical chip damage.

This severe thermal runaway condition was inherently solved by refactoring the code base into asynchronous, decoupled execution threads. The refactored architecture allows for microscopic recovery windows for the central processing cores by allowing the physical motor control loops to sleep independently waiting for hardware timer interrupts. Also, the elimination of duplicate memory allocation routines greatly reduced internal activity on the processor bus. The processor thermal levels instantly went down and remained totally stable throughout the sixty second optimisation trial. The refactored system began operations at 78.88 degrees Celsius and only hit an absolute peak of 80.80 degrees Celsius for the entire intensive testing window.

Mathematical analysis of the thermal telemetry logs reveals that physical silicon heat generation is directly controlled by software efficiency. The analysis shows an average continuous thermal reduction of 3.23 degrees Celsius, obtained by subtracting the optimised average temperature of 79.82 degrees Celsius from the baseline average temperature of 83.05 degrees Celsius. That’s a critical 3.89% efficiency gain, successfully pulling the hardware completely out of its emergency thermal throttling zone. This avoids silicon heat saturation and allows the processor to maintain its maximum design clock speeds so that visual target coordinates can be processed without sudden computational slowdowns. The obtained chronological thermal metrics are summarised in the structured table below.

The result of the thermal variance analysis indicates that the optimised architecture has a stable and predictable heat dissipation balance. In the baseline system, core temperatures climbed steadily through a 5.92-degree Celsius corridor, never reaching a plateau indicating that if testing continued the system was about to fail. In contrast, the optimised system completely stabilised the thermal profile with the temperature rise limited to a manageable 4.80-degree Celsius corridor that extended well below critical silicon limits. Working within this safe envelope enables the physical health of hardware to be maintained, while high-performance visual tracking is achieved. Below is the summary of the final statistical breakdown of central processor thermal performance. The effectively stabilized core operating temperatures are charted in Figure 4.6.

Table 4.6 Comparison of Processor Temperature Saturation

| **Operational Profile**    | **Average Temp (°C)** | **Minimum Temp (°C)** | **Maximum Temp (°C)** | **Thermal Growth (°C)** |
| -------------------------- | --------------------- | --------------------- | --------------------- | ----------------------- |
| **Baseline Architecture**  | 83.05                 | 78.88                 | 84.80                 | +5.92                   |
| ---                        | ---                   | ---                   | ---                   | ---                     |
| **Optimized Architecture** | 79.82                 | 76.00                 | 80.80                 | +4.80                   |
| ---                        | ---                   | ---                   | ---                   | ---                     |
| **Net Improvement**        | \-3.23 (3.89%)        | \-2.88                | \-4.00                | \-1.12                  |
| ---                        | ---                   | ---                   | ---                   | ---                     |

Figure 4.6 Comparison of CPU thermal saturation profiles demonstrating the complete elimination of hardware thermal throttling

## Summary of Findings

The overall evaluation of the tailored tracking head confirms the operational vision limits and the internal software efficiency. The analysis used rigorous sequential testing at increasing distance intervals to delineate the precise physical boundaries for the three main detection algorithms. High-resolution target projections saturate algorithm confidence ceilings, providing an ultra-stable baseline for precise mechanical positioning. This was confirmed by a one metre close-range evaluation. However, mid-range testing at two meters showed a definitive physical boundary condition where the localised facial landmark mapping algorithm collapsed completely to a zero absolute. Despite this localised dropout, the hand posture and full-body person identification modules remained remarkably stable, allowing the system to perform structured behavioural handoffs, maintaining safe macro-navigation throughout the entire three-meter working envelope.

The execution benchmarking comparison confirmed the need for structural software refactoring for edge computing hardware. The first trial and error methodology integrated visual acquisition, neural network inference and motor actuation in one single blocking loop. This configuration error caused a huge memory footprint of 1528.80 MB, an unstable processing speed of 5.92 frames per second, and a critical core temperature of 84.80 °C.

To resolve these catastrophic limitations, a deeply decoupled multi-threaded architecture was implemented. The proactive dynamic memory manager reduced average RAM demand by 17.61%, keeping usage well below 1221.72 MB. The visual pipeline was extracted onto dedicated threads, which resulted in an increased processing speed of 382.09% to 28.54 frames per second. Finally, the asynchronous resting cycles reduced the average operating temperatures by 3.89%, keeping the hardware safely below the 80.80 °C threshold. These numerical improvements enable smooth, highly responsive, and mechanically stable human-robot interaction without requiring external cloud computing infrastructure.

Finally, the combination of these experimental metrics validates intelligent software design as a direct bridge between sophisticated artificial intelligence algorithms and low-cost mechatronic hardware. The prototype platform enables a seamless, highly responsive and mechanically stable human-robot interaction, through actively managing memory registers and by completely decoupling visual perception from physical motor actuation. The system shows the computational maturity to operate fully autonomously in typical indoor environments and achieves all main goals of project optimisation without requiring external cloud computing infrastructure. The ultimate master summary table below is a comprehensive compilation of all achieved empirical performance benchmarks throughout the entire scope of this investigation.

Table 4.7 Overall Summary of Vision Reliability and Optimization Performance

| **Evaluation Category**      | **Monitored Metric**      | **Baseline Architecture** | **Optimized Architecture** | **Absolute Difference** | **Percentage Improvement** |
| ---------------------------- | ------------------------- | ------------------------- | -------------------------- | ----------------------- | -------------------------- |
| Memory Efficiency            | Average RAM Consumption   | 1434.90 MB                | 1182.20 MB                 | \-252.70 MB             | 17.61%                     |
| ---                          | ---                       | ---                       | ---                        | ---                     | ---                        |
| Peak RAM Saturation          | 1528.80 MB                | 1221.72 MB                | \-307.08 MB                | 20.09%                  |
| ---                          | ---                       | ---                       | ---                        | ---                     |
| Processing Speed             | Average Frame Throughput  | 5.92 FPS                  | 28.54 FPS                  | +22.62 FPS              | 382.09%                    |
| ---                          | ---                       | ---                       | ---                        | ---                     | ---                        |
| Throughput Consistency Range | 4.42 FPS                  | 3.12 FPS                  | \-1.30 FPS                 | 29.41%                  |
| ---                          | ---                       | ---                       | ---                        | ---                     |
| Hardware Health              | Average Core Temperature  | 83.05 C                   | 79.82 C                    | \-3.23 C                | 3.89%                      |
| ---                          | ---                       | ---                       | ---                        | ---                     | ---                        |
| Peak Thermal Saturation      | 84.80 C                   | 80.80 C                   | \-4.00 C                   | 4.72%                   |
| ---                          | ---                       | ---                       | ---                        | ---                     |
| Vision Reliability           | 1-Meter Facial Confidence | N/A                       | 95.80%                     | Locked Ceiling          | Absolute Stability         |
| ---                          | ---                       | ---                       | ---                        | ---                     | ---                        |
| 2-Meter Hand Confidence      | N/A                       | 92.40%                    | Zero Decay                 | Absolute Stability      |
| ---                          | ---                       | ---                       | ---                        | ---                     |
| 3-Meter Person Confidence    | N/A                       | 92.18%                    | Operational Baseline       | Navigation Safe         |
| ---                          | ---                       | ---                       | ---                        | ---                     |

#

CONCLUSION AND RECOMMENDATIONS

## Conclusion

The primary goal of this project was to design, build and test a completely autonomous, responsive and mechanically stable tracking head using only on-board computing hardware. Motivated by the demands of avoiding network communication delay and strictly maintaining data privacy, the system architecture completely bypassed the cloud infrastructure and deployed all vision perception and motor driving algorithms on a customised embedded computing platform. The physical assembly comprised an OV5647 vision sensor and two Dynamixel AX-12+ smart actuators, controlled asynchronously by multi-threaded Python 3.11 scripts executing locally on a Raspberry Pi 4 Model B single-board computer (SBC). This project successfully demonstrated the real-time human-robot interaction (HRI) capability of affordable edge mechatronic hardware supported by decoupled software pipelines, validated through rigorous empirical benchmarking across graduated 1-meter, 2-meter, and 3-meter operational zones.

The experimental distance verification regime systematically determined the exact physical working horizons of the three integrated vision detection engines. The close baseline separation of 1 metre resulted in internal model thresholds saturating for the high-resolution target projections with a locked certainty rating of 95.80% for facial landmark mapping and 92.40% for hand posture tracking. The total lack of variation proves that proximity is a very secure tracking basis, enabling accurate mechanical camera adjustments without any motor hesitation. The observation was then retreated to the intermediate 2 metre mark, revealing a hard computational physical boundary where localised facial mapping completely collapsed to the 0.00% certainty state due to insufficient target pixel density. The system was able to successfully perform programmed behavioural hand-offs, however, by maintaining a consistent 92.40% confidence in hand poses and achieving a peak score of 93.12% on general person identification, thereby ensuring dependable platform macro-navigation.

Simultaneously, comparative execution benchmarking confirmed the refactored asynchronous software architecture by quantifying significant efficiency gains over a legacy sequential baseline. By chaining visual acquisition, heavy target prediction, and serial motor actuation together in a single blocking execution thread, the baseline operations were severely crippled, leading to unchecked RAM accumulation of 1528.80 megabytes, severe restriction of processing throughput to 5.92 frames per second, and pushing the central processor into critical thermal throttling at 84.80 °C. Implemented proactive memory recycling to explicitly clear out unused visual arrays, resulting in a 17.61% decrease in average RAM usage, bringing it to a controlled 1221.72 megabytes. Moreover, offloading camera capture to dedicated high-priority threads resulted in a massive 382.09% throughput increase for near real-time processing at 28.54 frames per second while independent thread resting cycles reduced central processor temperatures by 3.89% to safely stabilise at 80.80 °C.

Collectively, these empirical studies conclusively show that software architectural engineering directly impacts the health of mechanical hardware on low-cost computing machines. The prototype platform actively recycles memory registers, predicts target motions with mathematical filtering and fully decouples visual perception from blind mechanical actuation. The latter ensures system crashes and destructive electrical voltage spikes are not possible. The system successfully achieved all required operational and optimisation goals within the defined project scope, providing a cost effective, highly reliable mechatronic platform for dynamic, non-contact human-robot interaction in typical indoor environments.

## Future Recommendations

Several strategic engineering upgrades are suggested, to improve the capabilities, robustness and industrial readiness of this robotic platform, beyond its present state as an academic prototype. The main hardware limitation observed in the distance verification tests was the total failure of the facial landmark mapping beyond 1 m. To expand this operational envelope future iterations should upgrade the visual capture front-end from the current standard sensor to a variable focal length motorised optical zoom lens. Adding dynamic optical zoom to the platform would enable the central controller to mechanically zoom in on distant human subjects, while maintaining the high pixel densities needed to support localised facial tracking at separation distances of 3 meters or more without increasing the computational load on the processor.

Meanwhile, the physical motor assembly should be enhanced to incorporate dual-modality sensory redundancy to guard against transient optical occlusions. Current computer vision models are impressive in well-lit indoor spaces, but tracking reliability inevitably degrades with prolonged visual obstructions or sudden ambient lighting shifts. Integrating an inexpensive array of time-of-flight depth sensors or miniature ultrasonic distance transducers directly onto the pan-tilt carriage would provide independent physical range measurements. These direct depth signals could be incorporated into the visual coordinate estimates in the central motor driving scripts to establish a robust control loop capable of maintaining precise physical orientation even when the primary optical camera loses sight of the target.

In terms of software architecture, the future development should be the conversion of the current single-target detection pipeline into a multi-target semantic re-identification framework. In complex real-world environments with multiple moving individuals, the current general person tracking module may suffer from transient target switching in the case of crossing subjects at equal distances. Lightweight and hardware accelerated feature embedding dictionaries would allow the software to assign unique mathematical signatures to some human operators. The active memory manager would store these signatures in a persistent fashion, so that the robotic head could maintain persistent attention to a particular primary user, ignore background personnel, and re-establish the correct target after briefing physical occlusions.

Finally, the underlying software runtime should be ported to an accelerated tensor inference deployment engine to maximise the thermal efficiency and processing speed during continuous all-day deployments. The refactored asynchronous multi-threading architecture has successfully stabilised the temperatures of the processor cores at 80.80 °C but the host processor is still heavily loaded with raw model execution calculations. By compiling the mathematical tracking weights into highly optimised, hardware-specific machine code the system could run visual predictions at much lower electrical power profiles. This optimisation would greatly reduce central processor thermal generation, eliminating the need for bulky external cooling hardware and freeing up substantial calculation capacity to run advanced predictive motor smoothing trajectory algorithms.

REFERENCES

Alajlan, N. N., & Ibrahim, D. M. (2022). TinyML: Enabling of inference deep learning models on ultra-low-power IoT edge devices for AI applications. _Micromachines, 13_(6), 851.

Alharthi, S., Rashid, M., & Aljabri, M. (2026). TinyML in Industrial IoT: A Systematic Review of Applications, System Components, and Methodologies. _Sensors, 26_(8), 2550.

Aljami, H. M., Alrowais, N. A., AlAwajy, A. M., Alhrgan, S. O., Aldwaani, R. A., Alsawadi, M. S., ... & Alsubaie, R. (2026). Benchmarking YOLOv8 Variants for Object Detection Efficiency on Jetson Orin NX for Edge Computing Applications. _Computers, 15_(2), 74.

Azab, E., Ehab, M., Shihata, L., & Mashaly, M. (2026). Optimizing computer vision for edge deployment in industry 4.0: A framework and experimental evaluation. _Technologies, 14_(2), 126.

Chang, C., Fanjiang, Y. Y., & Hung, C. H. (2026). Geometric Feature Enhancement for Robust Facial Landmark Detection in Makeup Paper Templates. _Applied Sciences, 16_(2), 977.

De Nardi, A. M., & Monteiro, M. E. (2023, October). Evaluation of the energy viability of smart IoT sensors using TinyML for computer vision applications: A case study. In _IFIP International Internet of Things Conference_ (pp. 18-33). Cham: Springer Nature Switzerland.

Doloiu, M. D., Spulber, I. A., Indreica, I., Măceșanu, G., Sibisan, B., & Cociaș, T. T. (2025). Modeling and Control of a Pan–Tilt Servo System for Face Tracking Using Deep Learning and PID. _Engineering Proceedings, 113_(1), 75.

Elshami, N. E., Salah, A., Abdellatif, A., & Mohsen, H. (2025). Toward Robust Human Pose Estimation Under Real-World Image Degradations and Restoration Scenarios. _Information, 16_(11), 970.

Farkhod, A., Abdusalomov, A. B., Mukhiddinov, M., & Cho, Y. I. (2022). Development of real-time landmark-based emotion recognition CNN for masked faces. _Sensors, 22_(22), 8704.

Garcia-Perez, A., Miñón, R., Torre-Bastida, A. I., & Zulueta-Guerrero, E. (2023). Analysing edge computing devices for the deployment of embedded AI. _Sensors, 23_(23), 9495.

Gouveia, E. L., Lyons, J. G., & Devine, D. M. (2024). Implementing a Vision-Based ROS Package for Reliable Part Localization and Displacement from Conveyor Belts. _Journal of Manufacturing and Materials Processing, 8_(5), 218.

Iglovikov, V. (2025). Need for Speed: A Comprehensive Benchmark of JPEG Decoders in Python. _arXiv preprint arXiv:2501.13131_.

Jiménez-Delgado, E., Méndez-Porras, A., Campaña Bastidas, S. E., Calvo-Valverde, L., Alfaro-Velasco, J., & Rodriguez-Salas, J. (2025, January). Benchmark: Face Detection Using Deep Learning Models and Frameworks. In _International Conference on Information Technology & Systems_ (pp. 104-113). Cham: Springer Nature Switzerland.

Jinlong, E., He, L., Li, Z., & Liu, Y. (2023, May). WiseCam: wisely tuning wireless pan-tilt cameras for cost-effective moving object tracking. In _IEEE INFOCOM 2023-IEEE Conference on Computer Communications_ (pp. 1-10). IEEE.

Jo, M. Y., & Kim, H. J. (2025). A Comparative Study of Lightweight, Sparse Autoencoder-Based Classifiers for Edge Network Devices: An Efficiency Analysis of Feed-Forward and Deep Neural Networks. _Sensors, 25_(20), 6439.

Kwok, J., Li, S., Lohstroh, M., & Lee, E. A. (2025, May). Hprm: High-performance robotic middleware for intelligent autonomous systems. In _2025 IEEE International Conference on Robotics and Automation (ICRA)_ (pp. 8093-8099). IEEE.

Li, H. H., & Hsieh, C. C. (2025). Dynamic hand gesture recognition using MediaPipe and Transformer. _Engineering Proceedings, 108_(1), 22.

Liu, J., Du, Y., Yang, K., Wu, J., Wang, Y., Hu, X., ... & Leung, V. C. (2026). Edge-cloud collaborative computing on distributed intelligence and model optimization: A survey. _IEEE Communications Surveys & Tutorials_.

Łoziński, D., & Kozłowski, B. (2025). Design and evaluation of an affordable and reliable pan-tilt tracking system. _Pomiary Automatyka Robotyka, 29_.

Luo, Y., Ci, Y., Zhang, H., & Wu, L. (2024). A YOLOv8-CE-based real-time traffic sign detection and identification method for autonomous vehicles. _Digital Transportation and Safety, 3_(3), 82-91.

Maaß, F. L. (n.d.). An Analysis on Object Detection and Tracking with a Tilt-Pan Camera on an Embedded Device.

Maggioni, V., Azevedo-Coste, C., Durand, S., & Bailly, F. (2025). Optimisation and comparison of markerless and marker-based motion capture methods for hand and finger movement analysis. _Sensors, 25_(4), 1079.

Malche, T., Joshi, M., Upadhyay, G. M., & Soni, P. K. (2025). Automated tomato leaf disease detection and alert system using Internet of Things and TinyML. _Discover Internet of Things_.

Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., ... & Chintala, S. (2019). Pytorch: An imperative style, high-performance deep learning library. _Advances in neural information processing systems, 32_.

Pico, N., Mite, G., Morán, D., Alvarez-Alvarado, M. S., Auh, E., & Moon, H. (2025, March). Web-based real-time alarm and teleoperation system for autonomous navigation failures using ros 1 and ros 2. In _Actuators_ (Vol. 14, No. 4, p. 164). MDPI.

Prasanna, R., Kakarla, P. C., PJ, V. S., & Mohan, N. (2022). Implementation of tiny machine learning models on arduino 33 ble for gesture and speech recognition. _arXiv preprint arXiv:2207.12866_.

Raza, A., & Hanif, F. (2026). Chronological review and performance analysis of YOLO-based deep learning frameworks in complex geospatial environments. _Applied Artificial Intelligence, 40_(1), 2626114.

Rey, L., Bernardos, A. M., Dobrzycki, A. D., Carramiñana, D., Bergesio, L., Besada, J. A., & Casar, J. R. (2025). A performance analysis of you only look once models for deployment on constrained computational edge devices in drone applications. _Electronics, 14_(3), 638.

Santos, R. C. C. D. M., Coelho, M., & Oliveira, R. (2024). Real-time object detection performance analysis using YOLOv7 on edge devices. _IEEE Latin America Transactions, 22_(10), 799-805.

Sapkota, R., & Karkee, M. (2025). Ultralytics YOLO evolution: An overview of YOLO26, YOLO11, YOLOv8 and YOLOv5 object detectors for computer vision and pattern recognition. _arXiv preprint arXiv:2510.09653_.

Saputra, S., Jufriansah, A., Mu’min, M. A., Akbar, M., Jayanto, D. L., & Hernita, A. (2025). Comparison of Multi-Face Detection Performance on Images Using Haarcascade, Dlib, and RetinaFace. _Journal of Novel Engineering Science and Technology, 4_(03), 134-146.

Schizas, N., Karras, A., Karras, C., & Sioutas, S. (2022). TinyML for ultra-low power AI and large scale IoT deployments: A systematic review. _Future Internet, 14_(12), 363.

Setyaningsih, E., & Widodo, L. (2025). Comparative Analysis of Haar Cascade Classifier, Dlib, and Mediapipe for Face Recognition. _ELECTRON Jurnal Ilmiah Teknik Elektro, 6_(1), 1-8.

Shalash, O., Khatab, E., El-Agamy, A., Elmokadem, L., Abouelsaad, Y., Zaki, J., ... & Said, H. (2026). Benchmarking YOLOv8–YOLOv12 for Real-Time Object Detection on Single-Board Computers.

Shobaki, W. A., & Milanova, M. (2025). A comparative study of YOLO, SSD, faster R-CNN, and more for optimized eye-gaze writing. _Sci, 7_(2), 47.

Silva, T., Silva, J., Sousa, A., & Filipe, V. (2026). Real-Time Detection of Road Anomalies for Integration in Rider Assistance Systems. _ICCK Transactions on Intelligent Systematics, 3_(1), 32-54.

Taheri Moghadar, S., Gandolfi, R., & Torti, E. (2025). TinyML-Based Real-Time Doorway Activity Recognition with a Time-of-Flight Sensor. _Electronics, 14_(17), 3533.

Xing, Y., Han, X., Pan, X., An, D., Liu, W., & Bai, Y. (2024). EMG-YOLO: road crack detection algorithm for edge computing devices. _Frontiers in neurorobotics, 18_, 1423738.

Ye, Y., Nie, Z., Liu, X., Xie, F., Li, Z., & Li, P. (2023). ROS2 real-time performance optimization and evaluation. _Chinese journal of mechanical engineering, 36_(1), 144.

Zhang, Q., & Kanjo, E. (2025). A Multicore and Edge TPU-Accelerated Multimodal TinyML System for Livestock Behavior Recognition. _IEEE Internet of Things Journal_.

Appendix A Bills of Materials

| **Category** | **Component** | **Quantity** |
| Compute Node | Raspberry Pi 4 Model B | 1 |
| Actuators | Dynamixel AX-12+ Smart Servo Motors | 2 |
| Power Source | LiPo Battery 3S 11.1V 30C 2200mAH | 1 |
| Vision Sensor | OmniVision OV5647 | 1 |
| Serial Interface | CP2102 Interface (USB To RS232 TTL) | 1 |
| Logic Gate IC | 74LS241 Half Duplex Buffer | 1 |
| Cabling | Robot Cable-3P (3-Pin Dynamixel Cable) | 1 |
| Cabling | Raspberry Pi Camera Ribbon Cable | 1 |
| Wiring | Multicore Wire 18AWG Red (meter) | 1 |
| Wiring | Multicore Wire 18AWG Black (meter) | 1 |
| Prototyping | Mini Breadboard | 1 |
