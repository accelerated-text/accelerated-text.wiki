**Note**. Accelerated Text is not a strict implementation of AMR specification, there are differences between AMR and our approach. Any comments and suggestions in that regard are very welcome!

# Conceptual differences

Accelerated Text bases it's text construction blocks on the idea of _Abstract Meaning Representations_. We are not strictly following their specification though.

AMR v1.2 spec states the following [slogans](https://github.com/amrisi/amr-guidelines/blob/master/amr.md#amr-slogans)

1. AMR captures the rough meaning of a sentence in a single, traversable directed acyclic graph.
1. AMR does not say anything about how it wants to be processed.
1. _AMR is not an interlingua._
1. There are no nouns and verbs in AMR.
1. When we write AMR by hand, constituent trees and dependency trees are generally not needed.
1. We cannot read off a unique English sentence from an AMR.

Point *3* is not in accordance with what Accelerated Text allows. _Document Plans_ are the basis for the multi language text generation.

AMR also lists the following [limitation](https://github.com/amrisi/amr-guidelines/blob/master/amr.md#limitations-of-amr-12):

> It does not include deep frames such as Earthquake (with roles for magnitude, epicenter, casualties, etc) or Pregnancy (with roles for mother, father, baby gender, time since inception, etc). AMR 1.2 looks forward to AMR 2.0!

While in Accelerated Text we'd allow such specification.

# ConceptNet

Accelerated Text in its core implementation provides ConceptNet based AMRs.

