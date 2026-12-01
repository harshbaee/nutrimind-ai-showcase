# NutriMind: nutrition on a budget

**Personal project, 2026.** A full-stack nutrition and food-budget app with machine-learning models I trained myself. It finds cheaper foods that do the same job, plans a day of real meals inside a budget, and answers questions about the user's own food.

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?logo=greensock&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**[Live preview](https://harshbaee.github.io/nutrimind-ai-showcase/)** · The source code is private; this repository shows the project.

![The NutriMind preview page](screenshots/landing.png)

## At a glance

| | |
|---|---|
| **Project** | NutriMind, a web app for eating enough protein on a food budget |
| **Context** | Personal project, built on my own |
| **Timeline** | May to December 2026 |
| **What I did** | Product and design, frontend, backend, data, optimisation, machine learning, security |
| **Scale** | A React app with 4 screens, a FastAPI backend with 9 API groups, 3 trained models, 58 automated tests |

## The problem

Calorie trackers count what you eat; budgeting apps count what you spend. Nobody tells you that a cheaper food does the same job, or plans meals around both your protein goal and your budget.

## The solution

- **A pantry with real prices.** Products and nutrition come from Open Food Facts. Each price is the median of what shoppers recorded on Open Prices over the past year.
- **Plan my day.** Enter calories, protein, a budget and meals per day. NutriMind picks real dishes from your pantry, like lentil dal with rice, pasta with tuna and tomatoes or eggs on toast, in normal portions, and writes the shopping list. Choose the cheapest day, or one that spends about two thirds of the budget on better food.
- **Swaps that save.** Cheaper foods of the same kind, compared on the price of 100 g and the protein in it.
- **Log a meal** from a photo or by searching for a food.
- **Ask the coach** about your day, meals, spending and pantry. It cites its sources and says "I don't know from your data" rather than make up a number.
- **Progress:** weekly analytics, a spending forecast, streaks and challenges.

## Screenshots

| Plan a day inside your budget | Ask the coach |
|---|---|
| ![A planned day of four meals and its shopping list](screenshots/plan.png) | ![The coach ranking the pantry by protein](screenshots/coach.png) |

| Today | Pantry | On a phone |
|---|---|---|
| ![Today's protein and budget](screenshots/today.png) | ![The pantry ranked by protein per euro](screenshots/pantry.png) | ![Today on a phone](screenshots/phone-today.png) |

## What I built

- **Frontend:** React 19 and TanStack Start, with two designs side by side. The newer one has GSAP animations and a phone layout with a tab bar.
- **Backend:** FastAPI, SQLAlchemy and PostgreSQL. It covers accounts, per-user pantries, meal logging, barcode lookup, recommendations, analytics and the coach.
- **Meal planning as an optimisation problem:** OR-Tools CP-SAT chooses dishes and portion sizes. It must stay inside the budget and hit the calorie and protein targets, with no protein food twice in a day. A day is planned in about a second.
- **Real-world data:** nutrition from Open Food Facts and USDA FoodData Central, and prices as medians of a year of Open Prices records.
- **Machine learning:** three models, trained on a laptop GPU (GTX 1650) and run on a CPU-only laptop with ONNX Runtime and llama.cpp. Results are below.
- **Security:**
  - scrypt password hashing, and an account lock after five wrong passwords;
  - hashed login tokens that expire;
  - a check on every request that users only reach their own data;
  - a limited database login, and an API that only answers our own site.
- **Testing:** 58 automated API tests, run against a throwaway database.

## Results

Every model number below comes from data the model never trained on, next to a baseline.

| Model | Job | Result | Baseline |
|---|---|---|---|
| Food photo classifier: EfficientNet-B0, then fine-tuned DINOv2 when unsure | Photo to dish (Food-101, 101 dishes) | **94.0% top-1** on the 25,250-photo test split, 77 ms per photo on a laptop CPU | 74.2%: a linear layer on frozen ImageNet features |
| Food search retriever: fine-tuned bge-small | Text to food (USDA FoodData Central) | **35.2% recall@10** on real alternate food names | BM25 19.7%, the untuned model 27.9% |
| Coach: Qwen2.5-0.5B with a LoRA | Answers from the user's own figures, with citations | **95.6% fully right** on 500 test questions; refuses 97.4% of unanswerable ones | The untuned model: 19.6% |

The coach's questions are synthetic (built from templates over real food data, with made-up users), and it was scored on a held-out split of them. The photo and search results are on real data.

## How it fits together

```mermaid
flowchart TD
    A["Web app<br/>Today, Plan, Pantry, Progress"] --> B["API server<br/>checks the login and that the data is yours"]
    B --> C[Meal planner]
    B --> D[Swaps and tips]
    B --> E[Coach]
    B --> F[Photo and food search]
    C --> G[(PostgreSQL)]
    D --> G
    E --> G
    E --> H[Trained models]
    F --> H
    F --> I["Open Food Facts and Open Prices"]
```

## Challenges and what I learned

- **Real prices change the answer.** With made-up prices, a €50 budget and a €500 budget gave the same plan. Real Open Prices medians made the swaps and plans believable.
- **"Optimal" isn't "edible."** The first planner reached its targets with 800 g of tomatoes for lunch. Modelling meals as real dishes with normal portions fixed it, and the constraints turned out to matter more than the solver.
- **Small models need guard rails.** A 0.5-billion-parameter model quotes numbers well but compares them badly, so comparisons and rankings are settled in code, and the model learned to refuse rather than guess.
- **Measure on held-out data.** Each model was compared with a simple baseline on data it never saw. That showed where the real gains were: photos 94.0% against 74.2%.
- **Security is a list of small checks.** It took logins, ownership checks on every request, a limited database account and a locked-down database server.

## Timeline

| When | Milestone |
|---|---|
| May 2026 | Project set up |
| October 2026 | Backend: nutrition, recommendations, meal-plan optimisation, behaviour analytics, forecasting, gamification, coach |
| November 2026 | Accounts, per-user pantries, barcode scanning, Open Prices, the four-screen app; three models trained and running in the app |
| December 2026 | New design, real-price demo pantry, dish-based planner, security hardening, this showcase |

## About this repository

`docs/` is the preview page, built with Vite and served by GitHub Pages. The food photos are from Wikimedia Commons and Unsplash; each one is credited at the foot of the page.

Made by [@harshbaee](https://github.com/harshbaee).
