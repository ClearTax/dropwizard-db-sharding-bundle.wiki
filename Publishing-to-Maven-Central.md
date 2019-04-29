1. Signup on [OSSRH](https://issues.sonatype.org/secure/Signup!default.jspa)
2. Request one of the existing members to comment on [OSSRH-43239](https://issues.sonatype.org/browse/OSSRH-43239) so that OSSRH whitelists your username for publishing to this module. You can find the name of existing members by looking for ```Username(s)``` under the ```Details``` when you open the issue link.
3. Create a private & public GPG key pair: https://central.sonatype.org/pages/working-with-pgp-signatures.html
4. Ask one of the existing repository creators to add you in Sonatype project.
5. Update .m2/settings.xml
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

6. Do a dry-run after committing all the changes:
```
mvn release:clean release:prepare -DdryRun=true
```

7. Prepare for release:
```
mvn release:clean release:prepare
```

8. Publish the release to maven central
```
mvn release:perform
```

9. Check in [nexus repository manager](https://oss.sonatype.org/#nexus-search;quick~in.cleartax) that it got published.

10. After about 30-60minutes check in [maven central](http://central.maven.org/maven2/in/cleartax/dropwizard/) whether it got published.