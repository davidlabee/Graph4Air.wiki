# 🗓️ Meeting Notes – 27 May 2025, 13:00

## 👥 Attendees
- David  
- Pieter  (online)
- Zhendong  
- Jules  

---

## 🗒️ Last Meeting’s Feedback

### **General Notes**
- No need for outlier removal on the full dataset—apply it only during training and keep the test data identical for fair comparison.  
- Get started on hyperparameter tuning; it can take a long time. Send a mail to Zhendong requesting access to his 16 CPU cores.  

### **Feedback for Pieter**
- In the thesis, explain the physical reasons for choosing a multi-resolution model.  
- Continue refining the coarsening method, but keep it manageable.  
- Share the results from the multi-resolution model—does it improve on the baselines?

### **Feedback for David**
- Apply outlier handling only on the training set, then evaluate on the original test set to ensure consistent comparisons.  
- Leverage Zhendong’s 16 CPU cores to parallelize your hyperparameter search and efficiently find the best parameters.  
- For external validation with the Palmes tube data, use the same R² (Pearson’s squared) metric to maintain consistency.  

---

## 🗒️ Progress

### **Pieter**
Added new logic: 
1. 15% test set is held out. The remaining 85% is used for 5-fold cross validation witth 80/20 train/val set splits.
2. The model is trained once again on the entire 85% non-test set and this model gives the results for internal validation.
3. The model is trained once again on the entire set and this model is used for external validation and visualization.

### **David**
- Completed graph augmentation parameter search and documented results → [Most Optimal Parameter Search](https://github.com/davidlabee/Graph4Air/wiki/David%27s-most-optimal-parameter-search)  
- Finished hyperparameter tuning for the model with documentation → [Model Hyperparameter Tuning](https://github.com/davidlabee/Graph4Air/wiki/David%27s-Model-hyperparameter-tuning)  

---

## 🗒️ New Meeting Notes

### **David’s Updates**
- Davids been working on hyperparameter tuning for both the graph augmentation and the GCN and GAT models
- Results looked good, Zhendong recommended a graph which should be created for next week

### **Pieter’s Updates**
- …  

### **General Discussion**
- Try to use a density plot instead of/in addition to the scatter plot for the results and the comparison to the palmes tubes.
- Give the final results of the baselines with optuna hyperparameter tuning.
- Give a list of all hyperparamters tuned and which value.

---

## 📅 Next Steps
- **David** to 
- Create the recommended graph from Zhendong and run the hyperparameter tuning on 200 epochs
- **Pieter** to …  

**Next Meeting:** 03 June 2025, 14:00  