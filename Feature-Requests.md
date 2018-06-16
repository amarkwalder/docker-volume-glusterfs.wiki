## Generalize the changelog
GoReleaser is nice but to tightly coupled to Golang itself.

General Requirements:
* Integration in Travis CI possible
* General reuse of changelog generation for other projects (language agnostic)

Possible alternatives:
* [GitHub Changelog Generator](https://github.com/github-changelog-generator/github-changelog-generator)


## Docker Container for GlusterFS Nodes
It should be possible to run the GlusterFS nodes within containers. Therefore the container has to run in "privileged" mode (most probably) to link himself into the Docker daemon to register the plugin (to be proven first). It would be nice, if the whole infrastructure is capable of running within containers.
 