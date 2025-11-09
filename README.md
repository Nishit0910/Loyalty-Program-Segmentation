# 🧠 Customer Segmentation & Loyalty Reward Optimization using K-Means Clustering

## 🎯 Objective
Design a **data-driven loyalty program** to segment customers and optimize reward allocation within a fixed marketing budget using unsupervised learning.

---

## 🧰 Tech Stack
- **Programming:** Python  
- **Libraries:** Pandas, Scikit-Learn (K-Means), Matplotlib, Seaborn  

---

## 🚀 Approach

1. **Data Preparation & Aggregation**  
   - Processed and aggregated multi-million-row transaction data (`customer_id`, `txn_amount`, `txn_date`)  
   - Derived customer-level metrics such as **total spend** and **purchase frequency**

2. **Customer Segmentation using K-Means**  
   - Applied **K-Means clustering** to group customers into **Low**, **Medium**, and **High-value** segments  
   - Features normalized using `StandardScaler` for unbiased clustering  

3. **Reward Assignment & ROI Validation**  
   - Assigned **tier-based rewards** dynamically based on customer segments  
   - Validated the model using pilot experiment data by calculating **ROI**:  

     \[
     ROI = \frac{sales - discount\_amount}{discount\_amount}
     \]

4. **Budget Optimization**  
   - Implemented a **budget-scaling mechanism** to ensure total rewards fit within a **$240K** marketing cap  

5. **Visualization & Insights**  
   - Created **histograms** and **boxplots** to visualize:  
     - Transaction amount distribution  
     - Cluster-wise spending behavior  

---

## 📊 Key Visuals
- Distribution of transaction amounts  
- Total spend per customer  
- Cluster-wise spend segmentation  

---

## 💡 Impact
- Enabled **data-backed customer segmentation** and **optimized reward allocation**  
- Improved **marketing efficiency** and ensured **ROI-positive loyalty campaigns**

---

## 📁 Files
- `data_transaction_validation_v2.csv` — Transaction data  
- `data_pilot_experiment_validation.csv` — Pilot experiment data  
- `loyalty_recommendations.csv` — Final customer-level recommendations  
- `loyalty_recommendations_with_pilot.csv` — ROI validation output  

---

## 🧩 Next Steps
- Integrate demographic or behavioral features for deeper segmentation  
- Automate ROI recalculation for new reward strategies  
- Deploy model via a dashboard for marketing insights  

---

## 📈 Author
**Nishit Shukla**  
_Data Science & Analytics Enthusiast_  
🔗 [LinkedIn](https://www.linkedin.com/in/nishitshukla/) | [GitHub](https://github.com/Nishit0910)
