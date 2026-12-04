# 🚗 Vehicle Analytics System

An intelligent vehicle detection and analytics system designed to detect, track, and analyze vehicles from video streams using computer vision and NVIDIA DeepStream.

## 📌 Project Overview

The Vehicle Analytics System is a real-time video analytics application that processes video streams and generates useful vehicle-related information.

The system integrates NVIDIA DeepStream for video analytics and a FastAPI backend for managing video streams and vehicle detection events.

It aims to automate vehicle monitoring, tracking, and analytics while reducing manual observation.

## 🎯 Objectives

- Detect vehicles from video streams.
- Track vehicles across video frames.
- Identify vehicle-related events.
- Record vehicle entry and exit events.
- Provide APIs to retrieve vehicle analytics.
- Support real-time video stream processing.
- Manage stream processing through backend services.

## ✨ Key Features

- **Vehicle Detection:** Detect vehicles from video streams.
- **Vehicle Tracking:** Track detected vehicles across frames.
- **Stream Management:** Register and manage video streams.
- **Event Management:** Store and retrieve vehicle detection events.
- **Analytics API:** Retrieve vehicle counts and event information.
- **Real-Time Processing:** Process video streams using NVIDIA DeepStream.
- **Backend API:** Manage application functionality through FastAPI.
- **Media Streaming:** Support video stream integration using RTSP and MediaMTX.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| NVIDIA DeepStream 9.2 | Video analytics |
| Docker | Containerization |
| MediaMTX | Media streaming |
| OpenCV | Computer vision |
| RTSP | Video stream communication |
| WebSocket | Real-time communication |
| Git & GitHub | Version control |

## 🏗️ System Architecture

The application follows a modular architecture.

```text
              Video Source
                   |
                   v
             MediaMTX Server
                   |
                   v
          NVIDIA DeepStream
                   |
                   v
          Vehicle Detection
                   |
                   v
           Vehicle Tracking
                   |
                   v
           Event Generation
                   |
                   v
             FastAPI Backend
                   |
          +--------+--------+
          |                 |
          v                 v
      REST APIs         WebSocket
          |                 |
          +--------+--------+
                   |
                   v
             Analytics Data
```

## 📂 Project Structure

The project is organized into separate modules for backend development and DeepStream integration.

```text
vehicle-analytics-system/
│
├── backend/
│   └── app/
│       ├── api/
│       ├── schemas/
│       ├── services/
│       └── ...
│
├── deepstream/
│   ├── README.md
│   ├── configs/
│   └── ...
│
├── .gitignore
├── README.md
└── ...
```

*Note: This is a simplified overview. Refer to the actual folders in the repository for the complete structure.*

## ⚙️ Requirements

Before running the project, install or configure:

- Python 3.10 or later (according to project dependencies).
- Docker.
- NVIDIA DeepStream SDK 9.2 environment.
- NVIDIA GPU and compatible drivers for GPU-based DeepStream execution.
- MediaMTX server.
- Git.

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/vehicle-analytics-system.git
```

Navigate to the project:

```bash
cd vehicle-analytics-system
```

### 2. Set Up Python Environment

Navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```cmd
venv\Scripts\activate
```

Activate it on Linux/WSL:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Start the Backend

From the backend directory, start the FastAPI application using the project's configured ASGI entry point.

For example, if the entry point is `app.main:app`:

```bash
uvicorn app.main:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 4. Configure NVIDIA DeepStream

Use the official NVIDIA DeepStream Docker environment.

Pull the DeepStream image:

```bash
sudo docker pull ghcr.io/nvidia/deepstream:9.2-triton-multiarch
```

Run the container with the required GPU access and project configuration.

Refer to the `deepstream/README.md` file for detailed DeepStream configuration and execution instructions.

### 5. Configure MediaMTX

Install and start the MediaMTX server.

Configure the required RTSP stream settings and connect the video source to the application.

Make sure the stream URL is correctly configured before starting vehicle detection.

## 🔌 API Documentation

The backend provides APIs for vehicle event management and stream processing.

API documentation is available through FastAPI Swagger UI:

```text
http://127.0.0.1:8000/docs
```

The API modules include:

- Vehicle event management.
- Vehicle analytics and counts.
- Video stream management.
- Real-time communication.

Refer to the backend API modules for available endpoints and request formats.

## 📊 Expected Applications

- Smart parking management.
- Traffic monitoring.
- Vehicle movement analysis.
- Campus vehicle monitoring.
- Automated vehicle counting.
- Intelligent transportation systems.

## 🔮 Future Enhancements

- Vehicle number plate recognition (ANPR).
- Vehicle classification by type.
- Advanced traffic analytics dashboard.
- Multiple camera integration.
- Historical analytics and reports.
- Improved real-time monitoring interface.

## 👨‍💻 Developer

**Project:** Vehicle Analytics System

**Domain:** Artificial Intelligence, Computer Vision and Video Analytics

**Technologies:** Python, FastAPI, NVIDIA DeepStream, Docker and MediaMTX.

## 📜 License

This project is developed for educational and academic purposes.

---

⭐ If you find this project useful, consider giving the repository a star!
