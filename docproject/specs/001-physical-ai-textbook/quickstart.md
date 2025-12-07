# Quickstart Guide

This guide provides a high-level overview of how to set up and run the "AI-Native Textbook on Physical AI & Humanoid Robotics" project.

## Prerequisites

-   A computer running Ubuntu 22.04 LTS.
-   A stable internet connection.
-   Basic knowledge of Python and the Linux command line.
-   (Optional) An NVIDIA GPU for accelerated simulations with NVIDIA Isaac.

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Set up the Frontend (Docusaurus)

The frontend is a Docusaurus site.

```bash
cd frontend
npm install
npm start
```

This will start the development server and you can view the textbook at `http://localhost:3000`.

### 3. Set up the Backend (FastAPI)

The backend powers the RAG chatbot.

```bash
cd backend
pip install -r requirements.txt
uvicorn src.main:app --reload
```

This will start the FastAPI server at `http://localhost:8000`.

### 4. Set up the Robotics Environment

The robotics labs and projects require ROS 2, Gazebo, and NVIDIA Isaac.

-   Follow the detailed instructions in the "Cloud vs On-Prem Lab Setup" section of the textbook to configure your environment.
-   This will involve installing ROS 2 Humble, Gazebo, and optionally the NVIDIA Isaac SDK.

## Running the Labs

-   Each chapter contains a "Step-by-Step Lab" section.
-   Follow the instructions in each lab to run the code examples and simulations.

## Using the RAG Chatbot

-   The RAG chatbot is an embedded widget on the Docusaurus site.
-   You can ask it questions about the content of the textbook.
-   You can also highlight text in a chapter and ask a question specifically about that text.
