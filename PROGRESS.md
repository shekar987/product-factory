# Progress

Newest entry first. Every tool ends a task with this block, and it gets logged here.

## 26 Dec 2026: menu-to-website, day 1

- **Tool:** ChatGPT in Chrome
- **Task:** Write a one-page PRD, a JSON schema and 10 made-up menus with correct answers
- **Result:** done, not yet reviewed by a second tool
- **Evidence:** menu-day-1.zip in the chat Create PRD and menus. ChatGPT reports that all checks passed. Weak spot: only 22 dishes across the 10 menus, too few for a fair accuracy score
- **Next step:** Grow each menu to at least 8 dishes, then have Grok attack the PRD and menus

## 26 Dec 2026: Highwater, day 1

- **Tool:** ChatGPT desktop
- **Task:** Write 30 made-up coding-agent runs with the right decision for each
- **Result:** done, not yet reviewed by a second tool
- **Evidence:** runs.json and schema.json in the chat Create Synthetic JSON Runs. ChatGPT reports that all 30 match the schema. Weak spot: the answers follow the same rule they will test (warn at $0.30, pause at $0.60), so they do not prove the rule is right
- **Next step:** Grok labels the 30 runs without seeing the answers, then compare the two

## 26 Dec 2026: new product line-up

- **Tool:** Claude
- **Task:** Sort every idea and choose two products to build side by side
- **Result:** done
- **Evidence:** Highwater and Menu-to-website are active, a study tool is next. Jobhuntz is no longer part of the factory
- **Next step:** One small task on each product every day

## 26 Dec 2026: factory template files

- **Tool:** ChatGPT desktop
- **Task:** Write the seven factory template files, based on Jobhuntz conventions
- **Result:** done, not yet reviewed
- **Evidence:** `factory-template.zip` in the chat "Write Factory Templates". ChatGPT reports 14 local checks passed. Not checked: the production build with dummy values, and protected paths across every Jobhuntz folder
- **Next step:** Independent review, then create the template repo and test CI with a draft PR

## 26 Dec 2026: one workspace per tool

- **Tool:** Claude
- **Task:** Set up the Modern Ideas project in every tool, with the same brief and plan
- **Result:** partly
- **Evidence:** ChatGPT (both accounts) and Grok have the brief and the plan. Gemini has the brief only
- **Next step:** Add the plan PDF to the Gemini notebook

## 20 Dec 2026: plan review

- **Tool:** ChatGPT desktop
- **Task:** Review the Product Factory plan
- **Result:** done
- **Evidence:** Five design issues raised in the chat "Write Factory Templates"
- **Next step:** Decide which suggestions to accept
