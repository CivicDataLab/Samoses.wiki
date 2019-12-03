## Introduction (using as little math as possible)

The machine translation system converts documents in the source language to documents in the target language.

Ideally, semantically adequate as well as linguistically fluent. That is all of the meaning in the source language should be carried over to target language. There should be no meaning lost. Whatever meaning rendered in the target language is fluent in that language. (Means to say that the words are not in some randomn order)


Bit of History:

- First conceived by Warren Weaver in 1949
- One of the most challenging (and popular) NLP tasks over the last two decades
- Three popular non-statistical approaches [1950s-1980s]
	- Rule-based: Manually construct rules that translate from SL to TL (with minimal analysis)
	- Interlingual: Reduce SL tet to an abstract, language-independent base-form and then generate TL text
	- Transfer-based: Analyze SL text into syntactic components, transfer SL syntax to TL syntax and then generate TL text

Driven by statistical machine learning methods:

- Step 0: Find LOTS of example SL sentences and corresponding human translations into TL (bilingual parallel corpora)
- Step 1: Apply a learning algorithm to parallel corpora and build an approximate model of human translation
- Step 2: Apply learned model to new SL text and obtain translations in TL (notice that I didn't say unseen SL text)

It can't translate unseen words.

### Learning A Translation Model

Let us take Hindi -> English translation system here.

Adequacy: This meaning expressed in Hindi language, this model should then produce all the english phrases that are needed to express the same meaning.

Fluency: Learn what English phrases are likely to follow other English phrases. This is just a Language Model

#### How do we do it?

- Take each Hindi-English sentence pair in the parallel corpus
- "Discover" what Hindi words correspond to what English words. Construct a matrix. Sometimes called Alignment matrix
- Now extract phrasal correspondences by drawing boxes around alignment points (each bo should be self-contained)
- At this point we have huge list of english phrases corresponding to hindi phrases. We have done it over the entire training data. We need to get some sense of goodness of the phrases. So we compute feature functions h(ep, fp) for each phrase pair <ep, fp>
- Most features are computed via maxium likelihood estimation
- Examples:
	- How frequently was fp extracted with ep, relative to other e's
	- How frequently was ep extracted with fp, relative to others f's
	- How well do words in ep align to those in fp
	- How well do words in fp align to those in ep

- At this point we have a huge list of phrasal correspondences and for each of them we have list of features.

- How to combine these various feature (hi) together into a probabilistic model?

Use a discriminative model

We want to directly model the conditional probability to generate e to given source language sentence f.

We are taking each feature function multiplying by a weight lambda and then summing them all together.
A weighted combination of all the features. This represents the likelihood of the target language e given source language sentence f.

So we have a model. How do we apply it?


### Applying a Translation Model

p(e|f) -> model score

Take all possible translations that can be constructed using the learned phrasal correspondence.

Find the one that has the highest score. argmax p(e|f). this will be the best translation.

Looking from the software side of things:

- Search - "Decode" (Weaver though of MT as "breaking a code")
- Brute-force decoding has been shown to be NP complete
- Writing an efficient decoder requires using heuristics e.g. beam search
- Phrasal reordering is a whole other problem
- Models/Decoders can both be imperfect (model/search errors)


### How do we tell that the SMT system is producing useful translations?
Errors in the decoding process:

Model errors: The model is mathematically inadequate. The correct translation is not in the space of all the possible translation

Decoder error: This is something you can fix, because there some problem in your software. The model can represent the correct answer but the decoder is not smart enough to put the answers on the top. This is a search error.

You actually have to know after all this hard work if you are getting satisfying results.

### Evaluation

There are two ways to evaluate your system:

- Ask bilingual Hindi-English speakers to rate the system output for adequacy and fluency
	- Informative but too slow to be useful as part of the system development cycle

- Test on datasets with already existing human-authored reference translations; use an automated metric to compare our system's translations to references.


#### Evaluating Translation

BLEU: MT metric that measures overlapping words sequences.

System Output: The issue of corruption has aroused strong resentment among the broad masses of people.

Reference Translation: The problem of corruption has caused great dissatisfaction among the vast majority of people.

There are only 4 phrases corresponding to each other, and we are getting a bad BLEU score. However, the non-overlapping are paraphrases of each other

How do we get around this?

One of the ways is to ask two more humans to give us independent translation of the same source sentence.

Then we'll tell BLEU to not only look at reference 1, but go on...

This is great! But it is too expensive! Most datasets only have 1.

BLEU score is generally between 0 and 1.


### The Magic


#### Paramter Tuning


- We still haven't talked about one very important step in the SMT pipeline. The Discriminative Model.

Where are these lambdas coming from

We need some held-out, development data (not training/test)


Best estimates of parameters lambdak obtained by optimizing an objective related to translation quality (BLEU)

This is the decoding equation, argmax p(e|f) for a particular f. This is telling us to find the best translation you can according to the model and then use BLEU to compare against reference translation and then you find the lambdas that has the maximum BLEU over all possible sentence pairs in the development dataset.

The argmax inside BLEU rules out gradient ascent. Because the function is discontinues.

Line maximization algorithm