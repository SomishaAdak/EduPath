# EduPath — Career Guidance & Mental Health Tracking for Students

EduPath is a lightweight web application that helps **10th and 12th grade students explore career paths while monitoring their mental well-being**. The platform combines career awareness with basic mental health tracking so students can make decisions aligned with their **interests, stress levels, and personal goals**.

🔗 **Live Demo:**
https://edupath-career-and-mental-health-guidance.streamlit.app/

---

## Overview

Choosing a career stream after 10th or 12th grade is often confusing and stressful for students. Most existing solutions focus only on career suggestions while ignoring the **mental and emotional pressure students face during this stage**.

EduPath addresses this gap by providing:

* A **simple career exploration interface**
* A **mental health tracking system**
* A **feedback mechanism for continuous improvement**

The goal is to support students in making **more informed and balanced career decisions**.

---

## Features

### Career Guidance

* Provides career exploration options based on student interests
* Encourages structured thinking while selecting academic streams

### Mental Health Tracking

* Allows students to track their emotional state
* Helps increase awareness of mental well-being during academic decision making

### User Authentication

* Secure login and registration
* Stores user data in a local database

### Feedback System

* Allows users to submit feedback about their experience
* Helps improve future iterations of the platform

---

## Tech Stack

**Frontend / Interface**

* Streamlit

**Backend**

* Python

**Database**

* SQLite

**Deployment**

* Streamlit Community Cloud

**Version Control**

* GitHub

---

## Project Structure

```
EduPath
│
├── edupath.py        # Main Streamlit application
├── users.db          # User database
├── feedback.db       # Feedback database
├── requirements.txt  # Project dependencies
└── README.md         # Project documentation
```
---

## Limitations

* Uses a **local SQLite database**, which may reset on cloud restarts.
* The system currently provides **basic guidance rather than AI-driven recommendations**.
* Mental health tracking is **self-reported and informational**, not diagnostic.

---

## Future Improvements

* AI-based career recommendation system
* Personality and aptitude assessment integration
* Cloud-based database for persistent data storage
* Analytics dashboard for student insights
* Expanded career datasets and resources

---

## Author

**Somisha Adak** , **Sancheeta Chavan** , **Vibhuti Patil**

2nd B.Tech – Information Technology
