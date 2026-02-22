# Assignment3-Data-Generation-using-Modelling-and-Simulation-for-ML

## Overview
This project focuses on generating a synthetic dataset using **physics-based modelling and simulation**, followed by applying **machine learning techniques** to predict combustion-related outputs. The primary goal is to evaluate and compare the performance of multiple regression models on simulated data.

The simulations were carried out using Cantera, a widely used open-source suite for chemical kinetics, thermodynamics, and transport processes.

### Input Parameters
Each simulation(Total: 1000 Simulations) run was carried out using different combinations of:
- Temperature  
- Pressure  
- Residence Time  
- Equivalence Ratio

## Machine Learning Models Used

The following regression models were implemented and compared:

1. Linear Regression  
2. Ridge Regression  
3. Decision Tree Regression  
4. Random Forest Regression  
5. Gradient Boosting Regression

## Results and Model Comparison

Figures belowe show RMSE,R2 Score, Final Rank of each model

<p align="center">
<img width="535" height="247" alt="image" src="https://github.com/user-attachments/assets/5a5da015-9497-454b-981a-5b654151c613" />
</p>

<br/>

<p align="center">
<img width="457" height="254" alt="image" src="https://github.com/user-attachments/assets/05f02679-77dd-444d-ac7e-d9c66db44a7d" />
</p>

<br/>

<p align="center">
<img width="792" height="587" alt="image" src="https://github.com/user-attachments/assets/f0585f0a-b884-4872-9240-19315f92dac5" />
</p>

<p align="center">
<img width="786" height="586" alt="image" src="https://github.com/user-attachments/assets/9319eb47-6441-44ad-acf4-cadd096c5378" />
</p>

<br/>

<p align="center">
<img width="777" height="590" alt="image" src="https://github.com/user-attachments/assets/cb4839c1-de03-4645-b057-3f52dbf5a7c3" />
</p>

## Observations
- Linear and Ridge Regression provide baseline performance but struggle with non-linear relationships.
- Decision Tree models capture non-linearity better but may overfit.
- **Random Forest and Gradient Boosting** models achieve the best performance, indicating strong generalization on simulated data.

## Conclusion
This assignment demonstrates how **simulation-driven data generation** can be effectively combined with **machine learning models** to analyze complex physical systems. Tree-based ensemble models significantly outperform linear approaches for this application.
<br/>
Best model used was tree based ensemble model: **Random Forest**.


