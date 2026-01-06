# Installation Guide

Complete installation instructions for all platforms.

## System Requirements

### Minimum Requirements
- **OS**: Windows 10, macOS 10.14+, or Linux
- **Python**: 3.8 or higher
- **RAM**: 4 GB
- **Storage**: 500 MB

### Recommended
- **Python**: 3.10+
- **RAM**: 8 GB or more (for large simulations)
- **CPU**: Multi-core processor

## Installation Methods

### Method 1: Virtual Environment (Recommended)

#### Windows
```bash
# 1. Clone repository
git clone https://github.com/limhueywen/radiation-shielding-sim.git
cd radiation-shielding-sim

# 2. Create virtual environment
python -m venv venv

# 3. Activate
venv\Scripts\activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Test installation
python -c "import streamlit; print('✓ Installation successful!')"

# 6. Run app
streamlit run app.py
```

#### macOS / Linux
```bash
# 1. Clone repository
git clone https://github.com/limhueywen/radiation-shielding-sim.git
cd radiation-shielding-sim

# 2. Create virtual environment
python3 -m venv venv

# 3. Activate
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Test installation
python -c "import streamlit; print('✓ Installation successful!')"

# 6. Run app
streamlit run app.py
```

### Method 2: Conda
```bash
# 1. Clone repository
git clone https://github.com/limhueywen/radiation-shielding-sim.git
cd radiation-shielding-sim

# 2. Create environment
conda create -n radshield python=3.10
conda activate radshield

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run app
streamlit run app.py
```

### Method 3: Docker (Advanced)
```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

Build and run:
```bash
docker build -t radshield .
docker run -p 8501:8501 radshield
```

## Troubleshooting Installation

### Issue: "Command 'python' not found"

**Solution**: Use `python3` instead of `python`:
```bash
python3 -m venv venv
```

### Issue: "pip: command not found"

**Windows**:
```bash
python -m pip install --upgrade pip
```

**macOS/Linux**:
```bash
python3 -m pip install --upgrade pip
```

### Issue: "Permission denied" (macOS/Linux)

**Solution**: Add `--user` flag:
```bash
pip install --user -r requirements.txt
```

### Issue: SSL Certificate Error

**Solution**: Upgrade pip and certifi:
```bash
pip install --upgrade pip certifi
```

### Issue: Streamlit won't start

**Check port 8501** is not in use:
```bash
# Find process using port 8501
lsof -i :8501  # macOS/Linux
netstat -ano | findstr :8501  # Windows

# Kill process if needed
kill -9 <PID>  # macOS/Linux
taskkill /PID <PID> /F  # Windows
```

## Verifying Installation

Run these commands to verify everything works:
```bash
# Test Python version
python --version
# Should be 3.8 or higher

# Test imports
python -c "import numpy, scipy, matplotlib, pandas, streamlit"
# Should complete without errors

# Test simulator
python -c "from simulator import run_simulation; print('✓ Simulator OK')"

# Test analysis
python -c "from analysis import compute_hvl; print('✓ Analysis OK')"

# Test physics
python -c "from physics import CrossSections; print('✓ Physics OK')"
```

## Next Steps

✅ Installation complete!

Now try:
1. [Quick Start Tutorial](Quick-Start)
2. [Basic Usage Guide](Basic-Usage)
3. [Understanding the Physics](Physics-Model)

---

Need help? Open an [issue](../../issues) or check [Troubleshooting](Troubleshooting).