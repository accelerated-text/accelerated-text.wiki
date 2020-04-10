Accelerated Text in its core implementation provides [ConceptNet relations](https://github.com/commonsense/conceptnet5/wiki/Relations) based AMRs.

Accelerated Text supports relations listed bellow. 

# IsA

> A is a subtype or a specific instance of B; every A is a B. This can include specific instances; the distinction between subtypes and instances is often blurry in language. This is the hyponym relation in WordNet.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Subtype** - the subtype of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _IsA_ relation.

## Examples

| **Name** | **Subtype** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| Red | color || Red is a color |
| screwdriver | tool || A screwdriver is a kind of tool|
| Alimentum | family-friendly | negative | Alimentum is not a family friendly place|

# HasA

> B belongs to A, either as an inherent part or due to a social construct of possession. HasA is often the reverse of PartOf.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Part** - the part of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _HasA_ relation.

## Examples

| **Name** | **Part** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| bird | wing || A bird has a wing |
| person | name || A person has a name |
| Alimentum | bathroom | negative | Alimentum does not have a bathroom |

# PartOf

> A is a part of B. This is the part meronym relation in WordNet.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Whole** - a whole to which the object provided in the _name_ role belongs.
* (**Polarity**) - negative or positive statement about _PartOf_ relation.

This covers only part meronym. Consider expanding it to different types of meronyms:

* Part meronym: a 'tire' is part of a 'car'
* Member meronym: a 'car' is a member of a 'traffic jam'

## Examples

| **Name** | **Whole** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| tire | car || Tire is part of a car |
| driver | car | negative | Driver is not a part of a car |

# MadeOf

> A is made of B.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Material** - material out of which the object provided in the _name_ role is made of.
* (**Polarity**) - negative or positive statement about _MadeOf_ relation.

## Examples

| **Name** | **Whole** | **Polarity** | Text            |
| :--------: | :-----------: | :------------: | --------------- |
| tire | rubber || Tire is made of rubber |
| object | void | negative | Object is not made of void |

# CapableOf

> Something that A can typically do is B.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Capability** - something that the object provided in the _name_ role is capable of.
* (**Polarity**) - negative or positive statement about _CapableOf_ relation.
* (**Modality**) - specify the modality of the capability. Currently supported modalities: can, must.

## Examples

| **Name** | **Action** | **Object** | **Modality** | **Polarity** | **Text**   |
| :------: | :--------: | :--------: | :----------: | ------------ | ---------- |
| knife | spread | butter | | | Knife spreads butter |
| knife | spread | butter | can | | Knife can spread butter |
| knife | spread | butter | can | negative | Knife can not spread butter |

# AtLocation

> A is a typical location for B, or A is the inherent location of B. Some instances of this would be considered meronyms in WordNet.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Location** - location of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _AtLocation_ relation.

## Examples

| **Name** | **Location** | **Polarity** | **Text**   |
| :------: | :--------: | :--------: | :----------: |
| butter | fridge | | Butter is in the fridge |
| Nida | Neringa | | Nida is in Neringa |
| kid | school | negative | Kid is not in the school |

# LocatedNear

> A and B are typically found near each other. Symmetric.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Object** - the other object near which the object provided in the _name_ role is located.
* (**Polarity**) - negative or positive statement about _AtLocation_ relation.

## Examples

| **Name** | **Object** | **Polarity** | **Text**   |
| :------: | :--------: | :--------: | :----------: |
| fire exit | elevator | | A fire exit is near an elevator |
| Nida | Klaipėda | | Nida is near Klaipėda |
| Earth | black hole | negative | Earth is not near a black hole |

# HasProperty

> A has B as a property; A can be described as B.

## Roles
* **Name** - name of the main object or concept for which this relation is applied.
* **Property** - describing property of the object provided in the _name_ role.
* (**Polarity**) - negative or positive statement about _HasProperty_ relation.

## Examples

| **Name** | **Propert** | **Modality** | **Polarity** | **Text**   |
| :------: | :--------: | :--------: | :----------: | ------------ |
| apple | red | | | Apple is red |
| apple | red | can | | Apple can be red |
| Earth | flat | | negative | Earth is not flat |
