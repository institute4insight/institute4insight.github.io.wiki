



## Spacy

spaCy https://spacy.io/ features neural models for tagging, parsing and entity recognition. The models have been designed and implemented from scratch specifically for spaCy, to give you an unmatched balance of speed, size and accuracy. A novel bloom embedding strategy with subword features is used to support huge vocabularies in tiny tables. Convolutional layers with residual connections, layer normalization and maxout non-linearity are used, giving much better efficiency than the standard BiLSTM solution. Finally, the parser and NER use an imitation learning objective to deliver accuracy in-line with the latest research systems, even when evaluated from raw text.

Installing the `spacy` package with `pip` is not enough. We also need to download language models, and create short cuts (links) https://spacy.io/models/en

```
# python3.6 -m spacy download   en_core_web_md
Collecting en_core_web_md==2.0.0 from https://github.com/explosion/spacy-models/releases/download/en_core_web_md-2.0.0/en_core_web_md-2.0.0.tar.gz#egg=en_core_web_md==2.0.0
  Downloading https://github.com/explosion/spacy-models/releases/download/en_core_web_md-2.0.0/en_core_web_md-2.0.0.tar.gz (120.8MB)
    100% |████████████████████████████████| 120.9MB 46.1MB/s 
Installing collected packages: en-core-web-md
  Running setup.py install for en-core-web-md ... done
Successfully installed en-core-web-md-2.0.0

    Linking successful
    /usr/local/lib/python3.6/site-packages/en_core_web_md -->
    /state/partition1/usr_local/lib64/python3.6/site-packages/spacy/data/en_core_web_md

    You can now load the model via spacy.load('en_core_web_md')

[root@cluster site-packages]# python3.6 -m spacy link en_core_web_md en 

    Linking successful
    /usr/local/lib/python3.6/site-packages/en_core_web_md -->
    /state/partition1/usr_local/lib64/python3.6/site-packages/spacy/data/en

    You can now load the model via spacy.load('en')
```