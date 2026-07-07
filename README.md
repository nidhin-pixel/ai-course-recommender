🔗 **Live Demo:** https://huggingface.co/spaces/nidna/techburstor-ai-course-recommender
# TechBurstor AI Course Recommender 🎓🤖

A beginner Generative AI project that recommends tech courses to students based on their interests, using a locally-run Hugging Face language model (Flan-T5) and a simple Gradio web interface.

## What it does
- Takes a student's stated interest (e.g. "I like building websites")
- Uses an AI model to generate personalized career advice
- Matches the interest to a relevant course using keyword scoring
- Uses AI to generate a fun course description
- Displays everything in a simple web app

## Tech Stack
- Python
- Hugging Face Transformers (`google/flan-t5-base` model)
- Gradio (for the web interface)
- PyTorch (backend for running the model)

## How to Run
1. Clone this repository
2. Install dependencies:
3. Run the notebook cells in order (top to bottom) in Jupyter Notebook
4. The Gradio app will launch a local link in your browser

## What I Learned
- Working with pretrained Hugging Face models
- Prompt engineering basics
- Debugging Python (variable naming, function scope, kernel/cell execution order)
- Building a simple UI with Gradio
- Understanding AI hallucination and generation parameters (temperature, repetition penalty)

## Author
[Nidhi Nagar] — BCA student (IGNOU), learning AI & software development