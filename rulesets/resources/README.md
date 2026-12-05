# HPXML Schematron

The Schematron files in this directory define the rules used to validate that an HPXML file has the inputs required (or disallowed) for an OpenStudio-ERI simulation.

- `301validator.sch`: The Schematron document to edit.
- `301validator_faster.sch`: Auto-generated from `301validator.sch` (do not edit by hand). This is the file used at runtime; it merges rules into fewer patterns for faster validation.

## Updating the Schematron

1. Edit `301validator.sch`, keeping exactly one `sch:rule` per `sch:pattern`.
2. From the repository root, run `openstudio tasks.rb update_measures` to regenerate `301validator_faster.sch`.

The test `test_faster_schematron_doc_is_up_to_date` fails if `301validator_faster.sch` is out of date.
