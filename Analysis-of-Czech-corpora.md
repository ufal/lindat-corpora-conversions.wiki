Analysis of Czech corpora 7.2017
===========================================

Use Case: Kontext:
------------------

### needs:

- best morphology and parsing
- tokenized without [UD multiword-tokens](http://universaldependencies.org/cs/overview/tokenization.html) 
    - but it can be useful to make accessible for queries the lemmas and
      morphology of individual syntactic words in each multiword-token 
        - `TODO example`
- [Prague-style morphological tags](http://ufal.ms.mff.cuni.cz/pdt2.0/doc/manuals/en/m-layer/html/ch02s02s01.html) 
    - in future hopefuly via UI tag-conversions ([Interset](https://metacpan.org/pod/Lingua::Interset)), but for now in data as an
      attribute
        - conversion is not quite trivial for V vs. AUX and select pronouns (??): `TODO details`



### state: 

- [UDPipe](http://lindat.mff.cuni.cz/services/udpipe) (I am linking to web services for easy reference and testing, but normally we use it in command-line of course) makes a complete analysis in CoNLL-U (UD 2)
    - all the information is there
    - morphology only learned from data, no dictionary: not state-of-the-art
    - tokenization with multiword-tokens
        - good: analysis of syntactic words
        - bad: need to modify the tree
- [Morphodita](http://lindat.mff.cuni.cz/services/morphodita)
    - best morphology
    - tokenization we want
        - doesn't produce analysis of syntactic words that we can utilise
    - "prague morphology"
        - translation to UPOS + Feats needs rules from Dan (as features in the morph. dictionary?)
- [Parsito](http://lindat.mff.cuni.cz/services/parsito)
    - případně udělá stromeček z výstupu morfodity
    - state of the art parsing models, or the same as UDPipe parsing?

### options:

- run a TreeX pipeline 
    - slow, complicated, can do everything we need
- run UDPipe and just post-process the tree
    - very fast
    - manageable post-processing of the tree (but TBD)
    - more errors in morphology and syntax
- run MorphoDiTa + Parsito + add UPOS+Feats via Interset conversion +
  postprocessing those few words (be, some pronouns)
    - doesn't get us the information from syntactic words
    - can be very fast
    - do we have "best" parsito models?

### visualisation without JSON output from TreeX
- do we need something in JSON that is not in the Kontext vertical format?
    - If not we can either utilise UCNK's re-implemented visualisation, or
      Milan Straka's version [in UDPipe](http://lindat.mff.cuni.cz/services/udpipe/)
    - personally I do like the sidebar with the node structure. But I also
      appreciate the simplicity of having just the limited tree everywhere the
      same. (Pavel)

