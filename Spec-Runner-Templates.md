The jasmine-maven-plugin uses a simple templating system for generating a Jasmine [Spec Runner](http://pivotal.github.com/jasmine/#section-The_Runner_and_Reporter). The plugin comes with some built-in templates. You can use one of these built-in templates using the `specRunnerTemplate` parameter. Here is a list of the current built-in templates:
 * **[DEFAULT](https://github.com/searls/jasmine-maven-plugin/blob/master/src/main/resources/jasmine-templates/SpecRunner.htmltemplate)** : this is the default runner used by default, it simply loads the preloads, then the sources, and finally the specs. Then it adds an onload event to execute jasmine.
 * **[REQUIRE_JS](https://github.com/searls/jasmine-maven-plugin/blob/master/src/main/resources/jasmine-templates/RequireJsSpecRunner.htmltemplate)** : this runner provides support for require.js. It expects you to wrap each of your specs in a `define` so that require.js dependencies can be pulled in.

Custom Runner Templates
-----------------------
If the built-in templates do not suit your needs you can write a custom template. You should omit the `specRunnerTemplate` parameter and instead use the `customRunnerTemplate` parameter to specify the location of your template file.

 