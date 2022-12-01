OpenNMT is a neural machine translation framework. It is great for translation, summary, and morphology. To install OpenNMT from pip, simply run the command: 
```sh
_pip install OpenNMT-py_
```
For the purposes of Code-Translation, we want to explore how OpenNMT uses pretrained embeddings such as, GloVe. GloVe is an unsupervised learning algorithm for obtaining vector representations for words. We can retrieve the glove files by running the command: 
```sh
_mkdir "glove_dir"_
_wget http://nlp.stanford.edu/data/glove.6B.zip_
_unzip glove.6B.zip -d "glove_dir"_
```
After getting the files, we can adapt the configuration to fit our data. 
To test your understanding of adapting the configuration, run through the Quickstart tutorial on the OpenNMT repo. This tutorial shows a good example of how to create a successful YAML configuration file based on the data at hand. 

Here is the link to the OpenNMT repo that I have been referencing:
https://github.com/OpenNMT/OpenNMT-py
https://opennmt.net/OpenNMT-py/FAQ.html#how-do-i-use-pretrained-embeddings-e-g-glove