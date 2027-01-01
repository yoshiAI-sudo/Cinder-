# Cinder-
 Cinder is a phone boot bench for a small GGUF model. It loads the model in this browser tab and tries to write one line of text. If that line appears, the model booted. If it does not, the model did not boot. No terminal, SSH, or separate app is involved.
You give it a model in one of three ways:
•  A .gguf file already in the iPhone Files app.
•  A public GitHub repo, release file, or direct link that ends in .gguf.
•  One of the two built-in tiny story models, so you can test the phone before using your own file.
Before it loads anything, Cinder reads the file header and tells you the architecture, the parameter count, the file size, and whether the phone is likely to have enough memory. A normal chat model is usually too big for a phone browser. Something around 1 MB can start. Something around 15 MB might. Past a few hundred megabytes, the phone usually kills the tab.
If it boots, you can type a prompt and get another reply from that same model. Past tries stay on the page as Booted or Did not boot.
It does not install the model, keep it running after you leave, or turn the phone into a computer. It only answers whether this model can start in the phone’s browser.
