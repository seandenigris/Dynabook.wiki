Midway into the project, it was decided that all objects accessible from the Soup should set their UID during initialization instead of lazily. Since these objects' identity is important, and the UID is the fingerprint that survives between images, it seems to make sense and can also help when debugging.

To migrate your existing objects which may not have their UIDs set:
```smalltalk
changedClasses := { CwSoftware. LlAuthoredWork. PpInventoryItem. MpRelatableEntity. PpValue. RlResource. SmallProject. PpEvent }.
changedClasses do: [ :cls | cls allSubInstancesDo: #ensureUUID ]
```