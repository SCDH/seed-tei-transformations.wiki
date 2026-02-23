---
title: Oxygen
---

# Oxygen

When writing your own scenarios, please take care of the following hints:

## Per scenario configuration

Oxygen allows you to declare the Saxon config file on the basis of an
XSL Transformation scenario. See [Oxygen
docs](https://www.oxygenxml.com/doc/versions/21.1/ug-editor/topics/advanced-saxon-xslt-options-x-publishing2.html).

What to enter into the URL field?

```
${pluginDirURL(de.wwu.scdh.tei.seed-transformations)}/saxon.ee.xml
```

Please notice the `ee` in the file name: There are versions of the
config file for all three editions of Saxon in the plugin
package. `ee` is for the Enterprise Edition, which ships with
oXygen. The default `saxon.xml` config file is also present, but it
would restrict the transformation engine to the functions of the Home
Edition.

For HTML output you may instead want to use a `html` variant of the
config, e.g., `saxon.ee.html.xml`.


## Project-wide configuration

A project-wide config is very helpful for developing XSL
transformations based on the packages. But please note, that it is not
needed for defining, distributing and using scenarios.

- See [Oxygen
  docs](https://www.oxygenxml.com/doc/versions/21.1/ug-editor/topics/preferences-xslt-saxon8.html)
  (**Use a configuration file ("-config")**) how to set this up. This
  option can be set on a *project-basis*. The options dialog is
  accessible from the **Options** menu, menu item **Preferences**;
  then descend into **XML**, **XSLT-Proc**, **XSLT**, **Saxon**,
  **Saxon-HE/PE/EE**.

- See [SEED_TEI_Transformations.xpr](SEED_TEI_Transformations.xpr) for
  an example for a project-wide configuration: The options named
  `saxon.latest.config.file` and `saxon.latest.use.config.file` do the
  thing.


## Stylesheet parameters with fully qualified names

```xml
<transformationParameter>
  <field name="paramDescription">
	<paramDescriptor>
	  <field name="localName">
		<String>lb-start</String>
	  </field>
	  <field name="prefix">
		<null/>
	  </field>
	  <field name="namespace">
		<String>http://scdh.wwu.de/hsde/transform/hidefacs#</String>
	  </field>
	</paramDescriptor>
  </field>
  <field name="value">
	<String>'µ'</String>
  </field>
  <field name="hasXPathValue">
	<Boolean>false</Boolean>
  </field>
  <field name="isStatic">
	<Boolean>false</Boolean>
  </field>
</transformationParameter>
```
