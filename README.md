# MediNote AI – Automated Clinical Note Generator

An AI-powered clinical documentation system that transforms doctor–patient consultation recordings into structured clinical notes using speech recognition, speaker diarization, and Large Language Models (LLMs).

## Project Overview

MediNote AI is a collaborative four-member final-year project developed to simplify the clinical documentation process.

The system processes doctor–patient consultation audio recordings, converts speech into text, identifies individual speakers, and uses a Groq-hosted Large Language Model (LLM) to organize the extracted information into structured clinical notes.

The generated documentation follows the SOAP (Subjective, Objective, Assessment, and Plan) format. The application also supports PDF and Excel report generation, along with QR-based access to prescription information.

## Key Features

- **Audio Processing:** Processes doctor–patient consultation recordings.
- **Speech-to-Text Transcription:** Uses WhisperX to convert consultation audio into text.
- **Speaker Diarization:** Integrates pyannote to distinguish between speakers.
- **AI-Assisted Clinical Documentation:** Uses a Groq-hosted LLM to organize transcribed consultation information.
- **SOAP Note Generation:** Structures clinical information into Subjective, Objective, Assessment, and Plan sections.
- **PDF Report Generation:** Generates downloadable clinical documentation using ReportLab.
- **Excel Export:** Organizes structured clinical information into Excel spreadsheets using Pandas.
- **QR-Based Prescription Access:** Provides QR-code access to prescription information.

## System Workflow

The application follows a sequence of audio processing, transcription, speaker identification, AI-assisted documentation, and report generation.

1. **Audio Input:** A doctor–patient consultation recording is submitted to the application.
2. **Speech Recognition:** WhisperX processes the recording and generates a text transcription.
3. **Speaker Diarization:** pyannote identifies and distinguishes individual speakers.
4. **Clinical Note Generation:** The transcribed information is processed using a Groq-hosted LLM to generate structured clinical notes.
5. **SOAP Documentation:** The generated information is organized into the SOAP format.
6. **Report Generation:** Clinical information is exported into PDF and Excel formats.
7. **Prescription Access:** QR codes provide access to prescription information.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Speech Recognition | WhisperX |
| Speaker Diarization | pyannote |
| Language Model Integration | Groq API |
| Data Processing | Pandas |
| PDF Generation | ReportLab |
| Audio Processing | FFmpeg |
| Frontend | HTML, CSS, Bootstrap, Jinja2 |
| Database | SQLite, SQLAlchemy |

## Screenshots

The following screenshots demonstrate the application's interface and major functionalities.

<table>
  <tr>
    <td align="center">
      <img src="docs/screenshots/Architecture diagram.png" width="400" alt="Application Interface">
      <br><b>1. Application Interface</b>
    </td>
    <td align="center">
      <img src="docs/screenshots/Consent form.jpg" width="400" alt="Audio Input">
      <br><b>2. Audio Input</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/Dashboard.jpg" width="400" alt="Audio Transcription">
      <br><b>3. Audio Transcription</b>
    </td>
    <td align="center">
      <img src="docs/screenshots/Transcribed Text.jpg" width="400" alt="Generated Clinical Notes">
      <br><b>4. Generated Clinical Notes</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/Report.jpg" width="400" alt="PDF Report">
      <br><b>5. PDF Report Generation</b>
    </td>
  </tr>
</table>

*Replace the image paths with the actual screenshots available in the repository. Remove any screenshot entries for features not demonstrated by the application.*

## Execution Video

[▶ Watch the Complete Project Demonstration](https://drive.google.com/file/d/1sk1E59C_TIvuvdmUVLfB6vay1Uc79G3N/view?usp=sharing)

The demonstration showcases the application's workflow, including audio submission, transcription, speaker diarization, AI-assisted clinical note generation, and report generation.

## Evaluation and Testing

The system was tested to demonstrate its primary functionalities, including:

- Processing doctor–patient consultation recordings.
- Generating speech transcriptions using WhisperX.
- Identifying speakers within consultation audio.
- Generating structured clinical notes using an LLM.
- Organizing clinical information into SOAP documentation.
- Exporting clinical information into PDF and Excel formats.
- Generating QR-based access to prescription information.

*Quantitative performance results can be added when measured evaluation data is available.*

## Project Documentation

Additional project documentation is available below.

- [Project Report](docs/Report.pdf)
- [Research Paper](docs/MediNoteAI Paper.pdf)

*Include only the documents that are available and approved for public sharing.*

## My Contributions

MediNote AI was developed collaboratively by a four-member team as part of our final-year academic project.

My contributions focused on:

- Developing the frontend interface.
- Researching the methodology and workflow for AI-assisted clinical documentation.
- Contributing to report-generation features.
- Working on the presentation of structured clinical information.

## Limitations and Future Improvements

- Improving transcription accuracy across different accents and recording conditions.
- Enhancing speaker diarization performance in overlapping conversations.
- Improving the consistency and reliability of AI-generated clinical notes.
- Strengthening data privacy and security for sensitive medical information.
- Evaluating the system with a wider range of consultation recordings.
- Exploring multilingual transcription and clinical documentation support.

## Important Note

MediNote AI is an academic project intended to demonstrate the application of Artificial Intelligence in clinical documentation. It is not intended to replace professional medical judgment. All AI-generated clinical notes and prescription information must be reviewed and verified by qualified healthcare professionals before clinical use.

---