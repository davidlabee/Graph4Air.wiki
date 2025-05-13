# 🗓️ Meeting Notes – 29 April 2025, 14:00

## 🗒️ Last Meeting’s Feedback

### **Feedback for Pieter**
- Confirm current aggregation method “works well enough” for initial experiments.
- Check the stats (distribution) of the current aggregation and try other options.
- Think about alternative graph construction with Highway segments separate from the rest.

### **Feedback for David** 
- **Parallelize** the similarity-computation function.  
- Instead of leaving nodes out, try to compute similarity across **all** node pairs.

### **General Notes**
- Continue **refining baseline** GAT/GCN architectures and document choices in the wiki.  
- **External validation**: Use Palmes tube data for final validation—and possibly include in training.  
- **Evaluation Metrics**: Report PearsonR, MAE and RMSE.
- **Dataset Imbalance**: Highway segments dominate; consider penalizing over-represented classes in the loss.

---

## 🗒️ Progress since last meeting

### **Pieter**
- Added all features to the baseline models.
- Created function for handling missing target(NO2) values in baseline graph construction -> [[Baseline Graph Design]]
- Organized all the code in different notebooks
   - Data exploration
   - Baseline Graph
   - Basic GNN models
   - Multi Resolution model
- updated wiki -> [[Baseline Model Architecture]]
- first trials with multi-scale GNN look promising
- created scoreboard -> [[Scoreboard]]

### **David**
- Created a little different graph augmentation method
- Will present the first testing results and working of the new graph augmentation method

---

## 🗒️ New Meeting Notes

### **General Notes**
- ...

### **Feedback for Pieter**
- ...

### **Feedback for David**
- ...

---

**Next Meeting:** TBD 