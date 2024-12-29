# Arabic

Typesetting an Arabic edition via LaTeX from TEI was one of the
requirements, that drove the development of the SEED TEI
Transformations. Thus, it is well supported.

- TEI-XML should have `xml:lang` declared for the whole document and
  whenever the language or script is switched. This is a general rule,
  and does not only apply towards Arabic.
- The text should be encoded as UTF-8 unicode. LuaTeX will be used as
  TeXing engine and it supports UTF-8 input very well.

## General setup

The LaTeX header should contain something like this, to make arabic
typesetting work:

```{latex}
\documentclass[12pt]{book}
\usepackage[utf8]{luainputenc}
\usepackage{luabidi}
\usepackage{arabluatex}% necessary at all?
\usepackage[ngerman,english,bidi=basic]{babel}    %% all languages, last is default 
\babelprovide[import,main]{arabic}                %% See below for more options!
\babelfont{rm}[Scale=1]{FreeSerif}                %% See below
\babelfont{sf}[Scale=1]{FreeSerif}
\babelfont{tt}[Scale=1]{FreeSerif}

...

\setRTLmain                                       %% right-to-left script for main text

\begin{document}

...

\end{document}
```

See usage example in `xsl/project/alea/latex/prose.xsl` for how to get
this into the header via a named template in XSLT.

Note: Have a look into the very instructive
[samples](https://github.com/lueck/babel/tree/main/samples) for
Arabic, Hebrew and bidi texts of the [`babel` package](https://ctan.org/pkg/babel?lang=en)!

Also visit
[https://latex3.github.io/babel/guides/locale-arabic.html](https://latex3.github.io/babel/guides/locale-arabic.html)!

Note: We have had not success with the KOMA-script classes yet.


## Font

E.g., if you want to use Arabic Typesetting, which comes closest to
Arabic manuscript, and you want to have a bold font, which must be
faked for this font, replace the `FreeSerif` lines from above with the
following:

```{latex}
\babelfont{rm}[Scale=1.4,AutoFakeBold=2.5]{ArabicTypesetting}
\babelfont{sf}[Scale=1.4,AutoFakeBold=2.5]{ArabicTypesetting}
\babelfont{tt}[Scale=1.4,AutoFakeBold=2.5]{ArabicTypesetting}
```

LuaTeX, which uses `fontspec` for specifying fonts, makes it very
simple to use True Type Fonts (ttf) and Open Type Fonts (otf). Just
put them in some place, where the engine finds it, e.g., in
`${TEXMF_LOCAL}/fonts/truetype/public` or even the location of your
system fonts may work.

See [`fontspec`](https://ctan.org/pkg/fontspec) for details.


## Reledmac

Reledmac needs little additional setup, to work with right-to-left
(rtl) scripts. Most important is the information about the writing
direction in the apparatus notes and familiar footnotes. Reledmac's
hooks can be used to set this up in the LaTeX header. E.g., use this
to set it on a global level for all kinds of notes:

```{latex}
%% setting for rtl script
\Xbhookgroup{\textdir TRT}
```

See usage example in `xsl/project/alea/latex/prose.xsl`.

## Page and Line Numbering

To get Arabic numerals (١, ٢, ٣, …‬) instead of the Western Arabic ones
(1, 2, 3, …) for page and line numbering, the `babel` package provides
a very nice [feature for converting
counters](https://latex3.github.io/babel/guides/locale-arabic.html).
We just have to use `mapdigits` in the `babelprovide` command:

```{latex}
\babelprovide[...,mapdigits,...]{arabic}
```

This causes the TeX engine (LuaHBTeX) to replace all western Arabic
digits with the ones of the Arabic script. We thus get numbers from
counters converted.

The alternative `maparabic` option instead rewrites the `\arabic`
command for representing a counter. So, it works on the macro
level. We do not use it, because it interferes with the `reledmac`
package.

Since `mapdigits` works on the engine level, all input digits are
converted, even those which were passed in as usual text. So, to have
western Arabic digits embedded in an Arabic text, a western language
has to be selected for the number. E.g., to keep the western digits in
the folio numbers in the inner margins, we write:

```{latex}
\renewcommand*{\pb}[1]{ {\normalfont |}\ledinnernote{\foreignlanguage{english}{#1}} }
```

As a consequence, all western Arabic numbers in the text have to be
encoded with as `xml:lang="english"` (or an other western language) in
TEI. Of course, numbers in editorial comments do not require extra
encoding, if the `<note>` is in English. The `xml:lang` attribute
defines the language of the whole subtree, until re-set otherwise.
And of course, folio numbers from `pb/@n` do not require an extra
`xml:lang` attribute on `<pb>`, because such setting can be done by
rule/convention in XSLT or LaTeX.

See usage example in `xsl/project/alea/latex/prose.xsl`.


## Kashida Insertion

In Arabic script, justification is not done by extending inter-word
spaces like in western script, but words are elongated by inserting
Kashidas, i.e., kind of underscores between letters.  For LuaLaTeX,
the `babel` package provides a very nice feature to insert Kashidas
automatically.


```{latex}
\babelprovide[...,justification=kashida,transforms=kashida.plain,...]{arabic}
```

The parameter `justification=kashida` selects Kashida insertion as the
justification method. The parameter `transforms=...` selects a
transformation algorithm.

In ALEA, we use `kashida.afterdiacritics.plain` instead of
`kashida.plain`, because it has much better results regarding the
position of diacritics or vocalization marks. Therefore, we also set
the following options:

```{latex}
\directlua{Babel.arabic.kashida_after_diacritics = true}
\directlua{Babel.arabic.kashida_after_ligature_allowed = false}
```

Kashida Insertion is not suitable in all contexts. LuaLaTeX and babel
provide some handy commands to switch it on and off as needed:

```{latex}
\directlua{Babel.arabic.justify_enabled=true} % on
```

```{latex}
\directlua{Babel.arabic.justify_enabled=false} % off
```


### Arabic poetry

In ALEA, we only switch Kashida insertion on for Arabic poetry to get
hemistiches nicely aligned. We use the hooks from the `hemistich.sty`
package here:

```{latex}
\directlua{Babel.arabic.justify_enabled=false} % off in general
\renewcommand*{\hemistichEnd}{\directlua{Babel.arabic.justify_enabled=true}}
\renewcommand*{\afterHemistich}{\directlua{Babel.arabic.justify_enabled=false}}
```

It works for hemistiches, only because we use
`\makebox[WIDTH][s]{...}` in `xsl/latex/hemistich.sty`, which
*spreads* (hence `s`) a half verse to a fixed horizontal width.

See usage example in `xsl/project/alea/latex/prose.xsl`.
