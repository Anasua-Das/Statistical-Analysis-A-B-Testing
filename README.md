# Statistical-Analysis-A-B-Testing
An end-to-end A/B testing and customer segmentation project using Python, SciPy, and K-Means clustering to evaluate conversion metrics and user groups.
# 📊 Statistical Analysis: A/B Testing & Customer Segmentation (Python)

An end-to-end data analytics project applying statistical hypothesis testing to validate A/B test results and performing customer segmentation using clustering techniques[cite: 23].

---

## 🛠️ Project Phases & Methodology

* **Phase 1: A/B Test Setup & Exploration** – Loaded and inspected the dataset, checked sample sizes, and verified group randomization and balance between control and treatment groups[cite: 23].
* **Phase 2: Hypothesis Testing & Statistical Analysis** – 
  * Applied the **Chi-Square Test** to evaluate categorical conversion differences between groups[cite: 23].
  * Calculated **Conversion Rates** and percentage lift for the treatment variant[cite: 23].
  * Computed **95% Confidence Intervals** using standard error and z-scores for proportions[cite: 23].
* **Phase 3: Customer Segmentation & Clustering** – 
  * Implemented feature scaling using `StandardScaler`[cite: 23].
  * Applied **K-Means Clustering** (`n_clusters=3`) to segment users based on their activity and conversion status[cite: 23].
  * Visualized customer segments using distribution bar plots and scatter plots[cite: 23].

---

## ⚠️ Assumptions & Statistical Limitations

* **Assumptions:** Assumed proper randomization without selection bias, independence of user conversion events, and spherical cluster variance in K-Means[cite: 23].
* **Limitations:** Large overall sample size (~294k records) with a relatively low conversion rate (~12%); dataset lacks rich multi-dimensional behavioral features (such as time spent or click-through rates)[cite: 23].

---

## 🚀 Tools & Libraries
* **Language:** Python[cite: 23]
* **Libraries:** Pandas, NumPy, SciPy, Scikit-Learn, Matplotlib, Seaborn[cite: 23]

---

## 👩‍💻 Developed By
* **Anasua Das**  
* 📧 Email: anasua.das46@gmail.com
