## Install archetype to local machine
1. git clone git@github.com:Microsoft/azure-maven-archetypes.git
2. cd azure-maven-archetypes
3. mvn clean install
4. mvn install archetype:update-local-catalog

## Generate archetype
mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype -DarchetypeCatalog=local -DarchetypeVersion={NEWEST_VERSION}

## Test according to the [Test Plan for Maven plugin](https://github.com/Microsoft/azure-maven-plugins/wiki/Test-Plan-for-Function)