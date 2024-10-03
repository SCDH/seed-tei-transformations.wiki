# Critical Apparatus

These XSLT packages are there for the critical apparatus:

- `xsl/common/libentry.xsl`: functions for generating data structures that represent an apparatus entry
- `xsl/common/libapp2.xsl`: base package that provide templates, modes
  and functions for printing on or multiple critical apparatus. In
  parts these components are abstract.
- `xsl/html/libapp2[a-c].xsl`: generate one or multiple critical
  apparatus for HTML output, deriving and overriding
  `xsl/common/libapp2.xsl`
- `xsl/latex/libapp2[a-c].xsl`: generate one or multiple critical
  apparatus for LaTeX output, deriving and overriding
  `xsl/common/libapp2.xsl`

Having the packages in `xsl/common/` is the key for providing similar
functions for different output formats.

## Generator approach

It may be obvious, to merge templates for generating the critical
apparatus into the mode, which produces the representation of the text
(aka `text` mode) when it traverses the document tree. E.g., when the
XSL processor running this `text` mode visits an `app` element, then
generate some HTML for representing the lemma and readings that make
up the apparatus entry, for example some popup code. If we instead
what an apparatus after the main text, we would traverse the text a
second time with an `apparatus` mode for generating the apparatus, a
third time for generating the editorial notes, etc. Let's call all
this the classical approach.

The approach of the SEED TEI Transformations is different:

1. It first runs a function, that *generates a data structure*, from
   which a critical apparatus can be build. This *generator function*
   this is at the heart of the *generator approach*. It is fed with
   context (the document or a part of it) and an arbitrary XPath
   expression, that determines which elements are to be represented in
   a critical apparatus. If multiple critical apparatus are required,
   the function can be called with different XPath expressions, so
   that each generated apparatus data structure covers a certain
   domain or regard of text criticism.
2. Such a data structure can then be consumed by a package for
   outputting the critical apparatus in HTML, LaTeX or some other
   format. Format-specific packages that derive from
   `xsl/common/libapp2.xsl` have templates for outputting the whole
   apparatus as a single block, like needed for apparatus at the end
   of the text referencing the text back by line number or back links;
   they also provide templates for hooking in a single entry at some
   inline location in the text, like needed for HTML popups or LaTeX
   footnotes; they also provide templates for hooking into the text a
   reference (link) to a apparatus entry printed elsewhere.
   
The advantages of the generator approach over the classical approach
are obvious:

- We can use the same XSL code for generating different critical
  apparatus from the same document by feeding different XPath
  expressions to the generator function.
- We can share a common code base for completely different
  representations of the apparatus, e.g., linked end- or footnotes,
  popups, line-based apparatus at the end of short texts; while we
  only need a handful of special named templates for hooking into the
  main text or for outputting the whole apparatus at once.
- Thus, we can add features to a common code base and simply opt out
  in projects that do not want them by means of the XPath expression
  fed to the generator function.



## Technical Definition of Apparatus

We call apparatus each note-like paratext, that references a portion
of the text by repeating some words like so `lemma]` or similar and
optionally by a link, line number or the like. Thus, editorial notes,
that reference the text not only by a footnote mark (or link), but
also with `lemma]`, are technically an apparatus.

E.g., in
[ALEA](https://www.uni-muenster.de/ALEA/ueberalea/index.html)'s
Edition of the works of Ibn Nubatah al-Misri, we have – technically
seen – two apparatus. 1. the proper critical apparatus presenting the
varietatis lectionis of the text, and 2. the editiorial notes. We use
the same functions, modes and templates for both of them. Only the
XPath expression passed to the generator function are different.


## Usage

### Generator function

The ternary generator function `app:apparatus-entries#3` is defined in
`xsl/common/libapp.xsl`.

```
app:apparatus-entries(context as node()*, app-entries-xpath as xs:string, type as xs:integer) as map(*)*
```

The third parameter is a integer serving as an identifier for the
apparatus. E.g., you could use 1 for your first apparatus, 2 for the
second etc. An integer is used, since integer comparison is much
faster than string comparison.

It returns a sequence of mappings, where each mapping represents an
apparatus entry as a data structure. This data structure is generated
by `seed:mk-entry-map#3` from `app/common.libentry.xsl`.

For convenience, `xsl/common/libapp2.xsl/` and all the packages
deriving it provide a unary function `app:apparatus-entries#1` that
uses a reasonable predefined XPath for generating the apparatus
entries and uses 1 as the apparatus identifier:

```
app:apparatus-entries(context as node()*) as map(*)*
```
