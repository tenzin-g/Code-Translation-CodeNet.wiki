Currently working through some AIMOS commands. 
Trying to build from a python package from source because the command:
```sh
pip install OpenNMT-py
```
will not work due to AIMOS restrictions. 
Work around these issues with these commands:

```sh
git clone https://github.com/OpenNMT/OpenNMT-py.git
cd OpenNMT-py
python setup.py install --user
```

