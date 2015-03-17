# Linguistics explanation, tools and algorithms.

Table of contents:
<wiki:toc max_depth="2" />

# General resources

 - Stanford links [- Software resources [http://www-a2k.is.tokushima-u.ac.jp/member/kita/NLP/nlp_tools.html](http://nlp.stanford.edu/links/statnlp.html])

# Linguistics tools

Suggested and used tools for linguistics analysis. We need to obtain a sentence structure and base form of all words. This process is composed of four parts, each is described below. 

## Tokenizer

A basic tool for string splitting. Tokenizer separates numbers from letters, separates words and deals with a punctuation.

<table>
  <tr><td>Input</td><td>Natural language sentence; negation detection</td></tr>
  <tr><td>Output</td><td>Array of tokens (eg. words, numbers)</td></tr>
</table>

### Tools

 - *The EGYPT toolkit - perl tokenizer*

Part of  a statistical machine translation toolkit.
http://www.clsp.jhu.edu/ws99/projects/mt/

 - LingPipe - tokenizer (added in version 4.0.1)

Good looking Java toolkit for processing text using computational linguistics.
[- Simple Java tokenizer for regular expressions

[http://introcs.cs.princeton.edu/72regular/Tokenizer.java.html](http://alias-i.com/lingpipe/])

## Tagger

Usually tool just for part-of-speech tagging. Identifies basic linguistic category for each word.

<table>
  <tr><td>Input</td><td>Array of tokens</td></tr>
  <tr><td>Output</td><td>Array of POS tagged tokens (eg. adjectives, verbs)</td></tr>
</table>

### Tools

 - *A Maximum Entropy Model for Part-Of-Speech Tagging*

Java implementation of this tagger - [Another wrapper - [http://godel.stanford.edu/public/doc-versions/util/doc/api/csli/util/nlp/postag/MXPOST.html](http://www.inf.ed.ac.uk/resources/nlp/local_doc/MXPOST.html]) as a part of basic tools (/util) at the Center for the Study of Language and Information at Stanford University [Penn Treebank Tags - explanation of all tags [http://bulba.sdsu.edu/jeanette/thesis/PennTags.html#RB](http://godel.stanford.edu/twiki/bin/view/Calo/CaloSoftwareMainPage])

 - *Stanford Log-linear Part-Of-Speech Tagger*

Java implementation of the log-linear part-of-speech taggers
[## Parser

Mainly a statistical parser. This tool is used to discover sentence structure, usually written as a syntactic tree. Part of a syntactic analysis.

<table>
  <tr><td>Input</td><td>Array of POS tagged tokens</td></tr>
  <tr><td>Output</td><td>Parse trees of each sentence</td></tr>
</table>

### Tools

 - M. Collins parsing model
[http://people.csail.mit.edu/mcollins/code.html](http://nlp.stanford.edu/software/tagger.shtml])

 - Multilingual Statistical Parsing Engine
in Java - based on Michal Collins's parser [- MaltParser
modern data-driven dependency parser in Java [http://maltparser.org/](http://www.cis.upenn.edu/~dbikel/software.html#stat-parser])

 - RASP: Robust Accurate Statistical Parsing toolkit
bigger parser - [## Morphological analyser

Analysis and description of the structure of morphemes. For our purpose is sufficient obtaining lemmas (base forms). Eg. _have_ for _had_. Lemmatizers are finding only lemmas, stemmers are for finding stems (eg. _bug_ for _debugging_).

<table>
  <tr><td>Input</td><td>Parse trees of each sentence</td></tr>
  <tr><td>Output</td><td>Lemma for each word</td></tr>
</table>

### Tools

 - _Morphological tool-set_
Developed by G. Minnen at the University of Sussex [http://www.informatics.susx.ac.uk/research/groups/nlp/carroll/morph.html](http://www.informatics.sussex.ac.uk/research/groups/nlp/projects/rasp.php])

 - *mate-tools* (anna)
Tools set including lemmatizer with models [- _Lttoolbox-java_
Part of Apertium project (translator) - java implementation [http://wiki.apertium.org/wiki/Lttoolbox-java](http://code.google.com/p/mate-tools/])

## General tools

 - *Core NLP*
Stanford suite of Core NLP Tools (allmost all operations)
[- _XTAG_
Tool for operations with Tree Adjoining Grammars [http://www.cis.upenn.edu/~xtag/](http://nlp.stanford.edu/software/corenlp.shtml])

# Sentence negation

<table>
  <tr><td>Keywords:</td><td>negative-positive conversion</td></tr>
</table>

 1. Identification of a negation in sentence
 1. Dealing with negation

- antonyms links in a corpora

 - WordNet [Testing WordNet online - [http://wordnetweb.princeton.edu/perl/webwn](http://wordnet.princeton.edu/])

 - MIT Java Wordnet Interface (JWI) [## Tools & Algorithms

 - Sentiment Analysis with Python NLTK Text Classification - online tool -http://text-processing.com/demo/sentiment/

 - Negation Detection Processes - basic algorithm - [http://blog.typeslashcode.com/voxpop/2010/02/negation-detection-processes/](http://projects.csail.mit.edu/jwi/])

# Reference

## Tools

 - Ying He, Mehmet Kayaalp: *A Comparison of 13 Tokenizers on MEDLINE* [- Adwait Ratnaparkhi: _A Maximum Entropy Model for Part-Of-Speech Tagging_ [http://www.ldc.upenn.edu/acl/W/W96/W96-0213.pdf](http://www.lhncbc.nlm.nih.gov/lhc/docs/reports/2006/tr2006003.pdf])

## Sentence negation

 - Sanda Harabagiu, Andrew Hickl and Finley Lacatusu: *Negation, Contrast and Contradiction in Text Processing* [- SSergey Goryachev, Margarita Sordo, Qing T. Zeng, Long Ngo: _Implementation and Evaluation of Four Different Methods of Negation Detection_ [https://www.i2b2.org/software/projects/hitex/negation.pdf](http://www.aaai.org/Papers/AAAI/2006/AAAI06-120.pdf])

 - Katsura, Y., Matsumoto, K., Ren, F.:*Flexible English writing support based on negative-positive conversion method* [- Pradeep G. Mutalik, MD, Aniruddha Deshpande, MD, and Prakash M. Nadkarni, MD: _Use of General-purpose Negation Detection to Augment Concept Indexing of Medical Documents_ [http://www.ncbi.nlm.nih.gov/pmc/articles/PMC130070/](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=5587778])


 