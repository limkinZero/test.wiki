### Almis Web Engine - **[Home](home)**
---

# **AWE Builder for AWE 4.0**
---

## Table of Contents

* **[Introduction](#introduction)**
* **[Setting up](#setting-up)**

---

## Introduction

AWE is a complex framework for generating screens using static xml's. But is not the only way to draw those screens. There is an AWE module for generating dynamic screens and elements using the powerful tools Java brings to the developers. **This module is called Awe-Builder**

Although it's tecnically possible to use it on AWE 3.2 and below, it pushes forward the AWE 4.0 potential.

## Setting up

In order to use AWE Builder in an AWE 4.0 project, we must add this dependency to the `pom.xml` of your project

```xml
        <dependency>
            <groupId>com.almis.awe</groupId>
            <artifactId>awe-builder</artifactId>
            <version>${awe.version}</version>
        </dependency>
```

It will take notice of the `awe.version` you are using in your proyect and download that version of the module. You could also specify a version.

And that's it, you can start to develop awesome screens!

