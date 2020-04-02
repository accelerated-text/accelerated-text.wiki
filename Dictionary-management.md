## Overview

Multi language dictionaries are managed through EDN ([Extensible Data Notion](https://github.com/edn-format/edn)) files. 

Example dictionary entry for nouns:

```
 #:acc-text.nlg.dictionary.item{:key      "box"
                                :category "N"
                                :language "Eng"
                                :forms    ["box"]}
```

Example entry for verbs:

```
 #:acc-text.nlg.dictionary.item{:key      "drink"
                                :category "V"
                                :language "Eng"
                                :forms    ["drink"]}
```

## Dictionary file use

In order to make dictionaries available in Accelerated Text EDN files have to be copied to [Accelerated Text root]/api/resources/dictionary` directory. Dictionary entries can be organised in multiple files. We recommend grouping them by language. For example `eng.edn` for English words, `ger.edn` for German. 

Accelerated Text restart is needed after dictionary change.

## Dictionary format

Dictionary entry has constant parts shared between different word types and a part which varies from part of speech type to language 

### Keys

Available keys in entry definition. Keys in *italics* mark fields which are part of speech or language specific.

* key - a key identifying the word, it will be used across all language files. Recommendation here i s to use English base form of the word, optional suffixed by part of speech tag. E.g. - `fox_N`
* category - part of speech category, available categories:
    * A - adjective (wet, dark)
    * N - noun (fox, box)
    * PN - proper noun (Nile)
    * Prep - preposition (in)
    * V - verb (run, jump)
* language - language code for this entry, use capitalised [three letter language code](https://www.loc.gov/standards/iso639-2/php/code_list.php). For example `Eng` for English, or `Ger` for German.
* *forms* - word words which will vary per part of speech, see the next section for `forms` specification.
* *attributes* - additional attributes for the entry, it will vary per language and part of speech, see description bellow. *This key is optional and can be omitted where not required*.

### Forms

In the form one has to provide a list of all the grammatical forms of a given word. Providing all forms is required only in cases where form construction is irregular. Thus for `box` it is not necessary to provide plural form `boxes` because it is constructed following standard plural word construction rules in English. Though for `knife` you'd need to specify `knives`. 

Table bellow lists forms per language, per part of speech. Numbered entries show possible variants. Note that there is always a variant `0.` where you can only provide base form of the word, and if deriving forms from it is done with regular grammar rules, then will be expanded autocratically.

| Language | Noun | Adjective | Verb |
|----------|------|--------|------|
| English  | 1. knife,knives <br> 2. knife,knives,knife,knives | 1. fat,fatter <br> 2. good,better,best,well | 1. stop,stopped <br> 2. drink,drank,drunk <br> 3. go,goes,went,gone,going |
| Spanish | 1. baston,bastones | 1. español,española <br> 2. solo,sola,solos,solas,solamente <br> 3. gran,grande,gran,grande,grandes,grandes,solamente | 1. mostrar,muestro |

### Attributes 

This optional section allows to specify *animacy*, *gender* and *case* of the word where this additional information is needed. For example in Russian language:

```
 #:acc-text.nlg.dictionary.item{:key        "require"
                                :category   "V"
                                :language   "Rus"
                                :forms      ["требует"]
                                :attributes {"Aspect" "Imperfective"
                                             "Case"   "instructive"} }
```

```
 #:acc-text.nlg.dictionary.item{:key        "electricity"
                                :category   "N"
                                :language   "Rus"
                                :forms      ["электричество"]
                                :attributes {"Gender"  "Masc"
                                             "Animacy" "Inanimate"}}

```









                                
                                


