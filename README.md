AI-Based Focus Monitoring System
Overview

This project is a real-time AI-based monitoring system that analyzes user attention and behavior using computer vision techniques. It detects face presence, drowsiness, multiple faces, and engagement levels to generate dynamic alerts and performance analytics.

 Features
 Face Detection (Single vs Multiple)
 Drowsiness Detection (EAR & MAR)
 Attention Monitoring (Not Looking Detection)
 Real-time Alert System (Beep + Visual Alerts)
 Auto Shutdown Logic (Violation-based)
 Focus Score Calculation (Dynamic + Interval-based)
 Event Tracking & Session Analytics
 Final Session Report (Console Output)

 Technologies Used
Python
OpenCV
MediaPipe
NumPy
Threading
Winsound

 System Workflow
Capture video from webcam
Detect face landmarks using MediaPipe

Analyze:
Eye Aspect Ratio (EAR)
Mouth Aspect Ratio (MAR)

Classify behavior:
Alert
Drowsy
Not Looking
Trigger alerts dynamically
Track events and durations
Compute focus score over intervals
Generate final session report

SESSION REPORT

Session Start : 2026-04-22 10:00:00
Session End   : 2026-04-22 10:15:00

--- TIME METRICS ---
Present Time  : 600 sec
Absent Time   : 300 sec
Focus Score   : 72 %

--- EVENT COUNTS ---
Drowsy Events     : 3
Multi-Face Events : 2
Absent Events     : 4
Not Looking Events: 6

--- EVENT DURATIONS ---
Multi-Face Duration : 40 sec
Not Looking Duration: 120 sec

Future Enhancements
Face Recognition (Identity tracking)
Streamlit Dashboard
Cloud-based logging
Voice-based alerts
Gaze tracking
