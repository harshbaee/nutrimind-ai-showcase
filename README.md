# NutriMind: nutrition on a budget

**Personal project, 2026.** A full-stack nutrition and food-budget app. It finds cheaper foods that do the same job, plans a day or a week of real meals inside a budget, and answers questions about the user's own food. Models I trained read food photos and find foods. For now, OpenAI's GPT answers questions and plans the week, from the user's own data only. GPT is temporary: our own model is in training to take over (see [GPT is temporary](#gpt-is-temporary-our-own-model-is-in-training)).

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?logo=greensock&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?logo=google&logoColor=white)
![OpenAI GPT](https://img.shields.io/badge/OpenAI_GPT-412991?logo=openai&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**[Live preview](https://harshbaee.github.io/nutrimind-ai-showcase/)** · The source code is private; this repository shows the project.

![The NutriMind preview page](screenshots/landing.png)

## At a glance

| | |
|---|---|
| **Project** | NutriMind, a web app for eating enough protein on a food budget |
| **Context** | Personal project, built on my own |
| **Timeline** | May to December 2026 |
| **What I did** | Product and design, frontend, backend, data, optimisation, machine learning, GPT features, testing, security |
| **Scale** | A React app with 4 screens, a FastAPI backend with 11 API groups, 3 trained models (a fourth in training), GPT in 3 features for now, 128 backend tests and 17 browser tests |

## The problem

Calorie trackers count what you eat; budgeting apps count what you spend. Nobody tells you that a cheaper food does the same job, or plans meals around both your protein goal and your budget.

## The solution

- **A pantry with real prices.** Products and nutrition come from Open Food Facts, by search or barcode. Each price is the median of what shoppers recorded on Open Prices over the past year.
- **Plan my day.** Enter calories, protein, a budget and meals per day. NutriMind picks real dishes from your pantry, like oats with skyr and a scoop of whey, lentil bolognese or tofu with rice and peas, in normal portions, and writes the shopping list. With only one or two meals a day, each plate is bigger, so the day still reaches its calories. Choose the cheapest day, or one that spends about two thirds of the budget on better food.
- **Plan my week.** GPT splits the week into seven day briefs, the seven days are planned at the same time, and checks in code judge the week for budget, protein and variety. Code shares the protein foods out between the days, so every day can reach its protein goal. Days that fail are redone, and whatever is still wrong is shown, not hidden. The week is saved for its seven days, and any meal can be swapped for another one from the same week.
- **Today at a glance:** the protein still to go, the money left, and the next planned meal, ready to log.
- **Swaps that save.** Cheaper foods of the same kind that your diet allows, compared on the price of 100 g and the protein in it.
- **Log a meal** from a photo, which our own model recognises, or from a food search, where our own models find the candidates and GPT re-ranks them.
- **A picture of every meal and food.** The app draws it from the name and from the foods logged in it, so nobody has to take a photo.
- **Ask the coach.** For now, GPT answers questions about your day, meals, spending and pantry by calling read-only tools over your own data, and cites them. It tells you that your question goes to OpenAI. Without GPT, our own trained coach answers, and our next coach is in training to replace GPT.
- **Progress:** the last 30 days against your goals, a spending forecast, streaks and challenges.

## Screenshots

The pictures show a made-up person, Robin, with a sample pantry; some of its prices are samples too. GPT was switched off, so the coach here is our own trained model.

| Plan a day inside your budget | Plan a week, judged by checks in code |
|---|---|
| ![A planned day of three meals with 97 g of protein for €4.01, and its shopping list](screenshots/plan.png) | ![A planned week for €30.76, with a picture and a swap button for each meal, and the judge's four checks, all passed](screenshots/week-plan.png) |

| Swaps and the coach | Pantry |
|---|---|
| ![Five swaps that would save €8.44, and our own coach answering how much was spent this week, with its source](screenshots/coach.png) | ![The pantry ranked by protein per euro, with a picture of each food and prices you can change in place](screenshots/pantry.png) |

| Today | On a phone, light and dark |
|---|---|
| ![Today: 36 g of protein to go and €4.35 left, the planned dinner ready to log, and the day's receipt](screenshots/today.png) | ![Today on a phone, in light and dark](screenshots/phone-today.png) |

## What I built

- **Frontend:** React 19 and TanStack Start. It comes in light and dark, with one button from which the new colours spread over the page, and it fits small phones, with a tab bar, up to wide desktop screens. Its animations stop when the device asks for less motion. The pictures of meals and foods are SVGs drawn in code: each food becomes its part of the plate, in its own shape and colour.
- **Backend:** FastAPI, SQLAlchemy and PostgreSQL. It covers accounts, per-user pantries, meal logging, barcode lookup, recommendations, analytics, the coach and the week planner.
- **Ready for more than one server:** several copies of the API can run at once, because everything they share is in the database or in Redis.
  - Slow work (a coach answer, a week plan, a photo) becomes a job that any copy can do.
  - Every call to another service has a time limit, and a service that keeps failing is left alone for a while.
  - A meal that is sent twice is added once.
  - The tests run two copies side by side. The app itself isn't online yet.
- **Meal planning as an optimisation problem:** OR-Tools CP-SAT chooses dishes and portion sizes. It must stay inside the budget and hit the calorie and protein targets, with no protein food twice in a day. A day is planned in about a second.
- **GPT for now, with checks in code** (temporary: see [GPT is temporary](#gpt-is-temporary-our-own-model-is-in-training)):
  - **The coach** calls seven read-only tools: today, the week, the pantry, swaps, plan a day, meal totals and food lookup. The tools read only the logged-in user's data and never write, and the coach is told to quote figures only from them.
  - **Food search:** our fine-tuned retriever and keyword search (BM25) find 20 candidates, and GPT re-ranks them within 8 seconds.
  - **The week planner is multi-agent:** a GPT planner writes seven day briefs (a budget, foods to use and foods to avoid). Seven workers plan the days at the same time with the optimiser. A judge, made of rule checks and then a GPT review, sends failing days back up to twice.
    - Code decides which protein foods each day may use, in a snake draft that keeps to the variety rules. A day short of protein gets the foods and budget the rest of the week leaves, and may have a food a third time in a different dish.
    - If GPT's split still leaves a day short of protein, the week is split again in code.
  - **One gateway:** every GPT call goes through one module, and every GPT step falls back to working without it.
- **Real-world data:** nutrition from Open Food Facts and USDA FoodData Central, and prices as medians of a year of Open Prices records.
- **Machine learning:** three models in the app, trained on a laptop GPU (GTX 1650) and run on a CPU-only laptop with ONNX Runtime and llama.cpp. A fourth, our own tool-calling coach, is in training. Results are below.
- **Security:**
  - Argon2id password hashing, and an account lock after five wrong passwords;
  - a login that no script on the page can read, that expires, and of which the database keeps only a hash;
  - a check on every request that users only reach their own data;
  - a limit on how often one account or one address can ask;
  - a limited database login, and an API that browsers reach only through our own site.
- **Testing:**
  - 128 backend tests, run on SQLite and on PostgreSQL, each time in a throwaway database;
  - 17 Playwright browser tests: the main goals (sign up, the pantry, a price change, logging a meal, planning a day and a week, asking the coach), every screen at four widths from 320 to 1,920 pixels, and answers that come late or get lost;
  - a GPT browser test agent: given a goal in plain words, it picks one action at a time, and code checks whether the goal was met;
  - GitHub Actions runs the backend tests, the type-check, the build and the browser tests on every push;
  - a day of using the app by hand as a gym-goer (see what I learned, below).

## Results

Every number below comes from data the model never trained on, next to a baseline.

### Our trained models

| Model | Job | Result | Baseline |
|---|---|---|---|
| Food photo classifier: EfficientNet-B0, then fine-tuned DINOv2 when unsure | Photo to dish (Food-101, 101 dishes) | **94.0% top-1** on the 25,250-photo test split, 77 ms per photo on a laptop CPU | 74.2%: a linear layer on frozen ImageNet features |
| Food search retriever: fine-tuned bge-small | Text to food (USDA FoodData Central) | **35.2% recall@10** on real alternate food names | BM25 19.7%, the untuned model 27.9% |
| Coach without GPT: Qwen2.5-0.5B with a LoRA | Answers from the user's own figures, with citations | **95.6% fully right** on 500 test questions; refuses 97.4% of unanswerable ones | The untuned model: 19.6% |

The coach's questions are synthetic (built from templates over real food data, with made-up users), and it was scored on a held-out split of them. The photo and search results are on real data.

### Search and answers with GPT (end-to-end RAG)

| | Our search and coach | Hybrid search, GPT re-ranking, GPT answers |
|---|---|---|
| The right food among the 4 sources | 71.8% | **80.0%** |
| Answers correct | 60.0% | **68.2%** |

These are 99 synthetic held-out questions, so the 95% intervals are wide (about ±10 points) and overlap. The sample suggests a gain but doesn't prove it. No answer stated a figure that wasn't in its sources. Our own coach still wins on "is this high in protein?" questions (86% against 52%), because the app settles those in code.

## GPT is temporary: our own model is in training

GPT is a stand-in until our own model is trained. Every GPT call goes through one module, using OpenAI's chat API with tool calls, and llama.cpp's server speaks the same API. So our own model can take over with a change of settings and no code changes, once it scores well enough on held-out data. The coach goes first. Each GPT feature has its own model settings, so the others can follow the same way, one at a time.

### How we train it to answer like GPT

Coach version 5 learns the coach's job the way GPT does it in the app: read the question, call the right tools, and answer from what they return.

- **The same tools.** The seven tools GPT uses are frozen as "tool contract version 1", so the training data and the app can't drift apart.
- **Training data from the app, not from GPT.**
  - Made-up accounts live in a throwaway database, each with a pantry of real products and prices, goals, meals and spending.
  - The app's own tools produce the tool results, and the answers are built from those results, so every figure is right by construction.
  - GPT's answers are never used for training. All of it is synthetic.
  - 6,000 conversations for training, 300 for validation and 500 for test, over 500, 25 and 41 accounts. Accounts and question wordings are kept apart between the three, so the test asks in words the model never saw, about people it never met.
- **12 kinds of question:** protein, calories or budget left today; the week's spending; the best protein per euro; the most of a nutrient; planning a day; meal totals; food lookups; swaps; off-topic questions, which it declines; and medical ones, which it refers to a professional.
- **The model:** Qwen2.5-0.5B-Instruct with a LoRA adapter, trained on a GTX 1650 laptop GPU with 4 GB.
  - Each conversation is written in the model's own chat template, with the tools in the system turn, as llama.cpp's server expects.
  - The model learns only from its own turns: its tool calls and its answers.
  - If a 1.5B model fits in 4 GB with a 4-bit LoRA, it's tried next, and whichever scores higher on validation is kept.

### How we tune it

Settings are chosen by how well the model does the job, not by its loss.

1. **Baseline:** the untuned model is scored first.
2. **Sweep:** three learning rates (1e-4, 2e-4, 3e-4) and two LoRA ranks (16, 32), one epoch each on the same 1,500 conversations.
3. **Scoring:** after each epoch, the model answers 120 validation conversations at temperature 0, in two steps: its first tool call from the question, then its answer from the real tool results. Both steps are scored with the same rules as the final test.
4. **Full run:** the best setting trains on all 6,000 conversations for 3 epochs, and the best epoch is kept.
5. **Fixed settings:** each update sees 16 conversations, with a 5% warm-up, LoRA alpha at twice the rank, and 0.05 dropout.
6. **Test:** the kept model is exported to an 8-bit GGUF file for llama.cpp. It answers the held-out test conversations at temperature 0, through the app's own coach loop and with the same checks as GPT.

### When it takes over

It replaces GPT as the coach once, on the held-out test, it gets:

- the right first tool 95% of the time;
- fully right 90% of the time;
- no number that isn't in the tool results;
- 95% of off-topic questions declined and medical ones referred;
- a median answer under 10 seconds on the app laptop's CPU.

For scale, on 152 synthetic test questions GPT is fully right 69.1% of the time. The version 4 coach, never trained to call tools, is fully right 6.6% of the time. Until our model clears the bar, the coach stays on GPT, with today's local coach as the fallback. Results will be published here when training ends.

## How it fits together

```mermaid
flowchart TD
    A["Web app<br/>Today, Plan, Pantry, Progress"] --> B["API server<br/>checks the login and that the data is yours"]
    B --> C["Day planner<br/>OR-Tools"]
    B --> W["Week planner<br/>GPT planner, 7 workers, judge"]
    B --> D[Swaps and tips]
    B --> E[Coach]
    B --> F[Photo and food search]
    W --> C
    E --> T["Read-only tools<br/>the user's own data"]
    C --> G[(PostgreSQL)]
    D --> G
    T --> G
    E -->|answers| P["OpenAI GPT<br/>for now"]
    E -.->|in training| V["Our tool-calling coach<br/>replaces GPT"]
    W -->|plans and judges| P
    F -->|re-ranks| P
    E -->|without GPT| H[Our trained models]
    F --> H
    F --> I["Open Food Facts and Open Prices"]
```

## Challenges and what I learned

- **Real prices change the answer.** With made-up prices, a €50 budget and a €500 budget gave the same plan. Real Open Prices medians made the swaps and plans believable.
- **"Optimal" isn't "edible."** The first planner reached its targets with 800 g of tomatoes for lunch. Modelling meals as real dishes with normal portions fixed it, and the constraints turned out to matter more than the solver.
- **Small models need guard rails.** A 0.5-billion-parameter model quotes numbers well but compares them badly, so comparisons and rankings are settled in code, and the model learned to refuse rather than guess.
- **GPT is a part, not the whole app.** It's good at reading a question and choosing what to look up, so it calls tools to get the figures, which come from code. Every GPT step has a time limit and a fallback, and its tools can only read the user's own data.
- **Hard limits belong in code.** On a tight budget, GPT's split of the week often left a day short of protein, and the judge's redo rounds couldn't catch up. Sharing the protein foods out in code made every day of the demo week reach 90% of its protein goal, on every run. Letting a food come back a third time in a different dish helped too. When a pantry can't reach the goal at all, the page says so.
- **Test it as a user.** I used the app for a day as a gym-goer: groceries with prices, custom dishes, a protein shake and twenty questions to the coach. That found bugs the tests missed: a vegetarian told to swap salmon for tuna, "log a meal" still suggested after four meals, and a coach that offered to log meals it can't log. Later, seven made-up profiles, from a vegan student on €25 a week to a bulker on five meals, found more. A student eating two meals a day was stuck at 1,750 of 2,000 kcal, because portions were sized for three meals. A week with nothing planned still said "Passed". Goals of 900,000 kcal were accepted. A second round found pasta sauce planned as the pasta, rice milk as the rice, and German foods like "Brokkoli" left out of plans. The main fixes came with new tests.
- **Measure on held-out data.** Each model was compared with a simple baseline on data it never saw. That showed where the real gains were: photos 94.0% against 74.2%.
- **Security is a list of small checks.** It took logins, ownership checks on every request, a limited database account and a locked-down database server.

## Timeline

| When | Milestone |
|---|---|
| May 2026 | Project set up |
| October 2026 | Backend: nutrition, recommendations, meal-plan optimisation, behaviour analytics, forecasting, gamification, coach |
| November 2026 | Accounts, per-user pantries, barcode scanning, Open Prices, the four-screen app; three models trained and running in the app |
| December 2026 | New design, real-price demo pantry, dish-based planner, security hardening, this showcase. Then the GPT coach with read-only tools, GPT re-ranking with a RAG evaluation, the multi-agent week planner, browser tests and CI. Then a calmer design in light and dark, with saved weeks and meal swaps, a drawn picture of every meal and food, and a backend that can run as several copies. Our own tool-calling coach is in training |

## About this repository

`docs/` is the preview page, built with Vite and served by GitHub Pages. The food photos are from Wikimedia Commons and Unsplash; each one is credited at the foot of the page.

Made by [@harshbaee](https://github.com/harshbaee).
