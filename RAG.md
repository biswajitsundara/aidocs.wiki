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
