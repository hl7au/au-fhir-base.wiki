The following conventions apply to all invariants within HL7 AU profiles (of resources and datatypes).

| element       | include       | convention    |
| ------------- | ------------- | ------------- |
| [element.constraint.key](http://hl7.org/fhir/elementdefinition-definitions.html#ElementDefinition.constraint.key) | yes | 1) For invariants not on slices: `'inv-'<abbreviated resource name>'-'<integer, starting from 0>` (There are no conventions on how to form abbreviations.) e.g. Invariants defined in AU Base BodySite profile: _inv-bodsit-0_, _inv-bodsit-1_ <br />2) For invariants on slices: `'inv-'<abbreviation of slice name>'-'<integer, starting from 0>` (There are no conventions on how to form abbreviations.) e.g. _inv-csp-0_, _inv-npio-0_, _inv-hpio-0_ |
| [element.constraint.severity](http://hl7.org/fhir/elementdefinition-definitions.html#ElementDefinition.constraint.severity) | yes | Use `'error'` (unless 'warning' is specifically required) |
| [element.constraint.human](http://hl7.org/fhir/elementdefinition-definitions.html#ElementDefinition.constraint.human) | yes | Conformance verbs are 'shall' and 'shall not' |
| [element.constraint.expression](http://hl7.org/fhir/elementdefinition-definitions.html#ElementDefinition.constraint.expression) | yes | Use relative paths |

### Obsolete patterns
* `'inv-'<abbreviation of slice name>'-value-'<integer, starting from 0>` e.g. _inv-ihi-value-0_, _inv-hpio-value-0_ - replace with _inv-ihi-0_, _inv-hpio-0_
* `'inv-'<abbreviation of slice name>'-length'` e.g. _inv-asic-abn-length_ - replace with _inv-asic-abn-0_
* `'inv-'<abbreviation of slice name>'-'<use case>` e.g. _inv-dva-number-gold_, _inv-amt-tpuu_ - replace with _inv-dva-number-0_, _inv-amt-0_
* `'inv-'<something random>` e.g. _inv-ahpra-value-id-0_, _inv-ahpra-qual-value-0_