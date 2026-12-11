# Bag-of-words language models



### Bag-of-words dictionaries

Given some training text, you can create a bag-of-words dictionary – this is a function from the text’s vocabulary to the number of times each word appears in the text.

This can be implemented in Python as follows:

```
from preprocessing import preprocess_text

def text_to_bow(some_text):
  bow_dictionary = {}
  tokens = preprocess_text(some_text)
  for token in tokens:
    if token in bow_dictionary:
      bow_dictionary[token] += 1
    else:
      bow_dictionary[token] = 1
  return bow_dictionary

print(text_to_bow("I love fantastic flying fish. These flying fish are just ok, so maybe I will find another few fantastic fish..."))
```
This code produces the following bag-of-words dictionary as output:
```
{'i': 2, 'love': 1, 'fantastic': 2, 'fly': 2, 'fish': 3, 'these': 1, 'be': 1, 'just': 1, 'ok': 1, 'so': 1, 'maybe': 1, 'will': 1, 'find': 1, 'another': 1, 'few': 1}
```

Note that the `preprocess_text()` function works as follows:

```
> print(preprocess_text("I love fantastic flying fish. These flying fish are just ok, so maybe I will find another few fantastic fish..."))
['i', 'love', 'fantastic', 'fly', 'fish', 'these', 'fly', 'fish', 'be', 'just', 'ok', 'so', 'maybe', 'i', 'will', 'find', 'another', 'few', 'fantastic', 'fish']
```

### Bag-of-words feature vectors and feature dictionaries

Another way of representing a bag-of-words dictionary is as a feature vector:

```
[2, 1, 2, 2, 3, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

Every number in the future vector records the number of times the relevant word occurs in the text the vector is derived from. Of course, a bag-of-words feature vector can only be understood against a corresponding feature dictionary, represented either as a list or as a dictionary:

```
['i', 'love', 'fantastic', 'fly', 'fish', 'these', 'be', 'just', 'ok', 'so', 'maybe', 'will', 'find', 'another', 'few']

{'i': 0, 'love': 1, 'fantastic': 2, 'fly': 3, 'fish': 4, 'these': 5, 'be': 6, 'just': 7, 'ok': 8, 'so': 9, 'maybe': 10, 'will': 11, 'find': 12, 'another': 13, 'few': 14}
```








----

Back up to: [Maglocvnus](../index.md)

