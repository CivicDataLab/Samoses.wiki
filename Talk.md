I'm decomposing it into two parts:

1. The introduction to SMT which would consist of the pipeline, learning a translation model, applying a translation model and evaluating translation
2. The parameter tuning - Something without which you cannot do machine translation.

The introduction to Statistical machine translation without showing lot of equations.

So when we have documents in our source language and here im using source language as Hindi and we send the this text to the black box SMT and then comes out the documents in the target language that we desire, which in this case in English.

One thing to mention here is that even though we talk of documents, Hindi documents going to a english document as MT exists. We model translations at the level of sentences, we dont know anything about intra sententrial relationship. The boundaries are externally imposed and the MT system doesn't know anything about it.


The two things to have ideally is:

The translation must be semantically adequate, which means that all of the meaning in the source language in the sentence/document should carry over to the target language. So there should be no meaning lost.

And the other thing is whatever meaning rendered in the target language, is fluent in that language. So words shouldn't be in some random order.

So adequacy and fluency are the two domains we are aiming for.

So, little bit of history:

Machine Translation System was first conceived by Warren Weaver in 1949, when he wrote this memoir called Translations and its a interesting read. If we think about what he was thinking from the book, as to whether a machine can do the translation. The Machine Translation domain went through lot of highs and lows in the last two decades, Machine Translation has become the most challenging task in NLP community.

Before Late 80s,

There were three popular approaches:

Rule Based - Write a bunch of rules that takes specific parts of the source language and translate them to specific parts of the target language. So we dont do any analysis as to what source language is, we just write rules. And as we can see, it requires a lot of knowledge and effort, so not very ideal for large scale translatiions.

Interlingual Translations - Here we basically take the source language text and you reduce it to language independent formalism and then you generate the target language text from that formalism. As you can imagine it involves lot of analysis and lot of moving parts that dont always work together very well.

Transfer Based - So what if we do something in the middle. where we do some bit of analysis and write some sort of rules to transfer from that analytic form to the target language analytic form. So its not all the way to language independent its going little bit towards it.


All three approaches no longer exists. Except for Rule Based in few hybrid systems.


So Statistical Machine Translation


Its driven by methods taken from Statistical Machine Learning community

0 - You go and find lots and lots of data as you would expect from machine learning techniques.
The data has to be special kind of data. It has to be text in the source language for example Hindi and text in the target language for example English at the level of sentences. So somebody should have gone through and said that this sentence translates to this sentence exactly. After we have this huge amounts of data, then,

1 - Apply a learning algorithm to parallel corpora and build an approximate model of human translation. We call it approximate because we are striving for exactly how a human does it

2 - Apply learned model to new Source Language text and obtain translations in TL. Typical machine learning setup. So one caveat here is that its not the unseen source language text. so one of the big things about SMT is if you are trying to translate word (hindi words that you have never seen before) it cant do it. it can translate different words that it has seen before. so its essentially memorizing translations from large amounts of data. as we'll go through, you'll see it.

Assuming that Step 0 is done. So we have found this parallel corpus or bitext, where we have sentence level correspondences between hindi and english.

We take this data and pass it through this black box that will be explained in detail later.
This black box learns what phrases in Hindi Language translate to what phrases in English language and it also outputs the likelihood of the sentences translating to each other.

So, what we get out is the chinese to english translation model. And this is the thing which accounts for semantic adequacy. that is, meaning expressed in Hindi language, the model should produce all the sentences that express the same meaning in English Language.

For the fluency, you take the english part of the bitext and you give to this other model called Language model. We are using N-gram model, where, we learn the probability of "woman" occuring before "the" is higher than "woman" before "of". So we have this model which addresses both semantic adequacy and linguisic (or language) fluency.

We can do a small excercise here:

Build a matrix of Hindi words that correspond to English words. and this is called Alignment Matrix.

Fine, but its still on the word level. Remember SMT works on sentence level.

(read from slides)

So we are trying to generalize words to phrases.


We have a huge list of english phrases corresponding to hindi phrases. we have done that on the entire training data

The next thing is we need to get some sense of goodness of these phrases that you've learnt. What we try to do then to try to compute the feature function.

These feature functions are mostly the relative frequency features that you can measure by maximum likelihood estimation. For example:

1. you started with a bunch of phrases. how many times did you see the hindi phrase c1, c2 extracted with the enlgish phrase e1, e2 as supposed to all the phrases extracted with it. So we use the frequncy of the hindi phrase c1, c2 with all the english phrases extracted from it as the denominator.
2. Looking inside the phrases how well do the words in the english phrase translate to the words in the hindi phrase. so you go back to the alignments you have discovered and say how many times did the word "the" in english translate to the hindi word (whatever equivalent, if there is one) within all phrases. So this is to get the goodness inside the phrase

So at this point we have a huge list of phrasal correspondences and for each of them we have list of features we have computed. How do we combine these two together to something that we could use as a model.


The most common approach is to use a Descriminative Moddel.

We want to directly model the conditional probability of generating the translation e for a given source language f. You dont have to pay attention to the math. All you need to know is that all we are doing is taking a feature function and multiplying by lambda and then summing them all together. Just some sort of additie socre that describes the weighted combination of all the features.


So this model describes the likelihood of generating target language sentence e given the source language sentence f.

How do we apply the model??

------------------------------------------------------------------------------------------------------------

PARAMETER Tuning

we'll figure out where are these lambdas coming from. these lambdas are called Parameters. figuring out what these lambdas are is what the Parameter tuning is.


The best way to estimate lambdas objectively is not to use model score. not to maximize p(e|f), but to maximize the translation quality. we want the best translation quality and not the model score.


whats the best objective here?

the closest to human translation automated metric we know is BLEU.


Notice that this is just the decoding equation (the argmax part) for a particular f. Use BLEU to compare against reference translation. find the lambdas that has the maximum BLEU over all possible sentence pairs in our held-out data. so thats the reason we have the argmax which indicates for the lambdas at which this sum is the maximum.

notice that the denominator is just a constant. we are just summing over all the e's

if we take the log on the numerator we end up with basically a weighted sum. its lambda times h over all the possible features.

if we extend this thought, we could hold all the lambdas constant except one.

what if we optimize one lambda at a time instead of optimizing all of the other. then we can do the line maximization which is a well known way of optimizing a single parameter.

the collection of those optimized values that give you the largest BLEU increase over the dev set, thats the lambdas you pass on to the next iteration.