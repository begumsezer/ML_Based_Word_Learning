\# Word2Vec Skip-Gram From Scratch



This project implements the \*\*Word2Vec Skip-Gram model from scratch\*\* using Python and NumPy.

The goal is to learn word embeddings by predicting surrounding context words for a given target word.



No high-level NLP libraries are used for the core model in order to better understand the underlying mechanics of Word2Vec.



---



\## Author



\- \*\*Name:\*\* Begüm Sezer  

\- \*\*Field:\*\* Computer Engineering  

\- \*\*Topic:\*\* Natural Language Processing  



---



\## Project Overview



The project follows the original \*\*Skip-Gram\*\* approach:



\- A target word is used to predict its surrounding context words

\- Word embeddings are learned through gradient-based optimization

\- Softmax is applied to generate probability distributions over the vocabulary

\- Learned embeddings are visualized using \*\*PCA\*\*



---



\## Dataset



\- Text file: `word2vec\_dataset.en`

\- Preprocessing steps:

&nbsp; - Lowercasing

&nbsp; - Punctuation removal

&nbsp; - Tokenization

&nbsp; - Limiting the corpus to the first 5000 words for efficiency



---



\## Vocabulary Construction



\- Word frequencies are computed using `Counter`

\- Vocabulary is sorted by frequency

\- Each word is mapped to an index (`word2idx`)

\- Reverse mapping (`idx2word`) is created for visualization



---



\## Training Data Generation



\- Skip-Gram training pairs are generated using a sliding window

\- Window size: 2

\- Each `(target, context)` pair is used as a training example



---



\## Model Architecture



\### Skip-Gram Neural Network



\- Input: One-hot encoded target word index

\- Hidden layer: Word embedding matrix

\- Output: Softmax probability over the vocabulary



\### Parameters



\- Vocabulary size: dynamic (based on corpus)

\- Embedding dimension: 50

\- Learning rate: 0.01

\- Epochs: 10



---



\## Training Process



\- Forward pass:

&nbsp; - Lookup embedding

&nbsp; - Compute scores

&nbsp; - Apply softmax

\- Backward pass:

&nbsp; - Compute error

&nbsp; - Update weight matrices using gradient descent

\- Training loss is printed for each epoch



---



\## Embedding Visualization



\- PCA is used to reduce embeddings to 2D

\- The first 100 word embeddings are visualized

\- Each word is plotted and labeled for interpretability



---



\## Files in This Repository



\- `word2vec\_skipgram.ipynb` (or `.py`)

&nbsp; - Full implementation of the Skip-Gram model

\- `word2vec\_dataset.en`

&nbsp; - Text dataset used for training



---



\## Results and Observations



\- Semantically related words tend to appear closer in the embedding space

\- Training on a small corpus limits embedding quality

\- PCA provides an interpretable but lossy 2D projection



---



\## Possible Improvements



\- Use Negative Sampling or Hierarchical Softmax

\- Train on a larger corpus

\- Add quantitative similarity evaluation

\- Experiment with different window sizes and embedding dimensions



---



\## Notes



This project was implemented for educational purposes to understand the internal workings of Word2Vec and neural word embeddings.



