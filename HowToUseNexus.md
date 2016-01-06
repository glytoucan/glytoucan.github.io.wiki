If using java, http://maven.apache.org is a very useful tool.
A local maven repository is available here: http://nexus.glycoinfo.org/nexus.
[This settings file](https://raw.githubusercontent.com/wiki/glytoucan/glytoucan.github.io/settings.xml) can be used to access this repository by default.  If you do not have a .m2 folder in your home directory, need to create one:

    mkdir ~/.m2

To use this repository copy the attached file into the .m2 folder.

    cp settings.xml ~/.m2/

Then it is possible to configure pom.xml to access the third-party dependencies found in this repository.

    <dependency>
      <groupId>org.eurocarbdb</groupId>
      <artifactId>MolecularFramework</artifactId>
      <version>0.1-b31</version>
    </dependency>
