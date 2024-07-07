# Project Setup

This page documents the steps taken to set up the Video Clipper application.

## Initial Setup Steps

The initial setup of the Video Clipper application began with installing Node.js and npm. Using `create-react-app` with a TypeScript template, the foundational project structure was created. This provided a well-organized starting point for the development of the application.

Next, a new repository named `video-clipper-app` was created on GitHub. To ensure the repository remained clean and free of unnecessary files, a `.gitignore` template for Node.js projects was added. The MIT License was selected for the project, making it open-source and available for others to use and contribute to.

The local project was then connected to the GitHub repository. This involved initializing a local git repository, linking it to the GitHub repository by adding the remote origin URL, and finally, staging, committing, and pushing the initial project setup to GitHub.

## Developing the Video Clipper Application

The development of the Video Clipper application began with setting up the project structure. This included creating the necessary directories and files to organize the project effectively.

Basic content was added to the `index.html` file located in the `public` directory. It was ensured that the file contained a root div for the React application to render into. Following this, essential dependencies such as React and TypeScript types were installed to support the development process.

A basic video player component was created in `src/components/VideoPlayer.tsx`. This component laid the groundwork for the primary functionality of the application—playing video files. The `src/App.tsx` file was then updated to include the `VideoPlayer` component, and basic styling was added in `src/styles/App.css` to enhance the appearance of the application.

To ensure the application rendered correctly, the `index.tsx` file was updated to correctly render the `App` component. With these changes in place, the development server was started, and the application was verified to be working as expected. Once everything was confirmed to be functioning correctly, the changes were staged, committed, and pushed to GitHub.

## Frontend-Backend Separation

As the project evolved, it became clear that separating the frontend and backend code would be beneficial for scalability and maintainability. A new directory structure was created, with `client` designated for the frontend code and `server` for the backend code.

All existing React code was moved to the `client` directory. For the backend setup, a new Node.js project was initialized in the `server` directory. TypeScript was configured for the backend to maintain consistency across the project. The backend directory structure was set up, and a basic Express server was created to handle API requests.

A sample video clip, "WelcomeToJurassicPark.mp4", was added to the `client/public` directory to demonstrate the video player's functionality. The `VideoPlayer` component was updated to reference this video file, allowing it to be played within the application.

The `README.md` file was updated to include information about the project setup, development steps, and future plans. After making these updates, all changes were staged, committed, and pushed to GitHub, ensuring that the repository was up-to-date with the latest improvements.

