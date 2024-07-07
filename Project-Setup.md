# Project Setup

This page documents the steps taken to set up the Video Clipper application.

## Initial Setup Steps

### 1. Setting Up the Project Environment
- Installed Node.js and npm.
- Used `create-react-app` with a TypeScript template to create the project.

### 2. Creating a GitHub Repository
- Created a new repository on GitHub named `video-clipper-app`.
- Added a `.gitignore` template for Node.js projects.
- Selected the MIT License for the project.

### 3. Connecting Local Project to GitHub
- Initialized a local git repository.
- Linked the local repository to the GitHub repository.
- Staged, committed, and pushed the initial project setup to GitHub.

## Developing the Video Clipper Application

### Step 1: Setting Up the Project Structure
- Created directories and files for organizing the project.

### Step 2: Adding Basic Content to `index.html`
- Ensured `index.html` in the `public` directory has a root div.

### Step 3: Installing Necessary Dependencies
- Installed React, TypeScript types, and additional dependencies.

### Step 4: Creating the VideoPlayer Component
- Created a basic video player component in `src/components/VideoPlayer.tsx`.

### Step 5: Setting Up the App Component
- Updated `src/App.tsx` to include the `VideoPlayer` component.
- Added basic styling in `src/styles/App.css`.

### Step 6: Updating the Entry Point
- Ensured `index.tsx` correctly renders the `App` component.

### Step 7: Running and Testing the Application
- Started the development server and verified the application.

### Step 8: Committing and Pushing Changes to GitHub
- Staged, committed, and pushed the changes to GitHub.

## Frontend-Backend Separation

### Step 1: Creating a New Directory Structure
- Created `client` for the front end and `server` for the back end.

### Step 2: Moving Front-End Code to `client`
- Moved all existing React code to the `client` directory.

### Step 3: Setting Up the Back End
- Initialized a new Node.js project for the back end.
- Configured TypeScript for the back end.
- Set up the back-end directory structure.
- Created a basic Express server.

### Step 4: Adding Sample Clip
- Saved "WelcomeToJurassicPark.mp4" in `client/public`.
- Updated `VideoPlayer` component to reference the video file.

### Step 5: Updating the README
- Added information about the project, setup, and next steps to the `README.md`.

### Step 6: Committing and Pushing All Changes
- Staged, committed, and pushed all changes to GitHub.
