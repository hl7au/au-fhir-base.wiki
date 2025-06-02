The following conventions apply to all additional binding keys within HL7 AU profiles.

1. A key SHALL be defined for each additional binding extension in an HL7 AU profile. 
2. Keys SHALL be lowercase, and consist of letters, numbers and hyphens only. 
3. Each key SHALL be unique per resource type within HL7 AU IGs.
4. Keys SHALL follow a consistent naming pattern that clearly identifies the resource, value set, and binding purpose.
5. Format: `adb`-`<resource>`-`<label>`-`<purpose>`
   - `adb`: fixed prefix
   - `<resource>`: abbreviated resource (e.g., medreq, obs)
   - `<label>`: short value set label (e.g., amt)
   - `<purpose>`: abbreviated binding purpose (e.g., pref, max, req)

#### Abbreviations for Binding Purpose
Binding purpose| Abbreviation
-- | --
maximum | max
minimum | min
required | req
extensible | ext
candidate | cand
current | curr
preferred | pref
ui | ui
starter | start
component | comp

Examples: 
- `adb-med-amt-pref`: Preferred additional binding to an AMT value set on the Medication resource.
- `adb-obs-gender-ext`: Extensible binding to a gender value set on the Observation resource.

#### Reuse rules
1. A key defined in a base profile MAY be reused in a derived profile if and only if the value set and binding purpose remain unchanged.
2. If the value set or binding purpose is changed in a derived profile, a new key SHALL be defined. 
3. New bindings added in new derived profiles are to use new keys. 
  