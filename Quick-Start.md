# Quick Start Tutorial

Get up and running in 5 minutes!

## Step 1: Launch the App
```bash
cd radiation-shielding-sim
source venv/bin/activate  # Or venv\Scripts\activate on Windows
streamlit run app.py
```

Browser opens at `http://localhost:8501`

## Step 2: Run Your First Simulation

### Single Thickness Mode

1. **Select Material**: Choose "Lead" from sidebar
2. **Select Source**: Choose "Cs-137" (662 keV)
3. **Set Photon Count**: Start with 1,000 for quick test
4. **Set Thickness**: Use slider to select 2.0 cm
5. **Click "Run Simulation"**

**Expected Results** (in ~2 seconds):
- Transmission: ~0.52 ± 0.002
- Interaction depth histogram
- Energy spectrum plot

## Step 3: Extract HVL

### Thickness Sweep Mode

1. Switch to **"Thickness Sweep"** in sidebar
2. Set range: **0.5 to 5.0 cm**
3. Number of points: **10**
4. **Click "Run Thickness Sweep"**

**Expected Results** (in ~20 seconds):
- HVL ≈ 1.9-2.1 cm (for lead at 662 keV)
- Transmission curve plot
- Comparison with theory

## Step 4: Understand the Output

### Metrics Explained

| Metric | Meaning |
|--------|---------|
| **Transmission** | Fraction of photons that passed through |
| **HVL (Interpolation)** | Thickness at which T = 0.5 (direct method) |
| **HVL (Exp Fit)** | HVL from exponential fitting |
| **μ_eff** | Effective attenuation coefficient (cm⁻¹) |

### Reading the Plots

**Depth Histogram**:
- Shows where interactions occur
- Blue bars = Compton scattering
- Orange bars = Photoelectric absorption
- Most interactions near entrance (exponential attenuation)

**Energy Spectrum**:
- Shows transmitted photon energies
- Red line = original source energy
- Shift to lower energies = Compton downscatter

**Transmission Curve**:
- Exponential decay shape
- Simulation (blue dots) vs Theory (green line)
- Simulation > Theory due to scattered photons (build-up)

## Step 5: Try Different Scenarios

### Scenario A: Thin Shield
```
Material: Lead
Energy: 662 keV
Thickness: 0.5 cm
Result: ~85% transmission (minimal shielding)
```

### Scenario B: Optimal Shield (HVL)
```
Material: Lead
Energy: 662 keV
Thickness: 2.0 cm
Result: ~50% transmission (reduces by half)
```

### Scenario C: Thick Shield
```
Material: Lead
Energy: 662 keV
Thickness: 5.0 cm
Result: ~10% transmission (good shielding)
```

### Scenario D: Concrete vs Lead
```
Material: Concrete 
Energy: 662 keV 
Thickness: 5.0 cm 
Result: ~40–50% transmission (weaker shielding compared to lead)
```

**Comparison:**
- Lead at 5.0 cm → ~10% transmission (strong shielding).
- Concrete at 5.0 cm → ~40–50% transmission (weaker shielding).
- Conclusion: Concrete requires much greater thickness to achieve the same attenuation as lead.

---

## Step 6: Advanced Features

### Energy Sweep Mode
```bash
# Example: sweep energies from 100 keV to 2000 keV
python -c "from analysis import energy_sweep; energy_sweep(material='lead', energies=[100,200,400,662,1000,2000])"
