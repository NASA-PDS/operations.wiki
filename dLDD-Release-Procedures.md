# Nominal dLDD Release with PDS4 Information Model

### Check on LDDTool
Verify a new version of LDDTool [has been released](https://github.com/NASA-PDS/pds4-information-model/releases) with this build

### Update [LDD Template CI config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml)
* Update [config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml) to use the "development" version of the PDS4 Information Model:

Was:
```bash
# Baseline: Set pds4 version to versions from file
echo "::set-output name=matrix::{\"pds4_version\": $versions}"
          
# Example of using development PDS4 Release for v1.16.0.0
# Update with appropriate version as needed
# echo "::set-output name=matrix::{\"pds4_version\": $versions, \"include\":[{\"pds4_version\":\"1.16.0.0\",\"pds4_development_release\":true}]}"
```
Is: (comment out previous line, uncomment out example, and replace with new PDS4 Version)
```bash
# Baseline: Set pds4 version to versions from file
# echo "::set-output name=matrix::{\"pds4_version\": $versions}"
          
# Example of using development PDS4 Release for v1.16.0.0
# Update with appropriate version as needed
echo "::set-output name=matrix::{\"pds4_version\": $versions, \"include\":[{\"pds4_version\":\"1.16.0.0\",\"pds4_development_release\":true}]}"
```

* Commit changes to master
```bash
$ git commit -m "Prep LDD CI/CD for IM Release"
```

### 

# Off-nominal dLDD Release
TBD