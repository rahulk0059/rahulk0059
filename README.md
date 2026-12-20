<!-- Save this as README.md in your profile repo: github.com/rahulk0059/rahulk0059 -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a78bfa,50:6366f1,100:0b0d21&height=160&section=header&text=Rahul%20Kumar&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Data%20Science%20%C2%B7%20AI%20%C2%B7%20Astronomical%20Imaging%20%C2%B7%20Quantum%20ML&descSize=15&descAlignY=60" width="100%" alt="header" />

<div align="center">

[![Typing tagline](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=A78BFA&center=true&vCenter=true&width=720&lines=BSc+Data+Science+%26+AI+%40+IIT+Guwahati+%C2%B7+Class+of+2028;Kaggle+competitor+%C2%B7+working+toward+Grandmaster;I+build+pipelines+that+measure+their+own+errors)](https://github.com/rahulk0059)

![IIT Guwahati](https://img.shields.io/badge/IIT_Guwahati-BSc_DS%26AI_·_2028-6366f1?style=flat-square)
![Kaggle](https://img.shields.io/badge/Kaggle-toward_Grandmaster-a78bfa?style=flat-square&logo=kaggle&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud_Skill_Boost-58_badges-6366f1?style=flat-square&logo=googlecloud&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-Agentic_AI_Foundations_Associate-a78bfa?style=flat-square)
![Microsoft](https://img.shields.io/badge/Microsoft-SQL_AI_Developer_Associate-6366f1?style=flat-square)

</div>

---

## 🧑‍🚀 About me

I'm a Data Science & AI undergraduate at the **Mehta School of Data Science & AI, IIT Guwahati**. I like problems where the answer can be checked against something external: a reference image, a held-out test set, a leaderboard. My projects tend to end with a table of honest numbers rather than a demo.

- 🔭 Building astronomical image-processing pipelines on real **JWST** data
- ⚛️ Exploring hybrid **quantum–classical** neural networks with Qiskit + PyTorch
- 🏆 Competing on **Kaggle**, with a long-term eye on the quantitative-finance track (Jane Street, Optiver, G-Research)
- 🧠 Strongest in Python, SQL, and gradient-boosted models (XGBoost, LightGBM, CatBoost)

---

## 🚀 Featured projects

### 🌌 [JWST Carina Nebula pipeline](https://github.com/rahulk0059/jwst-carina-nebula-pipeline)

<img src="https://raw.githubusercontent.com/rahulk0059/jwst-carina-nebula-pipeline/master/out/color_rgb.png" width="100%" alt="NGC 3324 colour composite from JWST NIRCam: F444W red, F200W green, F090W blue" />

<sub>NGC 3324 (Carina Nebula), built from JWST NIRCam program 2731. R = F444W, G = F200W, B = F090W.</sub>

An independent astrometric reduction pipeline for JWST NIRCam. It reprojects Level-2 exposures onto a shared WCS grid, registers them against each other by star matching, sigma-clips them into deep mosaics, and then **measures itself against NASA's official `i2d` products**.

| | |
|---|---|
| **Scale** | 640 calibrated exposures · 6 filters · all 8 detectors |
| **Best accuracy** | 0.065 px median stellar offset vs. MAST (F187N), 99.3% of ~5,500 stars within 0.5 px |
| **Memory** | Tiled streaming mosaic runs in ~4.5 GB RAM (the naive stack needs ~225 GB) |
| **Quality** | 294 offline tests |

The part I'm proudest of: I found a 0.79 px "convention difference" was actually **my own bug** (no cross-visit registration), fixed it, and rebuilt the validation so the pipeline can't hide that kind of error again.

`Python` `Astropy` `photutils` `reproject` `SciPy` `NumPy`

---

### ⚛️ [Hybrid QNN on MNIST](https://github.com/rahulk0059/hybrid-qnn-mnist)

A PyTorch CNN feeding a Qiskit `EstimatorQNN` (ZZFeatureMap + RealAmplitudes), compared against a **parameter-matched classical twin** over 2 tasks and 3 seeds, with noisy-simulator inference on top.

| Task | Hybrid acc | Classical twin acc |
|---|---|---|
| Binary (digits 0–1) | 100.0% | 99.8% |
| Four-class (digits 0–3) | 96.6% | 97.5% |

Deliberately honest write-up: **no quantum advantage claimed**, simulator-only, validation-only model selection, and the clean test set evaluated exactly once.

`Qiskit` `PyTorch` `Python`

---

### 🔭 [Astro image stacker](https://github.com/rahulk0059/Astro-image-stacker)

Aligns and stacks long-exposure astrophotography frames to pull faint detail out of noise: ORB star alignment, sigma-clipped stacking, background gradient removal, percentile stretch. Tested on North America Nebula frames.

Diagnosed a sigma-clipping runaway (5 iterations on 7 frames was rejecting ~35% of pixels as false outliers). Retuning dropped false rejection to **~2.6%**.

`OpenCV` `NumPy` `Astropy` `SciPy` `rawpy` · MIT licensed

---

### More

- 💧 **[Water quality prediction](https://github.com/rahulk0059/water-quality-prediction)**: machine-learning models for predicting water quality (Jupyter)
- 📷 **AI exam tool**: real-time pipeline that reads phone-camera frames and sends them to LLM APIs (Gemini, Claude), with frame-change detection and cooldown timers to control API calls

---

## 🛠️ Tech stack

[![Tech stack](https://skillicons.dev/icons?i=py,pytorch,sklearn,numpy,pandas,opencv,mysql,jupyter,git,github,docker,gcp,latex&theme=dark)](https://skillicons.dev)

![XGBoost](https://img.shields.io/badge/XGBoost-a78bfa?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-6366f1?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-a78bfa?style=flat-square)
![Qiskit](https://img.shields.io/badge/Qiskit-6366f1?style=flat-square)
![Astropy](https://img.shields.io/badge/Astropy-a78bfa?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-6366f1?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-a78bfa?style=flat-square)

---

## 📜 Certifications & experience

| | |
|---|---|
| 🎓 **Oracle Agentic AI Foundations Associate** | Nov 2026 · scored 98% |
| 🗄️ **Microsoft Certified: SQL AI Developer Associate** | Dec 2026 |
| ⚛️ **Quantum Computing Virtual Internship** (1M1B × AICTE × IBM SkillsBuild) | Nov–Dec 2026 · Qiskit, final project |
| ☁️ **Google Cloud Skill Boost** | 58 skill badges across ML/AI, data, infrastructure and security |
| 🤖 **5-Day AI Agents Intensive** | Kaggle × Google · Dec 2025 |
| 🐍 **Python for Everybody Specialization** | Coursera, University of Michigan |

<details>
<summary><b>⭐ Featured Google Cloud badges</b></summary>
<br>

![BigQuery ML](https://img.shields.io/badge/✅-Create_ML_Models_with_BigQuery_ML-6366f1?style=flat-square)
![Predictive Modeling](https://img.shields.io/badge/✅-Engineer_Data_for_Predictive_Modeling-a78bfa?style=flat-square)
![ML APIs](https://img.shields.io/badge/✅-Use_Machine_Learning_APIs-6366f1?style=flat-square)
![Gemini](https://img.shields.io/badge/✅-Enhance_Gemini_Model_Capabilities-a78bfa?style=flat-square)
![DeepMind](https://img.shields.io/badge/✅-DeepMind:_Train_a_Small_Language_Model-6366f1?style=flat-square)
![GenAI Apps](https://img.shields.io/badge/✅-Develop_GenAI_Apps_with_Gemini_and_Streamlit-a78bfa?style=flat-square)

</details>

---

## 🌠 Currently working on

```text
NOW      ▸ Automated astro-image processing tool: "Siril, but fully scripted and automatic"
           (clean-room Python, a long-term ~18-month build)
NOW      ▸ Extending the JWST pipeline toward a polished full-field colour composite
LEARNING ▸ Andrew Ng  →  fast.ai Parts 1–2  →  Kaggle Learn  →  Hugging Face NLP
GOAL     ▸ Kaggle Grandmaster  ·  quant-finance competitions
```

---

## 📊 GitHub stats

<div align="center">

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=rahulk0059&show_icons=true&theme=tokyonight&bg_color=0b0d21&border_color=6366f1&hide_border=true)](https://github.com/rahulk0059)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=rahulk0059&theme=tokyonight&bg_color=0b0d21&layout=compact&hide_border=true)](https://github.com/rahulk0059)

[![GitHub streak](https://streak-stats.demolab.com?user=rahulk0059&theme=tokyonight&background=0B0D21&hide_border=true)](https://github.com/rahulk0059)

[![Activity graph](https://github-readme-activity-graph.vercel.app/graph?username=rahulk0059&theme=tokyo-night&bg_color=0b0d21&color=a78bfa&line=6366f1&area=true&hide_border=true)](https://github.com/rahulk0059)

</div>

---

## 📫 Let's connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-rahulk0059-0b0d21?style=for-the-badge&logo=github&logoColor=a78bfa&labelColor=6366f1)](https://github.com/rahulk0059)
<!-- Add your own links below, e.g.:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rahul_Kumar-0b0d21?style=for-the-badge&logo=linkedin&logoColor=a78bfa&labelColor=6366f1)](https://www.linkedin.com/in/YOUR-HANDLE)
[![Email](https://img.shields.io/badge/Email-reach_me-0b0d21?style=for-the-badge&logo=gmail&logoColor=a78bfa&labelColor=6366f1)](mailto:YOUR-EMAIL)
-->

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:a78bfa,100:0b0d21&height=120&section=footer" width="100%" alt="footer" />
