- [Nominal dLDD Release with PDS4 Information Model](#nominal-dldd-release-with-pds4-information-model)
  * [Prep dLDDs for Steward Review](#prep-dldds-for-steward-review)
    + [Verify LDDTool and Ops Config](#verify-lddtool-and-ops-config)
    + [Update [LDD Template CI config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml)](#update--ldd-template-ci-config--https---githubcom-pds-data-dictionaries-ldd-template-edit-master-github-workflows-ldd-ciyml-)
    + [Execute script to update repos](#execute-script-to-update-repos)
  * [Prep dLDDs for Release](#prep-dldds-for-release)
    + [Verify LDDTool and Ops Config](#verify-lddtool-and-ops-config-1)
    + [Execute script to prep web pages and download all released schemas](#execute-script-to-prep-web-pages-and-download-all-released-schemas)
  * [After Release](#after-release)
    + [Update [LDD Template CI config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml)](#update--ldd-template-ci-config--https---githubcom-pds-data-dictionaries-ldd-template-edit-master-github-workflows-ldd-ciyml--1)
- [Off-nominal dLDD Release](#off-nominal-dldd-release)

# Nominal dLDD Release with PDS4 Information Model

## Prep dLDDs for Steward Review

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

2. Source the virtual environment
```
source $HOME/.virtualenvs/pdsen-ops/bin/activate
```

3. Go pdsen-operations codebase and pull for latest changes to code (if any)
```
cd $HOME/pdsen-operations
git pull origin master
```

4. Execute script to deploy new versions to all repos (update version for the current release)
```
$ cd bin/ldds
$ ./prep_for_ldd_release.sh
prep_for_ldd_release.sh <pds4_release_number>
          * pds4_release_number - e.g. 1.15.0.0

$ prep_for_ldd_release.sh 1.16.0.0
```

Unfortunately, the output is not great to monitor, but you should be able to go out to any of the dLDDs at https://github.com/pds-data-dictionaries/ and see pull requests being generated for each of the repos. You should also see a significant amount of email traffic for the creation of those pull requests.

5. If any repo's build FAILs, investigate if it is an issue with the tools, or an actual validation issue with the IngestLDD when running LDDTool / validation. If it is the latter, identify the issues, and contact the appropriate steward of the issues.

---

## Prep dLDDs for Release

### Verify LDDTool and Ops Config
* Verify a new version of LDDTool [has been released](https://github.com/NASA-PDS/pds4-information-model/releases) with this build
* Check that [Ops Config](https://github.com/NASA-PDS/pdsen-operations/blob/master/conf/ldds/config.yml) lists all of the dLDDs

### Execute script to prep web pages and download all released schemas
1. Login to pds-gamma as the pds4 user

2. Source the virtualenv
```
source $HOME/.virtualenvs/pdsen-ops/bin/activate
```

3. Go pdsen-operations codebase and pull for latest changes to code (if any)
```
cd $HOME/pdsen-operations
git pull origin master
```

4. Execute [ldd-corral.py script](https://github.com/NASA-PDS/pdsen-operations#ldd-corralpy) to pull all schemas and generate web page (update version for the current release)
```
$ cd bin/ldds
$ ldd-corral.py --pds4_version 1.16.0.0 --token $GITHUB_TOKEN
```

## After Release

### Update [LDD Template CI config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml)

1. Update [config](https://github.com/pds-data-dictionaries/ldd-template/edit/master/.github/workflows/ldd-ci.yml) to use the operational version of the PDS4 Information Model (NOTE: This will fail until the PDS4 IM is made public, but that is OK for now):

Was:
```bash
# Baseline: Set pds4 version to versions from file
# echo "::set-output name=matrix::{\"pds4_version\": $versions}"
          
# Example of using development PDS4 Release for v1.16.0.0
# Update with appropriate version as needed
echo "::set-output name=matrix::{\"pds4_version\": $versions, \"include\":[{\"pds4_version\":\"1.16.0.0\",\"pds4_development_release\":true}]}"
```

Is: (comment out previous line, uncomment out example, and replace with new PDS4 Version)
```bash
# Baseline: Set pds4 version to versions from file
echo "::set-output name=matrix::{\"pds4_version\": $versions}"
          
# Example of using development PDS4 Release for v1.16.0.0
# Update with appropriate version as needed
# echo "::set-output name=matrix::{\"pds4_version\": $versions, \"include\":[{\"pds4_version\":\"1.16.0.0\",\"pds4_development_release\":true}]}"
```

2. Update [pds4_versions.txt](https://github.com/pds-data-dictionaries/ldd-template/blob/master/pds4_versions.txt) by replacing the version in the file with the version to be released (e.g. 1.16.0.0).

3. Cleanup open release PRs that were not merged.
```
TBD
```

4. Update Github CI config for all repos.
TBD script

---

# Off-nominal dLDD Release
TBD