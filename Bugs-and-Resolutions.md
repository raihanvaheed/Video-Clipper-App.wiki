# Bugs and Resolutions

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

