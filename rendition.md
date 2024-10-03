# Rendition

The `xsl/common/librend.xsl` package defines modes responsible for
rendering text in important text rendering modes:

- `text:text`: the main text
- `app:reading-text`: the text of apparatus entries (not the lemma)
- `note:editorial`: the text of an editiorial note

## Support for TEI's `@rend` and `@rendition`

There are different implementations of this package.
`xsl/html/librend.xsl` is not derived from `xsl/common/librend.xsl`
but may be used as a preplacement package, that can be used instead of
`xsl/common/librend.xsl`. See [Using
Packages](packages#using-packages)!

The implementation in `xsl/html/librend.xsl` offers components that
support TEI's `@rend` and `@rendition` attributes out of the box,
while the default implemention from the `xsl/common/` does not.

To use this package, simply use the `saxon.he.html.xml` configuration
file.
