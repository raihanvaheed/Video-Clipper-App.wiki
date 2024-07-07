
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

```markdown
// server/src/app.ts
import express from 'express';
import cors from 'cors';
import routes from './routes';

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());
app.use('/api', routes);

app.listen(port, () => {
  console.log(`Server is running on port ${port}`);
});
```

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

```css
/* src/styles/index.css */
body, html {
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
}

#root {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

```typescript
// src/index.tsx
import React from 'react';
import ReactDOM from 'react-dom';
import './styles/index.css';
import App from './App';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```
