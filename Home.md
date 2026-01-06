# Monte Carlo Radiation Shielding Simulator Wiki

Welcome to the comprehensive documentation for the Monte Carlo Radiation Shielding Simulator!

## Quick Navigation

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start Tutorial](Quick-Start)
- [Basic Usage](Basic-Usage)

### Physics & Theory
- [Physics Model Details](Physics-Model)
- [Klein-Nishina Scattering](Klein-Nishina)
- [Cross-Section Data](Cross-Sections)

### Advanced Topics
- [Using NIST Data](Using-NIST-Data)
- [Custom Materials](Custom-Materials)
- [Parallel Processing](Parallel-Processing)
- [Validation & Benchmarking](Validation)

### Reference
- [API Documentation](API-Reference)
- [Configuration Options](Configuration)
- [Code Examples](Examples)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## What is This?

This simulator implements Monte Carlo methods to model gamma photon transport through shielding materials. It's designed for:

- **Students**: Learning radiation transport physics
- **Researchers**: Quick shielding calculations and HVL determination
- **Engineers**: Preliminary shielding design

## Key Features

✅ Physics-based Monte Carlo engine  
✅ Klein-Nishina Compton scattering  
✅ Interactive web interface  
✅ HVL extraction (two methods)  
✅ Energy spectrum analysis  
✅ Export results to CSV

## Quick Example
```python
from simulator import run_simulation
from analysis import compute_hvl

# Run simulation
results = run_simulation(10000, 662, 2.0, 'lead')

# Get transmission
T = sum(1 for r in results if r.outcome == "transmitted") / len(results)
print(f"Transmission: {T:.3f}")
```

## Support

- 📖 Read the [full documentation](Installation-Guide)
- 🐛 Report bugs in [Issues](../../issues)
- ⭐ Star the repo if you find it useful!

---

**Last Updated**: January 2025