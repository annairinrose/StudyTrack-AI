# StudyTrack AI – AI-Powered Student Task Management Assistant

## About the Project
StudyTrack AI is an AI-powered academic task management assistant developed using n8n, Telegram Bot, and Google Sheets. It helps students organize assignments and projects through simple natural-language messages on Telegram.

## Features
- **Add Tasks:** Add new assignments and projects.
- **Complete Tasks:** Mark existing tasks as completed.
- **View All Tasks:** Display all saved academic tasks.
- **Pending Tasks:** View assignments that are not yet completed.
- **Completed Tasks:** Check completed assignments.
- **Upcoming Deadlines:** Track tasks with approaching deadlines.

## Technologies Used
- **n8n:** Workflow automation.
- **Telegram Bot:** User interaction.
- **Google Sheets:** Task data storage.
- **AI Agent:** Understands user messages and identifies the required action.

## How It Works
1. The student sends a message to the Telegram bot.
2. The AI Agent understands the message and identifies the requested action.
3. n8n processes the request through the appropriate workflow.
4. Google Sheets stores or retrieves the task information.
5. The Telegram bot sends the result back to the student.

## Task Information
The system maintains the following details:
- Task Name
- Subject
- Due Date
- Status
- Description
- Completed Date

## Project Objective
The main objective is to simplify academic task management by helping students organize assignments, monitor their progress, and keep track of important deadlines.

## Security Note
This repository does not contain API keys, passwords, Telegram bot tokens, or private credentials. All sensitive credentials should be stored securely in the appropriate n8n credential settings and must not be uploaded to GitHub.

## Project Status
Developed as an academic project to demonstrate AI-powered workflow automation using n8n.
