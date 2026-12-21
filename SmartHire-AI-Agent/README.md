
===== SmartHire AI Agent ===========

This project is a text-based AI Mock Interview Agent. It conducts technical interviews, accepts student answers, sends those answers to a locally running Llama3 Large Language Model through Ollama, receives intelligent evaluation, extracts score, maintains interview history, and finally generates a detailed interview report.

Main Objective:
The main objective of this project is to help students practice technical interviews using an AI-based system.

The project helps students understand:
Generative AI
AI Agents
LLM integration
Prompt engineering
Interview automation
Answer evaluation
Report generation
Memory using interview history
Technologies Used
Technology	Purpose
Python	Main programming language
Ollama	Runs local LLM
Llama3	Evaluates student answers
requests	Sends API request to Ollama
os	Creates report folder
datetime	Generates timestamp for report
Text files	Stores generated interview report
Project File Structure
Marvellous_SmartHire_AI_Agent/
│
├── main.py
├── interview_agent.py
├── llm_engine.py
├── questions.py
├── report_generator.py
│
└── reports/
    └── Generated interview reports
Page 2
Explanation of Each File
main.py

This is the entry point of the project. It displays the project header, accepts the student name, shows the interview menu, starts full interview or topic-wise interview, and saves the final report.

Important functions:
print_header()
Displays Marvellous Infosystems information.

show_menu()
Displays options:

1. Start Full Interview
2. Start Topic-wise Interview
3. Exit

get_available_topics()
Extracts unique topics from the question bank.

start_interview(agent, selected_questions)
Conducts the interview question by question. It accepts the student answer, sends it to the AI Agent, displays evaluation, and asks whether the student wants to continue.

main()
Controls the complete project execution.

questions.py

This file contains the question bank of the project.
Currently, it contains questions from:
Python
OOP
Machine Learning
Deep Learning
Transformer
LLM
RAG
AI Agent
Each question is stored as a dictionary with two fields: topic and question.

Example:
{
    "topic": "Python",
    "question": "Explain the difference between list, tuple and set in Python."
}

This makes the question bank easy to extend.
interview_agent.py
This is the core intelligence of the project.
It contains the class:
MockInterviewAgent
This class performs the main AI Agent work:

Creates prompt for LLM
Sends student answer for evaluation
Receives LLM feedback
Extracts score
Maintains interview history
Calculates total score
Generates final report

Important data members:
self.student_name
Stores student name.

self.history
Stores complete interview history.

self.total_score
Stores accumulated score.

Important functions:
evaluate_answer(topic, question, answer)

This function creates a structured prompt and sends it to Llama3. The prompt asks the LLM to return:
Score
Evaluation
Missing Points
Improved Answer
Interview Suggestion

extract_score(evaluation)

This function reads the LLM response and extracts the numeric score from it.

Example:
Score: 7/10
Output: 7

generate_final_report()

This function generates the final interview report with:
Student name
Total questions
Total score
Average score
Overall performance
Question-wise analysis


llm_engine.py
This file connects the Python project with the locally running Llama3 model using Ollama.
It contains the function: ask_llm(prompt)

This function sends the generated prompt to:
http://localhost:11434/api/generate

The payload contains:

{
    "model": "llama3",
    "prompt": prompt,
    "stream": False
}

It sends a POST request to Ollama and returns the LLM-generated response.

This file acts as a bridge between:
Python Application → Ollama API → Llama3 Model
It also handles connection errors when Ollama or Llama3 is not running.
report_generator.py
This file is responsible for saving the final interview report.
It contains the function: save_report(student_name, report)

This function:
Checks whether the reports folder exists
Creates the folder if it does not exist
Generates a timestamp
Creates a safe filename using the student name
Saves the final report into a .txt file

Example generated report name:
reports/AI_Agent_Ganesh_Interview_Report_10_11_2026_18_30_45.txt

Complete Project Flow
Student starts project
        ↓
main.py executes
        ↓
Header is displayed
        ↓
Student enters name
        ↓
Student selects interview mode
        ↓
Questions are loaded from questions.py
        ↓
Student answers question
        ↓
MockInterviewAgent creates prompt
        ↓
Prompt is sent to llm_engine.py
        ↓
llm_engine.py sends request to Ollama Llama3
        ↓
Llama3 evaluates answer
        ↓
Evaluation is returned to AI Agent
        ↓
Score is extracted
        ↓
Answer, score, and feedback are stored in history
        ↓
Final report is generated
        ↓
Report is saved using report_generator.py
AI Agent Concepts Covered

This project is a practical example of an AI Agent because it has:

AI Agent Component	Implementation
User Input	Student answer
Goal	Evaluate interview answer
LLM Brain	Llama3
Tool/API	Ollama API
Memory	self.history
Decision	Score and feedback
Output	Evaluation and final report
