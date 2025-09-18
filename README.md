EEG-Depression-Detection

EEG-Based Depression Detection using SVM & CNN

This project detects depression from EEG signals using two approaches:
- Support Vector Machine (SVM) as the baseline model.
- Convolutional Neural Network (CNN)  as the deep learning model.
It provides a **Tkinter-based GUI** for easy use, enabling dataset upload, training, prediction, and results visualization.
📂 Project Structure:-
├── Dataset
│   ├── Depression_EEG.csv     # Main EEG dataset
│   ├── test_signal.csv        # Sample test dataset
│
├── model
│   ├── history.pckl           # Training history
│   ├── model.json             # Saved CNN architecture
│   ├── model_weights.h5       # Saved CNN weights
│
├── Main.py                    # Main project file (GUI + ML logic)
├── requirements.txt           # Required dependencies
├── run.bat                    # Windows batch script to run the project

Installation
1. Clone the repository or download the project files.  
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. (Optional) You can directly use `run.bat` to start the project.
Running the Project:-
Run the GUI:
```bash
python Main.py
```
or double-click `run.bat`.
🚀 Features:-
- Upload EEG dataset (`Dataset/Depression_EEG.csv`)  
- Feature extraction & preprocessing  
- Train **SVM** model  
- Train or load **CNN** model (saved in `model/`)  
- Predict depression levels from test EEG signals (`Dataset/test_signal.csv`)  
- Visualize accuracy & confusion matrix  
- Compare **SVM vs CNN performance**  

 📊 Workflow (GUI Buttons):-
1. Upload Dataset → Load EEG dataset.  
2. Feature Extraction → Clean and split features & labels.  
3. Run SVM → Train/test baseline classifier.  
4. Run CNN → Train/load CNN deep model.  
5. Predict → Predict depression on new EEG signals.  
6. Graph → Display SVM vs CNN performance.  
7. Exit → Close the GUI. 

🔮 Future Improvements:-

- Integration of **Fusion GANs** for synthetic EEG data generation.  
- More advanced deep learning architectures.  
- Real-time EEG data streaming & classification.  




