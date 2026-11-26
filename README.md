# AI Customer Support Automation

An end-to-end customer support automation system built with **n8n**, a free AI model, Google Sheets, Gmail, and Discord.

The system takes customer messages, classifies the request, assigns it to the appropriate team member, records the task, monitors its SLA, sends reminders, escalates overdue tasks, and automatically records completion.

## System Architecture

![System Architecture](architecture/system-architecture.png)

## What the System Does

A customer sends a message through the chat interface.

The automation then:

1. Classifies the message into **Sales, Support, Complaint, or General**.
2. Determines the **priority** and generates a short reason.
3. Assigns the task to the appropriate team.
4. Uses **round-robin assignment** to distribute work between team members.
5. Records the task in **Google Sheets**.
6. Sends an email notification to the assigned team.
7. Monitors pending tasks against their SLA.
8. Sends a reminder when the SLA is exceeded.
9. Escalates overdue tasks to a Discord operations channel.
10. Detects when a task is manually changed from `Pending` to `Completed`.
11. Automatically records **Completed At** and **Completed by**.
12. Sends an email alert when a workflow encounters an error.

## Workflows

### 1. AI Customer Classification

**Purpose:** Handle incoming customer requests.

```text
Customer Chat
     ↓
AI Classification
     ↓
Parse Classification
     ↓
Get Assignment State
     ↓
Round-Robin Assignment
     ↓
Update Assignment State
     ↓
Switch by Category
     ├── Sales
     ├── Support
     ├── Complaint
     └── General
     ↓
Google Sheets + Gmail Response
```

The AI produces:

- Category
- Priority
- Reason

The assignment logic then selects a team member using the team's current assignment index.

### 2. Customer Escalation / Reminder

**Purpose:** Monitor pending tasks and enforce response SLAs.

| Priority | SLA |
|---|---:|
| High | 30 minutes |
| Medium | 2 hours |
| Low | 24 hours |

When a pending task exceeds its SLA, a reminder is sent.

If the task remains unresolved through the escalation window, it is escalated to the Discord operations channel.

### 3. Task Completion

**Purpose:** Automatically record task completion.

The team member changes the task status in Google Sheets:

```text
Pending → Completed
```

The workflow detects the change and records:

- Completed At
- Completed by

No chat command is required to complete a task.

### 4. Error Handler

**Purpose:** Provide visibility when an automation fails.

The Error Trigger captures workflow failures and sends an email containing:

- Workflow name
- Last executed node
- Error message
- Time
- Execution ID

## Round-Robin Assignment

Team members are assigned automatically instead of repeatedly sending every request to the same person.

**Sales**
- John
- Christian
- Sam

**Support**
- Joshua
- Gift
- Promise
- Blessed

**Complaint**
- Sandra
- Lucy

**General**
- Naomi
- Josh

The workflow stores a `Next Index` for each team in the Assignment State sheet. After each assignment, the index is advanced so the next request goes to the next available team member.

## Technology Stack

- **n8n** — workflow automation and orchestration
- **AI model** — customer message classification
- **Google Sheets** — task database, assignment state, and tracking
- **Gmail** — team notifications, reminders, and error alerts
- **Discord** — overdue task escalation
- **Docker / WSL** — local development environment

## Key Features

- AI-powered customer request classification
- Priority detection
- Automatic team routing
- Round-robin task assignment
- Centralized task tracking
- SLA monitoring
- Automated reminders
- Discord escalation
- Automatic completion logging
- Workflow error handling
- Human-controlled task completion through Google Sheets

## Example

A customer sends:

> "My internet has been very slow since this morning."

The system can:

```text
Customer Message
      ↓
Support
      ↓
Priority
      ↓
Reason
      ↓
Assign to next Support team member
      ↓
Create task in Google Sheets
      ↓
Notify assigned team member
      ↓
Monitor SLA
      ↓
Reminder if overdue
      ↓
Discord escalation if still unresolved
      ↓
Team member changes status to Completed
      ↓
Completion time + assignee recorded automatically
```

## Project Structure

```text
AI-Customer-Support-Automation/
│
├── README.md
├── .gitignore
│
├── architecture/
│   └── system-architecture.png
│
├── screenshots/
│   ├── ai-customer-classification.png
│   ├── round-robin-assignment.png
│   ├── sla-escalation.png
│   ├── task-completion.png
│   ├── discord-escalation.png
│   └── error-handler.png
│
└── workflows/
    ├── ai-customer-classification.json
    ├── customer-escalation-reminder.json
    ├── task-completion.json
    └── error-handler.json
```

## Security

Workflow exports are included for demonstration and learning purposes.

Credentials and secrets should **not** be committed to the repository. Sensitive credential values remain stored inside n8n rather than inside the GitHub repository.

## Why I Built This

I built this project to demonstrate how AI, workflow automation, task management, notifications, and operational monitoring can work together to solve a real business problem.

The goal was not simply to automate one action, but to build a complete workflow around a customer request — from the initial message through assignment, monitoring, escalation, and completion.

## Author

**Christian Ojimah**

Automation | AI/ML | Problem Solving

Built with n8n.
