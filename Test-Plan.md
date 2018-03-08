## Install archetype to local machine
1. mvn clean install
2. mvn install archetype:update-local-catalog

## Generate archetype
mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype DarchetypeVersion={NEWEST_VERSION}

## Test according to the [Test Plan for Maven plugin](https://github.com/Microsoft/azure-maven-plugins/wiki/Test-Plan-for-Function)