## Setup Python
There are multiple ways to install python, we are doing with virtual environment
* A virtual environment keeps project dependencies isolated.
* Create a folder lets say `rag-demo`
* Run the below commands
```console
# create environment
python -m venv venv

# activate it
# On Windows:
venv\Scripts\activate

# On macOS/Linux:
source venv/bin/activate
```
* When activated, the terminal will show (venv) before the prompt.
* When you are done, deactivate it `deactivate`

## Install Dependencies
* Run the below commands to install dependencies
```console
pip install python-dotenv 
pip install openai
pip install chromadb 
```
* Save the dependencies so those can be installed later
```console
pip freeze > requirements.txt
```
* This will create the file and store all dependencies/sub dependencies
* For more readability you can manually edit and keep only the 3 dependencies we have installed.
* After this if we install any new package, we can run the freeze command again
```console
pip freeze > requirements.txt
```
* Later when we will clone the repo we just need to do this
```console
python -m venv venv
venv\Scripts\activate   # or source venv/bin/activate
pip install -r requirements.txt
```


