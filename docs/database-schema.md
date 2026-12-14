# Database schema

## Medicines

Mongoose model `Medicine` resolves to the `medicines` collection. `_id` is the DDInter ID. `genericName` preserves the source display name and `searchName` holds its normalized lowercase lookup form. The collection has the default unique `_id` index and a nonunique `searchName` index for name lookup and prefix autocomplete. The DDInter CSVs supply no brand names or synonyms. The full design and normalization rules are in [the DDI schema](ddi/04-schema.md) and [name standardization notes](ddi/06-name-standardization.md).

## DrugInteractions

Mongoose model `DrugInteraction` resolves to the `druginteractions` collection. `medicineA` and `medicineB` refer to medicine IDs and are stored in ascending canonical order. `severity` is one of `major`, `moderate`, `minor`, or `unknown`. `source` is `DDInter` and `sourceVersion` identifies the inspected CSV snapshot. A unique compound index on `(medicineA, medicineB)` prevents duplicate pairs. The CSVs contain no interaction descriptions. See [the DDI schema](ddi/04-schema.md) and [import report](ddi/05-import-report.md) for counts and provenance.
