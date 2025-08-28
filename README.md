# Sarcasm Detection Project

This project implements a sarcasm detection model using machine learning techniques. The model is trained on a dataset of headlines and their corresponding sarcasm labels. The primary goal is to classify whether a given text is sarcastic or not.

## Project Structure

- **data/Sarcasm.json**: Contains the dataset used for sarcasm detection, structured in JSON format with relevant fields for training the model.
- **sarcasm.ipynb**: A Jupyter Notebook that implements the sarcasm detection model. It includes data loading, preprocessing, model training using Bernoulli Naive Bayes, and a user input loop for making predictions on new text.

## Setup Instructions

1. Clone the repository to your local machine:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd sarcasm-detection
   ```

3. Install the required packages:
   ```
   pip install pandas numpy scikit-learn
   ```

## Usage

1. Open the `sarcasm.ipynb` notebook in Jupyter Notebook or Jupyter Lab.
2. Run the cells sequentially to load the data, preprocess it, and train the model.
3. After training, you can enter text in the input loop to get predictions on whether the text is sarcastic or not.

## License

This project is licensed under the MIT License.