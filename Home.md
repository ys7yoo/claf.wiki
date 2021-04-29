## Server setting

```
pip install torch overrides transformers msgpack pycm seqeval records babel h5py jsbeautifier gensim nltk konlpy
```


## Data
* KorQuAD 1.0
```
wget https://korquad.github.io/dataset/KorQuAD_v1.0_train.json
wget https://korquad.github.io/dataset/KorQuAD_v1.0_dev.json
```
Put these two json files under `dataset/KorQuAD`
 

## Embedding
```
wget https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.ko.300.vec.gz
gzip -d cc.ko.300.vec.gz
```
`cc.ko.300.vec` contains 2000000x300 embedding.
Put this file under `embedding/fasttext/`

## Training
```
python train.py --base_config korquad/docqa
python train.py --base_config korquad/bidaf
python train.py --base_config korquad/bert_base_multilingual_uncased
python train.py --base_config korquad/bert_base_multilingual_cased
```
