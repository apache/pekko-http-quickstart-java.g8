## Apache Pekko HTTP quickstart in Java

You can use [Giter8][g8] to create your own project from the quickstart.

Prerequisites:
- JDK 17 (Java Records are used in the sample code)
- sbt 1.9.x or higher

Open a console and run the following command to apply this template:
 ```
sbt new apache/pekko-http-quickstart-java.g8
 ```

You can also install [Giter8](http://www.foundweekends.org/giter8/setup.html) and install using:
 ```
g8 apache/pekko-http-quickstart-java.g8
 ```

This template will prompt for the following parameters. Press `Enter` if the default values suit you:
- `name`: Becomes the name of the project.
- `organisation`: Provides an organisation name for the project.
- `pekko-http-version`: Specifies which version of Pekko HTTP should be used for this project.
- `pekko-version`: Specifies which version of Pekko should be used for this project.

This template comes with example for a Pekko HTTP server on Java `QuickstartServer`, along with their respective tests.

Once inside the project folder, to run this code, you can issue the following command to run the server:
```
sbt run
```

This template also provides build descriptors for maven and gradle. You can use any of the following commands to run 
the application:
```
mvn compile
mvn exec:java
```
or
```
gradle run
```
Both commands run `QuickstartServer` by default.


Template license
----------------
Written in 2017 by Lightbend, Inc.

To the extent possible under law, the author(s) have dedicated all copyright and related
and neighboring rights to this template to the public domain worldwide.
This template is distributed without any warranty. See <http://creativecommons.org/publicdomain/zero/1.0/>.

[g8]: http://www.foundweekends.org/giter8/
[sbt]: http://www.scala-sbt.org/
[sbt_download]: http://www.scala-sbt.org/download.html

## Formatting generated projects

The generated sbt project uses the Apache Pekko Scalafmt configuration and Java formatter.
Run `sbt applyCodeStyle` to format source and build files, then
`sbt checkCodeStyle` to check formatting. Run these tasks on JDK 17 or later. Java import sorting is disabled.
These tasks do not format generated managed sources. Maven and Gradle build configurations are unchanged.

## Contributing to this template

Use a descriptive title for pull requests to this template repository.
A prefix such as `fix:` or `doc:` is optional. Individual commits do not need a prefix.
Maintainers can edit the final commit subject when squash-merging.

### Reviewing changes

**Check new-file license headers before pushing or merging.** List added files separately against the
target mainline (for example, `git diff --name-only --find-renames --diff-filter=A upstream/main...HEAD`).
For stacked pull requests, also compare against the direct parent branch to identify the files added
by this layer. Check the origin and header of each added file. New source and test files written
independently must use the repository's standard ASF Apache-2.0 header without Akka attribution.
Using an existing API or independently implementing equivalent behavior does not make a file
Akka-derived. If you copy or adapt upstream code, check its license and preserve the required notices.
Passing formatting, tests, or CI does not replace this check.

**Keep a stack of focused commits during development and review.** Each commit should explain one
coherent change. Append focused commits for review feedback so reviewers can see what changed
since the previous round. Do not squash or force-push simply to tidy a branch under review.
If the pull request is squash-merged, squash at merge time. For separately reviewable changes
that depend on each other, use stacked pull requests and identify the order in the descriptions.
