Food Insecurity in Kakuma

## 1. The problem
- Many households in Kakuma and Kalobeyei struggle to get enough nutritious food.
- Funding shortfalls led to deep ration cuts in 2025, and support now depends on how vulnerable a household is assessed to be.
- A household's situation can worsen (illness, lost income, new members) before anyone reassesses it.

## 2. The prediction
- The AI predicts whether a household is at **high risk of severe food insecurity in the next 3 months** (yes or no, with a probability).
- High-risk households are offered a visit from a caseworker, who decides what support is needed.

## 3. The data
- **Household information:** size, number of children, disability or illness, and income sources, from UNHCR and WFP records and voluntary surveys.
- **Food and nutrition:** food consumption surveys and child nutrition screening from health partners.
- **Outside conditions:** market food prices, ration levels and rainfall.
- **Labels:** follow-up surveys showing which households later became severely food insecure.
- Access would need permission, informed consent and strong privacy protection.

## 4. The paradigm
- **Supervised learning: binary classification.**
- The model learns from past household data labelled by what happened next, and predicts one of two categories.

## 5. The risks
- **Unfair exclusion:** households with missing or outdated records, such as new arrivals, could be wrongly marked low-risk and go without help.
- **How to reduce it:** use the model only to find people who need extra checks, never to cut anyone's rations. Let people request a visit or appeal, and check how often each nationality, gender and disability group is missed.
