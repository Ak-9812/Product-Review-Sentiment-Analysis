# 🛍️ Product Review Sentiment Analysis

**Type:** Certification Project — Gen AI for Business (Microsoft Azure OpenAI Program)

---

## 📌 Overview

Designed an AI-powered sentiment analysis system for a multinational phone, laptop, and hardware manufacturer using **Azure OpenAI Studio**. The system analyzes unstructured customer feedback and extracts structured business insights including sentiment classification, action items, and competitor comparisons.

---

## 🎯 Objective

To build a prompt-engineered AI assistant capable of:
- Classifying customer reviews as **Positive**, **Negative**, or **Neutral**
- Extracting **actionable insights** for product and service improvement
- Identifying **competitor mentions** and benchmarking feedback
- Generating structured, consistent output from unstructured review data

---

## 🧠 Approach

- Designed a detailed **system prompt** defining the AI assistant's role as a Product Review Sentiment Analysis Assistant
- Applied **few-shot prompting** by providing structured example inputs and expected outputs to guide the model
- Engineered prompts to extract:
  - Date of review
  - Product/service name
  - Star rating
  - Summary of feedback
  - List of action items
  - Competitor comparisons
  - Overall sentiment

---

## 📊 Sample Output Structure

```json
{
  "date_of_review": "2024-03-16",
  "product/service": "AeroMax Ultra 2024 Laptop",
  "rating": "2/5",
  "summary": "Battery drains within 3 hours. Keyboard feels unresponsive.",
  "list_of_action_items": [
    "Improve battery efficiency to 8-10 hours",
    "Redesign keyboard for better responsiveness"
  ],
  "competitors": {
    "EliteBook X1": "Better battery life and smoother keyboard"
  },
  "overall_sentiment": "Negative"
}
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Azure OpenAI Studio | AI model deployment and prompt testing |
| Prompt Engineering | System prompt and few-shot example design |
| NLP | Natural language understanding and classification |

---

## 💡 Key Learnings

- How to structure system prompts for consistent AI output
- The power of few-shot examples in guiding model behavior
- How to extract structured data from unstructured text using GenAI
- Business application of sentiment analysis for product improvement

---

## 🏅 Certification

**Gen AI for Business with Microsoft Azure OpenAI**
Completed via Great Learning

---

## 📁 Skills

`Azure OpenAI Studio` `Prompt Engineering` `Few-Shot Learning` `NLP` `Sentiment Analysis` `Generative AI`
