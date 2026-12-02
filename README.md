# CS 228 — Checkpoint 2
Chinni Krishna Bhukya and Yeraldin Crespo Valle, San Jose State University.

Open CS228_Final_With_PolyProtect.ipynb in Google Colab, select T4 GPU and run all cells in order. The notebook downloads original LFW and pretrained VGGFace2 weights, extracts MTCNN crops, evaluates verification and trains the three decoders. Seed 228; AdamW, learning rate 0.0003, batch 48, 30 epochs. The executed notebook retains training logs. Aggregate results are in results/. Do not commit raw images, embeddings or private caches. Review notebook outputs before publishing.

Environment observed: Python 3.13.16, torch 2.14.1+cu130, numpy 2.4.6, pandas 2.2.3. Keep Colab's existing compatible packages; install facenet-pytorch with `%pip install -q --no-deps facenet-pytorch` as in the notebook. This bypasses dependency resolution and is not a universal installation recipe. Other package versions were not logged. Dataset use remains subject to original LFW terms.

Results: corrected raw EER 9.11%, projection 9.56%, polynomial A 6.33%; same-encoder reconstruction match rates 89.00%, 89.00%, 24.90%.
