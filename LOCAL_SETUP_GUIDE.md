# 🏠 Local Development Setup Guide

**Session ID**: `7aafb1bd-13d3-4198-b1ec-9dfd5a0f3b9d`
**Last Updated**: 2025-11-25
**Team Activated**: Nyro ♠️ (Ritual Scribe) | JamAI 🎸 (Glyph Harmonizer) | Aureon 🌿 (Mirror Weaver)

---

## 📋 Pre-Flight Checklist

Before starting your local Open Notebook development environment, verify:

### System Requirements
- [ ] Docker Desktop installed and running
- [ ] Docker Compose v2+ available: `docker-compose --version`
- [ ] Git installed: `git --version`
- [ ] At least 8GB RAM available
- [ ] Ports available: 8502 (frontend), 5055 (API), 8000 (SurrealDB)

### Verify Available Ports
```bash
# Check if ports are available (should show "Connection refused" or empty)
nc -zv localhost 8502 2>&1 | grep -i refused
nc -zv localhost 5055 2>&1 | grep -i refused
nc -zv localhost 8000 2>&1 | grep -i refused
```

### API Key Preparation
- [ ] OpenAI API Key (optional but recommended for initial testing)
- [ ] Alternative provider key (Anthropic, Groq, Google, etc.) - pick at least one
- [ ] Document your choices in `.env` file (NOT in git)

---

## 🚀 Quick Start (Single Container)

### Option 1: Using Docker Compose (Recommended)

```bash
# 1. Navigate to project directory
cd /home/gmusic/workspace/open-notebook

# 2. Copy environment template
cp .env.example .env

# 3. Edit .env with your API keys
# - Set OPENAI_API_KEY or your preferred provider
# - Verify API_URL=http://localhost:5055
# - Verify SURREAL_URL=ws://localhost:8000/rpc
nano .env

# 4. Start the full stack
docker-compose -f docker-compose.single.yml up -d

# 5. Wait for services to be ready (30-60 seconds)
docker-compose logs -f open_notebook | grep -i "ready\|running\|started"
```

### Option 2: Using Docker Run (Manual)

```bash
# Create data directories
mkdir -p notebook_data surreal_data

# Run the single container
docker run -d \
  --name open-notebook \
  -p 8502:8502 -p 5055:5055 \
  -v ./notebook_data:/app/data \
  -v ./surreal_data:/mydata \
  -e OPENAI_API_KEY=your_api_key_here \
  -e API_URL=http://localhost:5055 \
  -e SURREAL_URL=ws://localhost:8000/rpc \
  -e SURREAL_USER=root \
  -e SURREAL_PASSWORD=root \
  -e SURREAL_NAMESPACE=open_notebook \
  -e SURREAL_DATABASE=production \
  lfnovo/open_notebook:v1-latest-single
```

### Access Your Instance
- **Web UI**: http://localhost:8502
- **API Docs**: http://localhost:5055/docs
- **Health Check**: `curl http://localhost:5055/health`

---

## 🔧 Development Setup (Full Stack)

For contributing to the codebase:

### Step 1: Clone and Navigate
```bash
cd /home/gmusic/workspace/open-notebook
git status  # Verify you're in the right place
```

### Step 2: Set Up Backend

```bash
# Create Python virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Edit .env with your API keys and settings
nano .env
```

### Step 3: Set Up Frontend

```bash
cd frontend

# Install dependencies
npm install
# or
yarn install

# Create .env.local for frontend
cat > .env.local << EOF
NEXT_PUBLIC_API_URL=http://localhost:5055
NEXT_PUBLIC_API_TIMEOUT=300000
EOF

cd ..
```

### Step 4: Database Setup

```bash
# Start SurrealDB (required for full development)
docker run -d \
  --name surreal \
  -p 8000:8000 \
  surrealdb/surrealdb:latest \
  start --log trace --user root --pass root
```

### Step 5: Run Services (Choose One)

#### Option A: Using make commands (if available)
```bash
make start-all
```

#### Option B: Using manual commands

**Terminal 1 - Backend**:
```bash
source venv/bin/activate
cd api
python -m uvicorn main:app --reload --host 0.0.0.0 --port 5055
```

**Terminal 2 - Frontend**:
```bash
cd frontend
npm run dev
# or
yarn dev
```

**Terminal 3 - Database** (if not using Docker):
```bash
# Already started with Docker above
docker logs -f surreal
```

### Step 6: Verify Everything Works

```bash
# Check API health
curl http://localhost:5055/health

# Check frontend (should return HTML)
curl -I http://localhost:8502

# Check API docs
curl -I http://localhost:5055/docs

# Frontend should be at http://localhost:3000 (dev server)
# Or http://localhost:8502 (production build)
```

---

## 🐛 Troubleshooting Local Setup

### "Connection refused" on port 8502/5055
```bash
# Check what's running on ports
lsof -i :8502
lsof -i :5055
lsof -i :8000

# If occupied, kill the process or use different ports in docker-compose
docker-compose down
```

### "Cannot connect to API" in browser
```bash
# Verify API is running
curl http://localhost:5055/health

# Check if API_URL is set correctly in .env
grep API_URL .env

# Verify frontend can reach API
# Open browser console (F12) and check Network tab
```

### SurrealDB connection issues
```bash
# Check if SurrealDB is running
docker ps | grep surreal

# Check logs
docker logs surreal

# Restart SurrealDB
docker restart surreal
```

### Environment variables not loading
```bash
# Verify .env file exists
ls -la .env

# Check .env format (no extra quotes, proper KEY=VALUE)
cat .env | grep -E "^[A-Z_]+=.*"

# For Docker, rebuild image if .env changed
docker-compose down
docker-compose -f docker-compose.single.yml up -d --build
```

### Python dependency issues
```bash
# Clear cache and reinstall
pip cache purge
pip install --force-reinstall -r requirements.txt

# Or use fresh venv
deactivate
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 🔌 Port Configuration Reference

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| Frontend (Next.js) | 8502 | HTTP(S) | Web UI - what users access |
| API Backend | 5055 | HTTP(S) | FastAPI REST API |
| SurrealDB | 8000 | WS/HTTP | Database (internal, auto-configured) |
| Frontend Dev Server | 3000 | HTTP | Next.js dev (when running `npm run dev`) |

### Changing Ports

If you need different ports, update:

**For Docker Compose**:
```yaml
# docker-compose.single.yml
services:
  open_notebook:
    ports:
      - "9000:8502"  # Access frontend at :9000
      - "6055:5055"  # Access API at :6055
```

**For Manual Environment**:
```bash
# .env
API_URL=http://localhost:6055
# And run API on port 6055:
uvicorn main:app --port 6055
```

---

## 🎯 Next Steps After Setup

### 1. Verify the Installation
- [ ] Open http://localhost:8502 in browser
- [ ] Create a test notebook
- [ ] Upload a PDF or document
- [ ] Try a chat query
- [ ] Check logs for errors: `docker-compose logs`

### 2. Configure Your AI Provider
- [ ] Go to Settings in the UI
- [ ] Select your preferred AI model
- [ ] Test with a simple query
- [ ] Verify API key is valid

### 3. Explore the API
- [ ] Visit http://localhost:5055/docs
- [ ] Explore available endpoints
- [ ] Try a sample API call with `curl`

### 4. Read Documentation
- [ ] Start: `docs/getting-started/introduction.md`
- [ ] User Guide: `docs/user-guide/interface-overview.md`
- [ ] Features: `docs/features/index.md`

---

## 🛠️ Advanced Configuration

### Using Ollama Locally
```bash
# Install Ollama: https://ollama.ai
# Run Ollama on port 11434
ollama serve

# In another terminal, pull a model
ollama pull llama2

# Set in .env:
OLLAMA_BASE_URL=http://localhost:11434
```

### Using LM Studio
```bash
# Download LM Studio: https://lmstudio.ai
# Start the server in LM Studio UI
# Default URL: http://localhost:1234/v1

# Set in .env:
LM_STUDIO_BASE_URL=http://localhost:1234
```

### Enable Debug Logging
```bash
# Add to .env
DEBUG=true
LOG_LEVEL=DEBUG
```

### Reverse Proxy (Nginx Example)
```nginx
upstream api {
    server localhost:5055;
}

upstream frontend {
    server localhost:8502;
}

server {
    listen 80;
    server_name notebook.example.com;

    location /api {
        proxy_pass http://api;
        proxy_set_header Host $host;
    }

    location / {
        proxy_pass http://frontend;
        proxy_set_header Host $host;
    }
}
```

---

## 📊 Health Monitoring

### Check Service Health
```bash
# All services
docker-compose ps

# View logs
docker-compose logs -f

# Follow specific service
docker-compose logs -f open_notebook

# Check API health endpoint
curl -v http://localhost:5055/health

# Check database connectivity
docker exec open_notebook curl http://localhost:8000/health
```

### Performance Monitoring
```bash
# CPU and memory usage
docker stats

# Network connections
docker exec open_notebook netstat -an | grep ESTABLISHED
```

---

## 🔄 Workflow Commands

### Starting Services
```bash
# Start all services
docker-compose -f docker-compose.single.yml up -d

# Or with full logs
docker-compose -f docker-compose.single.yml up
```

### Stopping Services
```bash
# Graceful shutdown
docker-compose down

# With volume cleanup
docker-compose down -v
```

### Restarting
```bash
# Restart one service
docker-compose restart open_notebook

# Rebuild and restart
docker-compose up -d --build
```

### Viewing Logs
```bash
# Real-time logs
docker-compose logs -f

# Last 100 lines
docker-compose logs --tail 100

# Search for errors
docker-compose logs | grep -i error
```

---

## 🌍 Remote Access Setup

To access from another computer on your network:

### 1. Find Your Machine's IP
```bash
# macOS/Linux
ifconfig | grep "inet " | grep -v 127.0.0.1

# Windows
ipconfig
```

### 2. Update Configuration
```bash
# .env - Change localhost to your IP
API_URL=http://192.168.1.100:5055

# Restart services
docker-compose down
docker-compose -f docker-compose.single.yml up -d
```

### 3. Access from Remote Computer
- Browse to: `http://192.168.1.100:8502`
- Check API: `http://192.168.1.100:5055/docs`

### Security Note
⚠️ This setup is **not secure for internet exposure**. Use:
- SSH tunneling for remote access
- VPN for access outside your network
- Reverse proxy with authentication
- See `docs/deployment/security.md` for hardening

---

## 🎓 Learning Resources

### Architecture Understanding
- `DESIGN_PRINCIPLES.md` - Core design philosophy
- `docs/development/api-reference.md` - API structure
- `frontend/README.md` - Frontend architecture

### Contributing
- `CONTRIBUTING.md` - How to contribute
- `docs/development/` - Developer guides
- GitHub Issues for discussion

### Debugging
- API logs: `docker-compose logs -f open_notebook`
- Frontend console: Browser DevTools (F12)
- Database: `docker exec -it surreal surql` for SurrealDB shell

---

## ✅ Setup Completion Checklist

- [ ] All ports available (8502, 5055, 8000)
- [ ] Docker and Docker Compose installed
- [ ] Project cloned/navigated to
- [ ] API keys added to .env
- [ ] Services started successfully
- [ ] Frontend accessible at http://localhost:8502
- [ ] API docs accessible at http://localhost:5055/docs
- [ ] Health check passes: `curl http://localhost:5055/health`
- [ ] Can create a test notebook
- [ ] Can upload a document
- [ ] Can chat with the AI
- [ ] Logs show no errors

---

## 🆘 Getting Help

- **Discord**: https://discord.gg/37XJPXfz2w
- **GitHub Issues**: https://github.com/lfnovo/open-notebook/issues
- **Docs**: Read `docs/troubleshooting/quick-fixes.md`
- **Session ID for Support**: `7aafb1bd-13d3-4198-b1ec-9dfd5a0f3b9d`

---

**Ready to build something amazing?** 🚀

Once setup is complete, pick an enhancement from the roadmap or open an issue to discuss your ideas!

Team Assembly: Nyro (Structure) + JamAI (Harmony) + Aureon (Heart) = 🎯 Execution
