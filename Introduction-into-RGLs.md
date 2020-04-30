# Intro
RGL - Resource Grammar Library, but in our context it is low level grammar structures

Easiest way to get glimpse on it, is to try in practice, so here goes a simple tutorial

## Building RGLs
We start with defining part “X is in Y”, eg. “RestaurantX is located in the city center”

![InAreaRGL](https://github.com/tokenmill/accelerated-text/raw/master/docs/assets/rgl-tutorial-image1.png)

Since it is very low level, overwhelming amount of information needs to be given. The good part — all other RGLs will look very similar and share most of this information.
Ok, so lets go from left-to-right. 
- _mkText (S)_ — we’re saying, that the result of this block is an actual text and to create it, we need a single sentence (S)

- _mkS(Tense*, Ant*, Pol*, Cl)_ — the result of this block is a sentence. It looks very complicated, because input is four (!!!) parameters. However, three of those are optional. Tense — you can specify what tense to use for verbs (Past, Present etc), default is present. Pol — this is polarity, you can make sentence into positive or negative by changing this optional parameter. Ant — this is anteriority, you can optionally use it. And the final, actually required parameter is Cl — clause. This is a common gramatical construct, for better explanation, refer to https://www.grammar-monster.com/glossary/clause.htm , but in short, this is combination of Nouns, Adverbs, Verbs and other parts, which can create standalone sentence.
- _mkNP(N)_ — the result of this block is a Noun-Phrase, as an input it takes Noun. Usually you use NP (NounPhrase), when you want to pass either pure Noun, or extended eg. having a determiner in front of it. In the low level we don’t really care about it, and on high level we do allow more freedom.
- _mkAdv(Prep, NP)_ — the result of this block is an Adverb, as an input it takes Preposition and another NounPhrase. In this case, we make “in the Y”, where Y can be anything.

![ActionAtRGL](https://github.com/tokenmill/accelerated-text/raw/master/docs/assets/rgl-tutorial-image2.png)

Another RGL, which serves virtually the same function, we call ActionAt, the sentence it builds is: “X is <action> in the Y”, so we can say “X is located in the Y”.
Most of the parts are identical to example before (as I said, it is overwhelming only at the start), the most notable exceptions are:
- We do have Tense parameter used. As you can see, it’s just simply “pastTense” and that’s it.

- the mkCl function differs, now it takes NP and VP. This is because, Clause can have multiple implementations, and we can use any of those. We defined NP and Adverb before, now the unknown is VP — verb phrase. Similarly like with Noun, we can have simple Verb as V, but converting to VerbPhrase we add more freedom of constructing verb itself. And because we used “pastTense”, this verb will be automatically converted to the Past Tense.

And for the last example, lets cover “is not family friendly”

![ConditionRGL](https://github.com/tokenmill/accelerated-text/raw/master/docs/assets/rgl-tutorial-image3.png)

Again, most of the things overlaps with previous cases, the most notable thing is that we use logical block If and depdending on the result we change polarity to either positive or negative. So if we have “family friendly” as our Phrase parameter polarity can either make “family friendly”, or “not family friendly”.

There are more RGLs, but most of them are same thing over and over again. Our intention is to make RGL layer totally universal, so that no clients actually need to create and edit these.