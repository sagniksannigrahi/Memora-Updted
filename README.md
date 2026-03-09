# Memora – AI Cognitive Assistant

Memora is an **AI-powered cognitive assistant system** designed to understand and analyze the surrounding environment using real-time computer vision. The system observes the environment through a camera, detects objects and people, interprets context, and provides interactive guidance through voice feedback.

The goal of Memora is to simulate a **digital caregiver** that can assist users by recognizing their surroundings, identifying familiar faces, and responding intelligently based on visual context.

---

# Project Vision

Memora aims to combine **Artificial Intelligence, Computer Vision, and contextual awareness** to create an intelligent assistant capable of supporting everyday activities.

Potential use cases include:

* Assisting elderly individuals with daily routines
* Environment-aware guidance systems
* Context-aware smart assistants
* AR-integrated cognitive support systems

---

# System Architecture

Memora is designed using a modular AI pipeline.

Camera Input
↓
Perception Layer (Computer Vision)
↓
Context Engine (Environment Understanding)
↓
Memory Engine (Routine & Recognition Data)
↓
Voice Feedback System

### 1. Perception Layer

The perception layer processes real-time visual input using computer vision models.

Functions:

* Object detection
* Face recognition
* Person detection
* Scene understanding

### 2. Context Engine

The context engine analyzes detected objects and people to infer situational meaning and decide appropriate responses.

Examples:

* Detecting familiar faces
* Identifying objects in the environment
* Interpreting surroundings for contextual feedback

### 3. Memory Engine

Stores known faces and contextual information that helps the system provide personalized responses.

### 4. Voice Feedback System

Memora communicates with users using voice output to provide guidance or information.

---

# Key Features

* Real-time **object detection using YOLOv8**
* **Face recognition system** for identifying known individuals
* **Live camera environment analysis**
* **Context-aware responses**
* **Voice-based feedback system**
* Modular AI architecture for easy extension

---

# Technologies Used

* Python
* OpenCV
* YOLOv8 (Ultralytics)
* Face Recognition Library
* Computer Vision
* Text-to-Speech (Voice Output)

---

# Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/memora.git
cd memora
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python main.py
```

---

# Example Output

Memora analyzes the camera feed and overlays real-time information including:

* Detected objects
* Recognized faces
* Contextual information
* Voice guidance

---

# Future Improvements

* AR interface integration
* Emotion recognition
* Fall detection for elderly users
* Smart routine reminders
* Integration with AR glasses or wearable devices

---

# Author

**Sagnik Sannigrahi**
Computer Science & Engineering
SRM Institute of Science and Technology

Portfolio:
[https://thesagnik.in](https://thesagnik.in)

