# Setup

## Using Maven

1) In your pom.xml add two more dependencies. Remember to replace `${easymath.version}` with latest version.

```xml
	<dependencies>
		<dependency>
			<groupId>com.github.eduardovalentim</groupId>
			<artifactId>easymath-processor</artifactId>
			<version>${easymath.version}</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>com.github.eduardovalentim</groupId>
			<artifactId>easymath-core</artifactId>
			<version>${easymath.version}</version>
			<scope>compile</scope>
		</dependency>
	</dependencies>
```

**NOTE:** The `com.github.eduardovalentim:easymath-processor:jar` is needed only at _compile time_.

2) Continue in the pom.xml to add a new plugin to include the generated packages and classes in route of the compiler

```xml
	<plugin>
		<groupId>org.codehaus.mojo</groupId>
		<artifactId>build-helper-maven-plugin</artifactId>
		<version>1.7</version>
		<executions>
			<execution>
				<id>add-source</id>
				<phase>generate-sources</phase>
				<goals>
					<goal>add-source</goal>
				</goals>
				<configuration>
					<sources>
						<source>${project.build.directory}/generated-sources/annotations</source>
					</sources>
				</configuration>
			</execution>
		</executions>
	</plugin>
```

**REFERENCE:** If you need more examples how to configure this plugin go to [Build Helper Maven Plugin Usage](http://www.mojohaus.org/build-helper-maven-plugin/usage.html)

3) In every module that need code generation add to `src/main/resources` the following file:

```
\META-INF\
    \services\
        \javax.annotation.processing.Processor
```

**NOTE:** Put inside the file `javax.annotation.processing.Processor` the content `com.github.eduardovalentim.easymath.processor.mathematical.MathematicalProcessor`

**REFERENCE:** If you have interest to know more about this, take a look at [Creating Extensible Applications](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html)

3) Cross your fingers and do a `BUILD SUCCESS`

```console
mvn clean install
```