# 🗓️ Meeting Notes – 11 June 2025, 10:00

## 👥 Attendees 
- David  (online)
- Pieter  
- Zhendong  (online)
- Jules  

---

## 🗒️ Progress
### **Our Updates** 
- Pieter created a final workflow which we both ran for all our different graphs
  - By doing this we made sure that we both followed exactly the same steps with the same reasoning behind it

Hereby the **Model optimization and evaluation protocol:**
- **Dataset split:** 100% of data  
- **Hyperparameter tuning on 85%:**
  - 100 trials (40 “startup” + 60 “normal”)
  - 3-fold cross-validation per trial (fixed folds)
  - Pruning allowed after each fold
  - Train each fold up to 20 epochs
  - Hyperparameters as in Section 4 (Methodology)
- **With best hyperparameters, 10 independent runs on remaining 15%:**
  - Report mean ± std over 10 runs
  - Early stopping after 50 epochs without improvement
- **Apply the single best model** (from those 10) _without retraining_ to external validation and mapping  

### **David’s Updates** 
- Adjusted the density plots again with the LUR model and mixed effect model predictions as well
![image](https://github.com/user-attachments/assets/4b134e68-91f4-48c3-8abb-155eb5328f3c)
- Davids final scores:
<img width="480" alt="image" src="https://github.com/user-attachments/assets/664bf9d5-cc0c-442f-80aa-b46ed5be46c4" />

<img width="354" alt="image" src="https://github.com/user-attachments/assets/3c5ffabb-0320-417f-9291-91289ec0118f" />

- Finished the first 3 chapters of my thesis and created a design for how I want to structure the final chapters:
Using the following link the thesis can be reviewed (could also send it as an pdf) (Still have to work on the page structure and not all sources are loaded in correctly yet):
https://www.overleaf.com/read/hmyssrdkkcjm#eca374


### **Pieter’s Updates**
- …

---

## 🗒️ New Meeting Notes

### **David’s Updates**
- …

### **Pieter’s Updates**
- …

### **General Discussion**
- …