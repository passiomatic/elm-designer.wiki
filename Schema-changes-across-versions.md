Changes to the document serialization structure will be documented here. Initial schema version is 4 (the numbering includes the old Electron releases).

A **MAJOR change** is considered as such when: 

* A record field is deleted or renamed
* There's a fundamental type change, e.g.: `fontColor : Local Color` becomes `fontColor : Animated (Local Color)`

A **minor change** is considered as such when:

* A new record field is added
* A new custom type variant is added

Every MAJOR schema change requires to adjust decoders in a significant way, so we should try to minimize such changes or at least to group those into a major schema version bump.

With `elm-codec` we can add new fields using `Maybe`'s or `withDefault`: e.g. https://ellie-app.com/htX5m7yc42ga1 

## Elm Designer version 0.4.1 

* Minor change: new `Device` variant, get rid of _unused_ `DeviceModel` one ([issue #48][i48])
* Minor change: add new `ImageData` `width`, `height` and `mimeType` fields


[i48]: https://github.com/passiomatic/elm-designer/issues/48