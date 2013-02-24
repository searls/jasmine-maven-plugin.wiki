If you are using an AMD implementation like require.js then the default [[Spec Runner Template]] will not work for you. We have provided an alternate template that should work with require.js. To use that template just set the value of the `specRunnerTemplate` parameter to `REQUIRE_JS`.

Here is an example configuration:

```
<plugin>
    <groupId>com.github.searls</groupId>
    <artifactId>jasmine-maven-plugin</artifactId>
    <version>${jasmine-maven-plugin.version}</version>
    <extensions>true</extensions>
    <executions>
        <execution>
            <goals>
                <goal>test</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <specRunnerTemplate>REQUIRE_JS</specRunnerTemplate>
        <preloadSources>
            <source>lib/require.js</source>
        </preloadSources>
    </configuration>
</plugin>
```

This template expects that you will wrap all of your specs in a `define` call so that they can be loaded as modules and in turn load any dependencies needed. So for example, if you had the follow module to be tested:


```
// example.js
define(function() {
  return {
    hello : function(name) {
      return "hello " + name;
    };
  };
});
```

Then the spec would look like this:
```
// example.spec.js
define("example", function(example) {
  describe("example.hello", function() {
    it("should return 'hello jim'", function() {
      expect(example.hello("jim")).toBe("hello jim");
    });
  });
});
```

More Examples
-------------
We use a couple of example projects for testing the AMD support. You may find it helpful to look at them as well:
 * [jasmine-webapp-amd-support](https://github.com/searls/jasmine-maven-plugin/tree/master/src/test/resources/examples/jasmine-webapp-amd-support)
 * [jasmine-webapp-advanced-requirejs](https://github.com/searls/jasmine-maven-plugin/tree/master/src/test/resources/examples/jasmine-webapp-advanced-requirejs)