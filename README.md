# mini-rag

This is minimal implementation of the RAG model for question answering.

## Requirements

- Python 3.8 or later

#### Install python using MiniConda
1. Download and install MiniConda from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install)

2.create a new environment using the following command:
``` bash
$ conda create -n mini-rag-app python=3.8
```

3. Activate the environment:
``` bash
$ conda activate mini-rag-app
```

## Installations

### Install the required packages

``` bash
$ pip install -r requirements.txt
```
### setup the environment variables

```bash
$cp .env.example .env
```

set your environment variables in the `.env` file. like `'OPENAI_API_KEY'` value.


## Run the FastAPI server

```bash
$ uvicorn src.main:app --reload --host 0.0.0.0 --port 5000
```
## Postman Collection

Download the Postman collection from [here](/assets/MiniRag-Collection.postman_collection.json).

