# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

**Date:** 07-12-2026  
**Register no.:** 212224060080 

---

## Aim
To design and build a prompt-based personal application (**Smart Meal & Kitchen Assistant**) using ChatGPT that helps a user decide what to cook based on available ingredients, time limits, and taste preferences, while showing how prompts improve from basic requests to adaptive, memory-based conversations.

---

## AI Tools Required
- **Primary Tool:** ChatGPT (Large Language Model)
- **Supporting Tool:** Google Gemini (for comparing clarity and recipe accuracy)

---

## Explanation
Instead of spending time scrolling through long recipe websites, a Large Language Model can act as a personal kitchen assistant using plain everyday language. 

In this experiment, we design a **Smart Meal & Kitchen Assistant** around this core prompt:

> *"Act as a friendly personal meal assistant. Help me decide what to cook using the ingredients I already have, fit my cooking time limit, suggest simple substitutes if something is missing, and remember my taste preferences over time."*

---

## Working Flow

```text
User Input (Available Ingredients + Time Limit)
                      │
                      ▼
       Recipe & Substitute Matching
                      │
                      ▼
     Simple Step-by-Step Instructions
                      │
                      ▼
    User Feedback ("Too spicy / Liked it")
                      │
                      ▼
      Memory Update (Save Preferences)
                      │
                      ▼
    Better Meal Suggestions Next Time
```

---

## Procedure

1. **Define Core Requirements:** List what the assistant must do—suggest meals from leftover ingredients, respect time limits, offer missing-ingredient swaps, and remember food preferences.
2. **Design Progressive Prompts:** Start with a simple one-line prompt and gradually add role, constraints, and memory rules.
3. **Simulate Natural Interaction:** Test realistic everyday inputs like *"I only have 15 minutes and 3 ingredients."*
4. **Collect User Feedback:** Tell the assistant what worked or didn't work (for example, *"Make it less spicy"*).
5. **Integrate Basic Memory:** Keep a small preference block in the prompt so future replies automatically adapt to the user's tastes.

---

## Prompt Progression (Simple to Advanced)

### Level 1: Basic Prompt (Simple Idea)
**Prompt:**
```text
I have bread, eggs, onion, and tomato. What can I cook?
```

**Output:**
```text
You can make a Masala Egg Toast, an Omelette Sandwich, or Tomato Egg Scramble.
```
* **Observation:** Helpful, but it doesn't give cooking steps, time estimates, or check what spices/tools the user has.

---

### Level 2: Role + Time-Constraint Prompt
**Prompt:**
```text
Act as my personal kitchen assistant. I have bread, eggs, onion, and tomato, and only 15 minutes before class. Suggest one quick meal with simple step-by-step instructions.
```

**Output:**
```text
Meal Idea: 10-Minute Masala Egg Toast

Ingredients Needed: 2 eggs, 2 bread slices, 1 small chopped onion, 1 small tomato, salt, and oil/butter.

Steps:
1. Beat the eggs in a bowl with chopped onion, tomato, and a pinch of salt.
2. Heat a pan with a little oil or butter on medium flame.
3. Pour the egg mix onto the pan and place the bread slices on top before it sets.
4. Flip once the bottom is cooked, toast the bread side for 1 minute, and serve hot.
```
* **Observation:** Much clearer and practical for a busy morning.

---

### Level 3: Smart Substitute & Grocery Helper Prompt
**Prompt:**
```text
Act as my personal meal assistant. I want to make pasta, and I have pasta, garlic, and cheese, but no heavy cream or pasta sauce. Give me a quick fix using normal home ingredients and a 2-item grocery list for next time.
```

**Output:**
```text
Quick Fix (Garlic Butter Cheese Pasta):
Use 2 tablespoons of butter (or olive oil) and 1/4 cup of the starchy water from boiling the pasta. Toss it with garlic and cheese—the starch and cheese melt together into a creamy sauce without needing cream.

Mini Grocery List for Next Time:
1. Canned crushed tomatoes or pasta sauce
2. Mixed Italian herbs
```
* **Observation:** Solves a real problem creatively without forcing the user to go shopping right away.

---

### Level 4: Adaptive Memory & Feedback Prompt
**Prompt:**
```text
You are my adaptive Personal Meal Assistant.
User Memory:
- Diet: Vegetarian on Tuesdays and Fridays
- Spice Level: Mild (dislikes heavy chili)
- Cooking Time: Under 20 minutes
- Past Feedback: "Loved the garlic pasta, but yesterday's curry was too oily."

Today is Tuesday, and I have potatoes, peas, and rice. Suggest a quick dinner and ask for feedback at the end.
```

**Output:**
```text
=== PERSONALIZED TUESDAY DINNER ===
Since today is Tuesday (Vegetarian) and you prefer mild, low-oil meals under 20 minutes:

Dish: Light Jeera Aloo & Peas Pulao (One-Pot Meal — 18 mins)
- Uses just 1 teaspoon of oil (keeping it light based on your feedback).
- Mildly seasoned with cumin seeds and a pinch of turmeric—no red chili powder.
- Cook diced potatoes, peas, and soaked rice together in a pressure cooker for 2 whistles.

Quick Check: How did the spice and oil level feel tonight? Let me know so I can adjust your next recipe!
```
* **Observation:** The assistant automatically remembered the Tuesday vegetarian rule, avoided heavy oil and chili based on past feedback, and stayed under the 20-minute limit.

---

## Expected Output (Application Features Summary)

**Personal Meal Assistant Features:**
1. **Ingredient-Based Meal Finder:**
   - Accepts everyday natural-language inputs (e.g., *"I have eggs, bread, and 15 minutes"*).
   - Gives clear, beginner-friendly cooking steps.
2. **Smart Substitute Helper:**
   - Suggests easy kitchen swaps when a key ingredient is missing.
   - Builds short grocery reminders for the next trip.
3. **Preference & Feedback Memory:**
   - Remembers dietary days, spice tolerance, and time limits.
   - Adjusts future recipes automatically based on user feedback.

---

## Evaluation

| Evaluation Criteria | Observation | Rating |
| :--- | :--- | :---: |
| **Ease of Understanding** | Simple, jargon-free steps anyone can follow in the kitchen. | High |
| **Practicality** | Uses real leftover ingredients and respects short time limits. | High |
| **Adaptability (Memory)** | Correctly applied dietary rules and past feedback ("less oil", "mild spice"). | High |
| **Creativity** | Suggested smart substitutes (pasta water + cheese) instead of extra shopping. | High |

---

## Result
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
* Understand how to tailor LLM prompts to real-life applications.
* Foster creativity by designing features suited to their personal or academic lives.
* Learn prompt engineering techniques for optimal interaction with AI tools.
* Experience the versatility and utility of generative AI in solving everyday problems.

---

## Conclusion
This experiment showed how an everyday problem—deciding what to cook with limited time and ingredients—can be solved cleanly using prompt engineering. By moving from a simple question to a structured prompt with time limits, substitutes, and user memory, a standard LLM becomes a helpful, personalized assistant that adapts to real-life habits.
