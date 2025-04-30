This project needs to be running under Laragon or XAMPP application.

# Installation

Run these commands through Visual Studio Code's PowerShell Terminal

### Step 1: Install dependencies.
`pip install fastapi uvicorn scikit-learn numpy`

### Step 2: Run the FastAPI server.

Once the dependencies is installed, create another terminal as it will turn into uvicorn terminal.

You have to execute this commands every time you re-launch Visual Studio Code.

`cd fastapi`

`python -m uvicorn main:app --host localhost --port 8000 --reload`

# Usage Instructions

### After starting the server, you can test the FastAPI

- Open the API docs at: http://localhost:8000/docs

- Send a POST request to /predict-nps with JSON body by expanding this tab:
![image](https://github.com/user-attachments/assets/753c8b92-f204-4553-8a09-1ca1b9b004e8)

- Press Try it out button to be able to modify the values below:
![image](https://github.com/user-attachments/assets/30e4b3a5-1ea1-4fff-b830-a4e6bbf87a7e)

- By pressing the execute button, it will show the expected result:
![image](https://github.com/user-attachments/assets/ae7f004c-6a20-4590-beb0-2ff54d4f1f7a)

### To run the system with a web functionality

Enter this command through powershell terminal

`bin/cake server`

Direct to this [link](http://localhost:8765/nps/) after the CakePHP is successfully running.

# Machine Learning Model
Model Used: Logistic Regression

Training Data: 40 labeled samples of 3-dimensional sentiment data

### Sample Training Data:

![image](https://github.com/user-attachments/assets/9abc6cff-79ff-4864-abad-9d23865d2207)

### Each datasets has 3 parameters:

- First number is positive.

- Second number is neutral.

- Third number is negative.

### Label parameter:

- 1 means Endorsed.

- 0 means Not Endorsed.

You can add more datasets by adding more array list.
