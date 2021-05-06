## Prep for I&T

### PDS4 Information Model
#### Release PDS4 IM to DEVELOP directories
**Responsible Party:** @jshughes
(TO BE REVIEWED AND UPDATED BY Steve)

1. Generate IM (procedure TBD)
2. On I&T machine, copy to develop directory at `$HTDOCS_HOME/datastandards/schema/develop/pds/`
3. Add and commit to Subversion.
```bash
ssh pds@pds-gamma
cd $HTDOCS_HOME/datastandards/schema/develop/pds/
svn add *1G00*
svn commit -m "my message here"
```

4. Go to production machines and update from Subversion with IM.
```bash
cd $HTDOCS_HOME/datastandards/schema/develop/pds/
svn update .
```

#### Add security protections to new RELEASE directory to prevent public access
**Responsible Party:** @csuh
1. As `pds` user on I&T machine, update `$HTDOCS_HOME/datastandards/schema/released/pds/v1/.htaccess` to restrict access to internal use. For example, to restrict access to a staged version of 1G00 of the IM

```
<FilesMatch "^PDS4_PDS_.*1G00\..*$">
    Require ip <subnet_1>/16 <subnet_2>/16 <subnet_3>/16
</FilesMatch>
```

2. Copy the staged IM from develop to the staged release directory. For example, for build 1G00 of the IM:
```bash
rsync -av $HTDOCS_HOME/datastandards/schema/develop/pds/*1G00* $HTDOCS_HOME/datastandards/schema/released/pds/v1/
```

3. Commit updates to `.htaccess` and `*1G00*` to Subversion.
```bash
cd $HTDOCS_HOME/datastandards/schema/released/pds/v1/
svn add *1G00* .htaccess
svn commit -m "stage PDS4 1G00 dictionaries for I&T"
```

4. Go to production machines and perform svn update:

```bash
cd $HTDOC_HOME/datastandards/schema/released/pds/v1/
svn update .
```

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

## Prep for Public Release

### Remove security from PDS4 IM directory
**Responsible Party:** @csuh

1. As `pds` user on I&T machine, update `$HTDOCS_HOME/datastandards/schema/released/pds/v1/.htaccess` to no longer restrict access to internal use. For example, to remove the restricted access to a staged version of 1G00 of the IM, you can just comment this out:

```
<!--
<FilesMatch "^PDS4_PDS_.*1G00\..*$">
    Require ip <subnet_1>/16 <subnet_2>/16 <subnet_3>/16
</FilesMatch>
-->
```

3. Commit updates to `.htaccess` to Subversion.
```bash
cd $HTDOCS_HOME/datastandards/schema/released/pds/v1/
svn add .htaccess
svn commit -m "release PDS4 1G00 dictionaries for public use"
```

4. Go to production machines and perform svn update:

```bash
cd $HTDOC_HOME/datastandards/schema/released/pds/v1/
svn update .
```