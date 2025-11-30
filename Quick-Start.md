### Prerequisites
- **Node.js** 18+ 
- **npm** 8+
- **NINA** running on the target machine
> **The following NINA Plugins needed:**
> - Advanced API
> - Target Scheduler (not required but will show missing on dashboard until hidden)
> - LiveStack (not required but will show missing on dashboard until hidden)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/englishfox90/NINA.WebControlPanel.git
   cd NINA.WebControlPanel
   ```

2. **Install dependencies**:
   ```bash
   npm install
   cd src/client && npm install
   cd ../..
   ```

3. **Start development environment**:
   ```bash
   npm start
   ```
   **Start production environment**:
   ```bash
   npm run deploy
   ```

This will start both the backend API server (port 3001) and frontend React app (port 3000).
- Backend runs at: `http://localhost:3001`
- Frontend dev server runs at: `http://localhost:3000`
- API requests from frontend to `/api/*` are automatically proxied to the backend

Once installed, make sure to set the correct NINA API Address, and other settings to ensure everything works as expected

