# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

**Date:** 07-12-2026  
**Register no.:** 212224060080

---

## Aim
To develop a prompt-based application using ChatGPT and to demonstrate how to create a personal productivity assistant that organizes daily tasks, manages schedules, suggests wellness tips, and answers general queries—showing the progression from simple to advanced, preference-adaptive prompt designs.

---

## AI Tools Required
- **ChatGPT (OpenAI)** — Primary Large Language Model for prompt testing and natural language interaction.
- **Google Gemini** — Secondary LLM for comparing clarity and response structure.

---

## Explanation
Large Language Models (LLMs) can work as helpful everyday assistants when guided with clear prompts. Instead of using rigid forms or menus, the user can talk to the assistant in plain English.

This experiment builds a **Personal Productivity Assistant** using the following core design prompt:

> *"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."*

---

## Procedure

### Step 1: Core Requirements of the Personal Productivity Assistant
1. **Daily Task Manager:** Understand natural-language tasks, sort them by priority and deadline, and show a clean summary of pending items.
2. **Smart Scheduler:** Add events with time context, warn the user about overlapping appointments, and suggest free time slots.
3. **Wellness Tips Generator:** Share practical advice on hydration, exercise, and screen-time breaks, adjusting suggestions based on user feedback.
4. **General Query Helper:** Answer everyday study or general knowledge questions clearly and briefly.
5. **Basic Preference Memory:** Remember user likes, dislikes, and schedule habits across turns to personalize future replies.

---

### Step 2: Prompt Progression (Simple to Advanced)

#### 1. Basic Prompt (Task Organization)
* **Prompt:**  
  > *"Organize my tasks for today: finish DBMS assignment, buy notebook, prepare for seminar, and go for a walk."*
* **LLM Output:**  
  > **Today's Tasks:**  
  > 1. Finish DBMS assignment  
  > 2. Prepare for seminar  
  > 3. Buy notebook  
  > 4. Go for a walk  
* **Observation:** Simple and neat, but it does not know deadlines, priorities, or time conflicts.

---

#### 2. Role + Priority Prompt (Daily Task Manager)
* **Prompt:**  
  > *"Act as my Personal Productivity Assistant. Sort these tasks by priority and deadline, and show a pending summary: 'Finish DBMS assignment by 4 PM (urgent)', 'Buy notebook anytime today', 'Prepare seminar slides by 8 PM'."*
* **LLM Output:**  

  | Priority | Task | Deadline | Status |
  | :--- | :--- | :--- | :--- |
  | **High** | Finish DBMS assignment | 4:00 PM | Pending |
  | **Medium** | Prepare seminar slides | 8:00 PM | Pending |
  | **Low** | Buy notebook | Anytime today | Pending |

* **Observation:** Much more useful—urgent work is clearly placed at the top.

---

#### 3. Context-Aware Prompt (Smart Scheduler with Conflict Detection)
* **Prompt:**  
  > *"Act as a Smart Scheduler. Check my afternoon events for overlaps and suggest a free slot if needed:*  
  > *- Existing event: Dentist appointment from 3:00 PM to 4:00 PM.*  
  > *- New request: Schedule group project discussion at 3:30 PM for 30 minutes."*
* **LLM Output:**  
  > **Conflict Detected:** Your **Group project discussion (3:30 PM – 4:00 PM)** overlaps with your **Dentist appointment (3:00 PM – 4:00 PM)**.  
  > **Suggested Free Slot:** Move the group project discussion to **4:15 PM – 4:45 PM**.  

---

#### 4. Wellness & General Query Prompt
* **Prompt:**  
  > *"As my Productivity Assistant, give me one quick wellness tip for long laptop study sessions (hydration/screen break/stretching), and answer this question in 2 sentences: 'What is the Active Recall study method?'"*
* **LLM Output:**  
  > **Wellness Tip:** Take a 20-second screen break every 20 minutes by looking at a distant object, and sip a glass of water between study blocks.  
  > **General Query (Active Recall):** Active Recall is a study technique where you test yourself on a topic from memory instead of passively re-reading notes. This forces your brain to retrieve information, making it stick much longer.

---

### Step 3, 4 & 5: Simulated CLI Interaction with Feedback & Preference Memory

To simulate a real command-line interface (CLI) that collects feedback and remembers preferences, the following interactive session was run using an **Adaptive Memory Prompt**:

* **System Memory Stored:**  
  `{ "user": "Student", "wellness_style": "short desk stretches", "study_preference": "morning slots", "tone": "brief and friendly" }`

```text
=== Personal Productivity Assistant (CLI Simulation) ===

User > Add a task: Revise Python notes before 7 PM, it's important.
Assistant > [Task Added] "Revise Python notes" | Priority: High | Deadline: 7:00 PM.
            Pending Today: 1. Revise Python notes (7:00 PM)

User > Schedule a 1-hour coding practice at 6:30 PM.
Assistant > [Schedule Note] Coding practice (6:30 PM - 7:30 PM) is close to your 7:00 PM deadline.
            Free slot available: 7:15 PM - 8:15 PM. Would you like me to book that instead?

User > Yes, book 7:15 PM. Also give me a wellness tip.
Assistant > [Booked] Coding practice set for 7:15 PM - 8:15 PM.
            [Wellness Tip] Since you prefer short desk stretches, stand up for 2 minutes,
            interlace your fingers overhead, and stretch your back.

User > Feedback: Actually, remind me to drink water instead of stretching from now on.
Assistant > [Memory Updated] Got it! I have updated your wellness preference to "hydration reminders".

User > Give me a wellness tip now.
Assistant > [Wellness Tip - Adapted] Time for a hydration check! Drink a full glass of water
            before starting your Python revision.
```

---

## Expected Output

**Personal Productivity Assistant Features:**
1. **Daily Task Manager:**
   - Accepts tasks in plain natural language (e.g., *"Revise Python notes before 7 PM"*).
   - Organizes tasks by priority and deadline.
   - Provides clear daily summaries and pending items.
2. **Smart Scheduler:**
   - Schedules events and reminders using time context.
   - Notifies the user of overlapping appointments and suggests free time slots.
3. **Wellness Tips Generator:**
   - Suggests daily wellness advice (hydration, exercise, screen-time breaks).
   - Adapts suggestions automatically based on past user feedback and preferences.

---

## Evaluation

| Feature / Criteria | Observation | Result |
| :--- | :--- | :---: |
| **Natural Language Input** | Understood casual task and schedule requests accurately. | High |
| **Conflict Detection** | Caught overlapping events and offered realistic free slots. | High |
| **Feedback & Memory** | Switched from desk stretches to hydration tips immediately after feedback. | High |
| **Readability** | Clean, simple, and easy to follow for everyday student use. | High |

---

## Result
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
* Understand how to tailor LLM prompts to real-life applications.
* Foster creativity by designing features suited to their personal or academic lives.
* Learn prompt engineering techniques for optimal interaction with AI tools.
* Experience the versatility and utility of generative AI in solving everyday problems.
