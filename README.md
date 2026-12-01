# NutriMind

**Same protein. Smaller bill.** NutriMind is a nutrition and food-budget app. It finds cheaper foods that do the same job, plans a day of real meals inside your budget, and answers questions about your own food.

**Live preview:** https://harshbaee.github.io/nutrimind-ai-showcase/

This is a showcase of a personal project. The app's source code is private; this repository holds the built preview page (`docs/`) and screenshots of the app.

![The NutriMind preview page](screenshots/landing.png)

## The app

| Plan a day inside your budget | Ask the coach |
|---|---|
| ![A planned day of four meals and its shopping list](screenshots/plan.png) | ![The coach ranking the pantry by protein](screenshots/coach.png) |

| Today | Pantry | On a phone |
|---|---|---|
| ![Today's protein and budget](screenshots/today.png) | ![The pantry ranked by protein per euro](screenshots/pantry.png) | ![Today on a phone](screenshots/phone-today.png) |

## What it does

- **A pantry with real prices.** Products and their nutrition come from Open Food Facts. Each price is the median of what shoppers recorded on Open Prices over the past year.
- **Plan my day.** Set calories, protein, a budget and the number of meals. NutriMind picks real dishes from your pantry, like lentil dal with rice, pasta with tuna and tomatoes or eggs on toast, in normal portions, and writes the shopping list. It plans either the cheapest day or a day that uses about two thirds of your budget on better food. The planner is a constraint solver (OR-Tools CP-SAT).
- **Swaps that save.** Cheaper foods of the same kind, compared on the price of 100 g and the protein in it.
- **Log a meal** from a photo or by searching for a food.
- **Ask the coach** about your day, meals, spending and pantry. It cites its sources and says "I don't know from your data" rather than make up a number.

## Models we trained ourselves

No paid AI service runs these. Every number below comes from data the model never trained on, next to a baseline.

| Model | Job | Held-out result | Baseline |
|---|---|---|---|
| Food photo classifier: EfficientNet-B0 first, fine-tuned DINOv2 when unsure | Photo to dish (Food-101, 101 dishes) | **94.0% top-1** on the 25,250-photo test split, 77 ms per photo on a laptop CPU | 74.2%: a linear layer on frozen ImageNet features |
| Food search retriever: fine-tuned bge-small | Text to food (USDA FoodData Central) | **35.2% recall@10** on real alternate food names | BM25 19.7%, the untuned model 27.9% |
| Coach: Qwen2.5-0.5B with a LoRA, run by llama.cpp on the CPU | Answers from the user's own figures, with citations | **95.6% fully right** on 500 test questions; refuses 97.4% of unanswerable ones | The untuned model: 19.6% |

The coach's questions are synthetic (built from templates over real food data, with made-up users), and the score is on a held-out split of them. The photo and search results are on real data.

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
    E --> H[Our own models]
    F --> H
    F --> I["Open Food Facts and Open Prices"]
```

**Security:**
- Passwords are hashed with scrypt; five wrong passwords lock the account for 15 minutes.
- Logins are random tokens, stored hashed, that expire after 30 days.
- Every request is checked for a login and for asking only about the user's own account, meals and foods.
- The app reaches the database through its own limited login, and only our own site may call the API from a browser.

## Built with

React 19, TanStack Start, GSAP · FastAPI, SQLAlchemy, PostgreSQL · OR-Tools · PyTorch (training), ONNX Runtime and llama.cpp (running on a CPU) · Open Food Facts, Open Prices, USDA FoodData Central, Food-101.

## About this repository

`docs/` is the preview page, built with Vite and served by GitHub Pages. The food photos are from Wikimedia Commons and Unsplash; each one is credited at the foot of the page.
