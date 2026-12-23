# maven-project

I'm Ian Ho, and this is my fork of [fallskygaoyan/maven-project](https://github.com/fallskygaoyan/maven-project), a small Java project for a Jenkins course. In 2019 I cleared every Checkstyle violation in it, from 5 to 0. I added the missing Javadoc and `package-info.java`, removed a TODO comment, and made one method and its parameter `final`.

[Compare my 2019 commits with the original](https://github.com/fallskygaoyan/maven-project/compare/master...evilryo0309:maven-project:f36cfb9). To count the violations yourself, run `mvn clean checkstyle:check` on Linux, first at `1128a1f` (the original) and then at `f36cfb9` (mine). On Windows, line endings can add false violations.

## Original README

Source code for Sunny's Jenkins course at Udemy.
