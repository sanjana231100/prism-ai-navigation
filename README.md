# PRISM 👁️
**AI-Powered Vision and Guidance for the Visually Impaired**

## 📌 Overview
PRISM is an assistive technology platform designed to empower blind and visually impaired individuals to navigate their environments with greater independence. Developed during the AWS x INRIX Hackathon, the app transforms visual data into real-time audio feedback and contextual guidance.

## 🏗 Architecture
```mermaid
graph TD
    User((User)) -->|Visual Input| Camera[Vision Assistant]
    Camera -->|Image Data| Rekognition[AWS Rekognition]
    Rekognition -->|Metadata| Bedrock[AWS Bedrock LLM]
    Bedrock -->|Contextual Analysis| Speech[Speech Synthesis]
    Speech -->|Audio Guidance| User
