# ACEest Fitness & Gym - DevOps Assignment 1

A Flask-based fitness and gym management application developed for the **Introduction to DevOps** assignment.  
This project demonstrates a complete DevOps workflow using **GitHub**, **Pytest**, **Docker**, **GitHub Actions**, and **Jenkins on the BITS Pilani VM**.

## Project Overview

The application provides basic gym management functionality such as:

- Client management
- Workout management
- Progress tracking
- Membership status checking
- Fitness program generation

The project is containerized with Docker and integrated with automated CI/CD workflows.

## Tech Stack

- Python 3
- Flask
- Pytest
- Docker
- Jenkins
- GitHub Actions
- Git / GitHub

## Repository Structure

```text
.
├── app.py
├── requirements.txt
├── test_app.py
├── Dockerfile
├── Jenkinsfile
├── .github/
│   └── workflows/
│       └── main.yml
└── README.md

Local Setup and Execution
1. Clone the repository
git clone https://github.com/2024tm93584-spec/devops-assignment-1.git
cd devops-assignment-1
2. Create and activate virtual environment
Linux / macOS
python3 -m venv venv
source venv/bin/activate
Windows
python -m venv venv
venv\Scripts\activate
3. Install dependencies
pip install -r requirements.txt
4. Run the Flask application
python app.py

The application will start on the configured host/port in the code.

Running Tests Manually

To execute the test suite manually:

pytest test_app.py -v

To generate a JUnit-style test report:

pytest test_app.py -v --tb=short --junitxml=test-results.xml
Lint Check

This project uses flake8 for syntax/error-focused linting.

Install flake8:

pip install flake8

Run lint check:

flake8 app.py --select=E9,F63,F7,F82 --count --show-source --statistics
Docker Usage
Build Docker image
docker build -t aceest-fitness .
Run Docker container
docker run -p 5000:5000 aceest-fitness
GitHub Actions Integration

GitHub Actions is configured to run automatically on every push and pull request.

The workflow performs the following stages:

Checkout source code
Install dependencies
Run lint/syntax checks
Execute Pytest test cases
Build Docker image

This ensures that every code change is validated automatically in the GitHub CI pipeline.

Jenkins Integration

Jenkins is configured on the BITS Pilani VM to act as the build environment.

The Jenkins pipeline performs the following steps:

Pull latest code from GitHub
Create Python virtual environment
Install dependencies
Run lint checks
Execute Pytest test suite
Build Docker image

This acts as a secondary validation layer to confirm that the application builds and runs correctly in a controlled Jenkins environment.

Pipeline Result

The project has been verified with:

Successful GitHub Actions execution
Successful Jenkins pipeline run on VM
Successful Docker image build
Successful Pytest execution
Commit and Version Control Strategy

GitHub is used as the remote version control repository.
Meaningful commits were used during development to track:

application development
pipeline setup
Docker integration
Jenkins compatibility fixes
testing improvements
Deliverables Covered

This repository includes all required deliverables:

Flask source code
Test suite
Dockerfile
Jenkinsfile
GitHub Actions workflow
README documentation
Author

Saharsh Vashishtha
BITS Pilani WILP
Introduction to DevOps - Assignment 1