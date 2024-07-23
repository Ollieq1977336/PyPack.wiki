# Installation
Follow these steps.
## 1. Prerequisites
Ensure you have the following installed on your system:

Python: PyPack requires Python 3.6 or higher. You can download Python from [python.org](https://www.python.org/downloads/).

Pip: Pip is the package installer for Python and should come bundled with Python installations. If you need to install or upgrade pip, use the following command: `python -m ensurepip --upgrade`

## 2. Installing PyPack
To install PyPack, you have two primary methods depending on whether you are installing from PyPI (Python Package Index) or from the local source.

### A. Installing from PyPI
If PyPack is published on PyPI, you can install it directly using pip. Open your terminal or command prompt and run:
`pip install pypack`

This command will download and install PyPack and its dependencies from the Python Package Index.

### B. Installing from the Local Source
If you are installing from the local source code (e.g., after cloning the repository), follow these steps:

Clone the Repository (if you haven't already):

`git clone https://github.com/Ollieq1977336/PyPack.git`

Navigate to the PyPack Directory:

`cd PyPack`

Install PyPack:

`pip install .`
This command will install PyPack from the current directory, including any local changes you have made. It will also handle dependencies specified in your setup.py file.
