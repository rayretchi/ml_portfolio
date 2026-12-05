# Data

This folder contains datasets that are too large or cannot be redistributed.

## LIAR

The fake-news notebook uses the LIAR dataset (Wang, ACL 2017). Download these three files:

- <https://raw.githubusercontent.com/tfs4/liar_dataset/master/train.tsv>
- <https://raw.githubusercontent.com/tfs4/liar_dataset/master/valid.tsv>
- <https://raw.githubusercontent.com/tfs4/liar_dataset/master/test.tsv>

Place them in `data/liar/` as `train.tsv`, `valid.tsv` and `test.tsv`. The files are not committed because the dataset is distributed for research purposes only.

## Old synthetic fake-news CSV

`fake_news_dataset.csv` is the original synthetic dataset from the first version of the project. It is kept locally but ignored by Git; the current portfolio uses LIAR instead.
