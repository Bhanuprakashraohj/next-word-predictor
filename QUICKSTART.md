# 🚀 Quick Start Guide - Next Word Predictor

## 📌 Setup Instructions

### Option 1: Using PowerShell (Recommended for Windows)
```powershell
# Open PowerShell in the project directory
.\run.ps1
```

### Option 2: Using Batch File
Double-click `run.bat` in the project folder

### Option 3: Manual Installation
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the app
streamlit run app.py
```

## 🎯 After Starting the App

Once the app starts, your browser will open at `http://localhost:8501`

### Features Available:

**Tab 1: 🎯 Predict Next Word**
- Enter any phrase
- Click "🔮 Predict"
- Get the predicted next word with confidence score

**Tab 2: ✍️ Generate Text**
- Enter a starting phrase
- Adjust the slider for word count (1-20)
- Click "✨ Generate"
- Get a complete generated sentence

**Tab 3: ℹ️ About**
- Learn about the model
- See example inputs
- Understand how it works

## 💡 Try These Examples

1. "what are you"
2. "the best way"
3. "i believe in"
4. "never give up"
5. "are you a"

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| "Module not found" error | Run: `pip install -r requirements.txt` |
| Port 8501 in use | Run: `streamlit run app.py --server.port 8502` |
| Model file not found | Make sure all .h5 and .pkl files are in the folder |

## 📱 Next Steps

- Try different input phrases
- Adjust text generation length
- Explore the About section for technical details
- Share results with friends!

---

**Troubleshooting Failed?** Check the README.md file for more detailed instructions.
