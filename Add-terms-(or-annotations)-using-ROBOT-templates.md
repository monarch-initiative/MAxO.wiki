# Merging a ROBOT template into MAxO

By [Nicole Vasilevsky](https://orcid.org/0000-0001-5208-3432), _updated 2022-07-28_

## Merging a ROBOT template into Mondo:

### Description
ROBOT can be used to add new terms or new annotations to terms via a spreadsheet format. You can add new terms (and annotations) to MAxO, or just add new annotations, like add new synonyms or definitions. Using this ROBOT workflow is very helpful if you need to add a lot of new terms or annotations at once. ROBOT encodes both the template and the data in the same TSV; after the table header, the second row basically encodes the entire template logic, and the data follows in table row 3.

### Instructions

1. Create Google sheet with ROBOT template. For example, see this [spreadsheet](https://docs.google.com/spreadsheets/d/1raMIqqnkgX4Kpymwf7lnxxf_1QTfXj59Yy7ceuw5OvM/edit#gid=0). See more details about ROBOT templates [here](https://oboacademy.github.io/obook/lesson/templates-for-obo/#robot-template-vs-dosdp-template).
1. Click File->Share->Publish to the Web.
1. Publish the specific sheet as TSV.
1. Copy the link to the TSV.
1. Run `git checkout master — maxo-edit.owl`  to revert maxo-edit.owl to the state it is on the master branch. This is only important if you have run the template command before.
1. Run `sh run.sh make TEMPLATE_URL="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ_G0rImuYa8o72cgQ97bH7xIq_V4TF6YfHkQaQY7HJUElcolO2RSh4bE7d50HTlSL1Vq7LoRJSkKBD/pub?gid=875350397&single=true&output=tsv" merge_template -B`  (the URL in the quotes (after the equal sign) should be your template link you have copied)
1. If all went well, `maxo-edit.owl` will be updated with the template.
1. Create a branch and move changes to the branch. 
1. Open Protege and spot-check the changes. If everything looks okay, save as and save the file.
1. As always, carefully review the diff before committing.
1. Create a pull request.

**Note** - If you just want to module a tsv you have edited locally, place it somewhere into the `src` directory and run:
`sh run.sh make merge_template MERGE_TEMPLATE="modules/name_of_your_template.tsv"`

## Recompile the template:

1. Check out the current maxo-edit from master: `git checkout master -- maxo-edit.owl`
1. In terminal: sh run.sh merge_template -B
