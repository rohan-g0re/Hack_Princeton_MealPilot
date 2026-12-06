# MealPilot

<p align="center">
  <img src="docs/img/cover.jpg" alt="MealPilot cover" width="560">
</p>

A grocery price co-pilot: enter a recipe, get its ingredients, and compare the cost across delivery platforms such as Instacart, Uber Eats and Amazon Groceries.

[Demo video on YouTube](https://www.youtube.com/watch?v=Ezjk6Yx-GTk)

## How it works

1. Search for a recipe by name.
2. Gemini extracts the ingredients with quantities and units.
3. Automation agents search each platform and total the prices.
4. Pick the best deal; past orders and receipts are kept in your history.

## Architecture

<p align="center">
  <img src="assets/system_architecture.png" alt="MealPilot system architecture" width="800">
</p>

Next.js frontend, FastAPI backend, Nova Act browser agents for the platforms, Gemini for recipe parsing, Knot API for order formatting, Supabase for users and orders.
