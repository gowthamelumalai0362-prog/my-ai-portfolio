
# 🧠 Prompt Engineering and AI Model Comparison

## 📌 Project Overview

This project demonstrates the importance of prompt engineering
by comparing weak and improved prompts across four popular
Generative AI tools.

The experiment focuses on improving response relevance,
accuracy, tone, and output formatting.

## 🤖 AI Tools Used

- ChatGPT
- Google Gemini
- Claude
- Microsoft Copilot

## 🎯 Objectives

- Understand the fundamentals of prompt engineering.
- Compare weak and structured prompts.
- Evaluate responses from different AI models.
- Improve response quality using specific instructions.
- Understand the importance of role, context, and constraints.

## 📂 Project Files

| File | Description |
|------|-------------|
| [prompt-template.md](prompt-template.md) | Prompt engineering templates |
| [score-sheet.md](score-sheet.md) | AI response evaluation |
| Screenshots | Experimental results and comparisons |

## 📝 Experiment 01: Explain the Stock Market

### Weak Prompt (Before)

> explain about stock market

### Improved Prompt (After)

**ROLE:** You are a finance lecturer teaching first-year students.

**TASK:** Explain how the stock market works.

**CONTEXT:** Students are 18–19 years old, have never invested,
and understand basic percentages.

**CONSTRAINTS:** Maximum 150 words. Use simple financial terms.
Do not provide investment advice or recommend specific stocks.

**FORMAT:** One short paragraph followed by four bullet points
explaining shares, exchanges, buyers, and sellers.

## 📊 Performance Evaluation

| AI Tool | Version | Relevance | Format | Tone | Accuracy | Total / 20 |
|---------|---------|-----------|--------|------|----------|------------|
| ChatGPT | Before | 3 | 2 | 4 | 5 | 14 |
| ChatGPT | After | 4 | 5 | 5 | 5 | 19 |
| Gemini | Before | 3 | 2 | 4 | 5 | 14 |
| Gemini | After | 5 | 5 | 5 | 5 | 20 |
| Claude | Before | 3 | 2 | 4 | 5 | 14 |
| Claude | After | 5 | 5 | 5 | 5 | 20 |
| Copilot | Before | 3 | 2 | 4 | 5 | 14 |
| Copilot | After | 4 | 5 | 5 | 5 | 19 |

## 📈 Overall Results

- Average score before improvement: 70%
- Average score after improvement: 97.5%
- Improvement: 27.5 percentage points
- Highest-scoring models: Gemini and Claude

## ⚙️ Prompt Engineering Workflow

```mermaid
flowchart TD
    A[Define Task] --> B[Create Weak Prompt]
    B --> C[Test Four AI Models]
    C --> D[Evaluate Responses]
    D --> E[Identify Failures]
    E --> F[Improve Prompt]
    F --> G[Retest AI Models]
    G --> H[Compare Scores]
    H --> I[Final Conclusion]
```

## 📸 Experimental Screenshots

### Screenshot 01

![Screenshot 01](Screenshot%202026-12-05%20102749.png)

### Screenshot 02

![Screenshot 02](Screenshot%202026-12-05%20102829.png)

### Screenshot 03

![Screenshot 03](Screenshot%202026-12-05%20102911.png)

### Screenshot 04

![Screenshot 04](Screenshot%202026-12-05%20103315.png)

### Screenshot 05

![Screenshot 05](Screenshot%202026-12-05%20103348.png)

### Screenshot 06

![Screenshot 06](Screenshot%202026-12-05%20103429.png)

### Screenshot 07

![Screenshot 07](Screenshot%202026-12-05%20112116.png)

### Screenshot 08

![Screenshot 08](Screenshot%202026-12-05%20112149.png)

## ❌ Failures Observed

- Responses exceeded the desired word limit.
- Unnecessary headings and explanations were generated.
- Output formatting was inconsistent.
- Responses were not sufficiently focused on the target audience.
- ChatGPT included a specific company name as an example.

## ✅ Improvements Made

- Defined a specific role for the AI.
- Provided clear audience context.
- Added a maximum word limit.
- Specified the required output format.
- Restricted investment advice and stock recommendations.

## 🎓 Learning Outcomes

- Prompt engineering fundamentals.
- AI model comparison and evaluation.
- Role-based prompting.
- Context-aware prompting.
- Structured output generation.
- AI response optimization.

## 🏁 Conclusion

Structured prompts significantly improved the quality of
AI-generated responses across all four tested platforms.

Gemini and Claude achieved the highest evaluation scores
in this experiment. The results demonstrate the importance
of clear instructions, context, constraints, and formatting
in prompt engineering.

## 👨‍💻 Developer

**Gowtham E**

AI Enthusiast | Prompt Engineering | Generative AI
