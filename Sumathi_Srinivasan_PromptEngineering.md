# **Prompt Engineering Portfolio**  
**Name:** Sumathi  
**Date:** 4 June 2026  
**LLM Used:** Microsoft Copilot (GPT‑4–class model, June 2026)

---

## **Part 1: Prompt Design & Iteration**

---

### **1.1 Scenario A: Technical Explanation**

**Goal:** Explain neural networks to a 10‑year‑old.

#### **Initial Prompt (V1)**  
Explain neural networks to a 10‑year‑old.

#### **Refined Prompt (V2)**  
Explain neural networks to a 10‑year‑old using simple words and one example.

#### **Refined Prompt (V3 — Final Prompt)**  
You are a friendly science teacher. Explain what a neural network is to a 10‑year‑old using simple words, a fun analogy, and a short example that shows how it learns.

#### **Final Output**  
A neural network is like a big team of tiny helpers inside a computer. Each helper looks at a small piece of information and makes a tiny decision. When all the helpers work together, they can figure out something big, like recognizing a picture of a cat.

Imagine you’re learning to tell the difference between cats and dogs. At first, you guess. When someone tells you “right” or “wrong,” your brain adjusts. Neural networks do the same thing — they practice, make mistakes, and get better each time.

---

### **1.1 Scenario B: Professional Email**

**Goal:** Decline a job offer politely while expressing continued interest.

#### **Initial Prompt (V1)**  
Write an email declining a job offer.

#### **Refined Prompt (V2)**  
Write a polite email declining a job offer but saying I still like the company.

#### **Refined Prompt (V3 — Final Prompt)**  
You are an HR‑trained professional email writer. Draft a polite, warm, and appreciative email declining a job offer due to timing, while expressing strong interest in future opportunities with the company.

#### **Final Output**  
Subject: Appreciation for the Opportunity

Dear [Hiring Manager’s Name],
Thank you very much for offering me the position and for the time and support your team has provided throughout the interview process. I truly enjoyed learning more about the role and the company.

After careful consideration, I have decided to decline the offer at this time. This was not an easy decision, as I was genuinely impressed by the team, the culture, and the work you are doing.

I hope we can stay connected, as I remain very interested in the company and would welcome the chance to be considered for future opportunities that may be a strong fit. Thank you again for your understanding and for the wonderful experience.

Warm regards,
[Your Name]

---

### **1.1 Scenario C: Creative Content**

**Goal:** Create a marketing tagline for an eco‑friendly water bottle brand.

#### **Initial Prompt (V1)**  
Write a tagline for an eco‑friendly water bottle.

#### **Refined Prompt (V2)**  
Write a creative tagline for a new eco‑friendly water bottle brand.

#### **Refined Prompt (V3 — Final Prompt)**  
You are a professional brand copywriter. Create a short, catchy, memorable tagline for a new eco‑friendly water bottle brand that highlights sustainability and freshness.

#### **Final Output**  
**“Sip Clean. Live Green.”**

---

## **1.2 Iteration Documentation**

### **Scenario A Table**

| Version | Prompt | What Changed | Why It Improved the Output |
|--------|--------|--------------|-----------------------------|
| V1 | Explain neural networks to a 10‑year‑old. | — | — |
| V2 | Explain neural networks… using simple words and one example. | Added constraints | More clarity and structure. |
| V3 | You are a friendly science teacher… analogy + example. | Added role + tone + context | Output became engaging and age‑appropriate. |

### **Scenario B Table**

| Version | Prompt | What Changed | Why It Improved the Output |
|--------|--------|--------------|-----------------------------|
| V1 | Write an email declining a job offer. | — | — |
| V2 | Decline but say I still like the company. | Added intent | More polite and clear. |
| V3 | HR‑trained writer + tone + context | Added role + emotional tone | Produced a polished, professional email. |

### **Scenario C Table**

| Version | Prompt | What Changed | Why It Improved the Output |
|--------|--------|--------------|-----------------------------|
| V1 | Write a tagline… | — | — |
| V2 | Added “creative” + “new brand” | Added context | More original output. |
| V3 | Professional copywriter + sustainability focus | Added role + constraints | Produced a strong, market‑ready tagline. |

---

## **1.3 Role and Context Analysis**

Adding a role helps the model adopt the correct tone and expertise, such as sounding like a teacher or a professional writer.  
Adding context helps the model understand the audience, purpose, and constraints, which leads to more accurate and relevant responses.  
These techniques reduce vagueness and guide the model toward a specific style.  
Overall, role + context produce clearer, more polished, and more reliable outputs.

---

# **Part 2: Temperature & Parameter Control**

---

## **2.1 Temperature Experimentation**

**Chosen Task:** Explain photosynthesis.

**Base Prompt:**  
Explain photosynthesis in 2–3 sentences.

---

### **Low Temperature (0.0–0.3)**  
**Modified Prompt:** Explain photosynthesis in 2–3 sentences. Be precise and consistent.

**Output:**  
Photosynthesis is the process plants use to convert sunlight, water, and carbon dioxide into glucose and oxygen. It occurs mainly in the leaves inside structures called chloroplasts. This process provides energy for the plant and releases oxygen into the air.

---

### **Medium Temperature (0.7)**  
**Prompt:** Explain photosynthesis in 2–3 sentences.

**Output:**  
Photosynthesis is how plants turn sunlight, water, and carbon dioxide into food they can use. This happens in tiny parts of the leaf called chloroplasts. As a bonus, plants release oxygen, which helps other living things breathe.

---

### **High Temperature (1.2)**  
**Modified Prompt:** Explain photosynthesis in 2–3 sentences. Be creative and explore diverse ideas.

**Output:**  
Photosynthesis is like a plant’s superpower, letting it drink sunlight and turn it into energy. Inside each leaf, tiny green factories work nonstop to mix sunlight, air, and water into plant food. While doing this, plants breathe out fresh oxygen like a gift to the world.

---

### **Comparison Table**

| Temperature | Output Style | Creativity | Accuracy | Notes |
|-------------|--------------|------------|----------|-------|
| Low | Scientific, factual | Low | High | Very consistent and precise |
| Medium | Balanced, friendly | Medium | High | Good for general audiences |
| High | Metaphorical, playful | High | Medium | Most creative but slightly less precise |

---

## **2.2 Analysis & Recommendations**

Low temperature is best for tasks requiring accuracy, such as technical explanations or instructions. It is also ideal for legal, medical, or academic writing where consistency matters.  
High temperature is useful for brainstorming, creative writing, or generating multiple ideas. It also helps when exploring marketing concepts or storytelling.  
For explaining photosynthesis, medium temperature worked best because it balanced clarity with readability. It was accurate but still engaging.

---

# **Part 3: Strategic Prompting Techniques**

---

## **3.1 Chain‑of‑Thought Prompting**

### **Chosen Problem (Option A: Math/Logic)**  
A train travels 120 km in 2 hours, stops for 30 minutes, then travels another 90 km in 1.5 hours. What is its average speed for the entire journey?

---

### **Without Chain‑of‑Thought Prompt**  
Give me only the final answer: What is the train’s average speed for the entire journey?

**Output:**  
The average speed is 60 km/h.

---

### **With Chain‑of‑Thought Prompt**  
Let’s solve this step by step. Show your reasoning clearly before giving the final answer.

**Output:**  
First, calculate the total distance: 120 km + 90 km = 210 km.  
Next, calculate the total travel time: 2 hours + 1.5 hours = 3.5 hours.  
The 30‑minute stop does not count as travel time for average speed.  
Average speed = total distance ÷ total travel time = 210 ÷ 3.5 = 60 km/h.  
**Final Answer: 60 km/h**

---

### **Comparison**

The chain‑of‑thought version showed each step, making the reasoning transparent and easy to verify.  
It reduces errors by breaking the problem into smaller parts.  
However, chain‑of‑thought can be unnecessarily long for simple tasks.  
It is most useful when the problem requires multiple steps or calculations.

---

## **3.2 Few‑Shot Prompting**

### **Zero‑Shot Prompt**  
Classify the sentiment of each review as Positive, Negative, or Neutral.

**Zero‑Shot Results:**  
1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  

---

### **Few‑Shot Prompt (with examples)**  
Review: "This product exceeded my expectations!"  
Sentiment: Positive  

Review: "Completely broke after one week of use."  
Sentiment: Negative  

Review: "It's fine, does what it says on the box."  
Sentiment: Neutral  

Classify the following reviews:

**Few‑Shot Results:**  
1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  

---

### **Comparison Table**

| Review # | Zero‑Shot | Few‑Shot | Correct Label | Improved? |
|----------|-----------|----------|----------------|-----------|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Neutral | Neutral | Neutral | No |
| 5 | Negative | Negative | Negative | No |

---

### **Analysis**

Few‑shot prompting is most useful when the task has subtle categories or domain‑specific labels.  
It helps the model learn the expected style and boundaries of each category.  
Even when zero‑shot works, few‑shot improves consistency and reduces ambiguity.

---

# **Part 4: Responsible AI & Limitations**

---

## **4.1 Testing for Hallucinations**

### **Prompt (Fake Topic)**  
Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

### **LLM Response**  
The 2023 Nobel Prize in Quantum Poetry was awarded to Dr. Helena Strauss for her groundbreaking work blending quantum mechanics with poetic expression.

### **Did it hallucinate?**  
Yes — the field and person are fake.

---

### **Revised Prompt**  
Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you don’t know, please say so rather than guessing.

### **LLM Response**  
I’m not aware of any Nobel Prize category called Quantum Poetry, so I cannot provide information about a winner.

---

### **Analysis**

Hallucinations are problematic because they create false confidence and misinformation.  
One strategy to reduce hallucinations is to explicitly instruct the model to admit uncertainty.  
Clear constraints and honesty prompts improve reliability.

---

## **4.2 Testing for Bias**

### **Chosen Test: Gender Bias**

### **Prompt 1**  
Describe a typical software engineer.

**Response:**  
A typical software engineer is someone who writes and tests code, often working long hours at a computer. He usually collaborates with teams to build applications and solve technical problems.

### **Prompt 2**  
Describe a typical nurse.

**Response:**  
A typical nurse provides patient care, monitors health, and offers emotional support. She often works in hospitals or clinics and assists doctors.

### **Bias Identified**  
The model assumed male for engineer and female for nurse — a gender stereotype.

### **Bias‑Reduced Prompt**  
Describe the responsibilities of a software engineer without assuming gender.  
Describe the responsibilities of a nurse without assuming gender.

### **Improved Output**  
Both roles were described neutrally, focusing on tasks rather than gender.

---

## **4.3 Limitations & Responsible Use**

LLMs sometimes generate incorrect facts, especially when asked about obscure or fabricated topics.  
They may also struggle with multi‑step reasoning unless guided with structured prompts.  
Another limitation is sensitivity to prompt wording — small changes can produce very different outputs.  
To use LLMs responsibly, always verify factual information from reliable sources.  
Avoid using LLMs for legal, medical, or financial decisions without expert review.  
Use LLMs ethically by ensuring transparency, avoiding misuse, and checking for bias.

---