# Smart Ad Optimization System

## Overview
This project implements a Smart Ad Optimization System in C using:

- Greedy Algorithm
- Dynamic Programming (0/1 Knapsack)

The system selects advertisements under a fixed budget to maximize profit and compares greedy and optimal solutions.

## Features
- Takes advertisement name, cost, and profit as input
- Calculates profit-to-cost ratio for greedy selection
- Uses Dynamic Programming for optimal ad selection
- Displays selected ads and total profit
- Compares both approaches

## Technologies Used
- C Programming
- Greedy Algorithm
- Dynamic Programming
- qsort()

## Algorithm Used

### Greedy Approach
Selects ads based on highest:

Profit / Cost Ratio

### Dynamic Programming
Uses 0/1 Knapsack to find optimal profit.

## Sample Input
```c
Number of Ads: 3

GoogleAds
Cost: 20
Profit: 100

FacebookAds
Cost: 10
Profit: 60

InstagramAds
Cost: 30
Profit: 120

Budget: 40
```

## Sample Output
```c
Greedy Result:
FacebookAds
GoogleAds
Total Profit: 160

Dynamic Programming Result:
InstagramAds
FacebookAds
Total Profit: 180
```

## How to Run

Compile:
```bash
gcc main.c -o ads
```

Run:
```bash
./ads
```

## Applications
- Digital Marketing Optimization
- Budget Allocation
- Resource Optimization

## Future Enhancements
- Real-time ad analytics
- ML-based profit prediction
- Web interface

## Author
Mini Project - Smart Ad Optimization System
