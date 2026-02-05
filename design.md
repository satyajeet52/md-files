# BharatSaarthi AI — Design Document

## 1. System Overview

BharatSaarthi AI is a cloud-based AI platform that converts government and public documents into simplified, translated, and voice-based explanations for Indian citizens.

## 2. High-Level Architecture

Components:
- Frontend: Web application (citizen + admin)
- Backend: API server
- AI Processing Pipeline
- Storage Layer

## 3. AWS Services Used

- Amazon S3: Store documents and generated outputs
- AWS Lambda: Processing pipeline
- Amazon Bedrock: Summarization and simplification using LLMs
- Amazon Translate: Language translation
- Amazon Polly: Text to speech conversion
- DynamoDB: Metadata storage
- CloudFront: Fast content delivery

## 4. System Flow

1. User uploads document
2. Document stored in S3
3. Lambda triggers processing
4. Bedrock generates summary and simplified text
5. Translate converts to regional language
6. Polly generates voice
7. Outputs stored in S3
8. User receives text + audio

## 5. Component Design

### Frontend
- Upload document
- Select language
- Play audio
- Read simplified text

### Backend
- Authentication
- File management
- Job triggering
- Result delivery

### AI Layer
- Summarization
- Simplification
- Translation
- Voice generation

## 6. Data Storage

- S3: Original and processed files
- DynamoDB: User data, job status, metadata

## 7. Scalability

- Serverless architecture using Lambda
- Auto scaling storage and processing
- CDN using CloudFront

## 8. Security

- IAM for access control
- Encrypted storage in S3
- Secure API access

## 9. Future Enhancements

- Video explainer generation
- WhatsApp delivery integration
- Offline access support

## 10. Architecture Diagram

The system architecture is represented in the architecture diagram included in the project presentation.

The diagram shows:
- User interacting with the Web Application
- Backend API handling requests
- Documents stored in Amazon S3
- AWS Lambda orchestrating the AI processing pipeline
- Amazon Bedrock for summarization and simplification
- Amazon Translate for language conversion
- Amazon Polly for voice generation
- Processed outputs stored back in Amazon S3
- CloudFront delivering the final content to the user

This diagram represents the complete end-to-end data flow of BharatSaarthi AI.

## 11. Use Case Diagram

The use case diagram is included in the project presentation.

It shows:
- Citizen user uploading documents, requesting summaries, simplified explanations, translations, and audio output.
- Admin / NGO user performing bulk uploads, processing public notices, managing content, and monitoring processing status.

This diagram explains how different types of users interact with the BharatSaarthi AI system.
