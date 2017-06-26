# Basics of YAML
The .pkgen format is a YAML file. YAML files have data fields followed by a colon and then a value. For example:
```YAML
name: example
version: v1.0
```
In addition, arrays can be implemented by going onto another line and then putting a - for each line. For instance:
```YAML
example:
- apples
- oranges
- pears
```
YAML can also use brackets for arrays, but this is not as common because it usually does not look as good.

Also, it is important to note that __you cannot put tabs in YAML__

# The .pkgen format
A basic .pkgen file follows the general format:
```YAML
name: packagename
version: v1.2.0-something
sources:
- https://example.com/download/{{.Version}}/somefile.ext
script:
- echo examplecommand
```
So the basic fields are:
* name: the name of the package
* version: the version of the package. Use [semver](http://semver.org/) compatible versioning.
* sources: list of source URLs. These will be downloaded to the subdirectory src of the build directory.
* script: script to be run for build. Output should be put in the out subdirectory of the build directory.

Sources and script are preprocessed with Go [text/template](https://golang.org/pkg/text/template/). The . is set to the parsed YAML file. There is also another field available in the YAML called data which unmarshals into a map[string]interface{} (you can put any type of values in it).

## Additional fields
* dependencies: list of packages that this package depends on
* buildDependencies: list of packages that are needed in order to build (currently alpine packages)

## Additional templating variables
* .Arch: CPU architecture (e.g. x86_64)