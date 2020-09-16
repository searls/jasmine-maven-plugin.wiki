Pull requests are always welcome and appreciated.  We do ask that you follow these guidelines:
 * Keep each pull request limited to one new feature or bug fix.  This simplifies the merge process and allows us to choose to pull in each set of changes individually.
 * Open a pull request as soon as you have something you'd like to contribute so that we are aware you are working on it and can give you comments along the way. 
 * We expect every pull request to be thoroughly tested so please don't expect a pull request to be merged in without good tests.  This includes JUnit tests and cucumber feature tests.

Build Requirements
------------------
 * Java 8 or newer
 * [Maven 3](http://maven.apache.org/download.cgi)

Needed only for cucumber tests:
 * Ruby 1.8 or higher
 * [Ruby Gems] (https://rubygems.org/)
 * [Bundler](http://gembundler.com/)
 * [Chrome](https://www.google.com/chrome/)

Getting the project on your system
----------------------------------
First create your own [fork](https://github.com/searls/jasmine-maven-plugin/fork).

Then
```
git clone https://github.com/<your_user_id>/jasmine-maven-plugin.git
cd jasmine-maven-plugin
```



Running a full build with cucumber tests
----------------------------------------
```
bundle install
bundle exec rake cucumber
```

Running just the maven build
----------------------------
```
mvn clean install
```