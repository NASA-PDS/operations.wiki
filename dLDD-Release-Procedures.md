# Nominal dLDD Release with PDS4 Information Model

### Verify LDDTool and Ops Config
* Verify a new version of LDDTool [has been released](https://github.com/NASA-PDS/pds4-information-model/releases) with this build
* Check that [Ops Config](https://github.com/NASA-PDS/pdsen-operations/blob/master/conf/ldds/config.yml) lists all of the dLDDs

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

* Commit changes to master (or to a branch and merge into master)
```bash
$ git commit -m "Prep LDD CI/CD for IM Release"
```

### Execute script to update repos
1. Login to pds-gamma as the pds4 user
2. cd go pdsen-operations codebase and pull for latest changes to code (if any)
```
cd $HOME/pdsen-operations
git pull origin master
```
3. Execute script to deploy new versions to all repos (update version for the current release)
```
$ cd bin/ldds
$ ./prep_for_ldd_release.sh
prep_for_ldd_release.sh <pds4_release_number>
          * pds4_release_number - e.g. 1.15.0.0

$ prep_for_ldd_release.sh 1.16.0.0
```

Unfortunately, the output is not great to monitor, but you should be able to go out to any of the dLDDs at https://github.com/pds-data-dictionaries/ and see pull requests being generated for each of the repos. You should also see a significant amount of email traffic for the creation of those pull requests.

4. If any repo's build FAILs, investigate if it is an issue with the tools, or an actual validation issue with the IngestLDD when running LDDTool / validation. If it is the latter, identify the issues, and contact the appropriate steward of the issues.

### 

# Off-nominal dLDD Release
TBD