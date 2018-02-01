### Create your own vocabulary files
If you want to be able to recognize other sentences you need to create your own .dic and .kwlist files.
These are models which provide the system with a mapping of vocabulary words to sequences of phonemes.
<br>  
:gear: &nbsp; [lmtool (currently only supports english)](http://www.speech.cs.cmu.edu/tools/lmtool.html)

> The lmtool builds a consistent set of lexical and language model files for decoders. The target decoders are the Sphinx family, though any system that can read ARPA-format files can use them.
  Create a corpus with the sentences you want to be able to recognize and run them through the lmtool which generates the files for you, example below.
  
##### :memo: &nbsp; Corpus.txt
```
Hello
How are you?
Thank you
Good bye
```

:arrow_down: &nbsp; [Corpus by CMU Sphinx, should cover most english words ](https://github.com/cmusphinx/cmudict)

<br>  

### Change language
If you want to recognize another language than english you need to change the speach recognition model. Here are some models from cmusphinx trained on different languages. 
Download the model you want and extract the files. Then replace the content in the "language_model" folder with the extracted files.  
<br>  

:gear: &nbsp; [Model Downloads](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/) 
<br>  
<br>