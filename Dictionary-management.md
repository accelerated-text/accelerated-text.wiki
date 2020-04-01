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

In order to make dictionaries available in Accelerated Text EDN files have to be named using [three letter language code](https://www.loc.gov/standards/iso639-2/php/code_list.php). For example `eng.edn` for English, or `ger.edn` for German.

Dictionary EDN files have to be copied to `[Accelerated Text root]/api/resources/dictionary`.

Accelerated Text restart is needed after dictionary change.


