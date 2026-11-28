# AI Calorie Coach (AI Nutrition Coach)

A web application built with Python, HTML, and CSS that analyzes uploaded food images and answers nutrition questions—such as portion calorie estimates, macronutrients, vitamins/minerals, and general health evaluation—using a multimodal AI model (`Llama 4 Maverick 17B 128E Instruct FP8` via watsonx.ai).

## Features

- **Food Image & Question Analysis:** Upload a food photo and ask a question (such as *"How many calories are in this food?"*) to get a structured breakdown.
- **Portion & Calorie Estimation:** Estimates calories per food item along with total calories for the meal.
- **Nutritional Breakdown:** Summarizes protein, carbohydrates, fats, key vitamins, and minerals.
- **Health Evaluation & Disclaimer:** Highlights nutritional trade-offs and includes a standard disclaimer that estimates are approximate and not medical or dietetic advice.

## Project Structure

```text
cal_coach_app/
├── app.py          # Backend application and model prompt logic
├── templates/      # HTML templates (e.g., index.html)
└── static/         # Frontend assets and stylesheets (e.g., style.css)
