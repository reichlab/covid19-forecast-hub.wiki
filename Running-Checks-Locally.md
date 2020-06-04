## Running Validations Locally

### For Mac

1. Install Python3.x https://www.python.org/downloads/
1. Clone the repository git clone https://github.com/reichlab/covid19-forecast-hub.git
1. Add your files to `data-processed/<TeamName>-<ModelName>`
1. Run these commands for one-time setup
```
sudo easy_install pip
pip3 install --upgrade setuptools
pip3 install --upgrade pip
pip3 install pandas pymmwr click requests urllib3 selenium webdriver-manager python-dateutil pyyaml numpy
pip3 install git+https://github.com/reichlab/zoltpy/
```
5. Validate with `python3 code/validation/test-formatting.py`