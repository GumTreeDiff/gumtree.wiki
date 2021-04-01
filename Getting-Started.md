# Installation

GumTree requires Java 11 to run. Also we use Gradle to manage the dependencies and the build of GumTree. We therefore recommend also to have Gradle.

## Prerequisites

* You have to install [srcML](http://www.srcml.org/) if you want to diff C++ and C# code
* You have to install [cgum](https://github.com/GumTreeDiff/cgum) if you want to diff C code
* You have to install [pythonparser](https://github.com/GumTreeDiff/pythonparser) to diff Python code

All external tools have to be available in your system's path.

## From a release

You can download a release of GumTree directly on [GitHub](https://github.com/GumTreeDiff/gumtree/releases). Unzip the file and you will find gumtree's binaries in the `bin` folder.

## From the sources

You can build GumTree with the following commands: 

```
git clone https://github.com/GumTreeDiff/gumtree.git
cd gumtree
./gradlew build -x test
```

You will have a `zip` distribution of GumTree in the `dist/build/distributions` folder. The `gumtree` binary is located in the `bin` folder contained in this archive.

### Windows notes

1. Instead of `./gradlew build -x test`, run `gradlew.bat build -x test`
2. If you get an `The input line is too long. The syntax of the command is incorrect.` error when trying to run `gumtree.bat`, then you've just bumped into [a Gradle issue](https://github.com/GumTreeDiff/gumtree/issues/72), see comments from there for possible workarounds.

## From Gradle

1. Create a personal access token at least with the `read:packages` scope (see [here](https://docs.github.com/en/packages/learn-github-packages/about-github-packages#authenticating-to-github-packages) for details) as the credential, suppose that your username is `<USERNAME>`, and the token is `<TOKEN>`.

2. Choose one of the following ways to store the credential:

- Create a `gradle.properties` file under the root folder of your project (and add `gradle.properties` in `.gitignore`), with the following content:
```
gpr.user=<USERNAME>
gpr.token=<TOKEN>
```
- Config system environment with command lines, e.g. for Linux/macOS:

```
export USERNAME=<USERNAME>
export TOKEN=<TOKEN>
```

3. Add the Github Packages Registry with authentication in `build.gradle`:

```groovy
repositories {
    mavenCentral()

    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/GumTreeDiff/gumtree")
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("USERNAME")
            password = project.findProperty("gpr.token") ?: System.getenv("TOKEN")
        }
    }
}
```
4. Add the dependency to gumtree modules as needed in `build.gradle`, e.g.:

```groovy
dependencies {
    implementation 'com.github.gumtreediff:core:3.0.0-beta2'
    implementation 'com.github.gumtreediff:gen.antlr3:3.0.0-beta2'
    implementation 'com.github.gumtreediff:gen.antlr3-xml:3.0.0-beta2'
}
```

## From Maven

> GumTree's Maven modules are available on GitHub packages (see [here](https://docs.github.com/en/free-pro-team@latest/packages/guides/configuring-apache-maven-for-use-with-github-packages) to see how to configure it).

> Note that there some outdated packages on Maven central, but we are not planning on updating them as we are now using GitHub packages for the distribution of our Maven package.

1. Create a personal access token at least with the `read:packages` scope (see [here](https://docs.github.com/en/packages/learn-github-packages/about-github-packages#authenticating-to-github-packages) for details) as the credential, suppose that your username is `<USERNAME>`, and the token is `<TOKEN>`.

2. Add Github Packages Registry with authentication in `~/.m2/settings.xml`, or create one if it doesn't exist:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <activeProfiles>
        <activeProfile>github</activeProfile>
    </activeProfiles>

    <profiles>
        <profile>
            <id>github</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://repo1.maven.org/maven2</url>
                </repository>
                <repository>
                    <id>github</id>
                    <url>https://maven.pkg.github.com/GumTreeDiff/gumtree</url>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
            </repositories>
        </profile>
    </profiles>

    <servers>
        <server>
            <id>github</id>
            <username><USERNAME></username>
            <password><TOKEN></password>
        </server>
    </servers>
</settings>
```

3. Add the dependency to gumtree modules as needed in `pom.xml`, e.g.:

```xml
    <dependency>
      <groupId>com.github.gumtreediff</groupId>
      <artifactId>core</artifactId>
      <version>3.0.0-beta2</version>
    </dependency>
```

See all available modules and corresponding dependency entry [here](https://github.com/orgs/GumTreeDiff/packages?repo_name=gumtree).

## From Docker

You can use our docker image. Follow [our instructions](https://github.com/GumTreeDiff/gumtree/tree/develop/docker).

# Usage

## From the distribution

You can unzip the archive previously described, and just run the `gumtree` binary suited to your system. The `gumtree` binary takes a command as first parameter. For instance `gumtree webdiff file1.java file2.java` will perform a diff and will display it in a browser.

## From Java

The class containing the `main` method to run GumTree is `com.github.gumtreediff.client.Run`. You can run this class without parameters to find out the available commands. Note that if you want to have all available commands and parsers at your disposal, you need to set up the classpath to include the projects of the gumtree distribution.

For instance, the arguments `webdiff file1.java file2.java` will compute the diff between file1.java and file2.java, and launch a local web server that will show you the output of the diff. This server is accessible via the URL [http://localhost:4567/](http://localhost:4567/).