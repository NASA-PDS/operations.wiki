## Prep for I&T

### PDS4 Information Model
#### Release PDS4 IM to DEVELOP directories
**Responsible Party:** S. Hughes
(TO BE REVIEWED AND UPDATED BY Steve)
1. Generate IM (procedure TBD)
2. On I&T machine, copy to develop directory at `$HTDOCS_HOME/datastandards/schema/develop/pds/`
3. Commit to Subversion.
4. Go to production machines and update from Subversion with IM.

#### Add security protections to new RELEASE directory to prevent public access
1. See [internal wiki]()

2. Update `.htaccess` to look something like this:

```

```


### Build Software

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


## Prep for Public Release

1. Remove security from PDS4 IM directory