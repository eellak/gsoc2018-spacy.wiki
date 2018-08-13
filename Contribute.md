# Contribute

Welcome to the wiki page for contribution. If you are interested in
extending or improving the Greek class of spaCy or the Greek models
(el_core_web_sm, el_core_web_lg) this place is for you. 

There are some suggestions on things you could work on if you are
interested. There is a difficulty score assigned to each task and an
analytical description following for each of them.

First, here is a list of things that you could do to improve the Greek
language support for spaCy:

1. Add more rules to lemmatizer (difficulty: *easy*)
2. Overwrite the spaCy tokenizer (difficulty: *hard*)
3. Improve models accuracy  (difficulty: *medium*)
4. Demo improvements (difficulty: medium)

## Add more rules to lemmatizer

First, it is highly recommended to have a look
[here](https://github.com/eellak/gsoc2018-spacy/wiki/Lemmatizer) in order to understand the lemmatization approach used in Greek language.

If you are reading this, it is assumed that you have read the wiki
page and you are comfortable enough with the approach followed.

Let's assume that you want to lemmatize the following sentence:

"Όταν η συμφορά συμφέρει, λογάριαζε την για πόρνη."

Normally, you would do something like this:

```python
import spacy
nlp = spacy.load('el_core_web_sm')
doc = nlp('Όταν η συμφορά συμφέρει, λογάριαζε την για πόρνη.')
for token in doc:
    print(token.tag_, token.lemma_)
```

The output is:

``` εάν
SCONJ όταν
DET η
NOUN συμφορά
VERB συμφέρω
PUNCT ,
VERB λογάριαζε
PRON την
ADP για
NOUN πόρνη
PUNCT .
```

You just discovered that it didn't find the correct lemma for the verb
"λογάριαζε".  This means that one of the following things happened: 

* The POS tag is wrong. The model predicted wrong the POS tag so the
  transformation rules failed. In our example, this didn't happen but
  it's actually pretty common. If this happens often, you may need to
  check the section following about improving models accuracy. 

* There is a rule missing. That's the case here. You need to add this
  rule (or any other rule missing) to the appropriate category. You
  have to update
  [this](https://github.com/eellak/gsoc2018-spacy/blob/master/spacy/lang/el/lemmatizer/_lemma_rules.py)
  file. "λογάριαζε" is a verb so you should update the VERB_RULES
  list. The correct lemma is "λογαριάζω", so an appropriate rule to
  add would be "-άζε" to "-άζω". You should be **really careful** when
  adding new rules:  The more specific the rule is, the better. Also,
  check that the new rule is not breaking any of the tests provided
  (*Coming soon*). 

* The word is an exception. There are cases in which the
  transformation rules are correct but they cannot be applied to this
  token because the word it represents is an exception. There are
  exceptions for
  [verbs](https://github.com/eellak/gsoc2018-spacy/blob/master/spacy/lang/el/lemmatizer/_verbs_irreg.py),
  [adjectives](https://github.com/eellak/gsoc2018-spacy/blob/master/spacy/lang/el/lemmatizer/_adjectives_irreg.py),
  [dets](https://github.com/eellak/gsoc2018-spacy/blob/master/spacy/lang/el/lemmatizer/_dets_irreg.py),
  [nouns](https://github.com/eellak/gsoc2018-spacy/blob/master/spacy/lang/el/lemmatizer/_nouns_irreg.py).
  If you think this is the case for the "wrong" lemmatization you
  spotted, update the corresponding file. Again, make sure that it
  doesn't break any of the tests (*Coming soon*). 


## Overwrite the spaCy tokenizer

Each language modifies the spaCy tokenization procedure by adding  tokenizer exceptions.

The tokenizer exceptions approach is not scalable for languages such
as Greek. If you are wondering why, have a look
[here](https://github.com/eellak/gsoc2018-spacy/wiki/Lemmatizer#reasons-not-to-use-a-lookup-for-lemmatization),
the reasons are pretty much the same.

A new approach, rule-based tokenization is proposed. The repo owners
are currently working on that, but any help is welcome. The steps we
are taking are: 

1. Rewrite the spaCy tokenizer in pure Python, following the
   pseudo-code provided
   [here](https://spacy.io/usage/linguistic-features#tokenization).
   This is already done, you can find the code
   [here](https://github.com/eellak/gsoc2018-spacy/blob/dev/spacy/lang/el/tokenizer.py). 
2. Write regex expressions to catch the following phenomena of Greek
   language: "εκθλίψεις", "αφαιρέσεις", "αποκοπές". This is an ongoing
   process. 
3. Transform the tokens that match one of the phenomena mentioned
   above, to other(s) tokens using transformation rules. This is an
   ongoing process. 



## Improve models accuracy

Greek models support DEP, POS and NER tagger.

POS/DEP tagger are trained on the Greek UD Treebank [dataset](https://github.com/UniversalDependencies/UD_Greek-GDT) and thus there are no instructions for futher training from our side.

For detailed instructions on how to train NER tagger you should have a look in the Prodigy Wiki [page](https://github.com/eellak/gsoc2018-spacy/wiki/Prodigy).



## Demo improvements

Our Demo is [NLPbuddy](https://nlpbuddy.io).

For Demo improvements, check NLPBuddy Contribute Wiki [page](https://github.com/eellak/nlpbuddy/wiki/Contribute).

