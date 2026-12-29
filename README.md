# Dev@Deakin – Developer Learning and Knowledge-Sharing Platform

A full-stack web application developed as part of a software engineering unit at Deakin University. The platform provides a space for developers to discover programming resources, publish technical questions and articles, and access additional learning features.

## Overview

Dev@Deakin is a developer-focused learning and knowledge-sharing platform designed to bring programming resources and technical discussions together in one application.

The application supports content discovery, user authentication, question and article publishing, and premium membership functionality.

## Features

### Learning and Content Discovery
- Homepage featuring programming articles and tutorials.
- Dedicated content discovery and navigation.
- Developer-focused learning resources.

### User Authentication
- User registration and login.
- Firebase Authentication integration.
- User account functionality.

### Questions and Articles
- Create and publish technical questions.
- Publish programming articles with abstracts and full content.
- Add tags and image attachments.
- Browse and search published content.
- Filter content by publication date.
- Expand posts to view additional information.

### Content Management
- Create and edit content.
- CodeMirror editor integration.
- Firebase Firestore data persistence.
- Firebase Storage integration for uploaded images.

### Premium Features
- Subscription pricing interface.
- Stripe payment integration.
- Premium feature access.
- Additional application features, including themes and analytics.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 18, JavaScript, React Router |
| Backend | Node.js, Express.js |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File Storage | Firebase Storage |
| Payment Integration | Stripe |
| Email Integration | SendGrid |
| Code Editing | CodeMirror |
| Development Tools | Git, GitHub, npm |

## Application Structure

The application follows a component-based React architecture.

- **Pages:** Application routes and page-level functionality.
- **Components:** Reusable interface elements and content components.
- **Styles:** Page-specific and shared styling.
- **Firebase:** Configuration and integration with Firebase services.
- **Backend:** Server-side functionality and external service integrations.

## Running Locally

### Prerequisites

- Node.js
- npm
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Paarthipa/Dev-Deakin.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Dev-Deakin
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure the required Firebase and external service credentials using the project's configuration requirements. Never commit private credentials or API keys.

5. Start the development server:

   ```bash
   npm start
   ```

The application should be available at `http://localhost:3000` when using the default Create React App configuration.

## Project Context

Developed as part of undergraduate Software Engineering studies at Deakin University.

The project provided practical experience in frontend development, application architecture, integrating backend services, managing application data, and working with third-party integrations.

## Repository

[View the source code on GitHub](https://github.com/Paarthipa/Dev-Deakin)
