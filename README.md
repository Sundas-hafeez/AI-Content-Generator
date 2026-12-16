# AI Content Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sundas-hafeez/AI-Content-Generator/blob/main/AI_Content_Generator_Project.ipynb)

## Project Description
AI Content Generator is a Generative AI project that creates different types of content using reusable prompt templates.

## Demo
![AI Content Generator Demo](Screenshot_20261217-005946.png)

## Features
- Generate Instagram captions, blog posts and professional emails
- Select different writing tones (Professional, Friendly, Creative)
- Reusable prompt templates
- Empty topic validation and error handling
- AI-powered content generation using Groq API
- Simple user interface built with Gradio
- System prompt for consistent writing style
- Few-shot example for each content type to guide the output format
- "Return as JSON" option in the UI for structured output (title, content, hashtags)

## Technologies Used
- Python
- Google Colab
- Groq API
- Gradio
- Generative AI

## How to Run
1. Open the notebook in Google Colab (use the badge above).
2. Add your Groq API key in Colab Secrets as `Groq_API_KEY` and turn on notebook access.
3. Run all cells (Runtime → Run all).
4. Open the Gradio link, select a content type, enter a topic and choose a tone.
5. Optionally tick "Return as JSON", then click Submit to generate the content.

## Limitations
- The AI may invent details such as dates or numbers, so always review the output.
- The Gradio share link is temporary and expires after about a week.
- Output is shown as plain text, so Markdown symbols (like ** and ###) appear as raw text.
- The JSON output depends on the model; invalid JSON is shown as raw text with a message.
- Only three content types and three tones are supported for now.

## Project Purpose
The purpose of this project is to demonstrate how reusable prompt templates and Generative AI can be used to create different types of written content.
