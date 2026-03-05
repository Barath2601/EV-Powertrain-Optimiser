# EV Powertrain Battery Efficiency Optimizer

A Python-based Model-in-the-Loop (MiL) simulation framework for electric vehicle powertrain modeling with focus on battery efficiency optimization.

## 🎯 Project Goals
- Develop comprehensive EV powertrain simulation for ADAS and EV software validation
- Optimize battery efficiency through intelligent energy management
- Implement MiL/SiL testing capabilities
- Demonstrate automotive software engineering skills

## 🚗 Features
- **Battery Pack Model**: Li-ion battery with SoC estimation
- **Electric Motor Model**: PMSM with efficiency mapping
- **Vehicle Dynamics**: Longitudinal dynamics simulation
- **Drive Cycle Simulation**: WLTP, NEDC, and custom cycles
- **Energy Management System**: Optimized power distribution
- **Efficiency Analysis**: Component-level energy flow visualization

## 📁 Project Structure

```
ev-powertrain-optimizer/
├── src/
│   ├── battery/       # Battery pack models and SoC estimation
│   ├── motor/         # Electric motor models with efficiency maps
│   ├── vehicle/       # Vehicle longitudinal dynamics
│   ├── ems/           # Energy Management System algorithms
│   ├── optimization/  # Optimization algorithms (MPC, DP, etc.)
│   └── utils/         # Helper functions and data processing
├── examples/          # Demo simulations and tutorials
├── data/             # Drive cycle data (WLTP, NEDC, custom)
├── results/          # Simulation outputs, plots, and analysis
├── tests/            # Unit tests for validation
└── docs/             # Technical documentation and theory
```

## 🛠️ Installation (Windows)

```cmd
# Clone repository
git clone https://github.com/BarathKuber/ev-powertrain-optimizer.git
cd ev-powertrain-optimizer

# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

## 🚀 Quick Start
Coming soon in Phase 1...
# Example usage (coming soon)
from src.battery.battery_model import BatteryPack
from src.motor.motor_model import ElectricMotor
from src.vehicle.vehicle_model import Vehicle

# Initialize components
battery = BatteryPack(capacity_ah=75, nominal_voltage=400)
motor = ElectricMotor(max_power=150000, max_torque=310)
vehicle = Vehicle(mass=1800, drag_coefficient=0.28)

# Run simulation
# ... (Phase 1 implementation)

```

## 📊 Development Roadmap
 Project setup and repository initialization

 Phase 1: Basic powertrain model (In Progress)
 Battery pack model with SoC estimation
 Electric motor model with efficiency mapping
 Vehicle longitudinal dynamics
 Drive cycle simulation framework

 Phase 2: Efficiency analysis and visualization
 Component-level efficiency mapping
 Energy flow analysis
 Loss breakdown and optimization opportunities

 Phase 3: Optimization algorithms
 Energy Management System (EMS)
 Regenerative braking optimization
 Thermal management strategies

 Phase 4: Validation & MiL testing
 Model validation with real-world data
 Parameter sensitivity analysis
 MiL simulation framework

 ## 🔧 Technologies Used
Python 3.8+: Core programming language

NumPy: Numerical computations and array operations

Pandas: Data handling and time-series analysis

Matplotlib: Visualization and plotting

SciPy: Optimization algorithms and scientific computing

## 👨‍💻 Author
**Barath Kuber**

## 📄 License
MIT License

## 🤝 Contributing
This is a portfolio project, but suggestions and feedback are welcome!

Note: This project is developed as part of a portfolio to demonstrate automotive software engineering capabilities for ADAS and EV validation roles.

## 📧 Contact
For collaboration or inquiries, please reach out via [LinkedIn](https://www.linkedin.com/in/barath-kuber-a43b5b161/) or [GitHub](https://github.com/Barath2601)
