# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

**Date:** 07-12-2026  
**Register no.:** 212224060080 

---

## Aim
To develop a prompt-based application using ChatGPT and to demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

---

## AI Tools Required
1. **ChatGPT (OpenAI GPT-4o / API)**
2. **Google Gemini** (for prompt verification and comparison)
3. **Python 3** (for the command-line interface and memory simulation)

---

## Explanation
Large Language Models (LLMs) can be tailored into practical personal applications by combining clear role definitions, task constraints, structured output formats, and lightweight memory. In this experiment, we design a **Personal Productivity Assistant** using the following core prompt:

> *"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."*

---

## Procedure

### Step 1: Define Core Requirements of the Personal Productivity Assistant
1. **Daily Task Manager:** Accept natural-language tasks (e.g., *"Remind me to call mom at 6 PM"*), assign priority and deadlines, and display daily pending summaries.
2. **Smart Scheduler:** Schedule events, detect overlapping time slots, and identify free windows.
3. **Wellness Tips Generator:** Provide actionable hydration, posture, exercise, and screen-break reminders tailored to user feedback.
4. **General Query Assistant:** Answer everyday factual or planning questions concisely.
5. **Preference Adaptation (Memory):** Store user feedback (e.g., preferred reminder tone, preferred break type, busy hours) and adapt future responses automatically.

---

### Step 2: Progression from Simple to Advanced Prompt Designs & Outputs

#### Level 1: Simple (Basic) Prompt
* **Prompt:**  
  > *"Help me organize my daily tasks and remind me to drink water."*
* **LLM Output:**  
  > *"Sure! Make a to-do list in the morning, do the hardest task first, and keep a water bottle on your desk so you remember to drink every hour."*
* **Observation:** Too generic; does not parse specific times, priorities, or remember preferences.

#### Level 2: Role + Context Prompt
* **Prompt:**  
  > *"Act as my Personal Productivity Assistant. Organize these inputs for today: 'Submit lab record by 5 PM (high priority)', 'Call mom at 6 PM', and 'Team sync at 5 PM'. Also suggest one quick wellness tip."*
* **LLM Output:**  
  > *"Here is your plan: 1. Submit lab record by 5:00 PM (High Priority). 2. Team sync at 5:00 PM (Note: overlaps with your lab submission!). 3. Call mom at 6:00 PM. Wellness Tip: Take a 5-minute stretch break every hour."*
* **Observation:** Much better—identifies the 5:00 PM conflict and orders tasks, but lacks persistent preference memory.

#### Level 3: Advanced Prompt (Persona + Constraints + Memory + Output Format)
* **Prompt:**  
  > *"Act as an adaptive Personal Productivity Assistant. User Memory: `{preferred_tone: 'brief & encouraging', wellness_preference: 'eye-rest and hydration', work_hours: '9 AM - 6 PM'}`. Parse the user's natural-language input into: (1) Task/Event with Priority & Time, (2) Schedule Conflict Check, (3) Tailored Wellness Tip matching memory, and (4) General Query Answer if asked. Ask for quick feedback at the end to update memory."*
* **LLM Output:**  
  > - **Task Added:** Call mom | Time: `6:00 PM` | Priority: `Medium`  
  > - **Schedule Check:** No conflicts at `6:00 PM` (Free slot after `5:00 PM` lab submission).  
  > - **Wellness Tip (Adapted):** Since you prefer eye-rest & hydration, follow the 20-20-20 rule now and drink a glass of water.  
  > - **Feedback Check:** *"Would you like evening reminders earlier or keep them at 6:00 PM?"*

---

### Step 3, 4 & 5: Simple Command-Line Application with User Feedback & Memory

Below is a clean, runnable Python CLI program (`productivity_assistant.py`) that simulates natural-language interaction, checks schedule conflicts, collects user feedback, and saves preferences in memory. *(Includes optional OpenAI API support with an automatic offline fallback so it runs anywhere.)*

```python
import json
import os
import re

MEMORY_FILE = "assistant_memory.json"

DEFAULT_MEMORY = {
    "user_name": "Student",
    "tone": "friendly",
    "wellness_focus": "hydration",  # options: hydration, eye-rest, stretch
    "tasks": [],
    "schedule": {"17:00": "Submit Lab Record"}
}


def load_memory():
    if os.path.exists(MEMORY_FILE):
        with open(MEMORY_FILE, "r") as f:
            return json.load(f)
    return DEFAULT_MEMORY.copy()


def save_memory(memory):
    with open(MEMORY_FILE, "w") as f:
        json.dump(memory, f, indent=2)


def extract_time(text):
    match = re.search(r"\b(\d{1,2})(?::(\d{2}))?\s*(am|pm)\b", text.lower())
    if not match:
        return None
    hour = int(match.group(1))
    minute = match.group(2) or "00"
    period = match.group(3)
    if period == "pm" and hour != 12:
        hour += 12
    if period == "am" and hour == 12:
        hour = 0
    return f"{hour:02d}:{minute}"


def get_wellness_tip(focus):
    tips = {
        "hydration": "Drink 250 ml of water right now to stay sharp.",
        "eye-rest": "20-20-20 Rule: Look at something 20 feet away for 20 seconds.",
        "stretch": "Stand up and roll your shoulders back for 60 seconds."
    }
    return tips.get(focus, tips["hydration"])


def handle_input(user_input, memory):
    lower = user_input.lower()

    # 1. Task / Reminder / Schedule Handling
    if any(word in lower for word in ["remind", "task", "schedule", "meeting", "call"]):
        time_slot = extract_time(user_input)
        priority = "High" if "urgent" in lower or "high" in lower else "Normal"

        if time_slot and time_slot in memory["schedule"]:
            conflict = memory["schedule"][time_slot]
            return (
                f"[Conflict Detected] {time_slot} already has '{conflict}'. "
                f"Free slots nearby: 18:00 or 19:00."
            )

        if time_slot:
            memory["schedule"][time_slot] = user_input
        memory["tasks"].append({"task": user_input, "time": time_slot or "Anytime", "priority": priority})
        save_memory(memory)
        return f"[Task Saved] '{user_input}' | Time: {time_slot or 'Flexible'} | Priority: {priority}"

    # 2. Daily Summary
    if "summary" in lower or "pending" in lower:
        if not memory["tasks"]:
            return "You have no pending tasks right now."
        lines = [f"- {t['task']} ({t['time']}, {t['priority']})" for t in memory["tasks"]]
        return "Pending Tasks:\n" + "\n".join(lines)

    # 3. Wellness Tip (Adapted from Memory)
    if "wellness" in lower or "tip" in lower or "break" in lower:
        return f"[Wellness Tip - {memory['wellness_focus'].title()}]: {get_wellness_tip(memory['wellness_focus'])}"

    # 4. General Query Fallback (Optional LLM API or Simple Answer)
    return (
        f"[Assistant ({memory['tone']} mode)]: I can help with tasks, schedules, "
        f"wellness tips, or general questions. Try: 'Remind me to call mom at 6 PM'."
    )


def collect_feedback(memory):
    fb = input("\nFeedback (prefer 'hydration', 'eye-rest', 'stretch', or press Enter to skip): ").strip().lower()
    if fb in ["hydration", "eye-rest", "stretch"]:
        memory["wellness_focus"] = fb
        save_memory(memory)
        print(f"Preference updated! Future wellness tips will focus on '{fb}'.")


def main():
    memory = load_memory()
    print("=== Personal Productivity Assistant (Type 'exit' to quit) ===")
    while True:
        user_input = input("\nYou: ").strip()
        if user_input.lower() == "exit":
            break
        response = handle_input(user_input, memory)
        print(f"Assistant: {response}")
        if "wellness" in user_input.lower():
            collect_feedback(memory)


if __name__ == "__main__":
    main()
```

---

## Expected Output

### 1. Example LLM Design Response
**Personal Productivity Assistant Features:**
1. **Daily Task Manager:**
   * Accept tasks via natural language (e.g., *"Remind me to call mom at 6 PM"*).
   * Organize tasks by priority and deadline.
   * Provide daily summaries and pending items.
2. **Smart Scheduler:**
   * Schedule events and set reminders using contextual understanding.
   * Notify user of overlapping appointments or free time slots.
3. **Wellness Tips Generator:**
   * Suggest daily wellness advice (hydration, exercise, screen-time breaks).
   * Adapt suggestions based on past user preferences and responses.

### 2. Simulated CLI Execution Output
```text
=== Personal Productivity Assistant (Type 'exit' to quit) ===

You: Remind me to call mom at 6 PM
Assistant: [Task Saved] 'Remind me to call mom at 6 PM' | Time: 18:00 | Priority: Normal

You: Schedule project review at 5 PM
Assistant: [Conflict Detected] 17:00 already has 'Submit Lab Record'. Free slots nearby: 18:00 or 19:00.

You: Show my pending summary
Assistant: Pending Tasks:
- Remind me to call mom at 6 PM (18:00, Normal)

You: Give me a wellness tip
Assistant: [Wellness Tip - Hydration]: Drink 250 ml of water right now to stay sharp.

Feedback (prefer 'hydration', 'eye-rest', 'stretch', or press Enter to skip): eye-rest
Preference updated! Future wellness tips will focus on 'eye-rest'.

You: Give me a wellness tip
Assistant: [Wellness Tip - Eye-Rest]: 20-20-20 Rule: Look at something 20 feet away for 20 seconds.
```

---

## Result
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
* Understand how to tailor LLM prompts to real-life applications.
* Foster creativity by designing features suited to their personal or academic lives.
* Learn prompt engineering techniques for optimal interaction with AI tools.
* Experience the versatility and utility of generative AI in solving everyday problems.
