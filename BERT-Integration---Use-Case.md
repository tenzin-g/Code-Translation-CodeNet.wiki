**BERT **stands for Bidirectional Encoder Representations from Transformers. BERT acts as a pretraining method for language and then aids in the NLP modeling space. You can use BERT to help delve into a specific task for your dataset such as: classification, entry recognition, question answering). 

For the purposes of Code-Translation-CodeNet, we need BERT for extracting features of our dataset. Here is a link to a Colab notebook that goes through one example of how BERT can be used to extract features for keyword expansion and information retrieval:  

https://github.com/tenzin-g/Code-Translation-CodeNet/blob/main/BERT/Copy_of_BERT_Word_Embeddings_v2.ipynb

Going through this example, you can see that BERT starts off with the process of tokenization which is standard for an ML model. Notice that BERT provides its own tokenizer which has the special tokens, [SEP] and [CLS]. 

After tokenization and segment IDing, BERT can actually be run on the dataset. The command, 
_model = BertModel.from_pretrained('bert-base-uncased', output_hidden_states = True, # Whether the model returns all hidden-states.)_
will grab the pretrained model and the command, 
_model.eval()_
will evaluate the model!

The initial output is just a bunch of hidden states. You can find out number of layers, number of batches, number of tokens, and number of hidden states from the output. From this point, you can concatenate layers to give a single world vector per token. This can be extended to sentence vectors. 

We can test for contextual dependency by running a cosine similarity test between vectors and evaluating from there. 

**Using this in Code-Translation:**
Code-Translation aims to use Python and C++ words to gain context and then ultimately translate from one programming language to another. From the tutorial, you can see how BERT uses its advanced modeling to gather words of similar meanings even if the structure of the actual words may be similar. This works because of how the vectors. 
