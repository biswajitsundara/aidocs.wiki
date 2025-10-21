RAG (Retrieval-Augmented Generation) is a way to make large language models (LLMs) give more accurate and relevant answers by letting them look up trusted information outside their training data before replying.
* LLMs are already powerful at tasks like answering questions, writing, or translating text.
* RAG makes them even better by letting them use specific or updated information (such as a company’s internal data) without retraining.
* This makes it a cheaper and smarter way to keep AI answers accurate, relevant, and useful.
* Normal AI models (like GPT) only know what they were trained on — and that knowledge can be `outdated` or `incomplete`
* RAG allows the model to access real, updated information (from your files, websites, or databases) making the answers more accurate and trustworthy.
* Also lets us add new data anytime without retraining the entire model.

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


