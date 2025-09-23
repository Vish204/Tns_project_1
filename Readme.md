Manufacturing Output Predictor
An interactive Streamlit application for predicting manufacturing parts output using a trained machine learning model and displaying key data insights.


Repository Contents

app.py	                                    Main Streamlit app containing both frontend (UI) and backend (prediction logic).
main.py	                                    Backend logic only (for API/internals; not used for deployed app).
model.pkl	                                Trained machine learning model (scikit-learn, used for prediction).
preprocessor.pkl	                        Preprocessing pipeline for input data (scaling, encoding, etc.).
model_info.json	Metadata:                   model type, training date, features, and evaluation metrics.
requirements.txt	                        List of all Python dependencies required to run the app.
manufacturing_dataset_1000_samples.csv	    Sample dataset for training/example predictions.
Manufacturing Equipment Output Prediction.ipynb	   Jupyter Notebook with the complete ML workflow (EDA, training, and evaluation).


Setup & Local Run Instructions

1. Clone the repository
git clone https://github.com/<your-username>/TNS_PROJECT_1.git
cd TNS_PROJECT_1

2. Create and activate a virtual environment (Recommended)
python -m venv myenv
# On Windows:
myenv\Scripts\activate

3. Install dependencies
pip install -r requirements.txt

4. Run the Streamlit app
streamlit run app.py


The app will automatically open in your browser.

Use sliders and dropdowns to make single predictions, or upload a CSV for batch predictions.

Switch to "Data Analysis" for visualizations and optimization tips.



Notes
For deployment: Only app.py is required (it includes both backend and frontend; supports direct deployment on Streamlit Cloud).

Notebooks and .csv: The notebook (.ipynb) and dataset file (.csv) are provided for transparency, retraining, and exploratory analysis—they are not used for predictions at runtime.

Model Files: Ensure model.pkl, preprocessor.pkl, and model_info.json are present in your working directory for the app to function.


Enjoy exploring your manufacturing output predictions!



Used Render.com Cloud service for Deployment
Deployed on: https://tns-project-1.onrender.com

It will go in sleep mode after 15 minutes of activation, since no traffic
Mail/message me to start the web service 