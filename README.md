# **FitGenie – AI-Powered Personal Fitness Coach 🏋️‍♂️🤖**
Your 24/7 adaptive multimodal AI fitness coach powered by a coordinated multi-agent system.

<p align="center">
  <img src="thumbnail.png" alt="FitGenie Thumbnail" width="600" />
</p>

📌 **Kaggle Notebook:**  
https://www.kaggle.com/code/fareshazem/fitgenie-ai-powered-personal-fitness-coach

📺 **YouTube Video:**  
https://youtu.be/HAs8oHnLQFc

---

# **Overview**

FitGenie is an advanced AI-driven fitness coaching system built using **Google’s Agent Development Kit (ADK)** and **Gemini models**.  
It provides personalized workouts, nutrition guidance, exercise video demos, weekly adaptation, injury-safe programming, and long-term progress tracking — all inside a single intelligent notebook.

FitGenie behaves like a real human coach: learning, adapting, correcting, and guiding the user over weeks.

---

# **The Problem**

Most people struggle with fitness because:

- Personal trainers are expensive  
- Generic fitness apps ignore injuries, experience, or equipment  
- No form guidance = high injury risk  
- Programs rarely adapt to progress or fatigue  
- Confusing online fitness information  

---

# **The Solution**

FitGenie solves these challenges using a **multi-agent AI system** that:

- Learns the user’s profile through conversational assessment  
- Generates weekly workout plans tailored to goals, experience, injuries, and equipment  
- Auto-fetches demonstration videos using YouTube API  
- Provides evidence-based nutrition plans  
- Guides users through workouts step-by-step  
- Stores long-term progress trends in a memory bank  
- Dynamically adjusts weekly training loads (progression, deloads, recovery scaling)

FitGenie becomes a 24/7 personal coach that evolves with the user.

---

# **Architecture**

FitGenie is built with **six coordinated agents**, each with defined responsibilities:

```
               ┌──────────────────────────┐
               │   FitGenie Root Agent    │
               │ (Orchestrator / Manager) │
               └─────────────┬────────────┘
                             │
     ┌───────────────────────┼────────────────────────┐
     │                       │                        │
┌──────────────┐     ┌──────────────┐        ┌─────────────────┐
│ Weekly Plan  │     │ YouTube Video│        │ Nutrition Agent │
│ Agent        │     │ Search Agent │        │ (Macros/Calories│
└──────────────┘     └──────────────┘        └─────────────────┘
     │                       │                        │
     └───────────────────────┼────────────────────────┘
                             │
          ┌──────────────────┴───────────────────┐
          │                                      │
┌──────────────────┐                     ┌───────────────────┐
│ Progress Memory  │                     │ Weekly Review     │
│ Agent            │                     │ Agent             │
└──────────────────┘                     └───────────────────┘
```

---

# **Key Features**

### ✔ Personalized Weekly Workout Generator  
Uses user profile + injury checks + evidence-based methods.

### ✔ Automatic Exercise Video Retrieval  
Uses YouTube API with fallback mapping.

### ✔ Nutrition Planning Agent  
Uses BMR formulas + OpenFoodFacts for real nutritional data.

### ✔ Weekly Adaptive Coaching  
Adjusts training difficulty based on soreness, performance, adherence, and fatigue.

### ✔ Persistent Memory System  
Stores long-term progress in a JSON file.

### ✔ Step-by-Step Workout Execution  
With rest-timers and exercise-by-exercise guidance.

---

# **Repository Contents**

```
📁 FitGenie/
│── FitGenie.ipynb      # Main Kaggle Notebook (full implementation)
│── thumbnail.png
│── README.md           # Documentation
```

---

# **Setup Instructions**

### **1. Run on Kaggle (Recommended)**  
The notebook is designed for **zero-install usage** on Kaggle.

Just open the linked notebook and run all cells.  
Make sure to add these secrets to **Kaggle > Settings > Secrets**:

- `GOOGLE_API_KEY`
- `GOOGLE_PROJECT_ID`
- `GOOGLE_OAUTH_CLIENT_ID`
- `GOOGLE_OAUTH_CLIENT_SECRET`
- `YOUTUBE_API_KEY`

### **2. Local Setup (Optional)**  
If running locally, install dependencies:

```bash
pip install google-generativeai google-adk requests google-auth google-auth-oauthlib
```

Add your environment variables:

```bash
export GOOGLE_API_KEY="YOUR_KEY"
export YOUTUBE_API_KEY="YOUR_KEY"
export GOOGLE_PROJECT_ID="YOUR_PROJECT_ID"
```

---

# **How to Use FitGenie**

### **1. Start the Root Agent**
The orchestrator begins a guided conversation to collect:
- Biometrics  
- Experience  
- Goals  
- Injuries  
- Available equipment  
- Weekly availability  

### **2. Generate Personalized Weekly Plan**
The Weekly Planner Agent creates a customized routine with:
- Sets  
- Reps  
- Rest  
- RPE  
- Form cues  
- YouTube demonstration links  

### **3. (Optional) Generate Nutrition Plan**
Based on BMR and workout structure.

### **4. Execute Workouts Step-by-Step**
The system provides exercise-by-exercise guidance with rest timers.

### **5. Weekly Review & Adaptation**
The agent:
- Reads stored memory  
- Detects fatigue, plateaus, PRs  
- Adjusts training volume + intensity  
- Replans the next week  

---

# **Future Work**

- Automatic Google Calendar workout scheduling  
- Email weekly progress reports  
- Wearable device integration  
- Mobile app  
- Voice-based workout assistant  
- Form feedback via computer vision  

---

# **License**

MIT License. Free to use, modify, and extend.

---

# **Acknowledgements**

- Google Agent Development Kit (ADK)  
- Gemini 2.5 Flash Models  
- YouTube API  
- OpenFoodFacts API  

---

# **Contact**

For questions or contributions:
**Fares Hazem**  
🌐 Kaggle: https://www.kaggle.com/fareshazem  
🔗 LinkedIn: https://www.linkedin.com/in/fares-hazem-b55902114b/