# Economic System Justification and Charitable Giving: Evidence from a Dictator Game

**Author:** Narayanan Puthillam
**Date:** May 2022

---

### **Abstract**

*This repository contains the dissertation and all associated materials for my Post-Graduate Diploma in Economics. The research investigates the relationship between an individual's belief in the fairness of the economic system and their propensity for charitable giving. This was tested experimentally using a modified dictator game.*

---

### **Repository Contents**

This repository includes the following files:

*   `dissertation.pdf`: The full, final version of the dissertation paper.
*   `analysis.R`: The R script used for all statistical analysis and data visualization presented in the paper.
*   `data.xlsx`: The raw, anonymized data collected from the dictator game experiment.

---

### **Methodology Overview**

The study was conducted using a dictator game where participants were asked to divide a sum of money between themselves and a charity. Before the game, participants' beliefs in economic system justification were measured using a standardized questionnaire. The R script in this repository performs the statistical analysis to test the hypothesis that higher system justification correlates with lower charitable donations.

---

### **How to Reproduce the Analysis**

To replicate the results from this paper, please follow these steps:

1.  **Prerequisites:**
    *   Ensure you have R and RStudio installed.
    *   The following R packages are required: `readxl`, `dplyr`, `ggplot2`, `lme4`. You can install them with the command: `install.packages(c("readxl", "dplyr", "ggplot2", "lme4"))`

2.  **Running the Analysis:**
    *   Set your working directory in R to the location of these files.
    *   Open and run the `analysis.R` script. The script will load the `data.xlsx` file, perform the statistical tests, and generate the plots used in the dissertation.

---

### **Key Findings**

The analysis found a statistically significant negative correlation between economic system justification and the amount donated to charity. This suggests that individuals who strongly believe the economic system is fair are, on average, less likely to engage in altruistic economic behavior.

---

### **Contact**

For any questions about this research, please feel free to reach out to me at puthillamnarayanan@gmail.com
