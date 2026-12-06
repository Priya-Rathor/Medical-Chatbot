# Medical Chatbot

A chatbot that answers medical questions using a medical reference book as its source, so the answers come from the book rather than only from what the model already knows.

## How it works

- `store_index.py` loads the PDF in `data/`, splits it into chunks, embeds them and uploads them to a Pinecone index. You only need to run it once.
- `app.py` is a Flask app with a simple chat page. Each question is matched against the Pinecone index, and the closest passages go to the LLM along with the prompt in `src/prompt.py`.

## Running it

Add your Pinecone key and environment to a .env file first (the variable names are in `store_index.py` and `app.py`). Then:

~~~bash
pip install -r requirements.txt
python store_index.py
python app.py
~~~

Open the address Flask prints and start asking questions.

This is a learning project. Don't use it for real medical advice.
