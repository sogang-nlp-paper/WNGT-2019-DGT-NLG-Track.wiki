## Download
- [RotoWire data link](https://github.com/harvardnlp/boxscore-data)
  - OpenNMT에 맞게 formatting된 data [gdrive link](https://drive.google.com/drive/folders/1GvFBVvOa2YPy_X9aJ6KYLoz_CnqZN796)

## Size
![rotowire size](https://github.com/sogang-nlp-paper/WNGT-2019-DGT-NLG-Track/blob/master/datastat.png?raw=true)

## Vocab
```
* tgt vocab size: 9989.
* src vocab size: 1165.
* src_feat_0 vocab size: 705.
* src_feat_1 vocab size: 39.
* src_feat_2 vocab size: 4.
* merged vocab size: 10147.
```

## Peek
src는 602개의 record로 이루어져 있고 각 record는 아래와 같은 형식. 구분자(￨: U+FFE8)는 |(pipe)랑 다름에 유의.  
Wiseman et al., 2017 notation에 따르면 `r.e`: Carmelo_Anthony, `r.t`: START_POSITION, `r.m`: F, `'home-away' indicator`: HOME.  
OpenNMT에 따르면 `src_feat_0`: Carmelo_Anthony, `src_feat_1`: START POSITION, `src_feat_2`: HOME.  
```
F￨Carmelo_Anthony￨START_POSITION￨HOME
```

## EDA
간단한 EDA [notebook link](https://github.com/sogang-nlp-paper/WNGT-2019-DGT-NLG-Track/blob/master/eda.ipynb)