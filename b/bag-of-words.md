# Bag-of-words language models

A bag-of-words language model is simply a frequency distribution over a vocabulary of word-types – a function from the vocabulary to the number of times each word-type occurs in the training corpus.

A bag-of-words language model is also known as a unigram language model.

You can create a bag-of-words language model as a Python dictionary:

```
from preprocessing import preprocess_text

def bowModel(text):
  model = {}
  for token in preprocess_text(text):
    if token in model:
      model[token] += 1
    else:
      model[token] = 1
  return model

print(bowModel("I love fantastic flying fish. These flying fish are just ok, so maybe I will find another few fantastic fish..."))
```

Note that the input to the `bowModel` function is a simple text string, which is then normalised, stemmed and tokenised by the `preprocess_text()` function:

```
> print(preprocess_text("I love fantastic flying fish. These flying fish are just ok, so maybe I will find another few fantastic fish..."))
['i', 'love', 'fantastic', 'fly', 'fish', 'these', 'fly', 'fish', 'be', 'just', 'ok', 'so', 'maybe', 'i', 'will', 'find', 'another', 'few', 'fantastic', 'fish']
```

The bag-of-words language model looks like this:

```
{
  'i': 2,
  'love': 1,
  'fantastic': 2,
  'fly': 2,
  'fish': 3,
  'these': 1,
  'be': 1,
  'just': 1,
  'ok': 1,
  'so': 1,
  'maybe': 1,
  'will': 1,
  'find': 1,
  'another': 1,
  'few': 1
}
```

Another way of understanding a bag-of-words language model over a vocabulary of *N* word-tokens is as a **vector** identifying a point in *N*-dimensional space.

So, the Python dictionary above can be re-interpreted as the following 15-dimensional vector:

```
[2, 1, 2, 2, 3, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

The value on the first dimension is the number of times the word-type `I` occurs in the text/corpus, the second dimension the number of times `love` occurs, etc.

This kind of bag-of-words vector can be understood as a simple representation of the **meaning** of the text/corpus from which it is derived. 

----

The following Python code creates a bag-of-words features dictionary from a list of documents (strings):

```
from preprocessing import preprocess_text

def create_features_dictionary(documents):
  features_dictionary = {}
  merged = " ".join(documents)
  tokens = preprocess_text(merged)
  index = 0
  for token in tokens:
    if token not in features_dictionary:
      features_dictionary[token] = index
      index += 1
  return features_dictionary, tokens

training_documents = ["Five fantastic fish flew off to find faraway functions.", "Maybe find another five fantastic fish?", "Find my fish with a function please!"]

print(create_features_dictionary(training_documents)[0])
```

This code produces the following output:

```
{'five': 0, 'fantastic': 1, 'fish': 2, 'fly': 3, 'off': 4, 'to': 5, 'find': 6, 'faraway': 7, 'function': 8, 'maybe': 9, 'another': 10, 'my': 11, 'with': 12, 'a': 13, 'please': 14}
```

The following Python code creates a bag-of-words feature vector from a document (string) and a features dictionary:

```
from preprocessing import preprocess_text

def text_to_bow_vector(some_text, features_dictionary):
  bow_vector = len(features_dictionary) * [0]
  tokens = preprocess_text(some_text)
  for token in tokens:
    feature_index = features_dictionary[token]
    bow_vector[feature_index] += 1
  return bow_vector, tokens

features_dictionary = {'function': 8, 'please': 14, 'find': 6, 'five': 0, 'with': 12, 'fantastic': 1, 'my': 11, 'another': 10, 'a': 13, 'maybe': 9, 'to': 5, 'off': 4, 'faraway': 7, 'fish': 2, 'fly': 3}

text = "Another five fish find another faraway fish."
print(text_to_bow_vector(text, features_dictionary)[0])
```

This code produces the following output:

```
[1, 0, 2, 0, 0, 0, 1, 1, 0, 0, 2, 0, 0, 0, 0]
```


Every number in the future vector records the number of times the relevant word occurs in the text the vector is derived from. Of course, a bag-of-words feature vector can only be understood against a corresponding features dictionary, represented either as a list or as a dictionary:

```
['i', 'love', 'fantastic', 'fly', 'fish', 'these', 'be', 'just', 'ok', 'so', 'maybe', 'will', 'find', 'another', 'few']

{'i': 0, 'love': 1, 'fantastic': 2, 'fly': 3, 'fish': 4, 'these': 5, 'be': 6, 'just': 7, 'ok': 8, 'so': 9, 'maybe': 10, 'will': 11, 'find': 12, 'another': 13, 'few': 14}
```

### Training a naive Bayes spam classifier

`training_span_docs` is a list of 2000 training documents, each of which is a list of words, giving 32,819 words in total:

```
[['go', 'until', 'jurong', 'point', 'crazy', 'available', 'only', 'in', 'bugis', 'n', 'great', 'world', 'la', 'e', 'buffet', 'cine', 'there', 'get', 'amore', 'wat'], ['ok', 'lar', 'joke', 'wif', 'u', 'oni'], ['free', 'entry', 'in', '2', 'a', 'wkly', 'comp', 'to', 'win', 'fa', 'cup', 'final', 'tkts', '21st', 'may', '2005', 'text', 'fa', 'to', '87121', 'to', 'receive', 'entry', 'question', 'std', 'txt', 'rate', 't', 'c', 's', 'apply', '08452810075over18', 's'], ...]
```

`training_doc_tokens` is the same 32,819 words as a single list of words.

`training_docs` is the same 32,319 words, as a list of string documents.

`training_labels` is a list of 2000 ones and zeros, one for each training document. A `1` denotes that the document is spam; a `0` that it is not spam.

`test_spam_docs` is a list of 100 training documents, each of which list of words, giving 1,638 words in total.

`test_docs` is the same 1,638 words, as a list of string documents.

`test_labels` is a list of 100 ones and zeros, one for each test document. A `1` denotes that the document is spam; a `0` that it is not spam.


1. Derive a features dictionary from `training_doc_tokens`, containing 4,331 word-types – a bag-of-words.

2. Convert each of the 2000 training documents in `training_spam_docs` into a 4331-dimensional vector of word counts – `training_vectors`.

3. Convert each of the 100 test documents in `test_spam_docs` into a 4331-dimensional vector of word counts – `test_vectors`.




----

Back up to: [Maglocvnus](../index.md)

