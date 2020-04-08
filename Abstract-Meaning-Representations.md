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

Accelerated Text in its core implementation provides [ConceptNet relations](https://github.com/commonsense/conceptnet5/wiki/Relations) based AMRs.

Accelerated Text supports relations listed bellow. 

## IsA

> A is a subtype or a specific instance of B; every A is a B. This can include specific instances; the distinction between subtypes and instances is often blurry in language. This is the hyponym relation in WordNet.

### Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Subtype** - the subtype of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _IsA_ relation.

### Examples

| **Name** | **Subtype** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| Red | color || Red is a color |
| screwdriver | tool || A screwdriver is a kind of tool|
| Alimentum | family-friendly | no | Alimentum is not a family friendly place|

## HasA

> B belongs to A, either as an inherent part or due to a social construct of possession. HasA is often the reverse of PartOf.

### Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Part** - the part of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _HasA_ relation.

### Examples

| **Name** | **Part** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| bird | wing || A bird has a wing |
| person | name || A person has a name |
| Alimentum | bathroom | no | Alimentum does not have a bathroom |


## PartOf

> A is a part of B. This is the part meronym relation in WordNet.

### Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Whole** - a whole to which the object provided in the _name_ role belongs.
* (**Polarity**) - negative or positive statement about _PartOf_ relation.

This covers only part meronym. Consider expanding it to different types of meronyms:

* Part meronym: a 'tire' is part of a 'car'
* Member meronym: a 'car' is a member of a 'traffic jam'

### Examples

| **Name** | **Whole** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| tire | car || Tire is part of a car |
| driver | car | no | Driver is not a part of a car |

## MadeOf

> A is made of B.

### Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Material** - material out of which the object provided in the _name_ role is made of.
* (**Polarity**) - negative or positive statement about _MadeOf_ relation.

### Examples

| **Name** | **Whole** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| tire | rubber || Tire is made of rubber |
| object | void | no | Object is not made of void |