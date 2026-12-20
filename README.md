# Ex. No. 09: Building a Simple AI Agent – AI Tourist Guide for India

## Aim
To design, implement, and test a simple goal-based AI agent in Python that plans a personalised India trip itinerary for a tourist based on their interest, trip duration, and daily budget.

---

## Introduction
An **AI agent** is anything that can perceive its environment through sensors and act upon that environment through actuators in order to achieve a specific goal. A useful way to describe an agent is the **PEAS framework** — *Performance measure, Environment, Actuators, and Sensors*. Agents are commonly classified as:
* **Simple reflex agents:** React only to the current input.
* **Goal-based agents:** Choose actions that achieve a defined goal.
* **Utility-based agents:** Choose the action that maximises a measure of “goodness”.

In this experiment, an **AI Tourist Agent for India** is built as a **goal-based agent**: given a tourist's goal (an enjoyable trip within their interest and budget), the agent perceives the tourist's preferences, reasons over a knowledge base of Indian destinations, plans a day-wise itinerary, and acts by presenting the recommended plan.

---

## Procedure


### Step 1: Import Required Library

Import the textwrap library to format destination descriptions.

```python
from textwrap import fill
```

### Step 2: Create the Knowledge Base

Create a dictionary containing tourist destinations, estimated daily costs, suitable travel seasons and descriptions.

```python
destinations = {
    "heritage": [
        ("Hampi", 1500, "October to February", "Ancient temples and historical ruins."),
        ("Jaipur", 2500, "October to March", "Royal palaces and forts.")
    ],
    "beach": [
        ("Puducherry", 2000, "October to March", "Beautiful beaches and French architecture."),
        ("Goa", 3000, "November to February", "Beaches and water sports.")
    ],
    "adventure": [
        ("Rishikesh", 2000, "September to May", "River rafting and adventure activities."),
        ("Bir", 2500, "March to June", "Paragliding and mountain views.")
    ],
    "hill_station": [
        ("Ooty", 1800, "March to June", "Tea gardens and scenic mountains."),
        ("Munnar", 2200, "September to March", "Tea plantations and waterfalls.")
    ],
    "spiritual": [
        ("Varanasi", 1500, "October to March", "Temples and sacred river ghats."),
        ("Amritsar", 1800, "October to March", "Golden Temple and cultural heritage.")
    ],
    "nature": [
        ("Wayanad", 1800, "October to May", "Forests, hills and waterfalls."),
        ("Alleppey", 2500, "November to February", "Backwaters and houseboats.")
    ],
    "wildlife": [
        ("Ranthambore", 2500, "October to March", "National park and wildlife safari."),
        ("Kaziranga", 3000, "November to April", "One-horned rhinoceros and wildlife.")
    ]
}
```

### Step 3: Perceive – Identify Tourist Preferences

The agent receives the tourist's interest, number of travel days and daily budget.

```python
def perceive(interest, days, budget):
    print("\n--- Tourist Preferences ---")
    print("Interest:", interest)
    print("Duration:", days, "days")
    print("Daily Budget: Rs.", budget)
```

### Step 4: Reason – Select Suitable Destinations

Filter the destinations according to the tourist's interest and budget. Arrange the destinations in ascending order of cost.

If no destination matches the budget, display a warning and consider the cheapest available alternatives.

```python
def reason(interest, budget):
    places = destinations.get(interest, [])

    suitable = [p for p in places if p[1] <= budget]

    if not suitable and places:
        print("No destination fits your budget.")
        print("Showing affordable alternatives above your budget.")
        suitable = places

    return sorted(suitable, key=lambda p: p[1])
```

### Step 5: Plan – Generate a Day-wise Itinerary

Allocate up to three days for each destination and calculate the estimated cost.

```python
def plan(places, days):
    itinerary = []
    day = 1
    i = 0

    while day <= days:
        place = places[i % len(places)]

        stay = min(3, days - day + 1)

        if len(places) == 1:
            stay = days - day + 1

        itinerary.append((day, day + stay - 1, place))

        day += stay
        i += 1

    return itinerary
```

### Step 6: Act – Display the Travel Plan

Display the recommended destination, travel days, description, suitable season and estimated expenditure.

```python
def act(itinerary):
    total = 0

    print("\n--- Recommended Itinerary ---")

    for start, end, place in itinerary:
        name, cost, season, description = place

        amount = cost * (end - start + 1)
        total += amount

        print(f"\nDay {start} to {end}: {name}")
        print("Best Season:", season)
        print("Description:", fill(description, width=60))
        print("Estimated Cost: Rs.", amount)

    print("\nTotal Estimated Cost: Rs.", total)
```

### Step 7: Implement the Agent Cycle

Combine perception, reasoning, planning and action to complete the goal-based agent.

```python
def run_agent(interest, days, budget):
    if days <= 0 or budget <= 0:
        print("Please enter a valid duration and budget.")
        return

    perceive(interest, days, budget)

    places = reason(interest.lower(), budget)

    if not places:
        print("No matching destinations found.")
        return

    itinerary = plan(places, days)

    act(itinerary)
```

### Step 8: Test the Agent

Test the AI agent using different tourist profiles.

```python
run_agent("heritage", 5, 2500)
run_agent("adventure", 4, 3000)
run_agent("beach", 6, 3000)
```

### Step 9: Accept User Input

Allow the user to enter their own preferences and generate a personalised itinerary.

```python
print("\n--- AI Tourist Guide for India ---")

print("Categories:", ", ".join(destinations.keys()))

interest = input("Enter your interest: ")
days = int(input("Enter number of days: "))
budget = int(input("Enter daily budget: "))

run_agent(interest, days, budget)
```

## Output

<img width="1907" height="1026" alt="image" src="https://github.com/user-attachments/assets/6a401457-90d3-4911-9ed9-abcd1b5eb3ba" />


OUTPUT LINK: https://colab.research.google.com/drive/1DX1qQhT9nYYK1KvaJyueCx9OjDn_UjxM?usp=sharing
---

## Result
Thus, a simple goal-based AI Tourist Agent for India was successfully designed, implemented, and tested using Python. The agent follows the classic **Perceive → Reason → Plan → Act** cycle: it perceives a tourist's goal (interest, duration, and budget), reasons over a knowledge base of Indian destinations to find matching options, plans a day-wise itinerary, and acts by presenting a complete, costed trip recommendation. This experiment demonstrates the core building blocks of autonomous agents — environment knowledge, perception, reasoning/planning, and action — on which more advanced AI agents (using machine learning, real-time APIs, and large language models) are built.
