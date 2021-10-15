### Initial Setup

Ubuntu 18.04

Tesla V100

Using python 3.6

Remember to upgrade pip


```
sudo apt update
sudo apt-get install build-essential python3.X python3.X-dev python3.X-venv
```
## Jupyter

Jupyter setup (port 5000) (current external address: 35.239.151.173)
https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address
https://towardsdatascience.com/running-jupyter-notebook-in-google-cloud-platform-in-15-min-61e16da34d52

## CUDA

Follow OS specific instructions:
https://www.tensorflow.org/install/gpu


### Python environments

We use venv as in this tutorial: https://docs.python.org/3/tutorial/venv.html

CREATE THE VENV USING THE DESIRED PYTHON VERISON

The virtual environment lives in the env folder of the repo.  (Not committed)

We run: `pip freeze > requirements.txt` 


### Random

ln -s /usr/local/cuda-11.0/targets/x86_64-linux/lib/libcusolver.so.11 /home/nathanielbarshay/automl/efficientdet/env/lib/python3.6/site-packages/tensorflow/python/libcusolver.so.11