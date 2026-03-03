# Ticket Resolution Time Analysis using Survival Analysis

A survival analysis study of customer support ticket resolution behaviour
using the Kaplan-Meier estimator.

## Table of Contents
1. [Project Overview](#overview)
2. [Dependencies](#dependencies)
3. [Dataset](#dataset)
4. [Project Structure](#structure)
5. [Key Findings](#findings)
6. [How to Run](#run)

## Project Overview <a name="overview"></a>
This project analyses the lifecycle of customer support tickets to understand
how long tickets take to resolve and what factors influence resolution speed.

Key questions explored:
1. What is the overall resolution time distribution for support tickets?
2. Does ticket priority actually affect how fast tickets get resolved?
3. Which Priority × Ticket Type combinations take the longest to resolve?
4. What operational improvements can be made based on the data?

## Dependencies <a name="dependencies"></a>
```
Python 3.x
pandas
numpy
matplotlib
seaborn
lifelines
```

Install dependencies:
```
pip install lifelines pandas numpy matplotlib seaborn
```

## Dataset <a name="dataset"></a>
Customer support ticket dataset containing 1,402 tickets with the following
key columns:
- Ticket Priority (Critical, High, Medium, Low)
- Ticket Type (Billing, Technical, Refund, Product, Cancellation)
- Ticket Channel (Chat, Email, Phone, Social Media)
- First Response Time
- Time to Resolution
- Customer Satisfaction Rating

## Project Structure <a name="structure"></a>
```
ticket_resolution_survival_analysis.ipynb  — main analysis notebook
tickets.csv                                — dataset
```

## Key Findings <a name="findings"></a>
- Median resolution time is **6.32 hours** across all tickets
- **Critical tickets** resolve fastest at 5.98 hrs
- **High Priority + Refund Request** is the slowest combination at 8.8 hrs
- Ticket Type and Channel have minimal effect on resolution speed
- Priority is the only statistically significant differentiator (p < 0.05)

## How to Run <a name="run"></a>
1. Clone the repository
2. Place `tickets.csv` in the same directory as the notebook
3. Install dependencies
4. Run all cells top to bottom