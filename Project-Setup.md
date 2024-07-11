# Project Setup

This page documents the steps taken to set up the Video Clipper application.

## Setup (Branch: Master)

The initial setup of the Video Clipper application began with installing Node.js and npm. Using `create-react-app` with a TypeScript template, the foundational project structure was created. This provided a well-organized starting point for the development of the application.

Next, a new repository named `video-clipper-app` was created on GitHub. To ensure the repository remained clean and free of unnecessary files, a `.gitignore` template for Node.js projects was added. The MIT License was selected for the project, making it open-source and available for others to use and contribute to.

The local project was then connected to the GitHub repository. This involved initializing a local git repository, linking it to the GitHub repository by adding the remote origin URL, and finally, staging, committing, and pushing the initial project setup to GitHub.

## Developing the Video Clipper Application (Branch: Master)

The development of the Video Clipper application began with setting up the project structure. This included creating the necessary directories and files to organize the project effectively.

Basic content was added to the `index.html` file located in the `public` directory. It was ensured that the file contained a root div for the React application to render into. Following this, essential dependencies such as React and TypeScript types were installed to support the development process.

A basic video player component was created in `src/components/VideoPlayer.tsx`. This component laid the groundwork for the primary functionality of the application—playing video files. The `src/App.tsx` file was then updated to include the `VideoPlayer` component, and basic styling was added in `src/styles/App.css` to enhance the appearance of the application.

To ensure the application rendered correctly, the `index.tsx` file was updated to correctly render the `App` component. With these changes in place, the development server was started, and the application was verified to be working as expected. Once everything was confirmed to be functioning correctly, the changes were staged, committed, and pushed to GitHub.

## Frontend-Backend Separation (Branch: Master)

As the project evolved, it became clear that separating the frontend and backend code would be beneficial for scalability and maintainability. A new directory structure was created, with `client` designated for the frontend code and `server` for the backend code.

All existing React code was moved to the `client` directory. For the backend setup, a new Node.js project was initialized in the `server` directory. TypeScript was configured for the backend to maintain consistency across the project. The backend directory structure was set up, and a basic Express server was created to handle API requests.

A sample video clip, "WelcomeToJurassicPark.mp4", was added to the `client/public` directory to demonstrate the video player's functionality. The `VideoPlayer` component was updated to reference this video file, allowing it to be played within the application.

The `README.md` file was updated to include information about the project setup, development steps, and future plans. After making these updates, all changes were staged, committed, and pushed to GitHub, ensuring that the repository was up-to-date with the latest improvements.

## Improve UI (Branch: improve-ui)

### Changes Overview

In the `improve-ui` branch, several changes were made to enhance the user interface and add new functionalities. Below are the changes made:

1. **Added an Upload Video Feature**:
   - A button was added to allow users to upload a video from their local computer.
   - When a video is selected, it is displayed in the video player.

2. **Updated UI Layout**:
   - The layout was updated to make the video player larger and cleaner.
   - Text was added to guide users to try playing a video.

3. **Styling Enhancements**:
   - CSS styles were updated to improve the visual appeal of the application.
   - A gradient blue button was added for the "Add Video" feature.

### Files Changed

1. **App Component (`src/App.tsx`)**:
   - Updated to include the upload video button and handle video file selection.
   - Modified to update the text to guide users.

2. **Video Player Component (`src/components/VideoPlayer.tsx`)**:
   - Updated to accept and display the video source from the uploaded file.

3. **Styles (`src/styles/App.css`)**:
   - Enhanced styles for the layout, video player, and buttons.

4. **TypeScript Configuration (`client/tsconfig.json`)**:
   - Updated to ensure proper inclusion and exclusion of paths for TypeScript compilation.

5. **Dependencies (`client/package.json`)**:
   - Added necessary dependencies for UI enhancements and functionality.

### Integrate YOLO with Python Backend (Branch: yolo)

### Changes Overview

In the `yolo` branch, several changes were made to integrate YOLO with OpenCV for video processing and enhance the backend with Python and Flask. Below are the changes made:

1. **Integrated YOLO with OpenCV**:
   - Added YOLO model integration to process videos and detect objects.
   - Created Python backend using Flask to handle video uploads and processing.

2. **Created Flask Application**:
   - Developed endpoints for uploading videos, tracking processing progress, and serving processed videos.

3. **Implemented Video Processing Logic**:
   - Added utility functions for processing uploaded videos using YOLO and OpenCV, and saving the processed videos in a designated folder.

4. **Enhanced UI for Video Processing**:
   - Updated the UI to show the original video and display a message indicating where the processed video is saved.
   - Added a progress bar to display the processing status of the uploaded video.

### Files Changed

1. **App Component (`src/App.tsx`)**:
   - Updated to handle video upload and integrate with the Flask backend.
   - Added a progress indicator for video processing.
   - Updated UI to show the original video and indicate the location of the processed video.

2. **Video Player Component (`src/components/VideoPlayer.tsx`)**:
   - Displayed the original video and added a message about the processed video location.

3. **Flask Application (`python-backend/src/app.py`)**:
   - Created Flask application with endpoints for video upload, progress tracking, and serving processed videos.

4. **YOLO Integration (`python-backend/src/yolo.py`)**:
   - Implemented YOLO model loading and object detection functions.

5. **Utility Functions (`python-backend/src/utils.py`)**:
   - Added utility functions for video processing using YOLO and OpenCV.

6. **Updated .gitignore**:
   - Added entries to exclude virtual environment directories, compiled Python files, uploads, and processed video directories from version control.

### Populate `models` Directory

Before running the backend server, ensure that the `models` directory is populated with the necessary YOLO configuration files, weights, and COCO labels. You can download these files from the following links:

- **YOLOv3 Configuration File (`yolov3.cfg`)**:
  - Download from: [YOLOv3 Config](https://github.com/pjreddie/darknet/blob/master/cfg/yolov3.cfg)

- **YOLOv3 Weights (`yolov3.weights`)**:
  - Download from: [YOLOv3 Weights](https://pjreddie.com/media/files/yolov3.weights)

- **COCO Labels (`coco.names`)**:
  - Download from: [COCO Labels](https://github.com/pjreddie/darknet/blob/master/data/coco.names)

Place these files in the `python-backend/models` directory.


