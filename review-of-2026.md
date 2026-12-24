# Day 25 - Raku 2026 Review

How time flies. Yet another year has flown by.

## New implementations

The big news of 2026 is that there are now **four** implementations of the Raku Programming Language in development.  All of these implementations were started in 2026 and produced an executable that is able to run at least a very significant part of [roast, the Official Raku Test Suite](https://github.com/raku/roast#the-official-raku-test-suite).

In order of the project start date:
- [Mutsu](https://tokuhirom.github.io/mutsu/) by *Tokuhiro Matsuno*.  A Raku implementation in [Rust](https://rust-lang.org).
- [Raku++](https://deepsoft.online/software/rakupp) by *Andrew Shitov*.  A Raku implementation in plain C++17 without third-party dependencies.
- [MicroRaku](https://opsbr.github.io/microraku/) by *Ryosuke Iwanaga*.  Raku 6.d for programs that fit on a small board.

What all of these implementations have in common, is the extensive use of LLMs in the development of the implementations.

### Collateral effects

The development of alternate implementations also de-facto makes [Rakudo](https://rakudo.org) a reference implementation of the Raku Programming Language, which brings additional responsibilities and need for coordination between development teams.

*Andrew Shitov* discussed the effects on testing in ["Raku beyond Roast: what is enough?"](https://raku-advent.blog/2026/12/06/day-6-raku-beyond-roast-what-is-enough/).

This also made it necessary to change the name of the weekly blog post about the Raku Programming Language to [Raku Weekly](https://rakuweekly.blog).

What Mutsu and Raku++ also bring, is the capability of running Raku programs **in the browser**, as can be seen on te [Raku Playground](https://raku.online) and [Raku Koans](https://koans.app/#/raku/), an interactive way to test your knowledge of the Raku Programming Language (by *Naoum Hankache* of [Raku Guide](https://raku.guide) fame).

Having the capability to run Raku in the browser with Mutsu and Raku++, also made it painfully clear that the Rakudo Javascript backend had bitrotted beyond repair.  If therefor has been removed from the Rakudo code base in the upcoming 2026.12 release.

### Associated Advent Posts

These Raku Advent blog posts all refer to these new developments:

- [Raku++ 101: What, Why and How](https://raku-advent.blog/2026/12/09/day-9-raku-101-what-why-and-how/) by *Andrew Shitov*.
- [mutsu 1.0: Raku, implemented in Rust](https://raku-advent.blog/2026/12/12/day-12-mutsu-1-0-raku-implemented-in-rust/) by *Tokuhiro Matsuno*.
- [Raku for the web, for both backend and frontend](https://raku-advent.blog/2026/12/14/day-14-raku-for-the-web/) by *Andrew Shitov*.
- [Rakudo vs Raku++ vs Mutsu](https://raku-advent.blog/2026/12/16/day-16-rakudo-vs-raku-vs-mutsu/) by *Anton Antonov*.
- [A Product Tree for Christmas: Fast Factorials under different Raku engines](https://raku-advent.blog/2026/12/22/day-22-a-product-tree-for-christmas-fast-factorials-under-different-raku-engines/) by *Andrew Shitov*.

Pretty sure the last hasn't been said on this :-)

## Raku Foundation

On the first of May 2026 the [Raku Foundation](https://raku.foundation) was officially incorporated as a "stichting" in the Netherlands.  Due to several legal, administrative and red tape hurdles, this too *way* longer to get together than was initially anticipated.  Trying to register a Dutch foundation with only one board member living in the Netherlands was not something notary publics or Chamber of Commerces are used to.

But there is now an Executive Board (in alphabetical order):
- Patrick Böker (patrickb)
- Bruce Gray (Util)
- Richard Hainsworth (finanalyst)
- Elizabeth Mattijsen (lizmat)
- Tadeusz Sośnierz (tadzik)

With [Regulations](https://codeberg.org/RakuFoundation/FoundationDocuments/src/branch/main/RakuFoundationRegulations.md) that call for the election of a Supervisory Board in January.  That will be the first of such yearly elections.  Stay tuned for more information!

The Raku Foundation can only do its work with your support, especially financially.  So please consider doing a i[donation](https://raku.foundation/Donations)!

## Rakudo


Rakudo: 1953
NQP: 112
MoarVM: 221
Doc: 201

And now for some tech news: Rakudo saw about 2450 commits (MoarVM, NQP, Rakudo, doc) this year, which is about 25% **more** than 2025.

About 65% of the Rakudo commits were in the development of RakuAST (up from 58% in 2025) although it is now getting a lot harder to track as the RakuAST backend has become default in September (2026.09 release), so many changes to the backend have no longer been marked as RakuAST specific.

About **65%** of the commits in Rakudo have been done by *Nick Logan*, and about 30% by *Elizabeth Mattijsen*.  Many kudos to them and the other people contributing to the development of Rakudo!

The 2026.12 release of Rakudo (to be released on 26/27 December) will be the first release of Rakudo that has the original backend removed, thus making the RakuAST based backend the only option when running Rakudo.

### Under the hood, behind the scenes

*Shimmerfairy* developed an update of the MoarVM Unicode support from 17.0 to 18.0. This includes support for some new emojis such as LIGHTHOUSE 🛙, MONARCH BUTTERFLY 🫌, NET WITH HANDLE 🪍..  This means that all of the [changes](https://www.unicode.org/versions/Unicode18.0.0/#Migration) of [Unicode 18](https://www.unicode.org/versions/Unicode18.0.0/) were implemented to a very high degree. Again, quite a feat and kudos to *Shimmerfairy* for taking care of this again!

Sadly, the JVM backend has **not** seen any updates the past year.  If no further support is given to the Rakudo JVM backend, it will most likely be removed sometime in 2027.

## New features in 6.d

As *Elizabeth Mattijsen* described in ["6.e: Then What?"](https://raku-advent.blog/2026/12/18/day-18-6-e-then-what/), additional features should be implemented in the **next** language level only.  This year we weren't there yet, so quite a few features were still added to 6.d language level.

The most notable new features were:

### Add support for `%*SUB-MAIN-OPTS<dash-as-STDIN>`

In 6.e the single dash as a command line parameter will no longer be considered to be representing standard input.  To activate this Unix-centric feature in the future in scripts, one would have to specify the dynamic variable `%*SUB-MAIN-OPTS` with the key "dash-as-STDIN" with a true value in order to get the pre-6.e behaviour.

### `QuantHash`es can now be parameterized with coercive types

In 2025 it had already become possible to parameterize QuantHashes, but not with coercive types (such as `Int(Str)`, a type that accepts `Str` and converts to `Int`).

### `Code.assuming` based on synthetic RakuAST creation

The argument priming logic in Raku provided by the [`.assuming`](https://docs.raku.org/routine/assuming) method, which allows you to create new `Callable`s from a given function, is now implemented by creating synthetic RakuAST trees.  This fixed a number of outstanding issues, and improved performance significantly.  For core developers a new environment variable `RAKUDO_ASSUMING_DEBUG` can be set to check what RakuAST was created for every call to `.assuming`.

### Add CallFrame.language-revision


- Add :without-backtrace named argument to die
- Add CallFrame.language-revision
- MVM_JIT_PERF_DUMP to get JITDUMP data
- %a/%A (C99 hex float) support
- Add support for shaped, ragged arrays
- Implement multidimensional shaped hashes
- Add IO::Path.resolve-inside method

- Add obituary for Clifton Wood

### Support for pseudo-terminals (PTY)

Writing terminal applications has become much simpler with the support for pseudo-terminals that *Patrick Böker* has written.  This [Advent post](https://raku-advent.blog/2025/12/21/a-terminals-tale/) explains the how and why of this development, and the new [`Anolis` terminal emulator module](https://raku.land/zef:patrickb/Anolis).

Support is still a bit raw around the edges: pretty sure the coming year will see a lot of smoothing over, so that it can e.g. be used to create a full featured terminal-based Raku debugger!

## Language changes (6.e.PREVIEW)

The most notable additions to the future language level of the Raku Programming Language:

- Allow "unit sub foo"

## Language changes in RakuAST

The following changes are only seen when using `RakuAST` (by calling `raku` with the `RAKUDO_RAKUAST=1` environment variable set), and thus available by default when the next language level is released.

## Ecosystem

The [Raku ecosystem](https://raku.land) has seen quite a lot of developments.

### Statistics

According to [raku.land](https://raku.land/stats) in 2026, *668* Raku modules have been updated (or first released): up from *508* in 2025 (an increase of 31%). There are now *2692* different modules installable by [`zef`](https://raku.land/zef:ugexe/zef) by just mentioning their name. And there are now 16011 different versions of Raku modules available from the Raku Ecosystem Archive, up from 13843 in 2025, which means more than 6 module updates / day on average in 2026 (up from 4.5 updates / day).

## Non-technical stuff

Yes, there's also non-technical stuff in the Raku world!

### Websites

The [raku.org](https://raku.org) website has been completely renewed, thanks to *Steve Roe* who has taken that on.  It's now completely dogfooded: hypered with [htmx](https://htmx.org/). Aloft on [Åir](https://harcstack.org/). Constructed in [cro](https://cro.raku.org/). Written in [raku](https://raku.org/).  &  Styled by [picocss](https://picocss.com/).

### Documentation

The [Raku Documentation Project](https://github.com/raku/doc?tab=readme-ov-file#official-documentation-of-raku) has remained active, with more than 200 commits in 2026!  But with the 6.e language level release coming in March 2027, a lot of work will need to be done to keep everything up-to-date.  So if you see a problem with the Raku documentation, please make at least an issue for it.  Or even better, a Pull Request!  You can now actually do this from the page on the [Raku documentation website](https://docs.raku.org) by clicking on the ✐ (pencil) in the upper right corner of a documentation page!

### Social Media

But [Bluesky](https://bsky.app) and [Mastodon](https://mastodon.social/explore) are good alternatives, and the people important to yours truly have moved to them.  If you haven't yet, you probably should.  As well as the people important to you.

Please be sure to mention the **#rakulang** tag when posting about the [Raku Programming Language](https://raku.org)!

### Conference / Core Summit

Sadly it has not been possible to organize a Raku Conference (either in-person or online) or a Core Summit this year.  Hoping for better times next year!  It just really depends on people wanting to put in the effort!

### Weekly

The [Raku Weekly News](https://rakuweekly.blog/blog-feed/) (formerly known as Raku**do** Weekly News) was brought to you by *Steve Roe* in the 1st half of 2026, and is now being published by *Elizabeth Mattijsen* again.

### CCR project

Raku's [Collect, Conserve, Remaster project](https://raku.github.io/CCR/Remaster/) now directly allows you to read remastered versions of old blog posts.

### Sparky

https://raku.land/zef:sp1983/Sparky
https://docs.rockylinux.org/10/guides/automation/sparky_getting_started/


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

Looking back, again an amazing amount of work has been done in 2026!  And not only on the technical side of things!

And on that note: Слава Україні!  Героям слава!
