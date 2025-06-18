# 🗓️ Meeting Notes – 18 June 2025, 10:15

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
- **Hyperparameter tuning on 100% of the labeled data:**
  - 100 trials (40 “startup” + 60 “normal”)
  - 3-fold cross-validation per trial (fixed folds)
  - Pruning allowed after each fold
  - Train each fold up to 20 epochs
- **With best hyperparameters, 10-fold cross validation, also on 100% of the labeled data:**
  - Report mean ± std (internal validation)
  - Early stopping after 50 epochs without improvement with a maximum of 2500 epochs
- **Final model training:**
  - Retrain the model once more on 100% of the labeled data.
  - Using the best hyperparameters found in tuning.
  - Early stopping after 50 epochs without improvement with a maximum of 2500 epochs
  - Predicts once for all labeled and unlabeled segments. 
  - Predictions are used for external validation and map visualization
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

![Attention Weights Plot](https://github.com/user-attachments/assets/8b984979-65b3-4c85-834f-3b9b7b2459ed)

![image](https://github.com/user-attachments/assets/8e84cc39-6c60-43ac-81b9-9ee7841edb33)

![Density_plots_predictions_gcn](https://github.com/user-attachments/assets/cb330ac5-0f21-41d3-8729-5551898be8aa)

![Density_plots_predictions](https://github.com/user-attachments/assets/84007715-af09-466a-ba85-0a5e3f41b776)

![zoomed_rf_k2](https://github.com/user-attachments/assets/33b8aac8-4f10-4723-b542-3ef860f7585d)

 - next steps: receptive field plots.

---

## 🗒️ New Meeting Notes

### **David’s Updates**
- …

### **Pieter’s Updates**
-

### **General Discussion**
- …