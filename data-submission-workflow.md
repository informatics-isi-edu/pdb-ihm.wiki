Detail of what scripts need to be called and what tables each script need to update.

## mmCIF file processing (Step 2)

### Installation
 - To do: 
    - Brinda is going to send the Git repo with instruction on how to install library
    - Brinda gives a hello world script similar to testSchemaDataPrepValidateIHM.py (with the goal to test that the installation is proper)
 
#### Installation Instruction for python-ihm
  1. 
  2. 

#### Installation Instruction for RCSB
  1. git clone 
  2. pip install 

### Workflow detail
- Convert PDB or CIF to mmCIF using [python-ihm](https://github.com/ihmwg/python-ihm): `python3 make-mmcif.py`
  - Requires [Biopython](https://biopython.org), and make-mmcif.py
- Copy output.cif from the previous step to rcsb/db/tests-validate/test-output/ihm-files
- Convert mmCIF to JSON using [py-rcsb_db](https://github.com/rcsb/py-rcsb_db): `python3 rcsb/db/tests-validate/testSchemaDataPrepValidate-ihm.py`
Requirements for this step:
  - Brinda will provide the followings files that need to be properly installed: 
    - a python script i.e. rcsb/db/tests-validate/testSchemaDataPrepValidate-ihm.py
    - Pre-configure exdb-config-example-ihm.yml in rcsb/db/config
    - Pre-configure rcsb/db/define/SchemaDefBuild.py
    - Pre-configure CACHE/data_type_and_coverage/scan-ihm_dev-type-map.json by running repo_scan_cli
    - Pre-configure ihm-extension.dic in CACHE/dictionaries
    - Copy outputfile from step a to rcsb/db/tests-validate/test-output/ihm-files (step b)
    - Output JSON file in rcsb/db/tests-validate/test-output
    - Use JSON file to populate tables


### Upload File processing (Step 4)
- Check out a file from Entry_Related_File table that hasn't been processed.
- Retrieves the file from hatrac.
- Populates the file's corresponding table (using the File_Type) with the file content. Make sure that a foreign key for each individual row to the Entry_Related_File is added. 

### Export entry into mmCIF File (export) 
- 
