### Initial Setup

Ubuntu 18.04

Tesla V100

Using python 3.8 (via apt-get install python3.8)

Remember to upgrade pip


```
sudo apt update
sudo apt-get install build-essential,python3.8,python3.8-dev,python3.8-venv
```

### Python environments

We use venv as in this tutorial: https://docs.python.org/3/tutorial/venv.html

The virtual environment lives in the env folder.  (Not committed)

We run: `pip freeze > requirements.txt` 