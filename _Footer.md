import os

# Define folder structure for frontend and backend
folders = {
    "frontend": ["public", "src/components", "src/pages", "src/assets"],
    "backend": ["routes", "controllers", "models", "middleware"]
}

# Create folders and placeholder files
for base, subfolders in folders.items():
    os.makedirs(base, exist_ok=True)
    for folder in subfolders:
        path = os.path.join(base, folder)
        os.makedirs(path, exist_ok=True)

# Create placeholder files for frontend
frontend_files = {
    "frontend/public/index.html": "<!DOCTYPE html><html><head><title>Trading App</title></head><body><div id='root'></div></body></html>",
    "frontend/src/index.js": "import React from 'react';\nimport ReactDOM from 'react-dom';\nimport App from './App';\nReactDOM.render(<App />, document.getElementById('root'));",
    "frontend/src/App.js": "import React from 'react';\nimport LoginPage from './pages/LoginPage';\nimport Dashboard from './pages/Dashboard';\nfunction App() { return (<div><LoginPage /><Dashboard /></div>); }\nexport default App;",
    "frontend/src/pages/LoginPage.js": "import React from 'react';\nfunction LoginPage() { return <div>Login Page</div>; }\nexport default LoginPage;",
    "frontend/src/pages/Dashboard.js": "import React from 'react';\nfunction Dashboard() { return <div>Dashboard</div>; }\nexport default Dashboard;"
}

# Create placeholder files for backend
backend_files = {
    "backend/server.js": "const express = require('express');\nconst app = express();\napp.use(express.json());\napp.get('/', (req, res) => res.send('API Running'));\napp.listen(5000, () => console.log('Server started on port 5000'));",
    "backend/routes/auth.js": "const express = require('express');\nconst router = express.Router();\nrouter.post('/login', (req, res) => res.send('Login route'));\nmodule.exports = router;",
    "backend/routes/trade.js": "const express = require('express');\nconst router = express.Router();\nrouter.post('/execute', (req, res) => res.send('Trade executed'));\nmodule.exports = router;",
    "backend/routes/market.js": "const express = require('express');\nconst router = express.Router();\nrouter.get('/data', (req, res) => res.send('Market data'));\nmodule.exports = router;"
}

# Write all files
for filepath, content in {**frontend_files, **backend_files}.items():
    with open(filepath, "w") as f:
        f.write(content)

print("Starter codebase for frontend and backend has been generated.")
