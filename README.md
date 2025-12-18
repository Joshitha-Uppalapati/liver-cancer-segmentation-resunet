# Liver Cancer Detection using ResUNet

This repository presents my published research on automated liver and tumor segmentation from CT scans using a cascaded Residual U-Net (ResUNet) architecture.  
The work reflects my interest in applied machine learning research, computer vision, and building reliable deep learning systems for real-world medical imaging problems.

---

## 📄 Publication

**Experimental Investigations to Detection of Liver Cancer Using ResUNet**  
Joshitha Sai Uppalapati et al.  
*Traitement du Signal*, Vol. 40, No. 5, October 2023

🔗 DOI: https://doi.org/10.18280/ts.400548  
📄 Full paper: [PDF](./Liver_Cancer_Detection_ResUNet.pdf)

---

## 🚀 Key Contributions & Results

- Designed a **cascaded ResUNet pipeline** to first segment the liver region and subsequently detect tumors from CT scans.
- Applied **medical image preprocessing and augmentation** techniques to improve robustness on limited labeled data.
- Evaluated on the **3D-IRCADb01 CT dataset**, a standard benchmark for liver tumor analysis.
- Achieved **99.4% liver segmentation accuracy** and **98.1% true value accuracy**, demonstrating strong performance over baseline U-Net models.

---

## 🔍 Research Motivation

- Accurate liver tumor segmentation from CT scans is critical for treatment planning and clinical monitoring, yet remains challenging due to low contrast, irregular tumor shapes, and limited labeled data.
- This work explores how architectural choices and preprocessing strategies can improve segmentation robustness under real-world medical imaging constraints.

---

## 👤 My Role & Research Approach

- Led model design decisions, including adopting a cascaded ResUNet architecture over standard U-Net.
- Worked on data preprocessing and augmentation strategies to address class imbalance and improve generalization.
- Analyzed model failures and limitations, particularly for small tumor regions, and documented their impact on performance.
- Interpreted experimental results and translated findings into a peer-reviewed publication.

---

## 🧠 Technical Focus

- Deep learning–based semantic segmentation  
- Residual U-Net (ResUNet) architectures  
- Medical CT image preprocessing and augmentation  
- Performance evaluation using Dice coefficient, accuracy, and confusion matrices

---

## 📊 Observations & Limitations

- Cascaded ResUNet significantly improved segmentation quality compared to single-stage approaches.
- Tumor detection performance degrades for **very small lesions**, highlighting a known challenge in CT-based medical imaging.
- Results emphasize the importance of architectural choices and preprocessing in clinical ML applications.
- The project reinforced a research-driven approach to model design, evaluation, and failure analysis that translates well to applied ML and research engineering roles.

---

## 📌 Notes

This repository documents the **published research contribution**.  
Source code and datasets are not included due to **licensing and academic constraints**, but the methodology and results are fully described in the paper.
