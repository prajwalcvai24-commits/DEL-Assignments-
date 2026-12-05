# Compact Transformer for Text Classification

A compact Transformer encoder built from scratch in PyTorch with sinusoidal positional encoding, multi-head self-attention, key padding masks, attention visualizations, and a student-designed extension (*[your extension]*), benchmarked against a *[CNN/RNN]* baseline on *[dataset name]*.

## Key Highlights
* **Padding Mask:** Masks `<PAD>` tokens before softmax so attention weights on padding stay zero.
* **Attention Visualization:** Head heatmaps show token focus across layers/heads and confirm zero pad leakage.
* **Extension:** *[1–2 lines on what you added and how it performed.]*

## Run in Colab
Open the `.ipynb` in Google Colab with a GPU runtime and run all cells top to bottom.
