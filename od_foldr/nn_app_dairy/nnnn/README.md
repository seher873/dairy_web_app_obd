# 🐄 Dairy Entry App

## Overview
This Streamlit application helps manage daily dairy records for customers, allowing for easy entry, viewing, editing, and reporting of milk collection data.

## Features
*   **Add New Entries**: Quickly add new dairy records with details such as customer name, date, shift, mound, kg, rate, mandi rate, average rate, remaining amount, paid amount, bandi, rent, commission, and total.
*   **View & Edit Records**: View all historical records for a customer and easily edit or delete individual entries.
*   **Milkman Calculations**: Displays various calculated fields like Mandi Rate, Average Rate, Remaining Amount, Paid Amount, Bandi, Rent, Commission, and Total.
*   **Monthly Reports**: Generate monthly summaries of records for specific customers.
*   **PDF Export**: Export individual or monthly records to PDF format, including a customizable logo.

## Data Fields
The application tracks the following fields for each record:
*   `Customer Name`: Name of the customer.
*   `Date`: Date of the record.
*   `Shift`: Morning or Evening.
*   `Mound`: Quantity in 'Mound' units.
*   `Kg`: Quantity in 'Kilograms'.
*   `Rate`: Rate per unit (optional).
*   `Mandi Rate`: Market rate.
*   `Average Rate`: Calculated average rate.
*   `Remaining Amount`: Outstanding amount.
*   `Paid Amount`: Amount already paid.
*   `Bandi`: A specific charge/deduction.
*   `Rent`: Transport charge for coming and going.
*   `Commission`: Commission amount.
*   `Total`: Total calculated amount.

## Setup and Installation

### Prerequisites
*   Python 3.7+
*   pip (Python package installer)

### Installation
1.  **Clone the repository (or download the files):**
    ```bash
    git clone https://github.com/seher873/streamlit_app_dairy.git
    cd streamlit_app_dairy/nn_app_dairy/nnnn
    ```
    (Note: If you downloaded the files, navigate to `C:\\Users\\computer lab\\Desktop\\od_foldr\\nn_app_dairy\\nnnn\` directly.)

2.  **Install the required Python packages:**
    ```bash
    pip install -r requirements.txt
    ```

### Running the Application
1.  **Navigate to the project directory:**
    ```bash
    cd "C:\\Users\\computer lab\\Desktop\\od_foldr\\nn_app_dairy\\nnnn\\"
    ```
    (Ensure your terminal prompt shows this directory.)

2.  **Run the Streamlit app:**
    ```bash
    streamlit run app.py
    ```
    The application will open in your default web browser (usually at `http://localhost:8501`).

## PDF Export
*   PDF reports are generated into an `exports/` subdirectory within the project folder.
*   These `exports/` directory and all `.pdf` files are configured to be ignored by Git via the `.gitignore` file, preventing them from being pushed to the remote repository.
*   The PDF includes a customizable logo (`logo.jpeg`) which should be placed in the same directory as `app.py`.

## Git Repository Setup (Important for your specific setup)
If you are setting up Git for this project:
1.  Ensure you have **manually deleted any previous `.git` folders** from higher-level directories (e.g., `C:\\Users\\computer lab\\Desktop\\od_foldr`).
2.  Initialize Git **inside this project directory**: `C:\\Users\\computer lab\\Desktop\\od_foldr\\nn_app_dairy\\nnnn\\`
    ```bash
    git init
    ```
3.  Ensure your `.gitignore` file in this directory contains:
    ```
    exports/
    *.pdf
    ```
4.  Add and commit your files:
    ```bash
    git add .
    git commit -m "Initial commit of dairy application with rent field, PDF logo fix, and gitignore"
    ```
5.  Set your remote and push (replace `YOUR_GITHUB_USERNAME` and `YOUR_REPOSITORY_NAME`):
    ```bash
    git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git
    git branch -M main
    git push -u origin main
    ```

---