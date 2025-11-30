
## 📁 Project Structure

```
NINA.WebControlPanel/
├── docs/                       # 📚 Documentation
│   ├── development/           # Development guides  
│   ├── database/              # Database schemas
│   └── widgets/               # Widget specifications
├── src/                       # 💻 Source code
│   ├── server/                # 🖥️ Express.js backend
│   ├── client/                # 🌐 React frontend
│   ├── services/              # 🔧 Shared services
│   └── types/                 # 📝 TypeScript definitions
├── scripts/                   # 🔧 Utility scripts
│   ├── database/              # Database management
│   ├── development/           # Development tools
│   └── deployment/            # Deployment scripts
├── tests/                     # 🧪 Test files
└── resources/                 # 📦 Development resources
```

## �️ Backend Stability & Architecture

### **Enhanced Stability Features (August 2025)**
- **Memory Leak Prevention**: Intelligent event cleanup with 4-hour history limits
- **WebSocket Health Monitoring**: Automatic connection recovery with heartbeat detection  
- **Graceful Error Handling**: Process crashes prevented with comprehensive error recovery
- **Modular API Architecture**: Organized routes with separated concerns for better maintenance
- **Process Monitoring**: Auto-restart capabilities with health monitoring and graceful shutdown
- **Performance Optimization**: 60-80% memory usage reduction with sub-second API responses

### **Stability Commands**
```bash
# Enhanced development with monitoring
npm run start:stable         # Auto-restart on crashes

# Monitor backend health in real-time  
npm run monitor

# Apply all stability fixes automatically
npm run fix-backend

# Check system and backend health
npm run health
```

### Logging & Troubleshooting

**Automatic Logging** (All modes generate logs):
- `npm start` - Logs to `logs/backend-startup-*.log` and `logs/frontend-startup-*.log`
- `npm run start:prod` - Logs to `logs/backend-startup-*.log` (production)
- `npm run start:stable` - Logs to `logs/backend-startup-*.log` and `logs/backend-monitor-*.log`
- `npm run start:logged` - Same as `npm start` (legacy alias for clarity)

**View Logs**:
```bash
npm run logs                 # View all logs in real-time
npm run logs:backend         # View backend logs only
npm run logs:frontend        # View frontend logs only

# Advanced log viewing (PowerShell)
.\scripts\monitoring\view-logs.ps1 -Type backend -Lines 100
.\scripts\monitoring\view-logs.ps1 -Type frontend -Follow
.\scripts\monitoring\view-logs.ps1 -Clean  # Delete old logs

# Debug modes (extra verbose console output)
npm run start:debug          # General debug logging
npm run start:debug-websocket # WebSocket event logging (verbose)
npm run start:debug-all      # Full debug mode (all logging)
```

**Log Management**:
- **Location**: `logs/` directory in project root
- **Retention**: Automatic 7-day rotation (old logs auto-deleted)
- **Files**: 
  - `backend-YYYY-MM-DD.log` - Backend server operations (API calls, errors)
  - `backend-startup-YYYY-MM-DD.log` - Backend initialization logs
  - `frontend-startup-YYYY-MM-DD.log` - Frontend build/webpack logs
  - `backend-monitor-YYYY-MM-DD.log` - Stability monitor logs (if using start:stable)
- **All Modes Generate Logs**: Logs are created automatically for normal start, production, and stable modes

## 🛠️ Development

### Available Scripts

**Development:**
- `npm start` - Start both frontend and backend (standard mode)
- `npm run start:logged` - Start with comprehensive file logging (7-day rotation)
- `npm run start:debug` - Start with debug logging enabled
- `npm run start:debug-websocket` - Start with verbose WebSocket logging
- `npm run start:stable` - Start with auto-restart on crashes

**Production:**
- `npm run build` - Build for production (creates optimized bundle)
- `npm run deploy` - Build and deploy in production mode
- `npm run start:prod` - Start in production mode with PM2
- **Access**: Production mode serves everything on **http://localhost:3001** (no port 3000)
- **Note**: CSS calc() warnings from Radix UI are suppressed - they're harmless

**Logging & Monitoring:**
- `npm run logs` - View all logs (live tail)
- `npm run logs:backend` - View backend logs only
- `npm run logs:frontend` - View frontend logs only
- `npm run logs:clean` - Clean all log files
- `npm run monitor` - Real-time backend health monitoring
- `npm run health` - Check system and backend health

**Database & Maintenance:**
- `npm run reset-db` - Reset database to fresh state
- `npm run validate` - Validate configuration
- `npm run fix-backend` - Apply stability fixes

**Component Testing:**
- `npm run server` - Start backend only
- `npm run client` - Start frontend only
- `npm test` - Run tests

### Configuration

The application features a comprehensive **Settings Modal** with native file picker integration:

#### 🔧 **Settings Interface**
- **NINA Connection**: Host/IP and port configuration with connection testing
- **SQLite Database**: Native file picker for target scheduler database (Chrome/Edge) 
- **Live Streams**: Configure up to 3 RTSP camera feeds
- **File System Access API**: Modern browser integration with SQLite file filtering
- **Cross-browser Support**: Manual input fallback for Firefox/Safari

#### 🗄️ **Database Configuration**
- **Configuration Database**: Auto-created `dashboard-config.sqlite` 
- **Target Scheduler**: Connect to NINA's `schedulerdb.sqlite`
- **Persistent Settings**: All configuration stored in SQLite
- **API Integration**: RESTful configuration management via `/api/config`

Key settings include:
- **NINA API**: Configure your NINA instance URL/IP and port  
- **Streams**: Set up RTSP camera feeds with individual URLs
- **Database Path**: SQLite target scheduler database selection 
- **Observatory**: Location and equipment details

## 🗄️ Database

The application uses SQLite databases:
- **Configuration**: `resources/samples/dashboard-config.sqlite`
- **Target Scheduler**: `resources/schedulerdb.sqlite` (from NINA)

See [database documentation](./docs/database/) for schema details.