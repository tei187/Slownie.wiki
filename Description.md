## General
Slownie package is a set of classes meant to transcribe currency values into it's wordly form. It supports every ISO4217-defined currency (by 2022-01-19) and allows translation to German, English and Polish languages. The package has no requirements other than PHP ^7.3

## Namespace
* tei187
  * **Slownie**
    * **Currency** _(class handling proper signing of set currency)_
    * **DE** _(German translation handler)_
    * **EN** _(English translation handler)_
    * **PL** _(Polish translation handler)_
    * **Slownie** _(abstract class for translation handlers)_
  * **Resources**
    * **DE** _(translation of numbers in German)_
    * **EN** _(translation of numbers in English)_
    * **PL** _(translation of numbers in Polish)_
    * **ISO4217**
      * **DE** _(translation of currencies in German)_
      * **EN** _(translation of currencies in English)_
      * **PL** _(translation of currencies in Polish)_
      * **Xref** _(cross-reference table between digit and char ISO4217 codes)_

## Why?
I've noticed that the required "words" transcription was often botched in order documents that went through my desk, so for example $150.000 got transcribed as "one hundred fifty dollars" which is of course incorrect. It is hardly a big deal, definately something that isn't a huge problem when it comes to legislature, but generally seemed very unprofessional. As such, it deemed necessary to create a script that would automatically translate currency values into correct words form in few select languages. As such, this. :)

## Further reading
* [tei187/slownie @ packagist](https://packagist.org/packages/tei187/slownie)
* [List of ISO 4217 codes @ wikipedia](https://en.wikipedia.org/wiki/ISO_4217#Active_codes)