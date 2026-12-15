# Caps In 30 Seconds – Backend API

## Overview

Caps In 30 Seconds is an educational quiz application designed to make revision more interactive and engaging for learners. The application provides timed quizzes based on selected grades, subjects and topics.

This repository contains the backend REST API, developed using C# and ASP.NET Core Web API. It handles application logic, user authentication, quiz data management and communication with the SQL Server database.

## Technologies Used

- **Language:** C#
- **Framework:** ASP.NET Core Web API
- **ORM:** Entity Framework Core
- **Database:** Microsoft SQL Server
- **Authentication:** JWT (JSON Web Tokens)
- **Password Security:** BCrypt
- **API Documentation:** Swagger / OpenAPI
- **Cloud Hosting:** Microsoft Azure App Service and Azure SQL Database
- **Version Control:** Git and GitHub

## Key Features

- **User Registration:** Allows learners to register using teacher-issued access codes.
- **User Authentication:** Implements login functionality using JWT authentication.
- **Password Security:** Uses BCrypt to hash passwords before storing them.
- **Question Management:** Provides API endpoints for retrieving quiz questions.
- **Database Integration:** Uses Entity Framework Core to interact with SQL Server.
- **Access Code Management:** Validates access codes and associates learners with their registered grade.

## Architecture

The application follows a client-server architecture:

1. The React frontend sends HTTP requests to the ASP.NET Core Web API.
2. The API processes requests through its controllers and application logic.
3. Entity Framework Core communicates with the SQL Server database.
4. The API returns JSON responses to the frontend.

## Database

The application uses Microsoft SQL Server with Entity Framework Core.

The database includes entities for:

- Users
- Subjects
- Categories
- Questions
- Scores
- Access Codes

## Live Deployment

- **Frontend Application:** https://caps-in-30-frontend.vercel.app
- **Wake Up Backend/DB:** https://capsin30-webapi-brgtara8cpbretbs.southafricanorth-01.azurewebsites.net/api/warmup
- **Backend API Documentation:** https://capsin30-webapi-brgtara8cpbretbs.southafricanorth-01.azurewebsites.net/swagger
- **Demo Login:**
      • Username: learner
      • Password: learner12345

The backend is hosted on Microsoft Azure App Service, with the database hosted on Azure SQL Database.
**Important Note:**: This project is hosted on Azure's serverless tier, which automatically pauses the SQL database after periods of inactivity to optimize cloud costs. Before logging in, please click the Ping Warmup Endpoint link above.

## Running Locally

### Prerequisites

- .NET SDK 10.0
- Microsoft SQL Server
- Visual Studio or Visual Studio Code
- Git

### 1. Clone the repository

```bash
git clone YOUR_BACKEND_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd YOUR_PROJECT_FOLDER
```

### 3. Configure the database connection

Add your database connection string to your local configuration.

For development, you can use User Secrets or an untracked configuration file. Do not commit database credentials or JWT secrets to GitHub.

### 4. Apply database migrations

```bash
dotnet ef database update
```

### 5. Run the application

```bash
dotnet run
```

The API will be available at the local URL displayed in your terminal. Swagger can be accessed at `/swagger` when enabled for the current environment.

## Security

- Passwords are hashed using BCrypt.
- JWT authentication protects authorised API endpoints.
- Access codes are validated during registration.
- Sensitive configuration values should be stored outside source control.

## Project Status

This project is an independently developed personal project. The backend is deployed on Microsoft Azure and integrates with the Caps In 30 Seconds React frontend.

## Author

Developed as a personal software development project to explore backend engineering, REST API development, database integration and cloud deployment using the Microsoft technology stack.
