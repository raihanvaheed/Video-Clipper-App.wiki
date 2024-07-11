This page documents the steps taken to set up the Video Clipper application per merge.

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

The `improve-ui` branch focused on improving the user experience by adding an upload video feature, updating the layout for better usability, and enhancing the overall visual appeal of the application. This stage involved several key changes, including the addition of an upload video feature, updates to the UI layout, and styling enhancements to improve the overall visual appeal of the application. These changes were committed and merged into the `master` branch, resulting in a more functional and visually appealing Video Clipper application.

### Changes Overview

To begin with, an upload video feature was added to the application. This involved introducing a button that allows users to upload a video from their local computer. Once a video is selected, it is displayed in the video player, providing users with an interactive way to view their videos directly within the application.

The UI layout was also updated to make the video player larger and cleaner. This change aimed to improve the user experience by providing a more visually appealing and user-friendly interface. Additionally, text was added to guide users, prompting them to try playing a video, which helps in making the application more intuitive.

Styling enhancements were made to further refine the visual appeal of the application. CSS styles were updated to improve the layout, video player, and buttons. A gradient blue button was specifically designed for the "Add Video" feature, adding a modern and attractive touch to the UI.

### Files Changed

1. **App Component (`src/App.tsx`)**:
   - The `App.tsx` file was updated to include the upload video button and handle video file selection. The text in the application was also modified to guide users, encouraging them to try playing a video.

2. **Video Player Component (`src/components/VideoPlayer.tsx`)**:
   - The `VideoPlayer.tsx` component was updated to accept and display the video source from the uploaded file. This change allows the video player to dynamically display the video selected by the user.

3. **Styles (`src/styles/App.css`)**:
   - The CSS styles in `App.css` were enhanced to improve the layout, video player, and buttons. These changes aimed to provide a more polished and visually appealing interface.

4. **TypeScript Configuration (`client/tsconfig.json`)**:
   - The `tsconfig.json` file in the `client` directory was updated to ensure proper inclusion and exclusion of paths for TypeScript compilation. This helps in maintaining the integrity and consistency of the TypeScript configuration.

5. **Dependencies (`client/package.json`)**:
   - Necessary dependencies for UI enhancements and functionality were added to the `client/package.json` file. This ensures that all required packages are included, allowing the new features and styling enhancements to work correctly.


## Integrate YOLO with Python Backend (Branch: yolo)

The integration of YOLO with the Python backend marks a significant milestone in the development of the Video Clipper application. This stage involved enhancing the backend to handle video processing using YOLO and OpenCV, as well as updating the UI to reflect these changes.

To start, YOLO was integrated with OpenCV to enable video processing and object detection. A Python backend was created using Flask to manage video uploads, process the videos using YOLO, and handle the progress tracking of the video processing.

The Flask application was developed to include endpoints for uploading videos, tracking the progress of video processing, and serving the processed videos. This provided a robust backend solution to manage and process videos uploaded by users.

To facilitate the video processing, utility functions were implemented to handle the video processing logic using YOLO and OpenCV. These functions were responsible for taking the uploaded video, processing it to detect objects, and saving the processed video in a designated folder.

On the frontend, the UI was enhanced to show the original video uploaded by the user and display a message indicating where the processed video is saved. A progress bar was also added to display the processing status of the uploaded video, providing users with real-time feedback on the processing progress.

### Files Changed

1. **App Component (`src/App.tsx`)**:
   - The `App.tsx` file was updated to handle video uploads and integrate with the Flask backend. A progress indicator was added to show the status of video processing, and the UI was updated to display the original video and indicate the location of the processed video.

2. **Video Player Component (`src/components/VideoPlayer.tsx`)**:
   - The `VideoPlayer.tsx` component was modified to display the original video uploaded by the user. Additionally, a message was added to inform users about the location of the processed video.

3. **Flask Application (`python-backend/src/app.py`)**:
   - A new Flask application was created in `app.py`. This application includes endpoints for uploading videos, tracking the progress of video processing, and serving the processed videos.

4. **YOLO Integration (`python-backend/src/yolo.py`)**:
   - The `yolo.py` file was developed to implement YOLO model loading and object detection functions, enabling the backend to process videos using YOLO and OpenCV.

5. **Utility Functions (`python-backend/src/utils.py`)**:
   - Utility functions were added in `utils.py` to handle the video processing logic, including the integration with YOLO and OpenCV to detect objects in the videos.

6. **Updated .gitignore**:
   - The `.gitignore` file was updated to exclude virtual environment directories, compiled Python files, uploads, and processed video directories from version control, ensuring the repository remains clean and free of unnecessary files.

### Note on YOLO Model Weights

Due to the large size of the YOLO model weights, these files are not included in the repository. Users need to download the YOLO configuration file, weights, and COCO labels themselves and place them in the `python-backend/models` directory. Refer to the README for download links and detailed instructions. This ensures that the repository remains manageable and avoids issues with large file sizes.

### Fixing Processed Video Not Playing in UI (Branch: fixvideoui)

**Resolution:**
- Updated the `process_video` function in `utils.py` to use the H264 codec for encoding processed videos. This ensures better compatibility and playback in the UI.
- Enhanced the `App.tsx` component to handle both original and processed video URLs, updating the UI to display the processed video once processing is complete.
- Modified the `VideoPlayer.tsx` component to display both the original and processed videos, ensuring the video player elements correctly reference the provided video sources.
- Verified the processed video is correctly displayed in the UI and plays without issues, resolving the problem where the processed video was not being displayed.
- Closed the GitHub issue with the merge of the pull request that implemented these fixes.


## Project Structure

This section outlines the directory structure of the Video Clipper application. The project is organized into separate frontend and backend directories to enhance scalability and maintainability. The frontend code resides in the `client` directory, while the backend code is housed in the `python-backend` and `server` directories. Each directory contains relevant subdirectories and files necessary for the development and functionality of the application.

```
video-clipper-app/
├── client/
│   ├── public/
│   │   ├── WelcomeToJurassicPark.mp4
│   │   ├── index.html
│   │   └── ...
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   └── VideoPlayer.tsx
│   │   ├── pages/
│   │   ├── styles/
│   │   │   ├── App.css
│   │   │   └── index.css
│   │   ├── App.tsx
│   │   ├── index.tsx
│   │   ├── react-app-env.d.ts
│   │   └── ...
│   ├── .gitignore
│   ├── package.json
│   ├── tsconfig.json
│   └── ...
├── python-backend/
│   ├── models/
│   │   └── yolov3.weights
│   ├── processed/
│   │   └── (processed videos)
│   ├── src/
│   │   ├── app.py
│   │   ├── utils.py
│   │   └── yolo.py
│   ├── uploads/
│   ├── venv/
│   ├── .gitignore
│   ├── requirements.txt
│   └── ...
├── server/
│   ├── src/
│   │   ├── routes/
│   │   │   └── index.ts
│   │   ├── controllers/
│   │   ├── models/
│   │   └── app.ts
│   ├── .gitignore
│   ├── package-lock.json
│   ├── package.json
│   ├── tsconfig.json
│   └── ...
├── .gitignore
├── README.md
└── ...
```