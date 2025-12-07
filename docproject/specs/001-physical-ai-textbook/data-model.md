# Data Model

This document defines the data structures for the "AI-Native Textbook on Physical AI & Humanoid Robotics" platform.

## 1. User

Represents a learner interacting with the platform. This entity is primarily for the personalization bonus feature.

- **user_id**: `UUID` (Primary Key)
- **programming_level**: `String` (e.g., "beginner", "intermediate", "advanced")
- **ai_knowledge_level**: `String` (e.g., "beginner", "intermediate", "advanced")
- **hardware_availability**: `String` (e.g., "laptop-only", "desktop-with-gpu", "cloud-gpu-access")
- **created_at**: `Timestamp`

## 2. Chatbot Interaction

Represents a single Q&A exchange with the RAG chatbot. This is for logging and potential future analysis.

- **interaction_id**: `UUID` (Primary Key)
- **user_id**: `UUID` (Foreign Key to User)
- **user_query**: `Text`
- **selected_text**: `Text` (Optional)
- **chatbot_response**: `Text`
- **source_citation**: `String` (e.g., "Chapter 1, Section 2")
- **timestamp**: `Timestamp`

## 3. Textbook Chapter

Represents a single instructional unit of the book. This is primarily for the content generation and RAG pipeline.

- **chapter_id**: `String` (e.g., "01-ros2-basics")
- **title**: `String`
- **content_markdown**: `Text`
- **learning_objectives**: `Array[String]`
- **labs**: `Array[String]`
- **summary**: `Text`
