# vibe-coding-notes

## Vibe Coding Notes – Monday & Wednesday
*(Detailed version with examples)*

---

### Monday – Foundations

#### 1. What is Vibe Coding?
Vibe coding is a way of building software by talking to an AI in normal language instead of writing code yourself.

You describe what you want, the AI generates the code, you try the result, and then you tell the AI what to change — based on how it *feels* and works.

**Example of the difference:**

| Traditional way | Vibe coding way |
|-----------------|-----------------|
| You write: `function addTodo(text) { ... }` | You say: “Make a to-do list where I can add tasks and mark them as done.” |
| You carefully check every line of code | You mostly look at the running app and decide if it feels right |

**Origin:**  
Andrej Karpathy (AI researcher) coined the term in February 2025. He described it as “fully giving in to the vibes” and forgetting that the code even exists.

---

#### 2. The Core Loop (How Vibe Coding Actually Works)

This is the most important process to understand:

1. **Describe** – Tell the AI what you want
2. **Generate** – AI writes the code
3. **Run / Test** – You open the app and try it
4. **Feedback** – Tell the AI what’s wrong or what to improve
5. **Repeat**

**Detailed Example – Building a Simple Habit Tracker**

**Step 1 – Describe:**  
“Create a simple habit tracker app. I want to add habits like ‘Drink water’ or ‘Exercise’. Each habit should have a checkbox so I can mark it done for today. Show a list of all habits.”

**Step 2 – AI generates** the app (you usually see a live preview).

**Step 3 – You test it:**
- You can add habits
- But there’s no way to delete a habit
- The design looks very plain

**Step 4 – Feedback:**  
“Add a delete button next to each habit. Also make the design cleaner with better spacing and a soft blue color.”

**Step 5 – AI updates** the app. You test again and continue refining.

This back-and-forth is the heart of vibe coding.

---

#### 3. Comparison of Approaches

| Aspect | Traditional Coding | AI-Assisted Coding | Vibe Coding |
|-------------------------|-----------------------------|----------------------------------|--------------------------------------|
| Who writes the code | You | AI + You | Mostly AI |
| Do you read the code? | Yes, carefully | Yes, you review it | Usually little or none |
| Main skill needed | Programming knowledge | Programming + prompting | Clear communication & product thinking |
| Speed | Slow | Fast | Very fast |
| Best for | Complex real products | Professional development | Prototypes, personal tools, learning |

---

#### 4. Strengths & Limitations (Monday View)

**Strengths:**
- Extremely fast for getting ideas working
- Great for non-programmers
- Excellent for learning by building
- Perfect for personal tools and experiments

**Limitations:**
- You may not understand how the app actually works
- The code can become messy
- Security problems are common if no one reviews the code
- Not ideal for apps that handle real user data or money (without careful checking)

---

### Wednesday – Getting Practical

#### 1. Recommended Tools for Beginners

| Tool | Best For | Difficulty | Notes |
|---------------|------------------------------|------------|-------|
| **Lovable** | Full apps with nice design | Very easy | Browser-based, good for beginners |
| **Bolt.new** | Fast prototypes | Very easy | Quick results |
| **Replit** | Learning + full control | Easy | Good free plan, can grow with you |
| Cursor | More advanced control | Medium | Better once you understand some code |

**Beginner recommendation:** Start with **Lovable** or **Replit**.

---

#### 2. Prompting Tips with Detailed Examples

**Tip 1: Be specific about behavior**

Bad prompt:  
“Make a to-do app”

Better prompt:  
“Create a to-do list app. Users should be able to:
- Type a task and click Add
- See the task appear in a list
- Click a checkbox to mark it as completed
- Delete a task with a button”

**Tip 2: One change at a time**

Instead of saying:  
“Make it look better, add dark mode, fix the delete button, and add categories”

Say:  
“Add a delete button next to each task.”  
→ Test  
→ Then: “Make the completed tasks have a light gray background.”  
→ Test  
→ Then: “Add a simple dark mode toggle.”

**Tip 3: Describe problems clearly**

Bad: “It’s broken”  
Better: “When I click the delete button, nothing happens. I expected the task to disappear from the list.”

**Tip 4: Give context**

“This is a personal habit tracker for one user only. No login needed. Keep it simple and mobile-friendly.”

---

#### 3. Starter Project Ideas (with example prompts)

**Project 1: Simple To-Do List**

Prompt:  
“Build a clean to-do list app. I should be able to add tasks, mark them complete, and delete them. Use a modern and simple design.”

**Project 2: Habit Tracker**

Prompt:  
“Create a daily habit tracker. I want to add habits and check them off each day. Show how many habits I completed today.”

**Project 3: Personal Expense Tracker**

Prompt:  
“Make a simple expense tracker. I can add the amount, a short description, and the category (Food, Transport, Other). Show the total spent.”

**Project 4: Link-in-Bio Page**

Prompt:  
“Create a simple personal link page with my name, a short bio, and 4 buttons that link to different websites. Make it look modern and centered.”

---

#### 4. Good Habits & Warnings (Wednesday)

**Do:**
- Start with very small projects
- Test after every change
- Save working versions
- Ask the AI to explain what it changed if you’re curious

**Don’t:**
- Try to build a full complex app on day one
- Put real passwords or private data into the app
- Deploy something publicly without checking basic security
- Accept everything the AI gives without testing it

---

### Quick Study Checklist

**Monday:**
- [ ] I can explain what vibe coding is in my own words
- [ ] I understand the 5-step loop
- [ ] I know the main strengths and risks

**Wednesday:**
- [ ] I know which tool I will start with
- [ ] I can write a clear prompt
- [ ] I have chosen one small project to try
