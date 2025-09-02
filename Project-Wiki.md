# Welcome to the AI Job Application Assistant Wiki!

This project is a complete automation suite designed to streamline the job search process. It uses a series of AI agents and web scrapers to find job opportunities, generate highly personalized application documents, and track responses.

This wiki serves as the detailed instruction manual for the project, complementing the `README.md` file.

**Navigation**
* [Project Architecture](#project-architecture)
* [Setup & Configuration Guide](#setup--configuration-guide)
* [Key AI Prompts](#key-ai-prompts)
* [How to Use the Assistant](#how-to-use-the-assistant)

---

## Project Architecture

The system is divided into two main processes: Application Generation and Response Monitoring.

### Frontend: `app.py` (Streamlit)
This is the user interface. It captures the user's input (job description and company URL) and calls the backend to orchestrate the main workflow.

### Backend: `apply.py`
This is the core engine of the project. It contains all the helper functions for:
- Scraping web pages (`scrape_...` functions).
- Running the various AI agents (`get_company_insights`, `build_resume_for_job`, etc.).
- Creating output folders and files (`setup_application_folder`).
- Logging the application to the tracker (`log_application`).

### Core Data Files
These files provide the system with your personal information and knowledge:
- `master_resume.json`: Your complete professional history and skills.
- `knowledge_base.json`: Detailed STAR-method stories of your key accomplishments.
- `my_writing_style.txt`: Samples of your writing to guide the AI's tone.

### Output & Tracking
- `/applications/`: The output directory where all generated resumes and cover letters are stored.
- `seguimiento_aplicaciones.xlsx`: The master Excel file that tracks the status of every application.

### Email Monitoring: `email_checker.py`
This is a standalone script that connects to your Gmail, identifies replies from employers, uses an AI to classify them, and updates your tracking sheet.

---

## Setup & Configuration Guide

A detailed guide to getting the project running from scratch.

1.  **Python Environment:** Ensure you have created a virtual environment (`venv`) and installed all necessary libraries using `pip install -r requirements.txt`.

2.  **Personal Data Files:** You must create and populate the three core data files: `master_resume.json`, `knowledge_base.json`, and `my_writing_style.txt`.

3.  **Google AI (Gemini) API Key:** You need to get an API key from Google AI Studio. This key must be pasted into the `API_KEY` variable at the top of your Python scripts.

4.  **Gmail API Credentials:** This is a one-time setup:
    - Enable the Gmail API in the Google Cloud Console.
    - Create an **OAuth 2.0 Client ID** for a **Desktop app**.
    - Download the JSON file and rename it to `credentials.json` in your project folder.
    - The first time you run `email_checker.py`, you will be prompted to authorize access in your browser, which will create a `token.json` file.

---

## Key AI Prompts

This page documents the core prompts used to instruct the AI agents. They can be modified in `apply.py` to tune the AI's behavior.

### The Analyst Agent (`get_company_insights`)
Analyzes a company's "About Us" page to extract its mission, values, and goals.

### The Resume Experience Rewriter (`build_resume_for_job`)
Rewrites your past work experiences to align with the keywords of a new job.

### The Cover Letter Writer (`generate_and_save_cover_letter`)
Uses the "Problem-Solution" framework and your knowledge base to draft a compelling cover letter.

### The Style Reviser (`apply_writing_style`)
Edits AI-generated text to match the tone and phrasing found in `my_writing_style.txt`.

---

## How to Use the Assistant

The project is operated with two main commands.

1.  **To Generate an Application:**
    Run the Streamlit app from your terminal.
    ```bash
    streamlit run app.py
    ```
    Your web browser will open. Paste the job description and company URL into the input fields and click the "Generate Application" button.

2.  **To Check for Email Replies:**
    Run the email checker script from your terminal.
    ```bash
    python3 email_checker.py
    ```