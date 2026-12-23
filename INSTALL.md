# Dependencias

Python 3.8–3.11 de 64 bits y Jupyter Notebook. Se recomienda Python 3.11.
TensorFlow 2.12.1 no ofrece paquetes para Python 3.12 o superior ni para
macOS con Apple Silicon; estas instrucciones requieren Linux, Windows o
macOS con procesador Intel compatibles con esa versión.

Linux:

    $ sudo apt install python3 ffmpeg

Mac:

    $ brew install python@3.11

Backend para librosa: ffmpeg u otro

Windows:
    Procedimiento similar


## Dependencias generales

Crear un entorno con una de las versiones de Python indicadas (en Windows,
usar `py -3.11` y activar con `.venv\Scripts\activate`):

    $ python3.11 -m venv .venv
    $ source .venv/bin/activate
    $ python -m pip install --upgrade pip
    $ python -m pip install -r requirements.txt jupyter

`requirements.txt` contiene únicamente dependencias instalables con pip.
Las dependencias del sistema y la compilación de SMS Tools se describen abajo.

Librosa: Para manejar lectura/escritura de audio y STFT (https://github.com/librosa/librosa)
Numpy: manejo de matrices, plot, etc.
Jupyter Notebook: https://jupyter.org/install


## TensorFlow

Se fija TensorFlow 2.12.1 para corregir las 47 alertas de Dependabot existentes,
incluida [CVE-2023-33976](https://github.com/advisories/GHSA-gjh7-xx4r-x345),
que requiere como mínimo esta versión. También conserva Keras 2, utilizado
por `CNN-Style-Transfer-Demo-TFv2.ipynb` para construir grafos y calcular gradientes.

Las notebooks de `TF1-oldversion/` son material histórico y requieren una
migración para ejecutarse con TensorFlow 2. El Dockerfile basado en Ubuntu 19.04
también es histórico: su Python 3.7 no permite instalar estas dependencias.


## SMS Tools lite

Librería para realizar la transformación SMS (Spectral Modelling Synthesis) que separa en sinusoides y residuo.

Original: https://github.com/MTG/sms-tools

Ubuntu:

    $ sudo apt-get install python-dev ipython python-numpy python-matplotlib python-scipy cython
    $ pip install --no-use-wheel --no-cache-dir Cython h5py #fix ubuntu 18.04

Mac:

    $ pip install ipython numpy matplotlib scipy cython

Both:

    $ git clone --depth=1 https://github.com/hordiales/sms-tools-lite
    $ cd sms-tools-lite/software/models/utilFunctions_C
    $ python3 compileModule.py build_ext --inplace

### (optional) Essentia (http://essentia.upf.edu/)

    $ git clone https://github.com/MTG/essentia.git

You can install those dependencies on a Debian/Ubuntu system from official repositories using the commands provided below:

    $ sudo apt-get install build-essential libyaml-dev libfftw3-dev libavcodec-dev libavformat-dev libavutil-dev libavresample-dev python-dev libsamplerate0-dev libtag1-dev

In order to use python bindings for the library, you might also need to install python-numpy-dev (or python-numpy on Ubuntu) and python-yaml for YAML support in python:

    $ sudo apt-get install python-numpy-dev python-numpy python-yaml


    $ ./waf configure --mode=release --build-static --with-python --with-cpptests --with-examples --with-vamp 

To compile everything you’ve configured:
    $ ./waf

To install the C++ library and the python bindings (if configured successfully; you might need to run this command with sudo):

    $ sudo ./waf install

# PIP, virtualenv, etc

Get pip:

    curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    python get-pip.py


Virtualenv:

    python3.11 -m pip install virtualenv
    virtualenv style-transfer --python=python3.11
    
    source ./style-transfer/bin/activate


Requeriments:

     pip install -r requirements.txt 
