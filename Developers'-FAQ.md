## Why are there three different language settings?

For some thesauri, it makes sense to distinguish primary and secondary languages - e.g. if preferred labels should always be in English while other languages are allowed for alternative labels. Similarly, the selection of label languages does not necessarily apply to notes.

Thus iQvoc's instance configuration distinguishes the following settings:

* selectable languages for preferred labels (`languages.pref_labeling`)
* selectable languages for alternative labels (`languages.further_labelings.Labeling::SKOS::AltLabel` by default)
* selectable languages for notes (`languages.notes`)

Note that the selection of primary (i.e. pref. label) languages determines the available interface languages and is used for routing in the locale part of the URI.

The first value in pref_labeling_languages also determines the default UI localization when calling unlocalized URIs.