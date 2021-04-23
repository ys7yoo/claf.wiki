## Server setting

```
pip install torch
```


## Data
* KorQuAD 1.0
```
wget https://korquad.github.io/dataset/KorQuAD_v1.0_train.json
wget https://korquad.github.io/dataset/KorQuAD_v1.0_dev.json
```

## Embedding
```
wget https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.ko.300.vec.gz
gzip -d cc.ko.300.vec.gz
```

## Training
```
python train.py --basic_config korquad/drqa
python train.py --basic_config korquad/bidaf
```
