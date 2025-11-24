# mypackage
This library was created as an example of how to publish your own python package

# How to install 
## Install from PyPI (after publishing)
pip install mypackage

## Install from Local Directory

### If you have the package locally:

pip install .


Make sure you run this in the folder containing setup.py.

## Install from GitHub
pip install git+https://github.com/<username>/mypackage.git


Replace <username> with your GitHub username.

How to Use
from mypackage import myModule

# Example usage of top_n function
top_items = myModule.top_n([8, 3, 2, 7, 4], 3)
print(top_items)  # Output: [8, 7, 4]

Project Structure Example
mypackage/
│
├── mypackage/
│   ├── __init__.py
│   ├── myModule.py
│
├── tests/
│   └── test_myModule.py
├── setup.py
├── README.md
└── LICENSE