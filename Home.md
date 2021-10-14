### Initial Setup

Ubuntu 18.04

Tesla V100

Using python 3.6

Remember to upgrade pip


```
sudo apt update
sudo apt-get install build-essential,python3.X,python3.X-dev,python3.X-venv
```

## CUDA

Follow instructions per OS:
https://cloud.google.com/compute/docs/gpus/install-drivers-gpu#ubuntu-driver-steps

### Python environments

We use venv as in this tutorial: https://docs.python.org/3/tutorial/venv.html

The virtual environment lives in the env folder.  (Not committed)

We run: `pip freeze > requirements.txt` 