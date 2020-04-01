## Overview

Multi language dictionaries are managed through EDN ([Extensible Data Notion](https://github.com/edn-format/edn)) files. 

Example dictionary entry for nouns:

```
 #:acc-text.nlg.dictionary.item{:key      "box"
                                :category "N"
                                :language "Eng"
                                :forms    ["box" "boxes"]}
```

Example entry for verbs:

```
 #:acc-text.nlg.dictionary.item{:key      "drink"
                                :category "V"
                                :language "Eng"
                                :forms    ["drink" "drank" "drunk"]}
```

## Dictionary file usage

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


                                
                                


