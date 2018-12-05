### Almis Web Engine 4.0- **[Home](home)**
---

# **Configuration guide**

## Table of Contents

* **[Modules](modules-awe-4.0)**
* **[Maven](#maven)**
* **[Properties](properties)**
* **[Application options](application-options)**

---

## Maven

The maven dependencies needed to run an application with AWE engine are the next ones:

```xml
<dependency>
  <groupId>com.almis.awe</groupId>
  <artifactId>awe-web</artifactId>
  <version>3.0</version>
  <type>war</type>
</dependency>
<dependency>
  <groupId>com.almis.awe</groupId>
  <artifactId>awe-core</artifactId>
  <version>3.0</version>
</dependency>
```

If you want to use the *less plugin* to add stylesheets to your project add the following code fragment to your web module pom file:

```xml
<plugin>
  <groupId>org.lesscss</groupId>
  <artifactId>lesscss-maven-plugin</artifactId>
  <version>1.7.0.1.1</version>
  <executions>
    <execution>
      <phase>compile</phase>
      <goals>
        <goal>compile</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <sourceDirectory>${project.basedir}/src/main/webapp/{PROJECT-ACRONYM}/less/</sourceDirectory>
    <outputDirectory>${project.basedir}/src/main/webapp/{PROJECT-ACRONYM}/css/</outputDirectory>
    <compress>true</compress>
    <includes>
      <include>{project-acronym}.less</include>
    </includes>
    <outputFileFormat>{project-acronym}_style.min.css</outputFileFormat>
  </configuration>
</plugin>
```

> **Note:** More info about less plugin [here](https://github.com/marceloverdijk/lesscss-maven-plugin)

If you want to use the *minify plugin* to compress and minify your javascript files in your project add the following code fragment to your web module pom file:

```xml
<!-- Minimization of js files -->
<plugin>
  <groupId>com.samaxes.maven</groupId>
  <artifactId>minify-maven-plugin</artifactId>
  <version>1.7.4</version>
  <executions>
    <execution>
      <id>default-minify</id>
      <configuration>
        <skipMerge>true</skipMerge>
        <closureLanguage>ECMASCRIPT5</closureLanguage>
        <jsEngine>CLOSURE</jsEngine>
        <jsSourceDir>AWE/js</jsSourceDir>
        <closureAngularPass>true</closureAngularPass>
        <jsSourceIncludes>
        <jsSourceInclude>**/*.js</jsSourceInclude> <!-- Javascript sources -->
        </jsSourceIncludes>
        <jsSourceExcludes>
          <jsSourceExclude>**/*.min.js</jsSourceExclude>
        </jsSourceExcludes>
      </configuration>
      <goals>
        <goal>minify</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

> **Note:** More info about minify plugin [here](http://samaxes.github.io/minify-maven-plugin/)

Where **PROJECT-ACRONYM** is the acronym of the project in uppercase, and **project-acronym** is the same acronym but in lowercase.