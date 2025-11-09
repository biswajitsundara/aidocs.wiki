Ollama is a lightweight local runtime that allows us to run large language models (LLMs) directly on the computer
* Ollama is not a Large Language Model (LLM); it is a tool for running LLMs locally on your own machine
* It's designed work with open-source AI models simple, private, and efficient.
* Works on macOS, Windows, and Linux
* Lets us run models like Llama 3, Mistral, Gemma, Phi-3, etc.
* Similar to Docker but for AI models — you pull, run, and manage models locally.

## Features
* Run open-source LLMs entirely on your machine.
* Keeps data private — no external API calls.
* No internet required once models are downloaded.
* Works with popular frameworks and agents (LangChain, LlamaIndex, etc.).
* Ideal for building local AI applications or prototypes.

## System Requirement
* Python 3.10+
* Minimum 10 GB of memory
* Advanced CPU (It needs good amount of CPU usage)

## Installation
* Go to [https://ollama.com](https://ollama.com/)
* Download the ollama based on the OS
* Pull tha llama model `ollama pull llama3.1 `

## Run the llama model
* Using Ollama we can run the llama LLM locally
* The environment variables should be automatically set (if not set it manually)
* Then run the command `ollama run llama3.1`
* Ask any question like "how old is the universe?"

## Show the LLM information
* Type the command `/show info`
```console
 Model
    architecture        llama
    parameters          8.0B
    context length      131072
    embedding length    4096
    quantization        Q4_K_M

  Capabilities
    completion
    tools

  Parameters
    stop    "<|start_header_id|>"
    stop    "<|end_header_id|>"
    stop    "<|eot_id|>"

  License
    LLAMA 3.1 COMMUNITY LICENSE AGREEMENT
    Llama 3.1 Version Release Date: July 23, 2024
```
## How to stop Ollama
```
//Terminate the session
ctrl+c

//Stop all models
ollama stop all

//Stop a model
ollama stop llama3.1

//You will see empty list if nothing is running
ollama ps

//Exit command
/bye
```
## Run Llama models using Ollama
If Ollama is already downloaded and setup in local
* Use the below commands to run llama model
```console
ollama run llama3.2
or
ollama serve
```
If we don't have the models, we can pull from remote
```console
ollama pull llama3.2
ollama pull nomic-embed-text
```
Check the models available in your local
```console
ollama list
```
Once we start llama using ollama, the APIs will be available
```console
//if you open it in browser, it won't open
http://localhost:11434/v1
```

