# Ex.no:7 - Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

## Date: 30.11.2026
## Register no: 212225230202


## AIM

To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.


## AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot
4. Internet Browser

## 1. INTRODUCTION

Prompt-based applications use Large Language Models (LLMs) to understand user instructions and generate meaningful responses.

In this experiment, a Personal Productivity Assistant is developed using ChatGPT. It helps students manage their daily activities, organize academic tasks, prepare study schedules, and receive useful suggestions.

The application interacts with users through natural language and generates responses based on their requirements.

## 2. PROJECT TITLE

**AI-Based Personal Productivity Assistant for Students**

## 3. PROBLEM STATEMENT

Students often face difficulties in managing assignments, examinations, daily activities, and personal schedules. Managing multiple tasks manually can be time-consuming.

The proposed application uses ChatGPT to organize daily tasks, prioritize important activities, generate study schedules, and provide reminders and general wellness suggestions.

## 4. CORE REQUIREMENTS

The Personal Productivity Assistant contains the following features:

1. **Daily Task Manager:** Add, organize, and prioritize daily tasks.
2. **Smart Scheduler:** Prepare daily and weekly schedules.
3. **Reminder System:** Identify upcoming tasks and deadlines.
4. **Study Planner:** Organize subjects and examination preparation.
5. **Wellness Tips Generator:** Suggest simple healthy habits and study breaks.
6. **General Query Assistant:** Answer questions related to daily activities and productivity.

## 5. APPLICATION WORKFLOW

The application follows a simple process in which the user enters a request, the AI understands the prompt, processes the information, and generates a suitable response.

**Flowchart – Personal Productivity Assistant**

[Insert Flowchart 1 here]

## 6. PROCEDURE

### STEP 1 – Define the Core Requirements

First, identify the main requirements of the Personal Productivity Assistant.

The application should:

- Accept tasks through natural language.
- Organize tasks based on priority.
- Generate daily study schedules.
- Provide reminders for important activities.
- Suggest useful productivity tips.
- Respond to general user queries.

### STEP 2 – Construct Different Prompt Designs

Different prompting techniques are used to improve the application's responses.

### 1. Simple Prompting

**Explanation:**

Simple prompting provides a basic instruction to the AI model without additional details.

**Prompt:**

"Create a personal productivity assistant to manage my daily tasks."

**Generated Output:**

Welcome to your Personal Productivity Assistant!

I can help you:

1. Manage daily tasks.
2. Organize study schedules.
3. Set task reminders.
4. Prioritize important activities.
5. Improve daily productivity.

**Observation:**

Simple prompting generates a basic response and introduces the main functions of the application.

---

### 2. Detailed Prompting

**Explanation:**

Detailed prompting provides specific instructions about the application's functions and expected output.

**Prompt:**

"Act as a personal productivity assistant for a college student. Help me organize assignments, prepare study schedules, manage examination dates, and prioritize daily activities. Present the tasks in a table with task name, priority, and deadline."

**Generated Output:**

| Task | Priority | Deadline |
|---|---|---|
| Complete DBMS assignment | High | Today |
| Revise Computer Networks | High | Tomorrow |
| Practice Python programs | Medium | Wednesday |
| Read Prompt Engineering | Medium | Thursday |
| Organize study notes | Low | Friday |

**Observation:**

Detailed prompting generates organized information and provides a structured task management system.

---

### 3. Persona Pattern Prompting

**Explanation:**

Persona prompting assigns a specific role to the AI model. The AI responds according to the assigned role.

**Prompt:**

"Act as an experienced student productivity coach. Help a second-year engineering student manage college assignments, examination preparation, programming practice, and personal activities. Create a balanced daily schedule and provide simple productivity suggestions."

**Generated Output:**

**Daily Study Schedule**

| Time | Activity |
|---|---|
| 7:00 AM – 8:00 AM | Morning routine |
| 9:00 AM – 4:00 PM | College activities |
| 5:00 PM – 6:00 PM | Assignment completion |
| 6:00 PM – 7:00 PM | Programming practice |
| 7:00 PM – 8:00 PM | Break and personal activities |
| 8:00 PM – 9:00 PM | Subject revision |
| 9:00 PM – 9:30 PM | Plan next day |

**Productivity Suggestions:**

1. Complete important tasks first.
2. Avoid unnecessary distractions while studying.
3. Take regular breaks.
4. Review completed tasks daily.

**Observation:**

Persona prompting provides responses from a specific perspective and generates schedules suitable for student activities.

---

### 4. Context-Based Prompting

**Explanation:**

Context-based prompting provides background information before asking the AI to perform a task. It helps generate responses according to the user's situation.

**Prompt:**

"I am an engineering student with college activities, assignments, programming practice, and examination preparation. I have limited free time during weekdays. Prepare a realistic weekly study plan that balances all these activities."

**Generated Output:**

| Day | Main Activity |
|---|---|
| Monday | DBMS revision |
| Tuesday | Python programming |
| Wednesday | Computer Networks |
| Thursday | Prompt Engineering |
| Friday | Software Engineering |
| Saturday | Assignment completion |
| Sunday | Weekly revision |

**Observation:**

Context-based prompting generates more relevant responses by considering the user's academic situation and available time.

---

### 5. Advanced Prompting

**Explanation:**

Advanced prompting combines multiple instructions, conditions, and output formats to generate a complete response.

**Prompt:**

"Act as an AI-based Personal Productivity Assistant. Perform the following tasks:

1. Organize my daily activities.
2. Classify tasks as High, Medium, or Low priority.
3. Prepare a study schedule.
4. Identify pending assignments.
5. Suggest suitable breaks and productivity tips.
6. Present the final output in tables.
7. Ask for additional information if required."

**Generated Output:**

**Daily Task Summary**

| Task | Priority | Status |
|---|---|---|
| Complete DBMS assignment | High | Pending |
| Revise Python | Medium | Pending |
| Practice CN questions | High | Completed |
| Organize notes | Low | Pending |

**Pending Tasks:**

- Complete DBMS assignment.
- Revise Python concepts.
- Organize study notes.

**Suggestions:**

- Complete high-priority tasks first.
- Divide large assignments into smaller activities.
- Review pending tasks at the end of the day.
- Maintain a balanced study routine.

**Observation:**

Advanced prompting generates detailed and organized responses by combining multiple instructions into one prompt.

## 7. EXPECTED OUTPUT – APPLICATION FEATURES

The Personal Productivity Assistant provides the following outputs:

### A. Daily Task Manager

**User Prompt:**

"Add three tasks: complete DBMS assignment, revise Python, and practice CN questions. Arrange them according to priority."

**Expected Output:**

The AI organizes the tasks based on their importance and displays them in a table.

### B. Smart Scheduler

**User Prompt:**

"Prepare a study timetable for my upcoming examinations. Include DBMS, Python, Computer Networks, and Software Engineering."

**Expected Output:**

The AI generates a study timetable by distributing subjects across different days.

### C. Reminder Assistant

**User Prompt:**

"Add a reminder to complete my DBMS assignment tomorrow at 6 PM."

**Expected Output:**

The AI identifies the task and requested reminder time.

*Note: A prompt by itself does not create an actual notification. A calendar or reminder integration is required for automatic notifications.*

### D. Wellness Tips Generator

**User Prompt:**

"Suggest five simple habits to maintain productivity during college examination preparation."

**Expected Output:**

1. Follow a balanced study schedule.
2. Take regular breaks.
3. Maintain a consistent sleep routine.
4. Stay hydrated.
5. Avoid unnecessary distractions.

## 8. COMPARISON OF PROMPT DESIGNS

| Prompt Type | Output Quality | Main Advantage |
|---|---|---|
| Simple Prompting | Basic | Easy to use |
| Detailed Prompting | Good | Provides structured output |
| Persona Pattern | Very Good | Role-based responses |
| Context-Based Prompting | Very Good | Personalized suggestions |
| Advanced Prompting | Excellent | Handles multiple requirements |

*Note: These are illustrative qualitative ratings based on the expected outputs.*

## 9. USER INTERACTION AND FEEDBACK

The application interacts with users through natural language.

**Example Interaction:**

**User:** I have three assignments and two subjects to revise. Help me organize my day.

**AI Assistant:** Sure! I can organize your activities based on priority.

**User:** DBMS and Python are my important subjects.

**AI Assistant:** I will give higher priority to DBMS and Python revision and arrange the assignments around them.

**User:** Also include a break.

**AI Assistant:** Your updated schedule will include study sessions, assignment time, and regular breaks.

**Observation:**

Natural language interaction allows users to modify their requirements and receive updated suggestions.

## 10. PROMPT DEVELOPMENT WORKFLOW

The application is developed by gradually improving the prompts.

**Flowchart – Prompt Development Process**

[Insert Flowchart 2 here]

## 11. EVALUATION

The application is evaluated based on the following criteria:

| Criteria | Description |
|---|---|
| Accuracy | Generates correct task information |
| Relevance | Understands user requirements |
| Clarity | Provides understandable responses |
| Organization | Presents tasks in structured formats |
| Adaptability | Updates responses based on feedback |
| Usefulness | Helps manage daily activities |

## 12. ADVANTAGES

1. Saves time in organizing daily activities.
2. Helps prioritize important tasks.
3. Generates personalized study schedules.
4. Provides quick responses to user queries.
5. Reduces the effort required for manual planning.
6. Supports flexible interaction through natural language.

## 13. LIMITATIONS

1. AI-generated schedules may require manual correction.
2. Incorrect user information may produce unsuitable suggestions.
3. Automatic reminders require external integration.
4. AI responses should be checked before important decisions.
5. Preference adaptation depends on available memory or application storage.

## 14. CONCLUSION

The experiment demonstrates the development of a prompt-based Personal Productivity Assistant using ChatGPT. Different prompt designs, ranging from simple to advanced prompting, were implemented to organize daily activities, prepare study schedules, manage tasks, and generate useful suggestions.

The experiment helps understand how Large Language Models can be used to develop practical applications through effective prompt engineering.

## RESULT

Thus, a prototype concept of a Personal Productivity Assistant was successfully developed using ChatGPT. Different prompting techniques were implemented and evaluated to demonstrate how AI can assist students in managing their daily activities and improving productivity.
