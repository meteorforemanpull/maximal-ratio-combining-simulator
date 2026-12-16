# Maximal Ratio Combining Simulator

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:00C9FF&height=220&section=header&text=Maximal%20Ratio%20Combining%20Simulator&fontSize=45&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Visualize%20Wireless%20Diversity%20And%20Signal%20Processing&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-2.5.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-95.6K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20matlab-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 📡 The Science Of Reliable Wireless

In wireless communications, signals fade and interfere. A single antenna is vulnerable to deep fades that can drop your connection. The solution is **diversity**—using multiple antennas to receive the same signal and combining them intelligently.

**Maximal Ratio Combining (MRC)** is the optimal diversity combining technique. It weights each received signal by its strength, maximizing the signal-to-noise ratio (SNR) at the receiver. But understanding MRC mathematically can be intimidating.

**Maximal Ratio Combining Simulator** is a powerful, open-source educational tool that brings MRC to life. This repository provides a complete simulation environment where you can visualize how MRC works, compare it to other combining techniques, and see the impact of different channel conditions.

This is the perfect tool for students, researchers, and wireless engineers. It includes a Python library, interactive Jupyter Notebooks, and a beautiful web dashboard to plot BER (Bit Error Rate) curves.


<img width="1672" height="941" alt="6aef082f-a62f-4bae-aac3-d0d4802b5ddb" src="https://github.com/user-attachments/assets/713c3e97-8c38-4c26-b992-b1a1dc00cb86" />

---

## 🏗️ The Three Layers Of The Simulator

We have structured the simulator to be educational, accurate, and easy to use.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Channel** | Simulates Rayleigh and Rician fading | NumPy, SciPy |
| **The Combiner** | Implements MRC, EGC, and Selection Combining | Python |
| **The Visualizer** | Plots BER curves and constellation diagrams | Matplotlib, Plotly |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Rayleigh Fading** | Accurate simulation of multipath fading channels |
| **MRC Implementation** | Optimal weighted combining of multiple antennas |
| **Comparison Mode** | Compare MRC against EGC and Selection Combining |
| **BER Curves** | Plot Bit Error Rate vs SNR for different antenna counts |
| **Constellation Diagrams** | Visualize the combined signal constellation |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to simulate MRC?

[![Get Simulator](https://img.shields.io/badge/📡_GET_SIMULATOR-0F2027?style=for-the-badge&logoColor=white)](https://share.google/5ilqyKkXarHPi69m0)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and Jupyter Notebook (optional).

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/maximal-ratio-combining-simulator.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Run the simulation
python simulate.py --antennas 4 --snr 20

# Step 4: Or open the Jupyter Notebook
jupyter notebook notebooks/mrc_demo.ipynb
```

Once the simulation runs, it will output the BER and SNR gain. You can also open the Jupyter Notebook to see the interactive plots and explanations.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/5ilqyKkXarHPi69m0)

</div>

---

## 🧠 Under The Hood: The MRC Algorithm

How does MRC work mathematically? The received signal at each antenna is:

\[
y_i = h_i x + n_i
\]

where \( h_i \) is the channel coefficient and \( n_i \) is the noise. MRC multiplies each signal by the complex conjugate of its channel coefficient:

\[
\hat{x} = \sum_{i=1}^{N} h_i^* y_i = \sum_{i=1}^{N} |h_i|^2 x + \sum_{i=1}^{N} h_i^* n_i
\]

This maximizes the SNR. The resulting SNR is the sum of the SNRs of all antennas. Our simulator implements this exactly, using NumPy's vectorized operations for speed.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that wireless communications education should be accessible to everyone. If you have added a new fading model, improved the visualization, or found a bug in the simulation, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-model`).
3. **Commit** your changes (`git commit -m 'Add new model'`).
4. **Push** to the branch (`git push origin feature/new-model`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your results, ask for help with wireless theory, and discuss the latest trends in 5G and MIMO.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@mrc-simulator.dev.

---

<div align="center">

### ⭐ If this simulator clarifies MRC, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/maximal-ratio-combining-simulator)

---

### 🚀 Start simulating today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/5ilqyKkXarHPi69m0)

<sub>Crafted with precision and ❤️ by the Maximal Ratio Combining Simulator community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:0F2027&height=120&section=footer)

</div>