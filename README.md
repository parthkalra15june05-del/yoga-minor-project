# MERN Website Integration for Real-Time Yoga Pose Detection System

## Overview

To extend the research work beyond model training and offline evaluation, a fully functional MERN (MongoDB, Express.js, React.js, Node.js) web application was developed and integrated with the real-time yoga pose detection pipeline. The website serves as the deployment and user interaction layer of the project, enabling users to access live yoga pose recognition directly through a browser interface.

The web platform integrates the MoveNet + MLP real-time inference pipeline with a modern responsive frontend, allowing users to perform yoga in front of a webcam while receiving instant pose predictions and feedback. This addition transforms the research prototype into a practical AI-powered wellness application suitable for home users, fitness centers, telehealth systems, and smart wellness platforms.

---

# Objectives of the MERN Integration

The primary objectives of developing the MERN-based website were:

1. To provide a user-friendly interface for real-time yoga pose detection.
2. To demonstrate deployment feasibility of the trained machine learning models.
3. To enable live webcam-based inference directly from the browser.
4. To create a scalable architecture suitable for future cloud deployment.
5. To integrate AI-based pose classification with a modern full-stack application.
6. To store user activity and session data for future analytics and personalization.

---

# Technology Stack

| Component           | Technology Used            | Purpose                               |
| ------------------- | -------------------------- | ------------------------------------- |
| Frontend            | React.js                   | User interface and webcam interaction |
| Backend             | Node.js + Express.js       | API handling and server logic         |
| Database            | MongoDB                    | Storage of user/session data          |
| ML Integration      | Python Flask/FastAPI APIs  | Serving ML inference results          |
| Real-Time Detection | MoveNet Thunder + MLP      | Pose estimation and classification    |
| Computer Vision     | OpenCV                     | Frame preprocessing and visualization |
| Styling             | CSS / Tailwind / Bootstrap | Responsive UI design                  |
| Authentication      | JWT / Session Management   | User login and authentication         |

---

# System Architecture

The MERN application follows a client-server architecture integrated with the machine learning inference pipeline.

## Frontend Layer (React.js)

The frontend was developed using React.js to create a dynamic and responsive user interface. The frontend handles:

* Webcam access through browser APIs
* Display of live video feed
* Real-time prediction rendering
* Visualization of confidence scores
* User interaction and navigation
* Dashboard and pose monitoring

The webcam frames captured in the browser are continuously sent to the backend inference server for processing.

---

## Backend Layer (Node.js + Express.js)

The backend server was developed using Node.js and Express.js. It acts as an intermediary between the frontend and the machine learning inference engine.

The backend is responsible for:

* Handling API requests
* Managing user sessions
* Connecting with the database
* Receiving webcam frame data
* Forwarding frames to the ML inference service
* Returning prediction results to the frontend

REST APIs were implemented to ensure modular and scalable communication between components.

---

## Machine Learning Inference Layer

The machine learning inference engine contains the MoveNet-based real-time pose detection pipeline.

The workflow proceeds as follows:

1. Webcam frame received from frontend
2. Frame preprocessing using OpenCV
3. MoveNet Thunder extracts 17 body keypoints
4. Keypoints normalized into a 51-dimensional feature vector
5. MLP classifier predicts yoga pose class
6. Confidence score generated
7. Result sent back to frontend for visualization

This lightweight pipeline enables real-time performance even on CPU-only systems.

---

## Database Layer (MongoDB)

MongoDB was used to store application-related information including:

* User profiles
* Login credentials
* Yoga session history
* Pose tracking statistics
* Accuracy logs
* User progress data

The NoSQL architecture of MongoDB provides flexibility for storing semi-structured user activity data.

---

# Features Implemented

## 1. Real-Time Webcam Pose Detection

Users can start the webcam directly from the website and perform yoga poses while the AI model continuously predicts the detected pose.

## 2. Live Confidence Display

The application displays confidence percentages for detected poses in real time.

## 3. Responsive User Interface

The website was designed to work across laptops, tablets, and mobile devices.

## 4. User Authentication

Basic login and authentication functionality was implemented for personalized usage.

## 5. Session Tracking

User sessions and pose activities can be recorded for future analysis.

## 6. AI Integration

The frontend communicates seamlessly with the ML backend, enabling smooth AI-based inference.

---

# Real-Time Workflow

1. User opens the MERN web application.
2. Webcam permission is granted.
3. Live video stream starts.
4. Frames are captured continuously.
5. Frames are processed using MoveNet.
6. Keypoints are extracted and normalized.
7. MLP classifier predicts the yoga pose.
8. Results are displayed instantly on the screen.
9. User receives live visual feedback.

---

# Advantages of the MERN-Based Deployment

The MERN integration provides several practical advantages:

* Converts research into a deployable application
* Enables browser-based accessibility without specialized hardware
* Supports real-time AI inference
* Allows future cloud deployment and scaling
* Improves usability for non-technical users
* Creates foundation for future telehealth and wellness applications

---

# Future Enhancements

Several future improvements can further enhance the platform:

1. Personalized yoga recommendations using AI.
2. Real-time posture correction suggestions.
3. Cloud deployment using AWS/GCP/Azure.
4. Multi-user live sessions.
5. Integration with wearable fitness devices.
6. Voice-guided yoga assistance.
7. Mobile application version.
8. Advanced analytics dashboard.
9. AI-generated performance reports.

---

# Conclusion

The integration of the MERN stack with the MoveNet-based yoga pose classification system successfully bridges the gap between machine learning research and real-world deployment. The developed platform demonstrates that lightweight deep learning models can be effectively deployed in a full-stack web application capable of delivering real-time yoga pose recognition and feedback.

This deployment validates the practical applicability of the proposed system and establishes a strong foundation for future AI-powered healthcare and fitness applications.
