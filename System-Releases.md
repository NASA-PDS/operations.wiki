## Prep for I&T

### 1. Build PDS4 Information Model
**Responsible Party:** @jshughes

TBD procedure from @jshughes

### 2. Stage IM for I&T
**Responsible Party:** @c-suh

1. On I&T machine, copy IM to develop directory at `$HTDOCS_HOME/datastandards/schema/develop/pds/`

2. Add to Subversion.

```bash
# HTDOCS_HOME is set in .bash_profile
ssh pds@MY_MACHINE

# set pds4_version for easy use across command through rest of procedure
pds4_version=1G00

# example for 1G00 release
cd $HTDOCS_HOME/datastandards/schema/develop/pds/
svn add *$pds4_version*
```

3. Next we need to restrict access to the released LDDs to internal JPL only. Still logged in as `pds` user, open the following file: `$HTDOCS_HOME/datastandards/schema/released/pds/v1/.htaccess`

4. Uncomment out the `FilesMatch` block, and replace the previous IM version with the latest. For example, to restrict access to a staged version of 1G00 of the IM:

```html
<FilesMatch "^PDS4_PDS_.*1G00\..*$">
    Require ip subnet.1.he.re/16 subnet.2.he.re/16 subnet.3.he.re/16
</FilesMatch>
```

5. Commit the IM files and .htaccess to Subversion.
```bash
svn commit $HTDOCS_HOME/datastandards/schema/develop/pds/*$pds4_version* $HTDOCS_HOME/datastandards/schema/released/pds/v1/.htaccess -m "stage PDS4 $pds4_version dictionaries for I&T"
```

6. Copy the staged IM from develop to the staged release directory. For example, for build 1G00 of the IM:
```bash
rsync -av $HTDOCS_HOME/datastandards/schema/develop/pds/*$pds4_version* $HTDOCS_HOME/datastandards/schema/released/pds/v1/
```

7. Add, commit, and push updates to GitHub. (replace IM version as appropriate)
```bash
cd $HTDOCS_HOME/datastandards/schema/released/pds/v1/
git add *$pds4_version*
git commit -m "stage PDS4 $pds4_version dictionaries for I&T"
git push
```

8. Spot check that all the permissions are set properly:
* Should work anywhere on the web: https://pds-gamma.jpl.nasa.gov/datastandards/schema/develop/pds/PDS4_PDS_<IM_version>.xsd
* Should work INSIDE JPLNet ONLY: https://pds-gamma.jpl.nasa.gov/pds4/pds/v1/PDS4_PDS_<IM_version>.xsd

9. Go to production machines and update from Subversion with IM.
```bash
cd $HTDOCS_HOME/datastandards/schema/
svn update .

cd $HTDOCS_HOME/datastandards/schema/released/
git pull origin main
```

10. Spot check that all the permissions are set properly:
* Should work anywhere on the web: https://pds.nasa.gov/datastandards/schema/develop/pds/PDS4_PDS_<IM_version>.xsd
* Should work INSIDE JPLNet ONLY: https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_<IM_version>.xsd

---

### Build Software
**Responsible Party:** @tloubrieu-jpl

#### Tools Requiring Pre-Build

##### PDS4-JParser
```
$ build/pre-build.sh

pre-build.sh <dev_or_ops> <IM version>
     dev_or_ops - still in dev or released
     IM Version - e.g. 1D00
```

##### Validate
```
$ build/pre-build.sh
pre-build.sh <new-pds4-jparser-version>
```

2. Build and release Validate with new PDS4-JParser
2. Build and release PDS4 Information Model
3. Generate RDD (Build Summary)

#### Builds Apps
TBD

## Stage Release

### Remove security from PDS4 IM directory
**Responsible Party:** @c-suh

1. As `pds` user on I&T machine, update `$HTDOCS_HOME/datastandards/schema/released/pds/v1/.htaccess` to no longer restrict access to internal use. For example, to remove the restricted access to a staged version of 1G00 of the IM, you can just comment this out:

```
# <FilesMatch "^PDS4_PDS_.*1G00\..*$">
#    Require ip <subnet_1>/16 <subnet_2>/16 <subnet_3>/16
# </FilesMatch>
```

3. Commit updates to `.htaccess` to Subversion.
```bash
cd $HTDOCS_HOME/datastandards/schema/released/pds/v1/
svn commit .htaccess -m "release PDS4 1G00 dictionaries for public use"
```

4. Spot check permissions worked on pds-gamma and verify the schema is available outside of JPLNet, e.g. https://pds-gamma.jpl.nasa.gov/pds4/pds/v1/PDS4_PDS_1G00.xsd (replace with current IM version)

5. Once all other release staging activities have completed, go to production machines and perform svn update:

```bash
cd $HTDOCS_HOME/datastandards/schema/released/
svn update .
```

6. Spot check that all the permissions are set properly:
* Check available outside of JPLNet: https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_1G00.xsd
