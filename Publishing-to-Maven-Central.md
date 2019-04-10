1. Signup on OSSRH: https://issues.sonatype.org/secure/Signup!default.jspa
2. Create a private & public GPG key pair: https://central.sonatype.org/pages/working-with-pgp-signatures.html
3. Ask one of the existing repository creators to add you in Sonatype project.
4. Update .m2/settings.xml
```xml
<settings xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd"
          xmlns="http://maven.apache.org/SETTINGS/1.1.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <servers>
        <server>
            <id>ossrh</id>
            <username><your usename with which you signed up></username>
            <password><enter passwed here></password>
        </server>
    </servers>
    <profiles>
        <profile>
            <id>ossrh</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <gpg.executable>gpg2</gpg.executable>
                <gpg.keyname><gpg-key that you published></gpg.keyname>
                <gpg.passphrase><gpg password></gpg.passphrase>
            </properties>
        </profile>
    </profiles>
</settings>
```

5. Do a dry-run after committing all the changes:
```
mvn release:clean release:prepare -DdryRun=true
```

6. Prepare for release:
```
mvn release:clean release:prepare
```

7. Publish the release to maven central
```
mvn release:perform
```

8. Check in [nexus repository manager](https://oss.sonatype.org/#nexus-search;quick~in.cleartax) that it got published.

9. After about 30-60minutes check in [maven central](http://central.maven.org/maven2/in/cleartax/dropwizard/) whether it got published.