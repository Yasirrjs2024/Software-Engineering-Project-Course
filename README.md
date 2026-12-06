# Software Engineering – Project Course: Secure Health Insights System

This repository documents the **Secure Health Insights System**, developed
in 2025 for the Software Engineering – Project Course
(Mjukvarukonstruktion, projektkurs) at KTH Royal Institute of Technology.

The project combines full-stack development, software architecture,
machine learning and information security to collect, analyze and visualize
health metrics in a role-based web application.

## Key Features

### Patient Functions

- User registration, authentication and profile management
- Recording and viewing personal health metrics
- Health trends, simplified insights and abnormal-reading alerts
- Messaging with healthcare providers

### Doctor Functions

- Access to patient health data and historical trends
- Machine learning-based health risk classification
- Advanced health data visualization and graphical analysis
- Communication with patients through internal messaging

### Staff Functions

- User account and role management
- Monitoring and management of system activity logs
- Administrative tools for data management and auditing

## System Architecture

The system uses a modular architecture with a layered Spring Boot backend
and an independent machine learning service. Its design draws on Clean
Architecture, SOLID principles and event-driven architecture concepts.

| Component | Technology / Responsibility |
| --- | --- |
| Frontend | React, Chart.js and Axios |
| Backend | Java, Spring Boot and REST APIs |
| Machine Learning Service | Python, Flask and scikit-learn |
| Database | MySQL |
| Security | JWT authentication and role-based access control (RBAC) |
| Backend Structure | Controllers, Services, Repositories, DTOs and Security Components |

The React frontend communicates with the Spring Boot backend, which
interacts with MySQL and calls the Flask API for health risk predictions.

## Machine Learning and Data Analysis

A Logistic Regression model classifies health data as normal or high risk
using five health metrics:

- Heart rate
- Body temperature
- Systolic blood pressure
- Diastolic blood pressure
- Blood sugar level

### Model Development and Evaluation

- Synthetic dataset of 10,000 records and a separate test dataset of 2,000 records
- Missing-value handling, label noise and feature scaling using StandardScaler
- Model training with scikit-learn and persistence using joblib
- Evaluation using accuracy, precision, recall and F1-score
- Confusion matrix, feature importance and graphical analysis

**Reported test accuracy: 90% on synthetic data.**

## Development Methodology and Testing

- Agile methodology, requirements analysis and user stories
- Modular software design and REST API integration
- API testing using Postman
- Functional testing of role-specific user interfaces
- Machine learning evaluation and system integration analysis

## Tools and Technologies

- **Backend:** Java, Spring Boot
- **Frontend:** React, JavaScript, Chart.js, Axios
- **Machine Learning:** Python, Flask, Flask-RESTful, scikit-learn, joblib
- **Visualization:** Matplotlib, Seaborn
- **Database:** MySQL
- **Security:** JWT and RBAC
- **Development and Testing:** IntelliJ IDEA, Jupyter Notebook, Postman, GitHub

## Project Report and Source Code

The 57-page report includes project objectives, software architecture,
database ER diagrams, user stories, API endpoints, implementation details,
application screenshots, model evaluation and recommendations.

- [View Project Report (PDF)](./yasir_SE_project_report.pdf)
- [Original Source Code Repository](https://github.com/Yasirrjs2024/HealthInsightsProject)

## Limitations and Future Improvements

- Evaluate the model with representative real-world health data
- Improve classification thresholds and explore alternative ML models
- Extend asynchronous processing and optimize database performance
- Strengthen authentication and encryption
- Explore mobile applications, wearable integration and cloud deployment

This is an academic prototype tested locally using simulated health data.
It is not clinically validated or intended for medical diagnosis.

## Author

**Yasir Riyadh Jabbar**  
KTH Royal Institute of Technology, Sweden  
2025
