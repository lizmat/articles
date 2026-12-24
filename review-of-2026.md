# Day 25 - Raku 2026 Review

How time flies. Yet another year has flown by!

## New implementations

The **big** news of 2026 is that there are now **three** additional implementations of the Raku Programming Language in development.  All of these additional implementations were started in 2026 and produce an executable that is able to run at least a very significant part of [roast, the Official Raku Test Suite](https://github.com/raku/roast#the-official-raku-test-suite).

In order of the project start date:
- [Mutsu](https://tokuhirom.github.io/mutsu/) by *Tokuhiro Matsuno*.  A Raku implementation in [Rust](https://rust-lang.org).
- [Raku++](https://deepsoft.online/software/rakupp) by *Andrew Shitov*.  A Raku implementation in plain [C++17](https://en.wikipedia.org/wiki/C%2B%2B17) without third-party dependencies.
- [MicroRaku](https://opsbr.github.io/microraku/) by *Ryosuke Iwanaga*.  Raku 6.d for programs that fit on a small board, also based on Rust.

What all of these new implementations have in common, is the extensive use of LLMs in their development.

### Collateral effects

The development of alternate implementations also de-facto makes [Rakudo](https://rakudo.org) a reference implementation of the Raku Programming Language.  Which brings additional responsibilities and need for coordination between development teams.

*Andrew Shitov* discussed the effects on testing in ["Raku beyond Roast: what is enough?"](https://raku-advent.blog/2026/12/06/day-6-raku-beyond-roast-what-is-enough/).

This also made it necessary to change the name of the weekly blog post about the Raku Programming Language to [Raku Weekly](https://rakuweekly.blog).

What Mutsu and Raku++ also bring, is the capability of running Raku programs **in the browser**, as can be seen on the [Raku Playground](https://raku.online) and [Raku Koans](https://koans.app/#/raku/), an interactive way to test your knowledge of the Raku Programming Language (by *Naoum Hankache* of [Raku Guide](https://raku.guide) fame).

Having the capability to run Raku in the browser with Mutsu and Raku++, also made it painfully clear that the Rakudo Javascript backend had bitrotted beyond repair.  It therefore has been removed from the Rakudo code base in the upcoming 2026.12 release.

### Associated Advent Posts

These Raku Advent blog posts all refer to these new developments:

- [Raku++ 101: What, Why and How](https://raku-advent.blog/2026/12/09/day-9-raku-101-what-why-and-how/) by *Andrew Shitov*.
- [mutsu 1.0: Raku, implemented in Rust](https://raku-advent.blog/2026/12/12/day-12-mutsu-1-0-raku-implemented-in-rust/) by *Tokuhiro Matsuno*.
- [Raku for the web, for both backend and frontend](https://raku-advent.blog/2026/12/14/day-14-raku-for-the-web/) by *Andrew Shitov*.
- [Rakudo vs Raku++ vs Mutsu](https://raku-advent.blog/2026/12/16/day-16-rakudo-vs-raku-vs-mutsu/) by *Anton Antonov*.
- [A Product Tree for Christmas: Fast Factorials under different Raku engines](https://raku-advent.blog/2026/12/22/day-22-a-product-tree-for-christmas-fast-factorials-under-different-raku-engines/) by *Andrew Shitov*.

Pretty sure the last hasn't been said on this :-)

## Raku Foundation

On the first of May 2026 the [Raku Foundation](https://raku.foundation) was officially incorporated as a "stichting" in the Netherlands.  Due to several legal, administrative and red tape hurdles, this took *way* longer to get together than was initially anticipated.  Even after the initial registration of the "stichting", it took several months to officially register all of the Executive Board members and to get a bank account.  Trying to register a Dutch foundation with only one board member living in the Netherlands was not something notary publics, Chamber of Commerces or Dutch banks are apparently used to.

But there is now an Executive Board (in alphabetical order):
- Patrick Böker (patrickb)
- Bruce Gray (Util)
- Richard Hainsworth (finanalyst)
- Elizabeth Mattijsen (lizmat)
- Tadeusz Sośnierz (tadzik)

With [Regulations](https://codeberg.org/RakuFoundation/FoundationDocuments/src/branch/main/RakuFoundationRegulations.md) that call for the election of a Supervisory Board in January.  That will be the first of such yearly elections.  Stay tuned for more information!

> The Raku Foundation can only do its work with your support, especially financially.  So please consider doing a [donation](https://raku.foundation/Donations)!

## Sparky

The [Sparky](https://raku.land/zef:sp1983/Sparky) project, providing a flexible and minimalist continuous integration server and distributed tasks runner written in Raku, has [been adopted](https://docs.rockylinux.org/10/guides/automation/sparky_getting_started/) by the [Rocky Linux distribution](https://rockylinux.org) for their automated use-case testing against Rocky Linux.

Some of Sparky's features that will interest sysadmins:
- Defining jobs scheduling times in crontab style
- Triggering jobs using external APIs and custom logic
- Jobs scenarios are pure Raku code with additional support of Sparrow6 automation framework
- Use of plugins on different programming languages

It's great to see use cases like these for Raku becoming mainstream!

## People who will be missed

In May it became clear that *Clifton Wood* (aka *Xliff*) had [passed away](https://github.com/rakudo/rakudo/blob/main/IN-MEMORIAM.md#clifton-bryant-wood-xliff) in July 2025.  It's hard to keep track of reasons why people aren't in touch with the Raku Community anymore.  We should be keeping better track of each other!

## Rakudo

And now for some tech news: Rakudo saw about 2450 commits (MoarVM, NQP, Rakudo, doc) this year, which is about 25% **more** than 2025.

About 65% of the Rakudo commits were in the development of RakuAST (up from 58% in 2025) although it is now getting a lot harder to track as the RakuAST backend has become default in September (2026.09 release), so many changes to the backend have no longer been marked as RakuAST specific.

About **65%** of the commits in Rakudo have been done by *Nick Logan*, and about 30% by *Elizabeth Mattijsen*.  Many kudos to them and the other people contributing to the development of Rakudo!

The 2026.12 release of Rakudo (to be released on 26/27 December) will be the first release of Rakudo that has the original backend removed, thus making the RakuAST based backend the only option when running Rakudo.

### Under the hood, behind the scenes

*Shimmerfairy* developed an update of the MoarVM Unicode support from 17.0 to 18.0. This includes support for some new emojis such as LIGHTHOUSE 🛙, MONARCH BUTTERFLY 🫌, NET WITH HANDLE 🪍.

> If you didn't see these emojis, then you probably need to upgrade your OS to a version that does support Unicode 18.0  :-)

This means that all of the [changes](https://www.unicode.org/versions/Unicode18.0.0/#Migration) of [Unicode 18](https://www.unicode.org/versions/Unicode18.0.0/) were implemented to a very high degree. Again, quite a feat and kudos to *Shimmerfairy* for taking care of this again!

Sadly, the JVM backend has **not** seen any updates the past year.  If no further support is given to the Rakudo JVM backend, it will most likely be removed sometime in 2027.

## New features in 6.d

As *Elizabeth Mattijsen* described in ["6.e: Then What?"](https://raku-advent.blog/2026/12/18/day-18-6-e-then-what/), additional features should be implemented in the **next** language level only.  This year we weren't there yet, so quite a few features were still added to 6.d language level.

The most notable new features were:

### Add support for `%*SUB-MAIN-OPTS<dash-as-STDIN>`

In 6.e the single dash as a command line parameter will no longer be considered to be representing standard input.  To activate this Unix-centric feature in the future in scripts, one would have to specify the dynamic variable [`%*SUB-MAIN-OPTS`](https://docs.raku.org/language/create-cli#%*SUB-MAIN-OPTS) with the key "dash-as-STDIN" with a true value in order to get the pre-6.e behaviour.

### `QuantHash`es can now be parameterized with coercive types

In 2025 it had already become possible to parameterize [QuantHash](https://docs.raku.org/type/QuantHash)es, but not with coercive types (such as `Int(Str)`, a type that accepts `Str` and converts to `Int`).  Available from the Rakudo 2026.09 release.

### `Code.assuming` based on synthetic RakuAST creation

The argument priming logic in Raku provided by the [`.assuming`](https://docs.raku.org/routine/assuming) method, which allows you to create new `Callable`s from a given function, is now implemented by creating synthetic RakuAST trees.  This fixed a number of outstanding issues, and improved performance significantly.  For core developers a new environment variable `RAKUDO_ASSUMING_DEBUG` can be set to check what RakuAST code was created for every call to `.assuming`.  Available from the Rakudo 2026.06 release.

### Add `CallFrame.language-revision`

Mainly intended for internal usage, but can be handy for module developers as well: the `language-revision` method on a [`CallFrame`](https://docs.raku.org/routine/callframe) returns the language revision under which that callframe is running: 1 for 6.c, 2 for 6.d, 3 for 6.e.PREVIEW (and 6.e in the future).  Note these are numeric values so that this won't affect any future changes to versioning names.  Available from the Rakudo 2026.03 release.

### Add `IO::Path.resolve-inside` method

The [`IO::Path.resolve`](https://docs.raku.org/type/IO/Path#method_resolve) method now also works as expected on Windows since the Rakudo 2026.11 release.  For security reasons, the `IO::Path.resolve-inside` method was also added in the 2026.11 release: it also resolves the invocant `IO::Path` object, but returns `Nil` if it doesn't resolve into the given `IO::Path` as argument.  This way one can make sure that a [`.spurt`](https://docs.raku.org/type/IO/Path#method_spurt) will actually write into the expected directory structure and not outside of it.

### Add `%a` / `%A` (C99 hex float) support

Thanks to *Dan Kogai* Rakudo now also supports the `%a` / `%A` formats for C99 hex floats in the [`sprintf` family](https://docs.raku.org/routine/sprintf).  Available from the 2026.08 release.

### Several NQP regex fixes

*Nick Logan* fixed several long standing regex issues in NQP's regex code and also made the generated bytecode about 40% smaller.

### Support for shaped arrays 

Previously, shaped arrays could only have fixed sizes.  *Nick Logan* implemented support for unlimited dimensions as part of a shaped array (so called "shaped ragged arrays").  So a definition such as `my @a[2,*,4];` are now allowed, in which the second dimension can have arrays of any number of elements, but each of those arrays is constrained to exactly 4 elements.  Available from the 2026.08 release.

### Support for multi-dimensional shaped hashes

Around the same time *Nick Logan* also implemented support for multi-dimensional shaped hashes.  Alas, the only documentation for this can only be gleaned from the commit messages as of yet.  Available from the 2026.09 release.

### JITDUMP data

*Timo Paulssen* implemented support for the `MVM_JIT_PERF_DUMP` environment variable in MoarVM, which creates [JITDUMP](https://github.com/torvalds/linux/blob/master/tools/perf/Documentation/jitdump-specification.txt) compatible files from execution of Raku programs with the [`JIT`](https://en.wikipedia.org/wiki/Just-in-time_compilation) enabled.
Supported from the 2026.05 release.

### `die` without backtrace

The 2026.04 release of Rakudo saw a really small, but handy improvement in some use cases: an optional `:without-backtrace` argument to the [`die`](https://docs.raku.org/routine/die) function.  This can be especially handy in command-line programs where one would not necessarily expose any backtraces to users, but just the message.

## Ecosystem

The [Raku ecosystem](https://raku.land) has seen quite a lot of developments.

### Statistics

According to [raku.land](https://raku.land/stats) in 2026, *668* Raku modules have been updated (or first released): up from *508* in 2025 (an increase of 31%). There are now *2692* different modules installable by [`zef`](https://raku.land/zef:ugexe/zef) by just mentioning their name. And there are now 16011 different versions of Raku modules available from the Raku Ecosystem Archive, up from 13843 in 2025, which means more than 6 module updates / day on average in 2026 (up from 4.5 updates / day).

## Other non-technical stuff

### Documentation

The [Raku Documentation Project](https://github.com/raku/doc?tab=readme-ov-file#official-documentation-of-raku) has remained active, with more than 200 commits in 2026!  But with the 6.e language level release coming in March 2027, a lot of work will need to be done to keep everything up-to-date.  So if you see a problem with the Raku documentation, please make at least an issue for it.  Or even better, a Pull Request!  You can now actually do this from the page on the [Raku documentation website](https://docs.raku.org) by clicking on the ✐ (pencil) in the upper right corner of a documentation page!

### Books

*Andrew Shitov* made all of the books that they've written [available for online reading](https://andrewshitov.com/raku-books/).  A few of the more recent:

#### The complete course of the Raku Programming Language

Many years ago a grant proposal was made to create a [complete course with exercises](https://news.perlfoundation.org/post/grant_proposal_a_complete_perl).  This grant was completed this year and [made available](https://course.raku.org), but now also in the form of a book: [The Complete Course of the Raku Programming Language](https://andrewshitov.com/raku-books/the-raku-course/).

#### Raku One-Liners

[Short, powerful Raku programs](https://andrewshitov.com/raku-books/raku-one-liners/).  Command-line one-liners for files, numbers, strings, and dates, a tour of the language’s most expressive syntax, a round of Raku golf, and a look behind floating-point arithmetic.

#### Using Raku: 100 Programming Challenges

[100 programming challenges solved in Raku](https://andrewshitov.com/raku-books/using-raku/).  String handling, numbers, aggregate data, regexes and grammars, dates, and parallel computing — each with a runnable solution.

#### Creating a Compiler in Raku

[A step-by-step coding essay that builds a working compiler in Raku](https://andrewshitov.com/raku-books/creating-a-compiler-in-raku/). From a tiny translator through grammars, actions, and an abstract syntax tree to a full calculator and interpreter.

### Social Media

Please be sure to mention the **#rakulang** tag when posting about the [Raku Programming Language](https://raku.org)!

### Conference / Core Summit

Sadly it has not been possible to organize a Raku Conference (either in-person or online) or a Core Summit this year.  Hoping for better times next year!  It just really depends on people wanting to put in the effort!

### Weekly

The [Raku Weekly News](https://rakuweekly.blog/blog-feed/) (formerly known as Raku**do** Weekly News) was brought to you by *Steve Roe* in the 1st half of 2026, and is now being published by *Elizabeth Mattijsen* again.

### CCR project

Raku's [Collect, Conserve, Remaster project](https://raku.github.io/CCR/Remaster/) now directly allows you to read remastered versions of old blog posts.

### Problem Solving

The [Problem Solving repository](https://github.com/Raku/problem-solving?tab=readme-ov-file#-problem-solving) has seen an influx of [**24** new issues](https://github.com/Raku/problem-solving/issues?q=is%3Aissue%20created%3A%3E2026-01-01%20created%3A%3C%3D2026-12-31) in 2026. They [**all**](https://github.com/Raku/problem-solving/issues) deserve your attention and your feedback! Some of them specifically ask for your ideas, such as:

- [Implement IEEE P754 Divide By Zero Rules & `$*DBZ-SUPPRESS` Option](https://github.com/Raku/problem-solving/issues/515)
- [New RakuAST Panel on raku.org](https://github.com/Raku/problem-solving/issues/518)
- [Tree Manipulation and Data-Oriented Programming](https://github.com/Raku/problem-solving/issues/522)
- [Recommendation: involvement.raku.org](https://github.com/Raku/problem-solving/issues/523)
- [Adding type-graphs to documentation on Types](https://github.com/Raku/problem-solving/issues/526)
- [Should we make breaking changes to the regex engine along with RakuAST?](https://github.com/Raku/problem-solving/issues/528)
- [No way to read input from the terminal without echoing it](https://github.com/Raku/problem-solving/issues/530)

In January *Elizabeth Mattijsen* organised several [Raku Resolutions](https://dev.to/lizmat/raku-resolutions-17g7) online mini-conferences to find resolutions to (long-standing) problem solving issues.  Unfortunately this initiative died out after 3 meetings.

## Summary

Looking back, again an amazing amount of work has been done in 2026!  And not only on the technical side of things!  Many kudos to everyone involved!

2027 will be a year with many changes and developments!  Looking forward to it already!

And on that note: Слава Україні!  Героям слава!
