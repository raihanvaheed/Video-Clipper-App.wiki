This page documents the bugs encountered during the development of the Video Clipper application and how they were resolved.

## Bug: Cannot find module 'cors' or its corresponding type declarations

**Error Message:**
```
Cannot find module 'cors' or its corresponding type declarations.ts(2307) in app.ts
```

**Resolution:**
- Added `cors` and `@types/cors` to the `server/package.json` dependencies.
- Ran `npm install cors @types/cors` to install the modules.
- Updated `server/src/app.ts` to correctly import and use the `cors` module.
- Committed and pushed the changes.

## Bug: Module not found: Error: Can't resolve './styles/index.css'

**Error Message:**
```
ERROR in ./src/index.tsx 6:0-28
Module not found: Error: Can't resolve './styles/index.css' in 'C:\Users\rvahe\Documents\Coursework\ClipTractor\video-clipper-app\src'
```

**Resolution:**
- Created `index.css` file in `src/styles/` directory with basic styles.
- Ensured `index.tsx` correctly imports the `index.css` file.
- Committed and pushed the changes.

## Bug: File 'client/node_modules/@types/react/index.d.ts' is not a module.ts(2306)

**Error Message:**
```
File 'c:/Users/rvahe/Documents/Coursework/ClipTractor/video-clipper-app/client/node_modules/@types/react/index.d.ts' is not a module.ts(2306)
```

**Resolution:**
- Updated `client/package.json` to ensure compatibility between TypeScript and React types.
- Reinstalled dependencies to align versions correctly.
- Restarted the IDE to ensure changes were picked up.
- Committed and pushed the changes.

## Bug: ENOENT: no such file or directory, stat 'client/build/index.html'

**Error Message:**
```
Error: ENOENT: no such file or directory, stat 'C:\Users\rvahe\Documents\Coursework\ClipTractor\video-clipper-app\client\build\index.html'
```

**Resolution:**
- Ensured that the React app was built by running `npm run build` in the `client` directory.
- Verified that the `build` directory and `index.html` file were present.
- Committed and pushed the changes.

## Issue: npm error code ERESOLVE

**Error Message:**
```
npm error code ERESOLVE
npm error ERESOLVE could not resolve
npm error While resolving: react-scripts@5.0.1
npm error Found: typescript@5.5.3
```

**Resolution:**
- Downgraded TypeScript to a compatible version (`4.9.5`) in `client/package.json`.
- Reinstalled dependencies to ensure compatibility.
- Committed and pushed the changes.

## Issue: Missing script: "clean"

**Error Message:**
```
npm error Missing script: "clean"
```

**Resolution:**
- Added a `clean` script to `client/package.json` using `rimraf` for cross-platform compatibility.
- Committed and pushed the changes.

## Bug: No inputs were found in config file

**Error Message:**
```
No inputs were found in config file 'c:/Users/rvahe/Documents/Coursework/ClipTractor/video-clipper-app/client/tsconfig.json'. Specified 'include' paths were '["client/src"]' and 'exclude' paths were '[]'.
```

**Resolution:**
- Updated `client/tsconfig.json` to ensure proper inclusion and exclusion paths.
- Committed and pushed the changes.
```

### Explanation of Changes

- **Detailed each bug and issue** encountered during the development process.
- **Explained resolutions** clearly without including actual code, just descriptions of the actions taken.
- **Mentioned the files** that were affected or updated to resolve each issue.

## Bug: YOLO Weights Too Large to Push to GitHub

**Error Message:**
```
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
remote: error: File python-backend/models/yolov3.weights is 236.52 MB; this exceeds GitHub's file size limit of 100.00 MB
```

**Resolution:**
- Removed the large YOLO weight files from the commit using `git rm --cached`.
- Added the YOLO weight files to `.gitignore` to prevent future commits.
- Amended the commit to remove the large files and force-pushed the changes.

## Bug: Processed Video Not Playing in UI

**Error Message:**
```
GET /processed/PatrickWalking.mp4 HTTP/1.1 404 -
```

**Resolution:**
- Verified the processed video file path and ensured it was correctly written.
- Checked file permissions and confirmed the file could be accessed locally.
- Decided to inform users that the processed video is saved in the "processed" folder as a temporary workaround.
- Created a GitHub issue to address this problem in the next development stage.

## Bug: ReactDOM.render Deprecated in React 18

**Error Message:**
```
Warning: ReactDOM.render is no longer supported in React 18. Use createRoot instead.
```

**Resolution:**
- Updated `index.tsx` to use the new `createRoot` API from React 18.
- Verified that the application worked correctly with the updated React setup.
- Committed and pushed the changes.

## Issue: Video Processing Progress Bar Not Updating

**Error Message:**
```
No specific error message, but progress bar not showing correct progress.
```

**Resolution:**
- Added periodic polling to fetch progress updates from the backend using a `useEffect` hook.
- Verified that the progress bar correctly displayed the processing status.
- Committed and pushed the changes.

## Bug: Incorrect MIME Type for Video Files

**Error Message:**
```
No specific error message, but video files were not playing in the browser.
```

**Resolution:**
- Ensured that `send_from_directory` in Flask was correctly setting the MIME type for video files.
- Verified that video files could be played in the browser after the fix.
- Committed and pushed the changes.

## Bug: CORS Issues Preventing Frontend-Backend Communication

**Error Message:**
```
Access to XMLHttpRequest at 'http://localhost:5000/upload' from origin 'http://localhost:3000' has been blocked by CORS policy.
```

**Resolution:**
- Configured Flask to allow cross-origin requests by using the `flask_cors` module.
- Verified that the frontend could successfully communicate with the backend.
- Committed and pushed the changes.

## Issue: Flask Server Failing to Serve Static Files

**Error Message:**
```
GET /processed/BatemanWalking.mp4 HTTP/1.1 404 -
```

**Resolution:**
- Verified the absolute path for serving static files and ensured the path was correct.
- Added detailed logging to debug and confirm the paths being served by Flask.
- Verified that static files could be served correctly after the fix.
- Committed and pushed the changes.

### Explanation of Changes

- **Detailed each bug and issue** encountered during the development process.
- **Explained resolutions** clearly without including actual code, just descriptions of the actions taken.
- **Mentioned the files** that were affected or updated to resolve each issue.
