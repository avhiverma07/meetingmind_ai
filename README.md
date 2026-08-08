# MeetingMind AI

MeetingMind AI is an AI-powered meeting assistant that converts meeting audio into useful, structured information.

Instead of going through an entire meeting recording again, the application processes the audio, generates a transcript, summarizes the discussion, and extracts important information such as key points and action items.

## What it does

The basic workflow is:

```text
Meeting Audio
     ↓
Audio Processing
     ↓
Speech-to-Text
     ↓
Transcript
     ↓
AI Processing
     ↓
 ┌───────────────┬────────────────┐
 │   Summary     │  Key Points    │
 ├───────────────┼────────────────┤
 │ Action Items  │  Information   │
 └───────────────┴────────────────┘
```

## Features

* Convert meeting audio into text
* Generate a concise meeting summary
* Extract important points from the conversation
* Identify action items and tasks
* Extract useful information from the transcript
* AI-based processing of meeting content
* Modular backend architecture
* Support for integrating external speech-to-text and LLM services

## Tech Stack

* **Python**
* **Whisper** — speech-to-text
* **Sarvam AI** — language/audio processing
* **Mistral** — LLM-based processing
* **LangChain** — LLM application workflow
* **PostgreSQL** — data storage
* **FastAPI / REST APIs** — backend integration

## Project Structure

```text
meetingmind_ai/
│
├── core/
│   ├── transcriber.py
│   ├── summarizer.py
│   ├── extractor.py
│   └── rag_engine.py
│
├── utils/
│   └── audio_processor.py
│
├── requirements.txt
├── README.md
└── ...
```

## How it works

### 1. Audio Processing

The input meeting recording is first processed and prepared for transcription.

### 2. Transcription

The audio is converted into a text transcript using speech-to-text models/services.

### 3. Summarization

The transcript is passed through the language model to generate a shorter representation of the meeting while keeping the important information.

### 4. Information Extraction

The system identifies useful information from the transcript, such as:

* Important discussion points
* Decisions
* Tasks
* Action items
* Relevant details

### 5. Retrieval

The project also includes a retrieval component that can be used to work with previously processed meeting information and answer questions from the available content.

## Installation

Clone the repository:

```bash
git clone https://github.com/avhiverma07/meetingmind_ai.git
cd meetingmind_ai
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root and add the API keys required by the services used in the project.

Example:

```env
SARVAM_API_KEY=your_api_key
MISTRAL_API_KEY=your_api_key
```

Do not commit API keys or other secrets to GitHub.

## Running the Project

After installing the dependencies and configuring the required environment variables, run the application using the project's main entry point.

```bash
python main.py
```

The exact command may vary depending on the module you want to run.

## Example Workflow

```text
Upload Meeting Recording
          ↓
    Process Audio
          ↓
      Transcribe
          ↓
      Generate Summary
          ↓
   Extract Key Information
          ↓
   Review Meeting Results
```

## Why I built this

Meetings often contain a lot of information, but going through a complete recording to find one decision or action item can be time-consuming.

The goal of MeetingMind AI is to make meeting information easier to consume by automatically converting unstructured conversations into structured and searchable information.

## Future Improvements

Some possible improvements for the project:

* Speaker identification
* Better meeting search
* Semantic search across multiple meetings
* Improved RAG pipeline
* Meeting history and dashboard
* Automatic task tracking
* Calendar integration
* Support for more audio formats
* Better handling of long meetings
* Evaluation pipeline for transcription and summarization quality

## Project Status

This project is under active development. The architecture and features may change as new improvements are added.

## Author

**Avinash Verma**

GitHub:
https://github.com/avhiverma07
