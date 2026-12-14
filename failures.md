[Blin](https://github.com/Raku/Blin) results between 2026.11 ([cf80636](https://github.com/rakudo/rakudo/commit/cf806368ad0bc63ea56f8c44e90c5112c9b3c794)) and 0858e24191 ([0858e24](https://github.com/rakudo/rakudo/commit/0858e24191f29665a2c7baab90003188cef61d66)):

* [ ] [Pakku::Meta](https://raku.land/github:hythm7/Pakku::Meta) – Fail, Bisected: [0e26b76](https://github.com/rakudo/rakudo/commit/0e26b76929e1888e0b035fb149aa4a170b2d2cf6)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p828915-i844597.service; invocation ID: 684b9e5bfc8c4b30bd41e8bda87057ec
  Press ^] three times within 1s to disconnect TTY.
  The following candidates are already installed: Pakku::Meta
  ===> Searching for: Pakku::Meta
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797124489.828956.5234.286718884373/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797124489.828956.5234.286718884373/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Meta to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Testing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-ecosystem.rakutest
  [Pakku] ok 1 - add Fixture::Bar from an ecosystem index
  [Pakku] ok 2 - Fixture::Bar is installed from the tarball
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - the index was stored under home/.index
  [Pakku] ok 5 - fetched dists were cached
  [Pakku] ok 6 - add a local tarball
  [Pakku] ok 7 - the dist from the tarball is installed
  [Pakku] ok 8 - add a tarball by URL
  [Pakku] ok 9 - the dist from the URL is installed
  [Pakku] ok 10 - add a git repository
  [Pakku] ok 11 - the dist from the repository is installed
  [Pakku] 1..11
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-precomp.rakutest
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-831604/custom
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - installed in the path itself
  [Pakku]     ok 3 - every unit was precompiled
  [Pakku]     ok 4 - every unit loads
  [Pakku]     ok 5 - and loading recompiled nothing
  [Pakku]     ok 6 - add Fixture::Baz into the same repo: its id changes
  [Pakku]     ok 7 - Fixture::Baz takes the Fixture::Foo that is there: a second one would be the one Fixture::Bar loads
  [Pakku]     ok 8 - every unit loads after the second add
  [Pakku]     ok 9 - and loading recompiled nothing, neither the new dist nor the ones before it
  [Pakku]     1..9
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-831604/custom
  [Pakku] # Subtest: add to home
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - the stage moved in, not installed and precompiled again
  [Pakku]     ok 3 - every unit was precompiled
  [Pakku]     ok 4 - every unit loads
  [Pakku]     ok 5 - and loading recompiled nothing
  [Pakku]     ok 6 - add Fixture::Baz into the same repo: its id changes
  [Pakku]     ok 7 - Fixture::Baz takes the Fixture::Foo that is there: a second one would be the one Fixture::Bar loads
  [Pakku]     ok 8 - every unit loads after the second add
  [Pakku]     ok 9 - and loading recompiled nothing, neither the new dist nor the ones before it
  [Pakku]     1..9
  [Pakku] ok 2 - add to home
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-serial.rakutest
  [Pakku] ok 1 - serial add of Fixture::Bar into a custom repo
  [Pakku] ok 2 - Fixture::Bar is installed
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - bin wrapper for bar was deployed
  [Pakku] 1..4
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add.rakutest
  [Pakku] ok 1 - Create Pakku with the fixture recman
  [Pakku] ok 2 - refresh with no recman names dispatches
  [Pakku] ok 3 - refresh with a recman name dispatches
  [Pakku] ok 4 - add Fixture::Bar to a temporary repo
  [Pakku] ok 5 - Fixture::Bar is installed
  [Pakku] ok 6 - Fixture::Foo:ver<0.2+> dependency is installed
  [Pakku] ok 7 - Bar wants Foo:ver<0.2+>, Qux a bare Foo: one Foo is installed (B17)
  [Pakku] ok 8 - one alternative of the any-group is installed
  [Pakku] ok 9 - bin wrapper for bar was deployed
  [Pakku] ok 10 - installed Fixture::Bar has the expected version
  [Pakku] ok 11 - add Fixture::Solo 1.2 from a path
  [Pakku] ok 12 - add Fixture::Solo 1.2.1 from a path
  [Pakku] ok 13 - both releases of Fixture::Solo are installed
  [Pakku] ok 14 - exact remove of the older release
  [Pakku] ok 15 - the newer release, whose version starts the same, is still there
  [Pakku] ok 16 - add a dist that has a builder
  [Pakku] ok 17 - the builder ran and read the META it was given
  [Pakku] ok 18 - the dist with a builder is installed
  [Pakku] ok 19 - add a dist that has a Build.rakumod
  [Pakku] ok 20 - Build.rakumod ran, and was given its directory
  [Pakku] 1..20
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/archive.rakutest
  [Pakku] ok 1 - extract Foo-0.2.tar.gz
  [Pakku] ok 2 - META6.json lands at the destination root (Foo-0.2 layout)
  [Pakku] ok 3 - extract Baz-1.0.tar.gz
  [Pakku] ok 4 - META6.json lands at the destination root (Baz-1.0 layout)
  [Pakku] ok 5 - extract Qux-2.0.tar.gz
  [Pakku] ok 6 - META6.json lands at the destination root (Qux-2.0 layout)
  [Pakku] ok 7 - nested files are extracted
  [Pakku] ok 8 - files next to META6.json are extracted
  [Pakku] ok 9 - a plain (uncompressed) tar extracts
  [Pakku] ok 10 - all 20 modules of the plain tar are there
  [Pakku] ok 11 - file contents are complete
  [Pakku] # Subtest: dotdot.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 12 - dotdot.tar is rejected
  [Pakku] # Subtest: absolute.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 13 - absolute.tar is rejected
  [Pakku] # Subtest: symlink.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 14 - symlink.tar is rejected
  [Pakku] # Subtest: hardlink.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 15 - hardlink.tar is rejected
  [Pakku] # Subtest: nometa.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 16 - nometa.tar is rejected
  [Pakku] # Subtest: twometa.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 17 - twometa.tar is rejected
  [Pakku] # Subtest: shortread.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 18 - shortread.tar is rejected
  [Pakku] # Subtest: hugesize.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 19 - hugesize.tar is rejected
  [Pakku] # Subtest: truncated.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 20 - truncated.tar is rejected
  [Pakku] # Subtest: truncated.tar.gz is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 21 - truncated.tar.gz is rejected
  [Pakku] ok 22 - the .. entry wrote nothing above the destination
  [Pakku] ok 23 - the absolute entry wrote nothing
  [Pakku] ok 24 - the symlink entry was not created
  [Pakku] ok 25 - an archive with a setuid file extracts
  [Pakku] ok 26 - but the setuid bit is not restored
  [Pakku] ok 27 - while the executable bit is kept
  [Pakku] # Subtest: a missing archive throws X::Pakku::Archive
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 28 - a missing archive throws X::Pakku::Archive
  [Pakku] 1..28
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cache.rakutest
  [Pakku] ok 1 - Create Pakku::Cache
  [Pakku] ok 2 - Pakku::Cache type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cmd.rakutest
  [Pakku] ok 1 - add Spec
  [Pakku] ok 2 - add ./dist
  [Pakku] ok 3 - add /path/to/dist
  [Pakku] ok 4 - add /path/to/dist
  [Pakku] ok 5 - add nodeps
  [Pakku] ok 6 - add nodeps Spec
  [Pakku] ok 7 - add deps Spec
  [Pakku] ok 8 - add deps only Spec
  [Pakku] ok 9 - add deps runtime Spec
  [Pakku] ok 10 - add deps notest Spec
  [Pakku] ok 11 - add nodeps test Spec
  [Pakku] ok 12 - add deps test Spec
  [Pakku] ok 13 - add deps build Spec
  [Pakku] ok 14 - add build Spec
  [Pakku] ok 15 - add serial Spec
  [Pakku] ok 16 - add contained Spec
  [Pakku] ok 17 - add test Spec
  [Pakku] ok 18 - add Spec
  [Pakku] ok 19 - add nobuild Spec
  [Pakku] ok 20 - add build Spec
  [Pakku] ok 21 - add test Spec
  [Pakku] ok 22 - add notest Spec
  [Pakku] ok 23 - add Spec1 Spec2
  [Pakku] ok 24 - add Spec
  [Pakku] ok 25 - add exclude Dep1 Spec
  [Pakku] ok 26 - add exclude Dep1 exclude Dep2 Spec
  [Pakku] ok 27 - add depsforce Spec
  [Pakku] ok 28 - add nodeps xtest Spec
  [Pakku] ok 29 - recman add Spec
  [Pakku] ok 30 - recman pretty add Spec
  [Pakku] ok 31 - recman rea add Spec
  [Pakku] ok 32 - rec rea add Spec
  [Pakku] ok 33 - norecman rea add Spec
  [Pakku] ok 34 - norec rea add Spec
  [Pakku] ok 35 - nrec rea add Spec
  [Pakku] ok 36 - v 4 force add Spec
  [Pakku] ok 37 - v 4 add nodeps Spec
  [Pakku] ok 38 - cores 42 add Spec
  [Pakku] ok 39 - pretty v 4 noforce add Spec
  [Pakku] ok 40 - bar spinner add Spec
  [Pakku] ok 41 - nobar nospinner add Spec
  [Pakku] ok 42 - update
  [Pakku] ok 43 - update Dist
  [Pakku] ok 44 - upgrade Dist
  [Pakku] ok 45 - up Dist
  [Pakku] ok 46 - up clean Dist
  [Pakku] ok 47 - up noclean Dist
  [Pakku] ok 48 - up nc Dist
  [Pakku] ok 49 - up c
  [Pakku] ok 50 - remove Spec1 Spec2
  [Pakku] ok 51 - l
  [Pakku] ok 52 - list
  [Pakku] ok 53 - list details Spec
  [Pakku] ok 54 - list Spec
  [Pakku] ok 55 - search Spec
  [Pakku] ok 56 - search details Spec
  [Pakku] ok 57 - search relaxed Spec
  [Pakku] ok 58 - search norelaxed Spec
  [Pakku] ok 59 - download Spec
  [Pakku] ok 60 - down Spec
  [Pakku] ok 61 - nuke home
  [Pakku] ok 62 - nuke site
  [Pakku] ok 63 - nuke vendor
  [Pakku] ok 64 - nuke cache
  [Pakku] ok 65 - nuke pakku
  [Pakku] ok 66 - st
  [Pakku] ok 67 - state clean
  [Pakku] ok 68 - state noupdates
  [Pakku] ok 69 - state up
  [Pakku] ok 70 - state nu
  [Pakku] ok 71 - state updates
  [Pakku] ok 72 - state Spec
  [Pakku] ok 73 - add
  [Pakku] ok 74 - cache add Spec
  [Pakku] ok 75 - nocache add Spec
  [Pakku] ok 76 - cache /tmp/pakku-cache add Spec
  [Pakku] ok 77 - config
  [Pakku] ok 78 - config new
  [Pakku] ok 79 - config reset
  [Pakku] ok 80 - config add
  [Pakku] ok 81 - config pakku force
  [Pakku] ok 82 - config add view reset: no parse
  [Pakku] ok 83 - config add reset
  [Pakku] ok 84 - config add enable test
  [Pakku] ok 85 - config add disable test
  [Pakku] ok 86 - config add set to home
  [Pakku] ok 87 - config add unset to
  [Pakku] ok 88 - config search set count 7
  [Pakku] ok 89 - config search unset count
  [Pakku] ok 90 - config pakku enable dont
  [Pakku] ok 91 - config pakku enable pretty please
  [Pakku] ok 92 - config pakku set verbose debug
  [Pakku] ok 93 - config pakku unset dont verbose async 
  [Pakku] ok 94 - config recman default disable
  [Pakku] ok 95 - config recman pakku enable
  [Pakku] ok 96 - config recman default unset
  [Pakku] ok 97 - config recman reset
  [Pakku] ok 98 - config recman rea set priority 1 url http://my-recman.com
  [Pakku] ok 99 - config log debug unset
  [Pakku] ok 100 - config log info set prefix INFO: color green
  [Pakku] ok 101 - config log reset
  [Pakku] ok 102 - pretty config /tmp/config.json config pakku enable dont
  [Pakku] ok 103 - help
  [Pakku] ok 104 - help add
  [Pakku] ok 105 - a
  [Pakku] ok 106 - no cmd: no parse
  [Pakku] ok 107 - help no cmd: no parse
  [Pakku] ok 108 - help state
  [Pakku] ok 109 - help refresh
  [Pakku] ok 110 - refresh
  [Pakku] ok 111 - rfr
  [Pakku] ok 112 - refresh rea
  [Pakku] ok 113 - refresh fez rea
  [Pakku] ok 114 - refresh add Spec
  [Pakku] ok 115 - norefresh add Spec
  [Pakku] ok 116 - nrfr search Spec
  [Pakku] ok 117 - nuke index
  [Pakku] ok 118 - add p Spec
  [Pakku] ok 119 - t Spec
  [Pakku] ok 120 - b ./dist
  [Pakku] ok 121 - config recman fez set mirrors https://a/,https://b/
  [Pakku] ok 122 - config log info set comment-right-delimit X
  [Pakku] ok 123 - test timeout 600 Spec
  [Pakku] ok 124 - build timeout 0 ./dist
  [Pakku] ok 125 - add https://x.org/Foo-1.0.tar.gz
  [Pakku] ok 126 - add notest git@github.com:x/y.git
  [Pakku] ok 127 - add https://github.com/x/y.git \#v1.2
  [Pakku] ok 128 - add ./Foo-1.0.tar.gz
  [Pakku] ok 129 - info Foo
  [Pakku] ok 130 - search Pakku:ver<chou>
  [Pakku] ok 131 - add Foo:ver(* > 0.2):auth(/^zef/)
  [Pakku] ok 132 - add Foo:ver(any(1,2)):auth<zef:x> Bar:api<1>
  [Pakku] ok 133 - info Foo:auth<a<b>c>
  [Pakku] ok 134 - i Foo Bar
  [Pakku] ok 135 - help info
  [Pakku] ok 136 - info
  [Pakku] ok 137 - notest Spec: no parse
  [Pakku] ok 138 - nt Spec: no parse
  [Pakku] ok 139 - nobuild Spec: no parse
  [Pakku] ok 140 - nr add Spec: no parse
  [Pakku] ok 141 - addd Spec: no parse
  [Pakku] ok 142 - config add set to: no parse
  [Pakku] ok 143 - config add enable: no parse
  [Pakku] ok 144 - add
  [Pakku] 1..144
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/config.rakutest
  [Pakku] ok 1 - create new config
  [Pakku] ok 2 - enable option
  [Pakku] ok 3 - confirm enable option in config file
  [Pakku] ok 4 - disable option
  [Pakku] ok 5 - confirm disable option in config file
  [Pakku] ok 6 - disable Bool & Str option
  [Pakku] ok 7 - confirm disable Bool & Str option in config file
  [Pakku] ok 8 - set Bool & Str option
  [Pakku] ok 9 - confirm set Bool & Str option in config file
  [Pakku] ok 10 - set option
  [Pakku] ok 11 - confirm set option in config file
  [Pakku] ok 12 - unset option
  [Pakku] ok 13 - confirm unset option in config file
  [Pakku] ok 14 - set Int option
  [Pakku] ok 15 - confirm Int option stored as Int in config file
  [Pakku] ok 16 - set test timeout
  [Pakku] ok 17 - confirm test timeout stored as Int
  [Pakku] # Subtest: a non Int count is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 18 - a non Int count is refused
  [Pakku] # Subtest: an unknown option is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 19 - an unknown option is refused
  [Pakku] ok 20 - set Array option
  [Pakku] ok 21 - confirm set Array option in config file
  [Pakku] # Subtest: a new recman needs mirrors or a local directory
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 22 - a new recman needs mirrors or a local directory
  [Pakku] ok 23 - confirm the invalid recman was not written
  [Pakku] ok 24 - set new ecosystem recman
  [Pakku] ok 25 - type inferred from mirrors
  [Pakku] ok 26 - priority stored as Int
  [Pakku] ok 27 - mirrors stored as list
  [Pakku] ok 28 - new recman active
  [Pakku] ok 29 - set recman refresh hours
  [Pakku] ok 30 - refresh stored as Int
  [Pakku] ok 31 - set recman refresh false
  [Pakku] ok 32 - refresh stored as Bool
  [Pakku] # Subtest: refresh must be hours, true or false
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 33 - refresh must be hours, true or false
  [Pakku] # Subtest: unknown recman type refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 34 - unknown recman type refused
  [Pakku] # Subtest: unknown recman source refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 35 - unknown recman source refused
  [Pakku] ok 36 - set recman source and index
  [Pakku] ok 37 - recman disable
  [Pakku] ok 38 - confirm recman inactive in config file
  [Pakku] ok 39 - recman enable
  [Pakku] ok 40 - confirm recman active in config file
  [Pakku] ok 41 - set recman option
  [Pakku] ok 42 - confirm set recman option in config file
  [Pakku] ok 43 - unset recman option
  [Pakku] ok 44 - confirm unset recman option in config file
  [Pakku] ok 45 - set new local recman
  [Pakku] ok 46 - type inferred from location
  [Pakku] ok 47 - unset recman name
  [Pakku] ok 48 - confirm unset recman name in config file
  [Pakku] ok 49 - unset recman
  [Pakku] ok 50 - confirm unset recman in config file
  [Pakku] ok 51 - reset a module without options
  [Pakku] ok 52 - confirm empty module in config file
  [Pakku] ok 53 - set new log level
  [Pakku] ok 54 - set log level option
  [Pakku] ok 55 - confirm set log level option in config file
  [Pakku] ok 56 - unset log level option
  [Pakku] ok 57 - confirm unset log level option in config file
  [Pakku] ok 58 - unset log level
  [Pakku] ok 59 - confirm unset log level in config file
  [Pakku] ok 60 - unset a whole module
  [Pakku] ok 61 - set an option in a module that was unset
  [Pakku] ok 62 - confirm the module was recreated
  [Pakku] # Subtest: cores 0 is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 63 - cores 0 is refused
  [Pakku] ok 64 - set cache false
  [Pakku] ok 65 - cache false is stored as a boolean, not a path
  [Pakku] ok 66 - set cache to a path
  [Pakku] ok 67 - a cache path stays a path
  [Pakku] ok 68 - disable refresh
  [Pakku] ok 69 - confirm refresh in config file
  [Pakku] ok 70 - set an option of a log level that does not exist yet
  [Pakku] ok 71 - reset config module
  [Pakku] ok 72 - reset config
  [Pakku] 1..72
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/core.rakutest
  [Pakku] ok 1 - Compose Pakku::Core
  [Pakku] ok 2 - Native dependency exists
  [Pakku] ok 3 - Native dependency missing
  [Pakku] ok 4 - Binary dependency exists
  [Pakku] ok 5 - Binary dependency missing
  [Pakku] ok 6 - Raku dependency exists
  [Pakku] ok 7 - Raku dependency missing
  [Pakku] ok 8 - Native dependency no satisfy
  [Pakku] ok 9 - Binary dependency no satisfy
  [Pakku] ok 10 - native and binary alternatives, all missing: not satisfied
  [Pakku] ok 11 - native and binary alternatives, one present: satisfied
  [Pakku] # Subtest: a dist that requires them is refused, and told why
  [Pakku]     1..3
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku]     ok 3 - .comment matches / 'install one of them yourself' /
  [Pakku] ok 12 - a dist that requires them is refused, and told why
  [Pakku] ok 13 - a dist that requires them is fine when one is here
  [Pakku] ok 14 - Pakku requires an archive library and something that fetches
  [Pakku] ok 15 - Pakku's requirement is met here: any(archive:ver<13>:from<native> | archive:from<native> | archiveint:from<native>)
  [Pakku] ok 16 - Pakku's requirement is met here: any(curl:ver<4>:from<native> | curl:from<native> | curl:from<bin> | wget:from<bin>)
  [Pakku] ok 17 - Pakku recommends git and a sha1 tool
  [Pakku] ok 18 - Can satisfy a dependency from the fixture recman
  [Pakku] ok 19 - first available alternative wins
  [Pakku] ok 20 - can not satisfy native dependency
  [Pakku] ok 21 - can not satisfy unknown dependency
  [Pakku] ok 22 - get-deps resolves Fixture::Bar -> Fixture::Foo
  [Pakku] ok 23 - get-deps resolves one alternative of the any-group
  [Pakku] ok 24 - a group inside any resolves every member
  [Pakku] ok 25 - a group with a member nobody has is passed over for the next alternative
  [Pakku] ok 26 - no module of Pakku loads CompUnit::Repository::Staging at compile time
  [Pakku] 1..26
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/fetch.rakutest
  [Pakku] ok 1 - a backend was probed: libcurl
  [Pakku] ok 2 - a plain path is copied
  [Pakku] ok 3 - copied file has the same size
  [Pakku] ok 4 - a file:// url is copied
  [Pakku] # Subtest: a missing file throws X::Pakku::Fetch
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Fetch)
  [Pakku] ok 5 - a missing file throws X::Pakku::Fetch
  [Pakku] ok 6 - curl binary backend downloads (fake curl)
  [Pakku] ok 7 - fake curl delivered the fixture
  [Pakku] # Subtest: a failing curl throws X::Pakku::Fetch
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Fetch)
  [Pakku] ok 8 - a failing curl throws X::Pakku::Fetch
  [Pakku] ok 9 - no .part file is left behind
  [Pakku] ok 10 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] ok 11 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] ok 12 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] 1..12
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/log.rakutest
  [Pakku] ok 1 - Create Pakku::Log
  [Pakku] ok 2 - Pakku::Log type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/meta.rakutest
  [Pakku] ok 1 - Create Meta object
  [Pakku] ok 2 - Meta object is correct type
  [Pakku] ok 3 - Stringfy
  [Pakku] ok 4 - dist is correct
  [Pakku] ok 5 - name is correct
  [Pakku] ok 6 - ver accessor
  [Pakku] ok 7 - api accessor
  [Pakku] ok 8 - dist string (Int api)
  [Pakku] ok 9 - all phases, requires only
  [Pakku] ok 10 - test phase
  [Pakku] ok 11 - build phase, hash form of build-depends
  [Pakku] ok 12 - runtime phase
  [Pakku] ok 13 - recommends are available on request
  [Pakku] ok 14 - no deps
  [Pakku] # Subtest: an unknown deps value dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 15 - an unknown deps value dies
  [Pakku] ok 16 - by-vm, by-distro (inside name), by-kernel, by-raku, by-env-exists, by-env, Version-keyed by-distro.version, legacy by-backend
  [Pakku] ok 17 - by-env-exists yes and by-env value
  [Pakku] ok 18 - the whole depends section may be a by-* switch
  [Pakku] ok 19 - nested any alternatives
  [Pakku] # Subtest: an unknown by-* source dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 20 - an unknown by-* source dies
  [Pakku] # Subtest: no alternative and no default dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 21 - no alternative and no default dies
  [Pakku] # Subtest: a by-* key mixed with other keys dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 22 - a by-* key mixed with other keys dies
  [Pakku] ok 23 - latest: highest version, zef: auth breaks the tie
  [Pakku] ok 24 - latest: api breaks a version tie (Int api too)
  [Pakku] ok 25 - latest: a leading v does not confuse the order
  [Pakku] ok 26 - META.info is accepted like Spec.new does
  [Pakku] # Subtest: invalid JSON dies with X::Pakku::Meta
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 27 - invalid JSON dies with X::Pakku::Meta
  [Pakku] ok 28 - details gist: no stray spaces, alternatives on one line
  [Pakku] ok 29 - depends as one dependency object picked by the VM (S22)
  [Pakku] ok 30 - depends as one any object
  [Pakku] ok 31 - a phase given as one dependency object
  [Pakku] ok 32 - a level given as one dependency object
  [Pakku] ok 33 - a list inside depends is a group
  [Pakku] ok 34 - an empty dependency is no dependency, a broken one is skipped
  [Pakku] 1..34
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/network.rakutest
  [Pakku] 1..0 # Skipped: set PAKKU_TEST_NETWORK=1 to talk to fez and REA
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/recman.rakutest
  [Pakku] ok 1 - local: newest version wins regardless of directory order
  [Pakku] ok 2 - local: version range and auth constraint
  [Pakku] ok 3 - local: lookup by provided unit
  [Pakku] ok 4 - local: Int api in META matches api<1>
  [Pakku] ok 5 - local: source is the dist directory
  [Pakku] ok 6 - local: unknown dist is Nil
  [Pakku] ok 7 - local: unsatisfiable version is Nil
  [Pakku] ok 8 - local: relaxed search, newest first
  [Pakku] ok 9 - local: strict search by name
  [Pakku] ok 10 - local: latest folds to one row per name and auth
  [Pakku] ok 11 - local: count
  [Pakku] ok 12 - local: relaxed search matches several names
  [Pakku] ok 13 - local: nothing found is an empty list
  [Pakku] ok 14 - local: a META without a version does not kill the recman
  [Pakku] ok 15 - local: the other dists are still there
  [Pakku] ok 16 - local: the version-less one is not
  [Pakku] ok 17 - ecosystem: stale before the first refresh
  [Pakku] ok 18 - ecosystem: nothing is fetched or parsed until first use
  [Pakku] ok 19 - ecosystem: newest version
  [Pakku] ok 20 - ecosystem: the index was stored on first use
  [Pakku] ok 21 - ecosystem: fresh after the refresh
  [Pakku] ok 22 - ecosystem: source is mirror ~ path
  [Pakku] ok 23 - ecosystem: the meta remembers its recman
  [Pakku] ok 24 - ecosystem: version range and auth
  [Pakku] ok 25 - ecosystem: code selector
  [Pakku] ok 26 - ecosystem: lookup by provided unit
  [Pakku] ok 27 - ecosystem: Int api normalised to a string
  [Pakku] ok 28 - ecosystem: an auth-less entry does not match an auth constraint
  [Pakku] ok 29 - ecosystem: the duplicated index entry is collapsed
  [Pakku] ok 30 - ecosystem: latest search, one row per name and auth
  [Pakku] ok 31 - derived: refresh writes names, provides and by-name buckets
  [Pakku] ok 32 - derived: a missing derived index is made from the stored index, offline
  [Pakku] ok 33 - derived: and is back on disk
  [Pakku] ok 34 - derived: an outdated derived index is remade (lookup by provided unit)
  [Pakku] ok 35 - derived: with the current format
  [Pakku] ok 36 - derived: search reads names and provides
  [Pakku] # Subtest: ecosystem: norefresh with no local index dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 37 - ecosystem: norefresh with no local index dies
  [Pakku] ok 38 - ecosystem: refresh => True fetches
  [Pakku] ok 39 - ecosystem: and is always stale again
  [Pakku] ok 40 - ecosystem: forced refresh
  [Pakku] ok 41 - ecosystem: an index that is not a JSON array is refused
  [Pakku] ok 42 - ecosystem: and the previous index keeps working
  [Pakku] ok 43 - ecosystem: the second mirror is used when the first fails
  [Pakku] # Subtest: ecosystem: no index and no working mirror dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 44 - ecosystem: no index and no working mirror dies
  [Pakku] ok 45 - ecosystem: source-url mode uses the entry url as is
  [Pakku] ok 46 - release: before it, Fixture::Foo 0.2
  [Pakku] ok 47 - release: the index is refreshed in the middle of the run
  [Pakku] ok 48 - release: and the run sees it, not what it read before the refresh
  [Pakku] ok 49 - within: an index from before the release
  [Pakku] ok 50 - within: half an hour old is fresh, with refresh => 1 (hours)
  [Pakku] ok 51 - within: a run that does not ask does not see the release
  [Pakku] ok 52 - within: a run that asks for ten minutes finds half an hour stale
  [Pakku] ok 53 - within: and sees the release
  [Pakku] ok 54 - within: norefresh still means no network
  [Pakku] ok 55 - dispatcher: unknown-type, missing-directory and inactive entries are dropped, the rest sorted by priority
  [Pakku] ok 56 - dispatcher: the first recman answers
  [Pakku] ok 57 - dispatcher: the second recman was not touched
  [Pakku] ok 58 - dispatcher: Nil when nobody has it
  [Pakku] ok 59 - dispatcher: the fallback ecosystem loaded its index on the miss
  [Pakku] ok 60 - dispatcher: search aggregates every recman
  [Pakku] ok 61 - dispatcher: asked for a fresh index, the first recman answers
  [Pakku] ok 62 - dispatcher: and the fallback ecosystem is still not touched
  [Pakku] ok 63 - dispatcher: refresh by name
  [Pakku] ok 64 - dispatcher: refresh all ecosystems
  [Pakku] # Subtest: dispatcher: the norefresh override applies to every ecosystem
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 65 - dispatcher: the norefresh override applies to every ecosystem
  [Pakku] 1..65
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/spec.rakutest
  [Pakku] ok 1 - Spec
  [Pakku] ok 2 - Spec::Spec
  [Pakku] ok 3 - Spec::Spec:ver<0.42>
  [Pakku] ok 4 - Spec::Spec:ver<0.42>:auth<github:jojo>
  [Pakku] ok 5 - Spec::Spec:ver<0.42>:auth<github:jojo>
  [Pakku] ok 6 - Spec::Spec:ver<0.1>:auth<github:jojo>:api<0.42>
  [Pakku] ok 7 - Spec::Spec
  [Pakku] ok 8 - spec:from<bin>
  [Pakku] ok 9 - spec:from<bin>
  [Pakku] ok 10 - spec:from<native>
  [Pakku] ok 11 - spec:from<native>
  [Pakku] ok 12 - spec:ver<0.42>:from<native>
  [Pakku] ok 13 - {:any($["spec1:ver<1>", "spec2"])}
  [Pakku] ok 14 - {:any($["spec:ver<1>:from<bin>", {:from("Bin"), :name("spec")}])}
  [Pakku] ok 15 - {:any($[{:from("Native"), :name("spec")}, {:from("bin"), :name("spec")}])}
  [Pakku] ok 16 - Spec: is not valid spec
  [Pakku] ok 17 - Spec:: is not valid spec
  [Pakku] ok 18 - Spec::Spec:ver is not valid spec
  [Pakku] ok 19 - Spec::Spec:ver< is not valid spec
  [Pakku] ok 20 - Spec::Spec:ver<0.1>:auth<github:jojo>:api42> is not valid spec
  [Pakku] ok 21 - Spec from META6 file
  [Pakku] ok 22 - foo:ver<0.0.3>:auth<bar>:api<3> matches foo
  [Pakku] ok 23 - foo:ver<0.0.3>:auth<bar>:api<3> matches foo:ver<0.0.2+>
  [Pakku] ok 24 - foo:ver<0.0.3>:auth<bar>:api<3> matches any(bar:ver<0.0.1> | foo:ver<0.0.3>)
  [Pakku] ok 25 - foo:ver<0.0.3>:auth<bar>:api<3> does not match foo:ver<0.0.4+>
  [Pakku] ok 26 - foo:ver<0.0.3>:auth<bar>:api<3> does not match foo:api<5>
  [Pakku] ok 27 - Foo round-trips
  [Pakku] ok 28 - Foo vs Foo 1.5 zef:a api 4
  [Pakku] ok 29 - Foo vs Foo 0.1 cpan:b api 0
  [Pakku] ok 30 - Foo:ver<1.5> round-trips
  [Pakku] ok 31 - Foo:ver<1.5> vs Foo 1.5 zef:a api 4
  [Pakku] ok 32 - Foo:ver<1.5> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 33 - Foo:ver<1> round-trips
  [Pakku] ok 34 - Foo:ver<1> vs Foo 1.5 zef:a api 4
  [Pakku] ok 35 - Foo:ver<1> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 36 - Foo:ver<0.1+> round-trips
  [Pakku] ok 37 - Foo:ver<0.1+> vs Foo 1.5 zef:a api 4
  [Pakku] ok 38 - Foo:ver<0.1+> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 39 - Foo:ver<1.*> round-trips
  [Pakku] ok 40 - Foo:ver<1.*> vs Foo 1.5 zef:a api 4
  [Pakku] ok 41 - Foo:ver<1.*> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 42 - Foo:ver(* > 0.2) round-trips
  [Pakku] ok 43 - Foo:ver(* > 0.2) vs Foo 1.5 zef:a api 4
  [Pakku] ok 44 - Foo:ver(* > 0.2) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 45 - Foo:ver(* > 0.2):api(* > 3) round-trips
  [Pakku] ok 46 - Foo:ver(* > 0.2):api(* > 3) vs Foo 1.5 zef:a api 4
  [Pakku] ok 47 - Foo:ver(* > 0.2):api(* > 3) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 48 - Foo:ver(v1..v2) round-trips
  [Pakku] ok 49 - Foo:ver(v1..v2) vs Foo 1.5 zef:a api 4
  [Pakku] ok 50 - Foo:ver(v1..v2) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 51 - Foo:ver(1..*) round-trips
  [Pakku] ok 52 - Foo:ver(1..*) vs Foo 1.5 zef:a api 4
  [Pakku] ok 53 - Foo:ver(1..*) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 54 - Foo:ver(v0.1^..^v1.5) round-trips
  [Pakku] ok 55 - Foo:ver(v0.1^..^v1.5) vs Foo 1.5 zef:a api 4
  [Pakku] ok 56 - Foo:ver(v0.1^..^v1.5) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 57 - Foo:ver(v0.1 | v1.5) round-trips
  [Pakku] ok 58 - Foo:ver(v0.1 | v1.5) vs Foo 1.5 zef:a api 4
  [Pakku] ok 59 - Foo:ver(v0.1 | v1.5) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 60 - Foo:ver(Any) round-trips
  [Pakku] ok 61 - Foo:ver(Any) vs Foo 1.5 zef:a api 4
  [Pakku] ok 62 - Foo:ver(Any) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 63 - Foo:ver(any(v1.5, v9)) round-trips
  [Pakku] ok 64 - Foo:ver(any(v1.5, v9)) vs Foo 1.5 zef:a api 4
  [Pakku] ok 65 - Foo:ver(any(v1.5, v9)) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 66 - Foo:auth<zef:a> round-trips
  [Pakku] ok 67 - Foo:auth<zef:a> vs Foo 1.5 zef:a api 4
  [Pakku] ok 68 - Foo:auth<zef:a> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 69 - Foo:auth<zef:*> round-trips
  [Pakku] ok 70 - Foo:auth<zef:*> vs Foo 1.5 zef:a api 4
  [Pakku] ok 71 - Foo:auth<zef:*> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 72 - Foo:auth(/^zef/) round-trips
  [Pakku] ok 73 - Foo:auth(/^zef/) vs Foo 1.5 zef:a api 4
  [Pakku] ok 74 - Foo:auth(/^zef/) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 75 - Foo:auth(/^ "cpan:" /) round-trips
  [Pakku] ok 76 - Foo:auth(/^ "cpan:" /) vs Foo 1.5 zef:a api 4
  [Pakku] ok 77 - Foo:auth(/^ "cpan:" /) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 78 - Foo:api<4> round-trips
  [Pakku] ok 79 - Foo:api<4> vs Foo 1.5 zef:a api 4
  [Pakku] ok 80 - Foo:api<4> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 81 - Foo:api<4.0> round-trips
  [Pakku] ok 82 - Foo:api<4.0> vs Foo 1.5 zef:a api 4
  [Pakku] ok 83 - Foo:api<4.0> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 84 - Foo:api(* >= 1) round-trips
  [Pakku] ok 85 - Foo:api(* >= 1) vs Foo 1.5 zef:a api 4
  [Pakku] ok 86 - Foo:api(* >= 1) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 87 - a leading v is a version part, as it is for Rakudo
  [Pakku] ok 88 - so v0.0.5 is not 0.0.5 (use agrees)
  [Pakku] # Subtest: Foo:ver({ .substr(0,5) eq "cpan:" }) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 89 - Foo:ver({ .substr(0,5) eq "cpan:" }) is refused
  [Pakku] # Subtest: Foo:ver(say "pwned"; v1) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 90 - Foo:ver(say "pwned"; v1) is refused
  [Pakku] # Subtest: Foo:auth($*HOME) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 91 - Foo:auth($*HOME) is refused
  [Pakku] # Subtest: Foo:ver(Version.new("1")) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 92 - Foo:ver(Version.new("1")) is refused
  [Pakku] # Subtest: Foo:ver(* > ) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 93 - Foo:ver(* > ) is refused
  [Pakku] # Subtest: Foo:ver(* < 2 & * > 1) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 94 - Foo:ver(* < 2 & * > 1) is refused
  [Pakku] # Subtest: Foo:ver((* >= 1.2) & (* < 2)) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 95 - Foo:ver((* >= 1.2) & (* < 2)) is refused
  [Pakku] # Subtest: Foo:ver(v1.2 | (* > v2)) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 96 - Foo:ver(v1.2 | (* > v2)) is refused
  [Pakku] # Subtest: Foo:ver(* > 1 && * < 2) is refused
  [Pakku]     1..2
  [Pakku] Potential difficulties:
  [Pakku]     WhateverCode tested first by && does not curry the && expression,
  [Pakku]     and is always true and defined.
  [Pakku]     Try a block using $_ instead if results are not as expected.
  [Pakku]     at EVAL_26:1
  [Pakku]     ------> <BOL><HERE>* > 1 && * < 2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 97 - Foo:ver(* > 1 && * < 2) is refused
  [Pakku] # Subtest: Foo:ver(* > 1 or * < 2) is refused
  [Pakku]     1..2
  [Pakku] Potential difficulties:
  [Pakku]     WhateverCode tested first by or does not curry the or expression,
  [Pakku]     and is always true and defined.
  [Pakku]     Try a block using $_ instead if results are not as expected.
  [Pakku]     at EVAL_27:1
  [Pakku]     ------> <BOL><HERE>* > 1 or * < 2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 98 - Foo:ver(* > 1 or * < 2) is refused
  [Pakku] # Subtest: Foo:auth(qx{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 99 - Foo:auth(qx{true}) is refused
  [Pakku] # Subtest: Foo:auth(qqx{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 100 - Foo:auth(qqx{true}) is refused
  [Pakku] # Subtest: Foo:auth(Q:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 101 - Foo:auth(Q:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(q:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 102 - Foo:auth(q:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(q:w:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 103 - Foo:auth(q:w:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(/ (a+)+ b /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 104 - Foo:auth(/ (a+)+ b /) is refused
  [Pakku] # Subtest: Foo:auth(/ [ a | aa ]* b /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 105 - Foo:auth(/ [ a | aa ]* b /) is refused
  [Pakku] # Subtest: Foo:auth(/ $<x>=[ a+ ]+ /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 106 - Foo:auth(/ $<x>=[ a+ ]+ /) is refused
  [Pakku] # Subtest: Foo:auth(/ { say 1 } /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 107 - Foo:auth(/ { say 1 } /) is refused
  [Pakku] # Subtest: Foo:auth(/ <{ "x" }> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 108 - Foo:auth(/ <{ "x" }> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <?{ 1 }> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 109 - Foo:auth(/ <?{ 1 }> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <&say> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 110 - Foo:auth(/ <&say> /) is refused
  [Pakku] # Subtest: Foo:auth(/ $*CWD /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 111 - Foo:auth(/ $*CWD /) is refused
  [Pakku] # Subtest: Foo:auth(/ <~~> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 112 - Foo:auth(/ <~~> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <EVAL> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 113 - Foo:auth(/ <EVAL> /) is refused
  [Pakku] ok 114 - a plain regex selector matches
  [Pakku] ok 115 - and does not match what it should not
  [Pakku] ok 116 - built-in named rules are fine
  [Pakku] ok 117 - an unquantified group is fine
  [Pakku] ok 118 - all( ) joins star code
  [Pakku] ok 119 - and means both
  [Pakku] ok 120 - a junction of a regex and a string: the regex side
  [Pakku] ok 121 - and the string side
  [Pakku] ok 122 - and neither
  [Pakku] ok 123 - none( ) of a literal
  [Pakku] ok 124 - excludes that literal
  [Pakku] ok 125 - a list inside any is a group
  [Pakku] ok 126 - a nested list is a group
  [Pakku] ok 127 - a group accepts what every member accepts
  [Pakku] ok 128 - and nothing less
  [Pakku] ok 129 - an explicit version key wins over the adverb in name, like ver does
  [Pakku] ok 130 - a selector that dies on a value does not match it
  [Pakku] ok 131 - hash form accepts a version key
  [Pakku] ok 132 - hash form with ver auth api
  [Pakku] ok 133 - a name carrying adverbs is parsed (S22 hints example)
  [Pakku] ok 134 - and the bare name is kept
  [Pakku] ok 135 - hints are kept on the spec
  [Pakku] ok 136 - explicit keys win over adverbs in the name
  [Pakku] # Subtest: an unknown from<> dies instead of returning False
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 137 - an unknown from<> dies instead of returning False
  [Pakku] ok 138 - from<perl6> is Raku
  [Pakku] ok 139 - from<Perl5> is case-insensitive
  [Pakku] ok 140 - any gives a Pakku::Spec::Any
  [Pakku] ok 141 - alternatives are recursive
  [Pakku] ok 142 - alternatives have an id
  [Pakku] ok 143 - different alternatives have different ids
  [Pakku] ok 144 - Fixture::Foo finds the installed Fixture::Foo 0.2
  [Pakku] ok 145 - Fixture::Foo:ver<0.1+> finds the installed Fixture::Foo 0.2
  [Pakku] ok 146 - Fixture::Foo:ver(* > 0.1) finds the installed Fixture::Foo 0.2
  [Pakku] ok 147 - Fixture::Foo:ver(v0.1..*) finds the installed Fixture::Foo 0.2
  [Pakku] ok 148 - Fixture::Foo:auth(/^zef/) finds the installed Fixture::Foo 0.2
  [Pakku] ok 149 - Fixture::Foo:auth<zef:*> finds the installed Fixture::Foo 0.2
  [Pakku] ok 150 - Fixture::Foo:api(* >= 0) finds the installed Fixture::Foo 0.2
  [Pakku] ok 151 - Fixture::Foo:ver<0.3> does not match the installed Fixture::Foo 0.2
  [Pakku] ok 152 - Fixture::Foo:ver(* > 5) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 153 - Fixture::Foo:ver(v0.1^..^v0.2) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 154 - Fixture::Foo:auth(/^cpan/) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 155 - Fixture::Foo:api(* > 0) does not match the installed Fixture::Foo 0.2
  [Pakku] 1..155
  [Pakku] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/update.rakutest
  [Pakku] ok 1 - Fixture::Foo 0.1 and Fixture::Qux, which needs a Fixture::Foo
  [Pakku] ok 2 - update Fixture::Foo
  [Pakku] ok 3 - only Fixture::Foo was looked up, not Fixture::Qux
  [Pakku] ok 4 - and Fixture::Foo was updated to 0.2
  [Pakku] ok 5 - what was cleaned is a Fixture::Foo, nothing else
  [Pakku] ok 6 - update of a dist that is not added
  [Pakku] ok 7 - looks up nothing
  [Pakku] ok 8 - looks up everything that is added
  [Pakku] 1..8
  ===> Testing [OK] for Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  ===> Installing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  ===> Install [OK] for Pakku:ver<chou.5>:auth<zef:hythm>:api<0>

  1 bin/ script [pakku] installed to:
  /tmp/zSmUf2a6V1/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 3min 8.775s
               CPU time consumed: 4min 12.385s
                     Memory peak: 1.8G (swap: 6.7M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  The following candidates are already installed: Pakku::Meta
  ===> Searching for: Pakku::Meta
  Running as unit: run-p820762-i872609.service; invocation ID: f1acfb98be4e47808168c1745d1e4670
  Press ^] three times within 1s to disconnect TTY.
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797124132.820803.1642.5825819291051/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797124132.820803.1642.5825819291051/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Meta to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Testing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-ecosystem.rakutest
  [Pakku] ok 1 - add Fixture::Bar from an ecosystem index
  [Pakku] ok 2 - Fixture::Bar is installed from the tarball
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - the index was stored under home/.index
  [Pakku] ok 5 - fetched dists were cached
  [Pakku] ok 6 - add a local tarball
  [Pakku] ok 7 - the dist from the tarball is installed
  [Pakku] ok 8 - add a tarball by URL
  [Pakku] ok 9 - the dist from the URL is installed
  [Pakku] ok 10 - add a git repository
  [Pakku] ok 11 - the dist from the repository is installed
  [Pakku] 1..11
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-precomp.rakutest
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-822302/custom
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - installed in the path itself
  [Pakku]     ok 3 - every unit was precompiled
  [Pakku]     ok 4 - every unit loads
  [Pakku]     ok 5 - and loading recompiled nothing
  [Pakku]     ok 6 - add Fixture::Baz into the same repo: its id changes
  [Pakku]     ok 7 - Fixture::Baz takes the Fixture::Foo that is there: a second one would be the one Fixture::Bar loads
  [Pakku]     ok 8 - every unit loads after the second add
  [Pakku]     ok 9 - and loading recompiled nothing, neither the new dist nor the ones before it
  [Pakku]     1..9
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-822302/custom
  [Pakku] # Subtest: add to home
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - the stage moved in, not installed and precompiled again
  [Pakku]     not ok 3 - every unit was precompiled
  [Pakku]     # Failed test 'every unit was precompiled'
  [Pakku]     # at t/add-precomp.rakutest line 61
  [Pakku]     # precomp: 
  [Pakku] Failed to get the directory contents of '/tmp/pakku-add-precomp-test-822302/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub load at t/add-precomp.rakutest line 41
  [Pakku]   in block  at t/add-precomp.rakutest line 63
  [Pakku]   in block <unit> at t/add-precomp.rakutest line 49
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-serial.rakutest
  [Pakku] ok 1 - serial add of Fixture::Bar into a custom repo
  [Pakku] ok 2 - Fixture::Bar is installed
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - bin wrapper for bar was deployed
  [Pakku] 1..4
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add.rakutest
  [Pakku] ok 1 - Create Pakku with the fixture recman
  [Pakku] ok 2 - refresh with no recman names dispatches
  [Pakku] ok 3 - refresh with a recman name dispatches
  [Pakku] ok 4 - add Fixture::Bar to a temporary repo
  [Pakku] ok 5 - Fixture::Bar is installed
  [Pakku] ok 6 - Fixture::Foo:ver<0.2+> dependency is installed
  [Pakku] ok 7 - Bar wants Foo:ver<0.2+>, Qux a bare Foo: one Foo is installed (B17)
  [Pakku] ok 8 - one alternative of the any-group is installed
  [Pakku] ok 9 - bin wrapper for bar was deployed
  [Pakku] ok 10 - installed Fixture::Bar has the expected version
  [Pakku] ok 11 - add Fixture::Solo 1.2 from a path
  [Pakku] ok 12 - add Fixture::Solo 1.2.1 from a path
  [Pakku] ok 13 - both releases of Fixture::Solo are installed
  [Pakku] ok 14 - exact remove of the older release
  [Pakku] ok 15 - the newer release, whose version starts the same, is still there
  [Pakku] ok 16 - add a dist that has a builder
  [Pakku] ok 17 - the builder ran and read the META it was given
  [Pakku] ok 18 - the dist with a builder is installed
  [Pakku] ok 19 - add a dist that has a Build.rakumod
  [Pakku] ok 20 - Build.rakumod ran, and was given its directory
  [Pakku] 1..20
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/archive.rakutest
  [Pakku] ok 1 - extract Foo-0.2.tar.gz
  [Pakku] ok 2 - META6.json lands at the destination root (Foo-0.2 layout)
  [Pakku] ok 3 - extract Baz-1.0.tar.gz
  [Pakku] ok 4 - META6.json lands at the destination root (Baz-1.0 layout)
  [Pakku] ok 5 - extract Qux-2.0.tar.gz
  [Pakku] ok 6 - META6.json lands at the destination root (Qux-2.0 layout)
  [Pakku] ok 7 - nested files are extracted
  [Pakku] ok 8 - files next to META6.json are extracted
  [Pakku] ok 9 - a plain (uncompressed) tar extracts
  [Pakku] ok 10 - all 20 modules of the plain tar are there
  [Pakku] ok 11 - file contents are complete
  [Pakku] # Subtest: dotdot.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 12 - dotdot.tar is rejected
  [Pakku] # Subtest: absolute.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 13 - absolute.tar is rejected
  [Pakku] # Subtest: symlink.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 14 - symlink.tar is rejected
  [Pakku] # Subtest: hardlink.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 15 - hardlink.tar is rejected
  [Pakku] # Subtest: nometa.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 16 - nometa.tar is rejected
  [Pakku] # Subtest: twometa.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 17 - twometa.tar is rejected
  [Pakku] # Subtest: shortread.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 18 - shortread.tar is rejected
  [Pakku] # Subtest: hugesize.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 19 - hugesize.tar is rejected
  [Pakku] # Subtest: truncated.tar is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 20 - truncated.tar is rejected
  [Pakku] # Subtest: truncated.tar.gz is rejected
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 21 - truncated.tar.gz is rejected
  [Pakku] ok 22 - the .. entry wrote nothing above the destination
  [Pakku] ok 23 - the absolute entry wrote nothing
  [Pakku] ok 24 - the symlink entry was not created
  [Pakku] ok 25 - an archive with a setuid file extracts
  [Pakku] ok 26 - but the setuid bit is not restored
  [Pakku] ok 27 - while the executable bit is kept
  [Pakku] # Subtest: a missing archive throws X::Pakku::Archive
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Archive)
  [Pakku] ok 28 - a missing archive throws X::Pakku::Archive
  [Pakku] 1..28
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cache.rakutest
  [Pakku] ok 1 - Create Pakku::Cache
  [Pakku] ok 2 - Pakku::Cache type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cmd.rakutest
  [Pakku] ok 1 - add Spec
  [Pakku] ok 2 - add ./dist
  [Pakku] ok 3 - add /path/to/dist
  [Pakku] ok 4 - add /path/to/dist
  [Pakku] ok 5 - add nodeps
  [Pakku] ok 6 - add nodeps Spec
  [Pakku] ok 7 - add deps Spec
  [Pakku] ok 8 - add deps only Spec
  [Pakku] ok 9 - add deps runtime Spec
  [Pakku] ok 10 - add deps notest Spec
  [Pakku] ok 11 - add nodeps test Spec
  [Pakku] ok 12 - add deps test Spec
  [Pakku] ok 13 - add deps build Spec
  [Pakku] ok 14 - add build Spec
  [Pakku] ok 15 - add serial Spec
  [Pakku] ok 16 - add contained Spec
  [Pakku] ok 17 - add test Spec
  [Pakku] ok 18 - add Spec
  [Pakku] ok 19 - add nobuild Spec
  [Pakku] ok 20 - add build Spec
  [Pakku] ok 21 - add test Spec
  [Pakku] ok 22 - add notest Spec
  [Pakku] ok 23 - add Spec1 Spec2
  [Pakku] ok 24 - add Spec
  [Pakku] ok 25 - add exclude Dep1 Spec
  [Pakku] ok 26 - add exclude Dep1 exclude Dep2 Spec
  [Pakku] ok 27 - add depsforce Spec
  [Pakku] ok 28 - add nodeps xtest Spec
  [Pakku] ok 29 - recman add Spec
  [Pakku] ok 30 - recman pretty add Spec
  [Pakku] ok 31 - recman rea add Spec
  [Pakku] ok 32 - rec rea add Spec
  [Pakku] ok 33 - norecman rea add Spec
  [Pakku] ok 34 - norec rea add Spec
  [Pakku] ok 35 - nrec rea add Spec
  [Pakku] ok 36 - v 4 force add Spec
  [Pakku] ok 37 - v 4 add nodeps Spec
  [Pakku] ok 38 - cores 42 add Spec
  [Pakku] ok 39 - pretty v 4 noforce add Spec
  [Pakku] ok 40 - bar spinner add Spec
  [Pakku] ok 41 - nobar nospinner add Spec
  [Pakku] ok 42 - update
  [Pakku] ok 43 - update Dist
  [Pakku] ok 44 - upgrade Dist
  [Pakku] ok 45 - up Dist
  [Pakku] ok 46 - up clean Dist
  [Pakku] ok 47 - up noclean Dist
  [Pakku] ok 48 - up nc Dist
  [Pakku] ok 49 - up c
  [Pakku] ok 50 - remove Spec1 Spec2
  [Pakku] ok 51 - l
  [Pakku] ok 52 - list
  [Pakku] ok 53 - list details Spec
  [Pakku] ok 54 - list Spec
  [Pakku] ok 55 - search Spec
  [Pakku] ok 56 - search details Spec
  [Pakku] ok 57 - search relaxed Spec
  [Pakku] ok 58 - search norelaxed Spec
  [Pakku] ok 59 - download Spec
  [Pakku] ok 60 - down Spec
  [Pakku] ok 61 - nuke home
  [Pakku] ok 62 - nuke site
  [Pakku] ok 63 - nuke vendor
  [Pakku] ok 64 - nuke cache
  [Pakku] ok 65 - nuke pakku
  [Pakku] ok 66 - st
  [Pakku] ok 67 - state clean
  [Pakku] ok 68 - state noupdates
  [Pakku] ok 69 - state up
  [Pakku] ok 70 - state nu
  [Pakku] ok 71 - state updates
  [Pakku] ok 72 - state Spec
  [Pakku] ok 73 - add
  [Pakku] ok 74 - cache add Spec
  [Pakku] ok 75 - nocache add Spec
  [Pakku] ok 76 - cache /tmp/pakku-cache add Spec
  [Pakku] ok 77 - config
  [Pakku] ok 78 - config new
  [Pakku] ok 79 - config reset
  [Pakku] ok 80 - config add
  [Pakku] ok 81 - config pakku force
  [Pakku] ok 82 - config add view reset: no parse
  [Pakku] ok 83 - config add reset
  [Pakku] ok 84 - config add enable test
  [Pakku] ok 85 - config add disable test
  [Pakku] ok 86 - config add set to home
  [Pakku] ok 87 - config add unset to
  [Pakku] ok 88 - config search set count 7
  [Pakku] ok 89 - config search unset count
  [Pakku] ok 90 - config pakku enable dont
  [Pakku] ok 91 - config pakku enable pretty please
  [Pakku] ok 92 - config pakku set verbose debug
  [Pakku] ok 93 - config pakku unset dont verbose async 
  [Pakku] ok 94 - config recman default disable
  [Pakku] ok 95 - config recman pakku enable
  [Pakku] ok 96 - config recman default unset
  [Pakku] ok 97 - config recman reset
  [Pakku] ok 98 - config recman rea set priority 1 url http://my-recman.com
  [Pakku] ok 99 - config log debug unset
  [Pakku] ok 100 - config log info set prefix INFO: color green
  [Pakku] ok 101 - config log reset
  [Pakku] ok 102 - pretty config /tmp/config.json config pakku enable dont
  [Pakku] ok 103 - help
  [Pakku] ok 104 - help add
  [Pakku] ok 105 - a
  [Pakku] ok 106 - no cmd: no parse
  [Pakku] ok 107 - help no cmd: no parse
  [Pakku] ok 108 - help state
  [Pakku] ok 109 - help refresh
  [Pakku] ok 110 - refresh
  [Pakku] ok 111 - rfr
  [Pakku] ok 112 - refresh rea
  [Pakku] ok 113 - refresh fez rea
  [Pakku] ok 114 - refresh add Spec
  [Pakku] ok 115 - norefresh add Spec
  [Pakku] ok 116 - nrfr search Spec
  [Pakku] ok 117 - nuke index
  [Pakku] ok 118 - add p Spec
  [Pakku] ok 119 - t Spec
  [Pakku] ok 120 - b ./dist
  [Pakku] ok 121 - config recman fez set mirrors https://a/,https://b/
  [Pakku] ok 122 - config log info set comment-right-delimit X
  [Pakku] ok 123 - test timeout 600 Spec
  [Pakku] ok 124 - build timeout 0 ./dist
  [Pakku] ok 125 - add https://x.org/Foo-1.0.tar.gz
  [Pakku] ok 126 - add notest git@github.com:x/y.git
  [Pakku] ok 127 - add https://github.com/x/y.git \#v1.2
  [Pakku] ok 128 - add ./Foo-1.0.tar.gz
  [Pakku] ok 129 - info Foo
  [Pakku] ok 130 - search Pakku:ver<chou>
  [Pakku] ok 131 - add Foo:ver(* > 0.2):auth(/^zef/)
  [Pakku] ok 132 - add Foo:ver(any(1,2)):auth<zef:x> Bar:api<1>
  [Pakku] ok 133 - info Foo:auth<a<b>c>
  [Pakku] ok 134 - i Foo Bar
  [Pakku] ok 135 - help info
  [Pakku] ok 136 - info
  [Pakku] ok 137 - notest Spec: no parse
  [Pakku] ok 138 - nt Spec: no parse
  [Pakku] ok 139 - nobuild Spec: no parse
  [Pakku] ok 140 - nr add Spec: no parse
  [Pakku] ok 141 - addd Spec: no parse
  [Pakku] ok 142 - config add set to: no parse
  [Pakku] ok 143 - config add enable: no parse
  [Pakku] ok 144 - add
  [Pakku] 1..144
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/config.rakutest
  [Pakku] ok 1 - create new config
  [Pakku] ok 2 - enable option
  [Pakku] ok 3 - confirm enable option in config file
  [Pakku] ok 4 - disable option
  [Pakku] ok 5 - confirm disable option in config file
  [Pakku] ok 6 - disable Bool & Str option
  [Pakku] ok 7 - confirm disable Bool & Str option in config file
  [Pakku] ok 8 - set Bool & Str option
  [Pakku] ok 9 - confirm set Bool & Str option in config file
  [Pakku] ok 10 - set option
  [Pakku] ok 11 - confirm set option in config file
  [Pakku] ok 12 - unset option
  [Pakku] ok 13 - confirm unset option in config file
  [Pakku] ok 14 - set Int option
  [Pakku] ok 15 - confirm Int option stored as Int in config file
  [Pakku] ok 16 - set test timeout
  [Pakku] ok 17 - confirm test timeout stored as Int
  [Pakku] # Subtest: a non Int count is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 18 - a non Int count is refused
  [Pakku] # Subtest: an unknown option is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 19 - an unknown option is refused
  [Pakku] ok 20 - set Array option
  [Pakku] ok 21 - confirm set Array option in config file
  [Pakku] # Subtest: a new recman needs mirrors or a local directory
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 22 - a new recman needs mirrors or a local directory
  [Pakku] ok 23 - confirm the invalid recman was not written
  [Pakku] ok 24 - set new ecosystem recman
  [Pakku] ok 25 - type inferred from mirrors
  [Pakku] ok 26 - priority stored as Int
  [Pakku] ok 27 - mirrors stored as list
  [Pakku] ok 28 - new recman active
  [Pakku] ok 29 - set recman refresh hours
  [Pakku] ok 30 - refresh stored as Int
  [Pakku] ok 31 - set recman refresh false
  [Pakku] ok 32 - refresh stored as Bool
  [Pakku] # Subtest: refresh must be hours, true or false
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 33 - refresh must be hours, true or false
  [Pakku] # Subtest: unknown recman type refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 34 - unknown recman type refused
  [Pakku] # Subtest: unknown recman source refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 35 - unknown recman source refused
  [Pakku] ok 36 - set recman source and index
  [Pakku] ok 37 - recman disable
  [Pakku] ok 38 - confirm recman inactive in config file
  [Pakku] ok 39 - recman enable
  [Pakku] ok 40 - confirm recman active in config file
  [Pakku] ok 41 - set recman option
  [Pakku] ok 42 - confirm set recman option in config file
  [Pakku] ok 43 - unset recman option
  [Pakku] ok 44 - confirm unset recman option in config file
  [Pakku] ok 45 - set new local recman
  [Pakku] ok 46 - type inferred from location
  [Pakku] ok 47 - unset recman name
  [Pakku] ok 48 - confirm unset recman name in config file
  [Pakku] ok 49 - unset recman
  [Pakku] ok 50 - confirm unset recman in config file
  [Pakku] ok 51 - reset a module without options
  [Pakku] ok 52 - confirm empty module in config file
  [Pakku] ok 53 - set new log level
  [Pakku] ok 54 - set log level option
  [Pakku] ok 55 - confirm set log level option in config file
  [Pakku] ok 56 - unset log level option
  [Pakku] ok 57 - confirm unset log level option in config file
  [Pakku] ok 58 - unset log level
  [Pakku] ok 59 - confirm unset log level in config file
  [Pakku] ok 60 - unset a whole module
  [Pakku] ok 61 - set an option in a module that was unset
  [Pakku] ok 62 - confirm the module was recreated
  [Pakku] # Subtest: cores 0 is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Cnf)
  [Pakku] ok 63 - cores 0 is refused
  [Pakku] ok 64 - set cache false
  [Pakku] ok 65 - cache false is stored as a boolean, not a path
  [Pakku] ok 66 - set cache to a path
  [Pakku] ok 67 - a cache path stays a path
  [Pakku] ok 68 - disable refresh
  [Pakku] ok 69 - confirm refresh in config file
  [Pakku] ok 70 - set an option of a log level that does not exist yet
  [Pakku] ok 71 - reset config module
  [Pakku] ok 72 - reset config
  [Pakku] 1..72
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/core.rakutest
  [Pakku] ok 1 - Compose Pakku::Core
  [Pakku] ok 2 - Native dependency exists
  [Pakku] ok 3 - Native dependency missing
  [Pakku] ok 4 - Binary dependency exists
  [Pakku] ok 5 - Binary dependency missing
  [Pakku] ok 6 - Raku dependency exists
  [Pakku] ok 7 - Raku dependency missing
  [Pakku] ok 8 - Native dependency no satisfy
  [Pakku] ok 9 - Binary dependency no satisfy
  [Pakku] ok 10 - native and binary alternatives, all missing: not satisfied
  [Pakku] ok 11 - native and binary alternatives, one present: satisfied
  [Pakku] # Subtest: a dist that requires them is refused, and told why
  [Pakku]     1..3
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku]     ok 3 - .comment matches / 'install one of them yourself' /
  [Pakku] ok 12 - a dist that requires them is refused, and told why
  [Pakku] ok 13 - a dist that requires them is fine when one is here
  [Pakku] ok 14 - Pakku requires an archive library and something that fetches
  [Pakku] ok 15 - Pakku's requirement is met here: any(archive:ver<13>:from<native> | archive:from<native> | archiveint:from<native>)
  [Pakku] ok 16 - Pakku's requirement is met here: any(curl:ver<4>:from<native> | curl:from<native> | curl:from<bin> | wget:from<bin>)
  [Pakku] ok 17 - Pakku recommends git and a sha1 tool
  [Pakku] ok 18 - Can satisfy a dependency from the fixture recman
  [Pakku] ok 19 - first available alternative wins
  [Pakku] ok 20 - can not satisfy native dependency
  [Pakku] ok 21 - can not satisfy unknown dependency
  [Pakku] ok 22 - get-deps resolves Fixture::Bar -> Fixture::Foo
  [Pakku] ok 23 - get-deps resolves one alternative of the any-group
  [Pakku] ok 24 - a group inside any resolves every member
  [Pakku] ok 25 - a group with a member nobody has is passed over for the next alternative
  [Pakku] ok 26 - no module of Pakku loads CompUnit::Repository::Staging at compile time
  [Pakku] 1..26
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/fetch.rakutest
  [Pakku] ok 1 - a backend was probed: libcurl
  [Pakku] ok 2 - a plain path is copied
  [Pakku] ok 3 - copied file has the same size
  [Pakku] ok 4 - a file:// url is copied
  [Pakku] # Subtest: a missing file throws X::Pakku::Fetch
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Fetch)
  [Pakku] ok 5 - a missing file throws X::Pakku::Fetch
  [Pakku] ok 6 - curl binary backend downloads (fake curl)
  [Pakku] ok 7 - fake curl delivered the fixture
  [Pakku] # Subtest: a failing curl throws X::Pakku::Fetch
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Fetch)
  [Pakku] ok 8 - a failing curl throws X::Pakku::Fetch
  [Pakku] ok 9 - no .part file is left behind
  [Pakku] ok 10 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] ok 11 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] ok 12 - # SKIP set PAKKU_TEST_NETWORK=1 to exercise a real https download
  [Pakku] 1..12
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/log.rakutest
  [Pakku] ok 1 - Create Pakku::Log
  [Pakku] ok 2 - Pakku::Log type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/meta.rakutest
  [Pakku] ok 1 - Create Meta object
  [Pakku] ok 2 - Meta object is correct type
  [Pakku] ok 3 - Stringfy
  [Pakku] ok 4 - dist is correct
  [Pakku] ok 5 - name is correct
  [Pakku] ok 6 - ver accessor
  [Pakku] ok 7 - api accessor
  [Pakku] ok 8 - dist string (Int api)
  [Pakku] ok 9 - all phases, requires only
  [Pakku] ok 10 - test phase
  [Pakku] ok 11 - build phase, hash form of build-depends
  [Pakku] ok 12 - runtime phase
  [Pakku] ok 13 - recommends are available on request
  [Pakku] ok 14 - no deps
  [Pakku] # Subtest: an unknown deps value dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 15 - an unknown deps value dies
  [Pakku] ok 16 - by-vm, by-distro (inside name), by-kernel, by-raku, by-env-exists, by-env, Version-keyed by-distro.version, legacy by-backend
  [Pakku] ok 17 - by-env-exists yes and by-env value
  [Pakku] ok 18 - the whole depends section may be a by-* switch
  [Pakku] ok 19 - nested any alternatives
  [Pakku] # Subtest: an unknown by-* source dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 20 - an unknown by-* source dies
  [Pakku] # Subtest: no alternative and no default dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 21 - no alternative and no default dies
  [Pakku] # Subtest: a by-* key mixed with other keys dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 22 - a by-* key mixed with other keys dies
  [Pakku] ok 23 - latest: highest version, zef: auth breaks the tie
  [Pakku] ok 24 - latest: api breaks a version tie (Int api too)
  [Pakku] ok 25 - latest: a leading v does not confuse the order
  [Pakku] ok 26 - META.info is accepted like Spec.new does
  [Pakku] # Subtest: invalid JSON dies with X::Pakku::Meta
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Meta)
  [Pakku] ok 27 - invalid JSON dies with X::Pakku::Meta
  [Pakku] ok 28 - details gist: no stray spaces, alternatives on one line
  [Pakku] ok 29 - depends as one dependency object picked by the VM (S22)
  [Pakku] ok 30 - depends as one any object
  [Pakku] ok 31 - a phase given as one dependency object
  [Pakku] ok 32 - a level given as one dependency object
  [Pakku] ok 33 - a list inside depends is a group
  [Pakku] ok 34 - an empty dependency is no dependency, a broken one is skipped
  [Pakku] 1..34
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/network.rakutest
  [Pakku] 1..0 # Skipped: set PAKKU_TEST_NETWORK=1 to talk to fez and REA
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/recman.rakutest
  [Pakku] ok 1 - local: newest version wins regardless of directory order
  [Pakku] ok 2 - local: version range and auth constraint
  [Pakku] ok 3 - local: lookup by provided unit
  [Pakku] ok 4 - local: Int api in META matches api<1>
  [Pakku] ok 5 - local: source is the dist directory
  [Pakku] ok 6 - local: unknown dist is Nil
  [Pakku] ok 7 - local: unsatisfiable version is Nil
  [Pakku] ok 8 - local: relaxed search, newest first
  [Pakku] ok 9 - local: strict search by name
  [Pakku] ok 10 - local: latest folds to one row per name and auth
  [Pakku] ok 11 - local: count
  [Pakku] ok 12 - local: relaxed search matches several names
  [Pakku] ok 13 - local: nothing found is an empty list
  [Pakku] ok 14 - local: a META without a version does not kill the recman
  [Pakku] ok 15 - local: the other dists are still there
  [Pakku] ok 16 - local: the version-less one is not
  [Pakku] ok 17 - ecosystem: stale before the first refresh
  [Pakku] ok 18 - ecosystem: nothing is fetched or parsed until first use
  [Pakku] ok 19 - ecosystem: newest version
  [Pakku] ok 20 - ecosystem: the index was stored on first use
  [Pakku] ok 21 - ecosystem: fresh after the refresh
  [Pakku] ok 22 - ecosystem: source is mirror ~ path
  [Pakku] ok 23 - ecosystem: the meta remembers its recman
  [Pakku] ok 24 - ecosystem: version range and auth
  [Pakku] ok 25 - ecosystem: code selector
  [Pakku] ok 26 - ecosystem: lookup by provided unit
  [Pakku] ok 27 - ecosystem: Int api normalised to a string
  [Pakku] ok 28 - ecosystem: an auth-less entry does not match an auth constraint
  [Pakku] ok 29 - ecosystem: the duplicated index entry is collapsed
  [Pakku] ok 30 - ecosystem: latest search, one row per name and auth
  [Pakku] ok 31 - derived: refresh writes names, provides and by-name buckets
  [Pakku] ok 32 - derived: a missing derived index is made from the stored index, offline
  [Pakku] ok 33 - derived: and is back on disk
  [Pakku] ok 34 - derived: an outdated derived index is remade (lookup by provided unit)
  [Pakku] ok 35 - derived: with the current format
  [Pakku] ok 36 - derived: search reads names and provides
  [Pakku] # Subtest: ecosystem: norefresh with no local index dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 37 - ecosystem: norefresh with no local index dies
  [Pakku] ok 38 - ecosystem: refresh => True fetches
  [Pakku] ok 39 - ecosystem: and is always stale again
  [Pakku] ok 40 - ecosystem: forced refresh
  [Pakku] ok 41 - ecosystem: an index that is not a JSON array is refused
  [Pakku] ok 42 - ecosystem: and the previous index keeps working
  [Pakku] ok 43 - ecosystem: the second mirror is used when the first fails
  [Pakku] # Subtest: ecosystem: no index and no working mirror dies
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 44 - ecosystem: no index and no working mirror dies
  [Pakku] ok 45 - ecosystem: source-url mode uses the entry url as is
  [Pakku] ok 46 - release: before it, Fixture::Foo 0.2
  [Pakku] ok 47 - release: the index is refreshed in the middle of the run
  [Pakku] ok 48 - release: and the run sees it, not what it read before the refresh
  [Pakku] ok 49 - within: an index from before the release
  [Pakku] ok 50 - within: half an hour old is fresh, with refresh => 1 (hours)
  [Pakku] ok 51 - within: a run that does not ask does not see the release
  [Pakku] ok 52 - within: a run that asks for ten minutes finds half an hour stale
  [Pakku] ok 53 - within: and sees the release
  [Pakku] ok 54 - within: norefresh still means no network
  [Pakku] ok 55 - dispatcher: unknown-type, missing-directory and inactive entries are dropped, the rest sorted by priority
  [Pakku] ok 56 - dispatcher: the first recman answers
  [Pakku] ok 57 - dispatcher: the second recman was not touched
  [Pakku] ok 58 - dispatcher: Nil when nobody has it
  [Pakku] ok 59 - dispatcher: the fallback ecosystem loaded its index on the miss
  [Pakku] ok 60 - dispatcher: search aggregates every recman
  [Pakku] ok 61 - dispatcher: asked for a fresh index, the first recman answers
  [Pakku] ok 62 - dispatcher: and the fallback ecosystem is still not touched
  [Pakku] ok 63 - dispatcher: refresh by name
  [Pakku] ok 64 - dispatcher: refresh all ecosystems
  [Pakku] # Subtest: dispatcher: the norefresh override applies to every ecosystem
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Index)
  [Pakku] ok 65 - dispatcher: the norefresh override applies to every ecosystem
  [Pakku] 1..65
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/spec.rakutest
  [Pakku] ok 1 - Spec
  [Pakku] ok 2 - Spec::Spec
  [Pakku] ok 3 - Spec::Spec:ver<0.42>
  [Pakku] ok 4 - Spec::Spec:ver<0.42>:auth<github:jojo>
  [Pakku] ok 5 - Spec::Spec:ver<0.42>:auth<github:jojo>
  [Pakku] ok 6 - Spec::Spec:ver<0.1>:auth<github:jojo>:api<0.42>
  [Pakku] ok 7 - Spec::Spec
  [Pakku] ok 8 - spec:from<bin>
  [Pakku] ok 9 - spec:from<bin>
  [Pakku] ok 10 - spec:from<native>
  [Pakku] ok 11 - spec:from<native>
  [Pakku] ok 12 - spec:ver<0.42>:from<native>
  [Pakku] ok 13 - {:any($["spec1:ver<1>", "spec2"])}
  [Pakku] ok 14 - {:any($["spec:ver<1>:from<bin>", {:from("Bin"), :name("spec")}])}
  [Pakku] ok 15 - {:any($[{:from("Native"), :name("spec")}, {:from("bin"), :name("spec")}])}
  [Pakku] ok 16 - Spec: is not valid spec
  [Pakku] ok 17 - Spec:: is not valid spec
  [Pakku] ok 18 - Spec::Spec:ver is not valid spec
  [Pakku] ok 19 - Spec::Spec:ver< is not valid spec
  [Pakku] ok 20 - Spec::Spec:ver<0.1>:auth<github:jojo>:api42> is not valid spec
  [Pakku] ok 21 - Spec from META6 file
  [Pakku] ok 22 - foo:ver<0.0.3>:auth<bar>:api<3> matches foo
  [Pakku] ok 23 - foo:ver<0.0.3>:auth<bar>:api<3> matches foo:ver<0.0.2+>
  [Pakku] ok 24 - foo:ver<0.0.3>:auth<bar>:api<3> matches any(bar:ver<0.0.1> | foo:ver<0.0.3>)
  [Pakku] ok 25 - foo:ver<0.0.3>:auth<bar>:api<3> does not match foo:ver<0.0.4+>
  [Pakku] ok 26 - foo:ver<0.0.3>:auth<bar>:api<3> does not match foo:api<5>
  [Pakku] ok 27 - Foo round-trips
  [Pakku] ok 28 - Foo vs Foo 1.5 zef:a api 4
  [Pakku] ok 29 - Foo vs Foo 0.1 cpan:b api 0
  [Pakku] ok 30 - Foo:ver<1.5> round-trips
  [Pakku] ok 31 - Foo:ver<1.5> vs Foo 1.5 zef:a api 4
  [Pakku] ok 32 - Foo:ver<1.5> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 33 - Foo:ver<1> round-trips
  [Pakku] ok 34 - Foo:ver<1> vs Foo 1.5 zef:a api 4
  [Pakku] ok 35 - Foo:ver<1> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 36 - Foo:ver<0.1+> round-trips
  [Pakku] ok 37 - Foo:ver<0.1+> vs Foo 1.5 zef:a api 4
  [Pakku] ok 38 - Foo:ver<0.1+> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 39 - Foo:ver<1.*> round-trips
  [Pakku] ok 40 - Foo:ver<1.*> vs Foo 1.5 zef:a api 4
  [Pakku] ok 41 - Foo:ver<1.*> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 42 - Foo:ver(* > 0.2) round-trips
  [Pakku] ok 43 - Foo:ver(* > 0.2) vs Foo 1.5 zef:a api 4
  [Pakku] ok 44 - Foo:ver(* > 0.2) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 45 - Foo:ver(* > 0.2):api(* > 3) round-trips
  [Pakku] ok 46 - Foo:ver(* > 0.2):api(* > 3) vs Foo 1.5 zef:a api 4
  [Pakku] ok 47 - Foo:ver(* > 0.2):api(* > 3) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 48 - Foo:ver(v1..v2) round-trips
  [Pakku] ok 49 - Foo:ver(v1..v2) vs Foo 1.5 zef:a api 4
  [Pakku] ok 50 - Foo:ver(v1..v2) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 51 - Foo:ver(1..*) round-trips
  [Pakku] ok 52 - Foo:ver(1..*) vs Foo 1.5 zef:a api 4
  [Pakku] ok 53 - Foo:ver(1..*) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 54 - Foo:ver(v0.1^..^v1.5) round-trips
  [Pakku] ok 55 - Foo:ver(v0.1^..^v1.5) vs Foo 1.5 zef:a api 4
  [Pakku] ok 56 - Foo:ver(v0.1^..^v1.5) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 57 - Foo:ver(v0.1 | v1.5) round-trips
  [Pakku] ok 58 - Foo:ver(v0.1 | v1.5) vs Foo 1.5 zef:a api 4
  [Pakku] ok 59 - Foo:ver(v0.1 | v1.5) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 60 - Foo:ver(Any) round-trips
  [Pakku] ok 61 - Foo:ver(Any) vs Foo 1.5 zef:a api 4
  [Pakku] ok 62 - Foo:ver(Any) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 63 - Foo:ver(any(v1.5, v9)) round-trips
  [Pakku] ok 64 - Foo:ver(any(v1.5, v9)) vs Foo 1.5 zef:a api 4
  [Pakku] ok 65 - Foo:ver(any(v1.5, v9)) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 66 - Foo:auth<zef:a> round-trips
  [Pakku] ok 67 - Foo:auth<zef:a> vs Foo 1.5 zef:a api 4
  [Pakku] ok 68 - Foo:auth<zef:a> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 69 - Foo:auth<zef:*> round-trips
  [Pakku] ok 70 - Foo:auth<zef:*> vs Foo 1.5 zef:a api 4
  [Pakku] ok 71 - Foo:auth<zef:*> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 72 - Foo:auth(/^zef/) round-trips
  [Pakku] ok 73 - Foo:auth(/^zef/) vs Foo 1.5 zef:a api 4
  [Pakku] ok 74 - Foo:auth(/^zef/) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 75 - Foo:auth(/^ "cpan:" /) round-trips
  [Pakku] ok 76 - Foo:auth(/^ "cpan:" /) vs Foo 1.5 zef:a api 4
  [Pakku] ok 77 - Foo:auth(/^ "cpan:" /) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 78 - Foo:api<4> round-trips
  [Pakku] ok 79 - Foo:api<4> vs Foo 1.5 zef:a api 4
  [Pakku] ok 80 - Foo:api<4> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 81 - Foo:api<4.0> round-trips
  [Pakku] ok 82 - Foo:api<4.0> vs Foo 1.5 zef:a api 4
  [Pakku] ok 83 - Foo:api<4.0> vs Foo 0.1 cpan:b api 0
  [Pakku] ok 84 - Foo:api(* >= 1) round-trips
  [Pakku] ok 85 - Foo:api(* >= 1) vs Foo 1.5 zef:a api 4
  [Pakku] ok 86 - Foo:api(* >= 1) vs Foo 0.1 cpan:b api 0
  [Pakku] ok 87 - a leading v is a version part, as it is for Rakudo
  [Pakku] ok 88 - so v0.0.5 is not 0.0.5 (use agrees)
  [Pakku] # Subtest: Foo:ver({ .substr(0,5) eq "cpan:" }) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 89 - Foo:ver({ .substr(0,5) eq "cpan:" }) is refused
  [Pakku] # Subtest: Foo:ver(say "pwned"; v1) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 90 - Foo:ver(say "pwned"; v1) is refused
  [Pakku] # Subtest: Foo:auth($*HOME) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 91 - Foo:auth($*HOME) is refused
  [Pakku] # Subtest: Foo:ver(Version.new("1")) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 92 - Foo:ver(Version.new("1")) is refused
  [Pakku] # Subtest: Foo:ver(* > ) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 93 - Foo:ver(* > ) is refused
  [Pakku] # Subtest: Foo:ver(* < 2 & * > 1) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 94 - Foo:ver(* < 2 & * > 1) is refused
  [Pakku] # Subtest: Foo:ver((* >= 1.2) & (* < 2)) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 95 - Foo:ver((* >= 1.2) & (* < 2)) is refused
  [Pakku] # Subtest: Foo:ver(v1.2 | (* > v2)) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 96 - Foo:ver(v1.2 | (* > v2)) is refused
  [Pakku] # Subtest: Foo:ver(* > 1 && * < 2) is refused
  [Pakku]     1..2
  [Pakku] Potential difficulties:
  [Pakku]     WhateverCode tested first by && does not curry the && expression,
  [Pakku]     and is always true and defined.
  [Pakku]     Try a block using $_ instead if results are not as expected.
  [Pakku]     at EVAL_26:1
  [Pakku]     ------> <BOL><HERE>* > 1 && * < 2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 97 - Foo:ver(* > 1 && * < 2) is refused
  [Pakku] # Subtest: Foo:ver(* > 1 or * < 2) is refused
  [Pakku]     1..2
  [Pakku] Potential difficulties:
  [Pakku]     WhateverCode tested first by or does not curry the or expression,
  [Pakku]     and is always true and defined.
  [Pakku]     Try a block using $_ instead if results are not as expected.
  [Pakku]     at EVAL_27:1
  [Pakku]     ------> <BOL><HERE>* > 1 or * < 2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 98 - Foo:ver(* > 1 or * < 2) is refused
  [Pakku] # Subtest: Foo:auth(qx{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 99 - Foo:auth(qx{true}) is refused
  [Pakku] # Subtest: Foo:auth(qqx{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 100 - Foo:auth(qqx{true}) is refused
  [Pakku] # Subtest: Foo:auth(Q:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 101 - Foo:auth(Q:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(q:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 102 - Foo:auth(q:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(q:w:x{true}) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 103 - Foo:auth(q:w:x{true}) is refused
  [Pakku] # Subtest: Foo:auth(/ (a+)+ b /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 104 - Foo:auth(/ (a+)+ b /) is refused
  [Pakku] # Subtest: Foo:auth(/ [ a | aa ]* b /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 105 - Foo:auth(/ [ a | aa ]* b /) is refused
  [Pakku] # Subtest: Foo:auth(/ $<x>=[ a+ ]+ /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 106 - Foo:auth(/ $<x>=[ a+ ]+ /) is refused
  [Pakku] # Subtest: Foo:auth(/ { say 1 } /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 107 - Foo:auth(/ { say 1 } /) is refused
  [Pakku] # Subtest: Foo:auth(/ <{ "x" }> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 108 - Foo:auth(/ <{ "x" }> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <?{ 1 }> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 109 - Foo:auth(/ <?{ 1 }> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <&say> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 110 - Foo:auth(/ <&say> /) is refused
  [Pakku] # Subtest: Foo:auth(/ $*CWD /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 111 - Foo:auth(/ $*CWD /) is refused
  [Pakku] # Subtest: Foo:auth(/ <~~> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 112 - Foo:auth(/ <~~> /) is refused
  [Pakku] # Subtest: Foo:auth(/ <EVAL> /) is refused
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 113 - Foo:auth(/ <EVAL> /) is refused
  [Pakku] ok 114 - a plain regex selector matches
  [Pakku] ok 115 - and does not match what it should not
  [Pakku] ok 116 - built-in named rules are fine
  [Pakku] ok 117 - an unquantified group is fine
  [Pakku] ok 118 - all( ) joins star code
  [Pakku] ok 119 - and means both
  [Pakku] ok 120 - a junction of a regex and a string: the regex side
  [Pakku] ok 121 - and the string side
  [Pakku] ok 122 - and neither
  [Pakku] ok 123 - none( ) of a literal
  [Pakku] ok 124 - excludes that literal
  [Pakku] ok 125 - a list inside any is a group
  [Pakku] ok 126 - a nested list is a group
  [Pakku] ok 127 - a group accepts what every member accepts
  [Pakku] ok 128 - and nothing less
  [Pakku] ok 129 - an explicit version key wins over the adverb in name, like ver does
  [Pakku] ok 130 - a selector that dies on a value does not match it
  [Pakku] ok 131 - hash form accepts a version key
  [Pakku] ok 132 - hash form with ver auth api
  [Pakku] ok 133 - a name carrying adverbs is parsed (S22 hints example)
  [Pakku] ok 134 - and the bare name is kept
  [Pakku] ok 135 - hints are kept on the spec
  [Pakku] ok 136 - explicit keys win over adverbs in the name
  [Pakku] # Subtest: an unknown from<> dies instead of returning False
  [Pakku]     1..2
  [Pakku]     ok 1 - code dies
  [Pakku]     ok 2 - right exception type (X::Pakku::Spec)
  [Pakku] ok 137 - an unknown from<> dies instead of returning False
  [Pakku] ok 138 - from<perl6> is Raku
  [Pakku] ok 139 - from<Perl5> is case-insensitive
  [Pakku] ok 140 - any gives a Pakku::Spec::Any
  [Pakku] ok 141 - alternatives are recursive
  [Pakku] ok 142 - alternatives have an id
  [Pakku] ok 143 - different alternatives have different ids
  [Pakku] ok 144 - Fixture::Foo finds the installed Fixture::Foo 0.2
  [Pakku] ok 145 - Fixture::Foo:ver<0.1+> finds the installed Fixture::Foo 0.2
  [Pakku] ok 146 - Fixture::Foo:ver(* > 0.1) finds the installed Fixture::Foo 0.2
  [Pakku] ok 147 - Fixture::Foo:ver(v0.1..*) finds the installed Fixture::Foo 0.2
  [Pakku] ok 148 - Fixture::Foo:auth(/^zef/) finds the installed Fixture::Foo 0.2
  [Pakku] ok 149 - Fixture::Foo:auth<zef:*> finds the installed Fixture::Foo 0.2
  [Pakku] ok 150 - Fixture::Foo:api(* >= 0) finds the installed Fixture::Foo 0.2
  [Pakku] ok 151 - Fixture::Foo:ver<0.3> does not match the installed Fixture::Foo 0.2
  [Pakku] ok 152 - Fixture::Foo:ver(* > 5) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 153 - Fixture::Foo:ver(v0.1^..^v0.2) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 154 - Fixture::Foo:auth(/^cpan/) does not match the installed Fixture::Foo 0.2
  [Pakku] ok 155 - Fixture::Foo:api(* > 0) does not match the installed Fixture::Foo 0.2
  [Pakku] 1..155
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/update.rakutest
  [Pakku] ok 1 - Fixture::Foo 0.1 and Fixture::Qux, which needs a Fixture::Foo
  [Pakku] ok 2 - update Fixture::Foo
  [Pakku] ok 3 - only Fixture::Foo was looked up, not Fixture::Qux
  [Pakku] Failed to get the directory contents of '/tmp/pakku-update-test-825823/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub installed at t/update.rakutest line 37
  [Pakku]   in block <unit> at t/update.rakutest line 46
  ===> Testing [FAIL]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  ===> Install [OK] for Pakku:ver<chou.5>:auth<zef:hythm>:api<0>

  1 bin/ script [pakku] installed to:
  /home/coke/sandbox/blin/installed/Pakku::Meta_github:hythm7_0.0.4_0/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 5min 8.791s
               CPU time consumed: 4min 18.708s
                     Memory peak: 1.2G (swap: 373.1M)

  ```
  </details>
* [ ] [RakuPM](https://raku.land/zef:skyter10086/RakuPM) – Fail, Bisected: [a9267d8](https://github.com/rakudo/rakudo/commit/a9267d86e25eb26b20c150f8138a45aedf017bc4)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p660247-i701159.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: RakuPM
  ===> Found: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [RakuPM] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797119776.660256.6826.146360922357/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz https://360.zef.pm/R/AK/RAKUPM/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Fetching [OK]: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797119776.660256.6826.146360922357/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  [RakuPM] Command: tar -t -f ./5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  [RakuPM] Command: tar -xvf ./5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz -C ../5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Extraction [OK]: RakuPM to /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Testing: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-bump-docs.t
  [RakuPM] 1..14
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ==> 文档版本示例同步：README.en.md×1、README.md×1、docs/guide.md×1
  [RakuPM] ok 1 - ① 返回旧版本
  [RakuPM] ok 2 - ① 返回新版本（默认 patch）
  [RakuPM] ok 3 - ① META6.json 版本已递增
  [RakuPM] ok 4 - ① README.md 的版本示例已同步为新版
  [RakuPM] ok 5 - ① README.en.md 的版本示例已同步（双语必须一起走）
  [RakuPM] ok 6 - ① docs/ 子目录的 .md 也在扫描范围内
  [RakuPM] ok 7 - ② 历史引用 Alpha:ver<0.0.9> 原样保留（只替换恰好等于旧版本的实例）
  [RakuPM] ok 8 - ② 旧版本的示例已被替换掉（不是两份都留）
  [RakuPM] ok 9 - ① Changes 顶部加了新版本头
  [RakuPM] ok 10 - ① 返回值列出 3 个被同步的文件（两份 README + docs/guide.md）
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 11 - ③ --no-sync-docs：README 保持旧版本示例（不同步）
  [RakuPM] ok 12 - ③ --no-sync-docs 只关文档同步，版本照样递增
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-12）
  [RakuPM] ==> [dry] 文档版本示例：README.md×1（Gamma:ver<0.1.0> → Gamma:ver<0.1.1>）
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 13 - ④ --dry：README 一个字节都没改
  [RakuPM] ok 14 - ④ --dry：META6 版本保持原样
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-bump.t
  [RakuPM] 1..12
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 1 - patch：0.1.0 → 0.1.1
  [RakuPM] ok 2 - patch：Changes 加了  \# \# 0.1.1
  [RakuPM] ok 3 - patch：旧版本头  \# \# 0.1.0 保留
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.2.0
  [RakuPM] ==> Changes 顶部加 ## 0.2.0 - 2026-12-12
  [RakuPM] ok 4 - minor：0.1.0 → 0.2.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 1.0.0
  [RakuPM] ==> Changes 顶部加 ## 1.0.0 - 2026-12-12
  [RakuPM] ok 5 - major：0.1.0 → 1.0.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 2.5.0
  [RakuPM] ==> Changes 顶部加 ## 2.5.0 - 2026-12-12
  [RakuPM] ok 6 - to：→ 2.5.0
  [RakuPM] ok 7 - star：当前版本 * 无法推断，bump 报错
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-12）
  [RakuPM] ==> [dry] 文档版本示例：找不到 Bump::Sample:ver<0.1.0>，无需同步
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 8 - dry：META6 未被改动
  [RakuPM] ok 9 - dry：返回目标版本 0.1.1
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 10 - nochanges：缺失 Changes 时创建并加版本头
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 11 - headline：文件标题仍在最前面（没被新条目挤下去）
  [RakuPM] ok 12 - headline：新版本条目落在标题之后
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-check.t
  [RakuPM] 1..17
  [RakuPM] ==> 创建发行版骨架：/tmp/author-check-675330/Clean
  [RakuPM]   · lib/Clean/Mod.rakumod
  [RakuPM]   · Changes
  [RakuPM]   · META6.json
  [RakuPM]   · .gitignore
  [RakuPM]   · t/01-basic.rakutest
  [RakuPM]   ✓ 完成。下一步：cd /tmp/author-check-675330/Clean && raku-pm refresh && raku-pm install .
  [RakuPM] ==> 重建 META6.json 的 provides：/tmp/author-check-675330/Clean
  [RakuPM]     磁盘 lib/ 下扫到 1 个模块
  [RakuPM]   · 已与现有 provides 一致，未改动文件
  [RakuPM] ok 1 - 干净发行版 check 通过（ok=True）
  [RakuPM] ok 2 - 干净发行版无错误
  [RakuPM] ok 3 - version=* 时不通过
  [RakuPM] ok 4 - version=* 报错含「占位符」
  [RakuPM] ok 5 - auth 与 RAKUPM_AUTHOR_AUTH 不一致时不通过
  [RakuPM] ok 6 - auth 不一致报错含「不一致」
  [RakuPM] ok 7 - 同版本已发布（缝=True）时不通过
  [RakuPM] ok 8 - 已发布报错含「已发布」
  [RakuPM] ok 9 - 同版本未发布（缝=False）时通过
  [RakuPM] ok 10 - 联网未能确认（缝=Nil）时仍通过
  [RakuPM] ok 11 - 未能确认警告含「未能联网确认」
  [RakuPM] ok 12 - provides 声明磁盘上不存在的模块时不通过
  [RakuPM] ok 13 - 缺模块文件报错含「找不到文件」
  [RakuPM] ok 14 - bin 文件缺失时不通过
  [RakuPM] ok 15 - bin 缺失报错含「bin 声明的可执行文件」
  [RakuPM] ok 16 - license 缺失只是警告、仍通过
  [RakuPM] ok 17 - license 缺失警告含「license」
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-dist.t
  [RakuPM] 1..19
  [RakuPM] ok 1 - 场景1：tar 包已生成
  [RakuPM] ok 2 - 场景1：含 META6.json
  [RakuPM] ok 3 - 场景1：含 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：含 t/01-basic.rakutest
  [RakuPM] ok 5 - 场景1：返回 ok/name/version 正确
  [RakuPM] ok 6 - 场景1：正在生成的包自身被排除
  [RakuPM] ok 7 - 场景2：Build.pm 产物 generated.txt 进包
  [RakuPM] ok 8 - 场景3：--no-build 时构建产物不在包内
  [RakuPM] ok 9 - 场景4：version=* 预检不过，dist 拒打包
  [RakuPM] ==> [dry] 将打包 /tmp/rakupm-dist-test-1797119869/D-dry → /tmp/rakupm-dist-test-1797119869/Dist-Sample-0.1.0.tar.gz
  [RakuPM]   （未生成任何文件）
  [RakuPM] ok 10 - 场景5：--dry 未生成 tar 包且返回 ok
  [RakuPM] ok 11 - 场景6：常规文件照常进包
  [RakuPM] ok 12 - 场景6：.workbuddy/ 私有目录不进包
  [RakuPM] ok 13 - 场景6：.workflow/ 不进包
  [RakuPM] ok 14 - 场景6：根级 dot 文件不进包
  [RakuPM] ok 15 - 场景6：raku-pm.lock 锁文件不进包
  [RakuPM] ok 16 - 场景7：.distignore 列出的文件不进包
  [RakuPM] ok 17 - 场景7：第二条同样生效（行尾注释/空行不影响匹配）
  [RakuPM] ok 18 - 场景7：目录条目覆盖整棵子树
  [RakuPM] ok 19 - 场景7：常规文件照常进包，且 .distignore 自身不进包
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-publish.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 场景1：publish 返回 ok
  [RakuPM] ok 2 - 场景1：落点目录 <repo>/Dist-Sample-0.1.0/ 已创建
  [RakuPM] ok 3 - 场景1：落点含 META6.json 与 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：落点 META6 name 正确
  [RakuPM] ok 5 - 场景1：落点 META6 version 正确
  [RakuPM] ok 6 - 场景2：同版本已存在、无 --force → 拒绝
  [RakuPM] ok 7 - 场景3：--force 覆盖同版本目录，返回 ok
  [RakuPM] ok 8 - 场景3：覆盖后内容仍在
  [RakuPM] ==> [dry] 将把 sdist 解包到：/tmp/rakupm-publish-test-1797119873/repo4/Dist-Sample-0.1.0
  [RakuPM]   （未写入任何文件）
  [RakuPM] ok 9 - 场景4：--dry 返回 ok 且落点目录未创建
  [RakuPM] ok 10 - 场景5：--from 复用现成包，返回 ok
  [RakuPM] ok 11 - 场景5：复用包的落点含 META6.json
  [RakuPM] ok 12 - 场景6：version=* 预检不过，publish 拒发布
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-refresh.t
  [RakuPM] ok 1 - refresh 退出码 0
  [RakuPM] ok 2 - 「+ Demo::Extra」独占一行
  [RakuPM] ok 3 - 「+ Demo::Gone」独占一行（.pm6 老包也被扫到）
  [RakuPM] ok 4 - 「- Demo::Missing1」独占一行
  [RakuPM] ok 5 - 「- Demo::Missing2」独占一行
  [RakuPM] ok 6 - provides 含新增模块 Demo::Extra
  [RakuPM] ok 7 - 新增模块路径正确（正斜杠）
  [RakuPM] ok 8 - provides 含新增的 .pm6 老包 Demo::Gone
  [RakuPM] ok 9 - 老包路径保留 .pm6 扩展名
  [RakuPM] ok 10 - 磁盘上不存在的 Demo::Missing1 被剔除
  [RakuPM] ok 11 - 磁盘上不存在的 Demo::Missing2 被剔除
  [RakuPM] ok 12 - 原有正确条目保持不变
  [RakuPM] ok 13 - name 原样保留
  [RakuPM] ok 14 - version 原样保留
  [RakuPM] ok 15 - auth 原样保留
  [RakuPM] ok 16 - description 原样保留
  [RakuPM] ok 17 - tags 原样保留
  [RakuPM] ok 18 - source-url 原样保留
  [RakuPM] ok 19 - depends 原样保留
  [RakuPM] ok 20 - refresh（无改动）退出码 0
  [RakuPM] ok 21 - 无改动时明确提示「未改动文件」
  [RakuPM] ok 22 - 无改动时文件内容逐字未变
  [RakuPM] ok 23 - refresh --dry 退出码 0
  [RakuPM] ok 24 - --dry 明确提示未写入
  [RakuPM] ok 25 - --dry 也照常逐行报出将要加入的模块
  [RakuPM] ok 26 - --dry 不写文件（内容逐字未变）
  [RakuPM] ok 27 - refresh（写入）退出码 0
  [RakuPM] ok 28 - Demo::New 已写入 provides
  [RakuPM] ok 29 - 没有 META6.json 时非 0 退出
  [RakuPM] ok 30 - 报错说清了原因
  [RakuPM] ok 31 - 顶层是数组的 META6.json → 非 0 退出
  [RakuPM] ok 32 - 报错指出顶层不是对象（而不是底层的 Odd number of elements 栈）
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-remote.t
  [RakuPM] ok 1 - 场景1：login --api-key 返回 ok
  [RakuPM] ok 2 - 场景1：凭据文件已写入 RAKUPM_TARGET 下
  [RakuPM] ok 3 - 场景1：api-key 已存储
  [RakuPM] ok 4 - 场景1：host 已存储（默认上传端点）
  [RakuPM] ok 5 - 场景1b：凭据文件权限为 0600
  [RakuPM] ok 6 - 场景2：resolve-api-key 读到文件里的 key
  [RakuPM] ok 7 - 场景3：RAKUPM_API_KEY 优先于文件
  [RakuPM] ==> [dry] 将上传到真实生态：https://42.zef.pm/upload
  [RakuPM]     方法：POST   multipart 字段 dist
  [RakuPM]     认证：Authorization: Zef abc1…（key 已隐去）
  [RakuPM]     文件：/tmp/Dist-Sample-0.1.0.tar.gz
  [RakuPM]     （--dry：未发送任何请求、未写入本地仓库）
  [RakuPM] ok 8 - 场景4：publish --remote --dry 返回 ok
  [RakuPM] ok 9 - 场景4：--remote 标记为真
  [RakuPM] ok 10 - 场景4：endpoint 为规范上传端点
  [RakuPM] ok 11 - 场景4：remote --dry 未部署任何本地目录
  [RakuPM] ok 12 - 场景5：publish --remote 缺凭据报错
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-upload.t
  [RakuPM] 1..3
  [RakuPM] # Subtest: upload-multipart 发出正确 wire 格式
  [RakuPM]     1..5
  [RakuPM]     ok 1 - upload-multipart 返回 ok（mock 回 200）
  [RakuPM]     ok 2 - 上传请求带 Authorization: Zef <key> 头
  [RakuPM]     ok 3 - multipart 字段名为 dist
  [RakuPM]     ok 4 - dist 字段文件名正确
  [RakuPM]     ok 5 - 请求体含文件内容
  [RakuPM] ok 1 - upload-multipart 发出正确 wire 格式
  [RakuPM] # Subtest: login --username/--password 联网换 key（JSON 体）
  [RakuPM]     1..5
  [RakuPM]     ok 1 - login --username/--password 返回 ok
  [RakuPM]     ok 2 - login 已存 api-key（真实登录，非 M2 延迟路径）
  [RakuPM]     ok 3 - 凭据文件存的是服务端返回的 key
  [RakuPM]     ok 4 - 登录请求发 JSON 体（Content-Type）
  [RakuPM]     ok 5 - 登录请求的 JSON 体含 username / password 字段
  [RakuPM] ok 2 - login --username/--password 联网换 key（JSON 体）
  [RakuPM] # Subtest: publish --remote 真实上传
  [RakuPM]     1..4
  [RakuPM]     ok 1 - publish --remote 返回 ok（真实上传成功）
  [RakuPM]     ok 2 - publish --remote 标记为真
  [RakuPM]     ok 3 - 上传请求字段为 dist
  [RakuPM]     ok 4 - 上传的文件名是打包出的 sdist
  [RakuPM] ok 3 - publish --remote 真实上传
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/bin-path-order.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - win：两个目录各有一个候选
  [RakuPM] ok 2 - win：PATH 靠前的目录优先（即使后面的目录里有 .exe）
  [RakuPM] ok 3 - win：第二个候选来自后面的目录
  [RakuPM] ok 4 - win：同一目录只产生一个候选（只有它会被执行，其余都进不来）
  [RakuPM] ok 5 - win：同目录内 .exe 优先（PATHEXT）—— 这正是「升级了却还是旧版」的成因
  [RakuPM] ok 6 - win：位于 <target>/bin 下的候选被标记为 ours
  [RakuPM] ok 7 - linux：无扩展名的文件会被命中
  [RakuPM] ok 8 - linux：命中的就是文件本身（不拼后缀）
  [RakuPM] ok 9 - linux：只有 .bat/.exe 时零候选（Unix 不按扩展名解析命令名）
  [RakuPM] ok 10 - linux：PATH 靠前的目录优先
  [RakuPM] ok 11 - 空目录不产生候选（两个平台一致）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/build.t
  [RakuPM] ok 1 - 没有 Build 文件也没有 builder 字段 → 不构建
  [RakuPM] ok 2 - 三种文件名按 rakumod > pm6 > pm 的优先级取第一个存在的
  [RakuPM] ok 3 - 有 Build 文件 → 需要构建
  [RakuPM] ok 4 - 短名 MakeFromJSON 自动补全名（zef 同款兼容）
  [RakuPM] ok 5 - 全名原样保留
  [RakuPM] ok 6 - 没写 builder 字段 → 空串
  [RakuPM] ok 7 - build-depends 数组形式
  [RakuPM] ok 8 - build-depends 平铺 Hash 形式
  [RakuPM] ok 9 - build-depends 分阶段 Hash（取 build 相）
  [RakuPM] ok 10 - WithBuild：检测到 Build.pm
  [RakuPM]   · 构建：WithBuild 1.0（Build.pm）
  [RakuPM] ok 11 - Legacy Build.pm 执行成功
  [RakuPM] ok 12 - Build 生成的文件落在源码目录的 resources/ 下
  [RakuPM] ok 13 - build 返回 False → 构建（子进程 exit 1）失败
  [RakuPM] ok 14 - build 抛异常 → 构建失败
  [RakuPM] ok 15 - builder 字段解析进发行版对象
  [RakuPM] ok 16 - 只有 builder 字段（无 Build 文件）也要构建
  [RakuPM] ok 17 - builder 类执行成功
  [RakuPM] ok 18 - builder 类真的被调用并写出了构建产物
  [RakuPM] ok 19 - e2e 前再构建一次（静默）
  [RakuPM] ok 20 - store 的 META6 保留了无扩展名的 libraries/mydemo 声明（平台形状约定）
  [RakuPM] ok 21 - Build 产物被复制进 store
  [RakuPM] ok 22 - 装完后加载 WithBuild 成功
  [RakuPM] ok 23 - 装完后 %?RESOURCES<libraries/mydemo> 读到的是【构建产物】的内容
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · BuildApp:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-build-679171-1797120080/app
  [RakuPM]   · 先装构建依赖：BuildHelper
  [RakuPM] ==> 存入存储：BuildHelper 0.1 (25f56f78)
  [RakuPM] ==> 已暂存 BuildHelper 0.1（待整链通过后晋升）
  [RakuPM]   · 构建：BuildApp 1.0（Build.pm）
  [RakuPM] ==> 存入存储：BuildApp 1.0 (09b5d5e5)
  [RakuPM] ==> 已暂存 BuildApp 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-build-679171-1797120080/client-target/raku-pm.lock
  [RakuPM] ok 24 - build-depends 被先安装进 site
  [RakuPM] ok 25 - 目标包 BuildApp 安装成功
  [RakuPM] ok 26 - 构建产物（借助 build-depends 生成）被复制进 store
  [RakuPM] ok 27 - 装完后加载 BuildApp 成功
  [RakuPM] ok 28 - 装完后 %?RESOURCES<built.txt> 读到构建时写入的内容
  [RakuPM] ok 29 - Linux 形状（lib<名>.so）的资源声明不被误判为过时
  [RakuPM] ok 30 - store META6 保留 libraries/mydemo 声明（磁盘上是 libmydemo.so）
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/builder-field.t
  [RakuPM] ok 1 - META6 的 builder 字段被读进发行版对象
  [RakuPM] ok 2 - 构建依赖能从 depends.build.requires 取到（GDBM 的写法）
  [RakuPM] ok 3 - 构建依赖的版本约束被保留
  [RakuPM] ok 4 - resources 仍被读取
  [RakuPM] ok 5 - 索引行 build-depends 为空数组时回退到 depends.build.requires
  [RakuPM] ok 6 - 顶层 build-depends 数组仍被识别（不回归）
  [RakuPM] ok 7 - 只有 runtime 依赖时不产生构建依赖（不被误当成 build-depends）
  [RakuPM] ok 8 - 未声明 builder 的包 builder 为空（needs-build 不会误触发）
  [RakuPM] ok 9 - depends 为数组时不抛异常（不对 Array 做关联索引）
  [RakuPM] ok 10 - depends 为数组时不产生构建依赖
  [RakuPM] 1..10
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/builder-quote.t
  [RakuPM] ok 1 - 反斜杠被双写（含结尾反斜杠）
  [RakuPM] ok 2 - 单引号被转义成反斜杠+引号
  [RakuPM] ok 3 - 普通 Unix 路径原样返回
  [RakuPM] ok 4 - 转义结果含 \'（顺序正确：先 \ 后 '）
  [RakuPM] ok 5 - 转义后能编译且值不变："C:\\Users\\user\\"
  [RakuPM] ok 6 - 转义后能编译且值不变："C:\\Users\\user"
  [RakuPM] ok 7 - 转义后能编译且值不变："C:\\path\\with'single"
  [RakuPM] ok 8 - 转义后能编译且值不变："/home/user/pkg"
  [RakuPM] ok 9 - 转义后能编译且值不变："C:\\"
  [RakuPM] ok 10 - 反例：旧实现（不转义反斜杠）在结尾反斜杠路径上编译失败
  [RakuPM] ok 11 - 源码不再用 q|$bn| 做 builder 名分隔符（含 | 会被截断）
  [RakuPM] ok 12 - builder 名走单引号 + !quote 转义
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/by-distro-depends.t
  [RakuPM] ok 1 - 非 Windows 上这条依赖为空（不该去装 Win32::Registry）
  [RakuPM] ok 2 - 依赖表里没有含换行/制表符的畸形模块名
  [RakuPM] ok 3 - 命中当前 $*DISTRO.name 的分支
  [RakuPM] ok 4 - 未指定版本时约束为 *
  [RakuPM] ok 5 - 没有匹配平台且无兜底键 → 视为无依赖
  [RakuPM] ok 6 - 顶层形态：非 Windows 上为空
  [RakuPM] ok 7 - 顶层形态：非 Windows 上不引入 Foo::Bar
  [RakuPM] ok 8 - 纯数组依赖解析不变
  [RakuPM] ok 9 - META6 分阶段依赖仍只取 runtime
  [RakuPM] ok 10 - 平铺 Hash 依赖解析不变
  [RakuPM] ok 11 - :from<native> 仍不计入 raku 依赖
  [RakuPM] ok 12 - META6 文件：普通依赖照常解析
  [RakuPM] ok 13 - META6 文件：非 Windows 上条件依赖不生效
  [RakuPM] 1..13
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/clean.t
  [RakuPM] ok 1 - 账本里的版本受保护
  [RakuPM] ok 2 - 锁文件锁定的版本受保护
  [RakuPM] ok 3 - 没人认领的版本不在受保护集合里
  [RakuPM] ok 4 - 默认计划里有 store 旧版本
  [RakuPM] ok 5 - 只回收那一个没人认领的版本
  [RakuPM] ok 6 - 回收的正是 1.0.0（2.0.0/3.0.0 要留）
  [RakuPM] ok 7 - 识别出入库残骸
  [RakuPM] ok 8 - 识别出受保护条目里的 .precomp（派生产物）
  [RakuPM] ok 9 - 默认回收下载缓存 cache/dist
  [RakuPM] ok 10 - 默认回收原子写残留的 .tmp-*
  [RakuPM] ok 11 - 索引缓存默认【不】回收（重建要重新下载）
  [RakuPM] ok 12 - git 克隆缓存默认【不】回收（重建要重新 clone）
  [RakuPM] ok 13 - 算出了可回收空间（1236 字节）
  [RakuPM] ok 14 - 试算后 1.0.0 仍在（plan 不删任何东西）
  [RakuPM] ok 15 - 试算后下载缓存仍在
  [RakuPM] ok 16 - --all 时回收索引缓存
  [RakuPM] ok 17 - --all 时回收 git 克隆缓存
  [RakuPM] ok 18 - --name 时只回收该发行版的条目（dist/index 等不受影响）
  [RakuPM] ok 19 - --older-than=1 天时刚建的缓存不回收
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-683683-1797120133
  [RakuPM] 旧版本快照（1 项，1.0 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.0 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-683683-1797120133/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-683683-1797120133/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] 这是【试算】，没有删除任何文件。
  [RakuPM] 确认无误后执行：raku-pm clean --yes
  [RakuPM] ok 20 - run(:dry) 不删任何东西
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-683683-1797120133
  [RakuPM] 旧版本快照（1 项，1.0 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.0 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-683683-1797120133/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-683683-1797120133/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-683683-1797120133/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] ==> 删除 5 项……
  [RakuPM] ✓ 已释放 1.2 KB
  [RakuPM] ok 21 - 真删后 1.0.0 没了
  [RakuPM] ok 22 - 账本里的 2.0.0 还在
  [RakuPM] ok 23 - 锁定的 3.0.0 还在
  [RakuPM] ok 24 - .precomp 被清掉（受保护的条目本身还在）
  [RakuPM] ok 25 - 清 .precomp 没伤到条目本体
  [RakuPM] ok 26 - 残骸被清掉
  [RakuPM] ok 27 - 下载缓存被清掉
  [RakuPM] ok 28 - 索引缓存默认保留（没被顺手删了）
  [RakuPM] ok 29 - git 克隆缓存默认保留
  [RakuPM] ok 30 - 回收完再算：默认范围内没有可删的了
  [RakuPM] ok 31 - 回收完再算：--all 只剩索引与 git 缓存（这两个是刻意保留的）
  [RakuPM] ok 32 - 来源4：保留世代 manifest 引用的版本（1.0.0）受保护
  [RakuPM] ok 33 - 来源4：manifest 里没出现的版本不在保护集（仍可被回收）
  [RakuPM] ok 34 - 有世代引用时，1.0.0 不进 store 回收列表
  [RakuPM] ok 35 - 该场景下没有可回收的 store 版本（全部被保护）
  [RakuPM] ok 36 - 来源4 试算后 1.0.0 仍在
  [RakuPM] 1..36
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-flags.t
  [RakuPM] ok 1 - 拼错的旗标（命令之后）导致非 0 退出
  [RakuPM] ok 2 - 报错里说明是「未知选项」
  [RakuPM] ok 3 - 报错里点名拼错的旗标
  [RakuPM] ok 4 - 报错里列出正确的可用选项（便于对照）
  [RakuPM] ok 5 - 拼错的旗标（命令之前）同样非 0 退出
  [RakuPM] ok 6 - 命令之前的未知旗标给「未知选项」而不是 Rakudo 内部错误
  [RakuPM] ok 7 - 只有未知旗标时非 0 退出（不静默打印帮助）
  [RakuPM] ok 8 - 只有未知旗标时也说明是未知选项
  [RakuPM] ok 9 - 只带公共旗标 `--target=/tmp/xyz`（无命令）退出码 0
  [RakuPM] ok 10 - 只带公共旗标 `--target=/tmp/xyz`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 11 - 只带公共旗标 `--no-color`（无命令）退出码 0
  [RakuPM] ok 12 - 只带公共旗标 `--no-color`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 13 - 只带公共旗标 `--offline`（无命令）退出码 0
  [RakuPM] ok 14 - 只带公共旗标 `--offline`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 15 - 每命令旗标 `--dry` 无命令时仍非 0 退出（不放行）
  [RakuPM] ok 16 - `--dry` 无命令时仍报「未知选项」
  [RakuPM] ok 17 - 合法旗标（命令之后）正常执行
  [RakuPM] ok 18 - 确实走到了 clean 命令
  [RakuPM] ok 19 - 合法旗标写在【命令之前】同样正常执行（修复前会被 MAIN 拦掉）
  [RakuPM] ok 20 - 命令之前的旗标确实生效（走到了 clean）
  [RakuPM] ok 21 - 帮助入口 `help` 退出码 0
  [RakuPM] ok 22 - 帮助入口 `help` 打印了用法
  [RakuPM] ok 23 - 帮助入口 `?` 退出码 0
  [RakuPM] ok 24 - 帮助入口 `?` 打印了用法
  [RakuPM] ok 25 - 帮助入口 `--help-` 退出码 0
  [RakuPM] ok 26 - 帮助入口 `--help-` 打印了用法
  [RakuPM] ok 27 - 帮助入口 `--help` 退出码 0
  [RakuPM] ok 28 - 帮助入口 `--help` 打印了用法
  [RakuPM] ok 29 - 帮助入口 `-h` 退出码 0
  [RakuPM] ok 30 - 帮助入口 `-h` 打印了用法
  [RakuPM] ok 31 - 未知命令非 0 退出
  [RakuPM] ok 32 - 未知命令报「未知命令」
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-spec.t
  [RakuPM] ok 1 - 命令表规模合理（51 条）
  [RakuPM] ok 2 - 命令名都非空（空的：无）
  [RakuPM] ok 3 - 别名不与任何规范命令名撞车（撞车：无）
  [RakuPM] ok 4 - 每个别名都指向存在的规范命令（悬空：无）
  [RakuPM] ok 5 - 别名 i → install
  [RakuPM] ok 6 - 别名 rm → uninstall
  [RakuPM] ok 7 - 别名 ls → list
  [RakuPM] ok 8 - 规范名原样返回
  [RakuPM] ok 9 - 未知名原样返回（交给后面报「未知命令」）
  [RakuPM] ok 10 - 别名 su → self-upgrade
  [RakuPM] ok 11 - 公共旗标非空（6 项）
  [RakuPM] ok 12 - 公共旗标都进了 install 的白名单（缺：无）
  [RakuPM] ok 13 - 公共旗标都进了 version 的白名单（缺：无）
  [RakuPM] ok 14 - 公共旗标都进了 clean 的白名单（缺：无）
  [RakuPM] ok 15 - install 自己的旗标在（--pin）
  [RakuPM] ok 16 - install 有 --deps-only
  [RakuPM] ok 17 - 别的命令的旗标不在（version 没有 --pin）
  [RakuPM] ok 18 - 拼错的旗标不在白名单 —— 这正是它能被拦下的依据
  [RakuPM] ok 19 - 每个命令都有分组（漏登：无）
  [RakuPM] ok 20 - install 会写前缀
  [RakuPM] ok 21 - self-upgrade 会写前缀
  [RakuPM] ok 22 - installed 是读命令，不算写前缀
  [RakuPM] ok 23 - which 是读命令，不算写前缀
  [RakuPM] ok 24 - install 可能联网
  [RakuPM] ok 25 - search 可能联网
  [RakuPM] ok 26 - installed 不联网
  [RakuPM] ok 27 - help 不联网
  [RakuPM] ok 28 - completion-script(bash) 非空
  [RakuPM] ok 29 - completion-script(zsh) 非空
  [RakuPM] ok 30 - completion-script(fish) 非空
  [RakuPM] ok 31 - completion-script(pwsh) 非空
  [RakuPM] ok 32 - bash 补全含函数名 _raku_pm
  [RakuPM] ok 33 - zsh 走 bashcompinit
  [RakuPM] ok 34 - fish 用 complete -c
  [RakuPM] ok 35 - pwsh 用 Register-ArgumentCompleter
  [RakuPM] ok 36 - pwsh 与 powershell 是同一个别名（输出一致）
  [RakuPM] 1..36
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-version.t
  [RakuPM] ok 1 - bin/raku-pm.raku 存在
  [RakuPM] ok 2 - version 命令退出码 0
  [RakuPM] ok 3 - 报出版本号：raku-pm v1.2.0
  [RakuPM] ok 4 - 附带 raku 版本（排查环境问题用）
  [RakuPM] ok 5 - 查询未安装模块退出码 0
  [RakuPM] ok 6 - 未安装时明确提示
  [RakuPM] ok 7 - 查询已装模块退出码 0
  [RakuPM] ok 8 - 报出账本里的版本号
  [RakuPM] ok 9 - 标出激活版本
  [RakuPM] ok 10 - uninstall 不带包名时报错（而不是默默卸载 raku-pm 自身）
  [RakuPM] ok 11 - 报错里给出正确的用法示例
  [RakuPM] ok 12 - 并说明卸载自身需要显式写出名字
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/client-write-lock.t
  [RakuPM] ok 1 - with-write-lock 返回 block 的值
  [RakuPM] ok 2 - 锁文件在 target 下被创建
  [RakuPM] ok 3 - 持锁期间另一个进程拿不到锁
  [RakuPM] ok 4 - block 结束后锁被释放
  [RakuPM] ok 5 - 嵌套 with-write-lock 不死锁
  [RakuPM] ok 6 - 持锁期间下发凭证（Build.pm / 测试里再调 raku-pm 不会自锁）
  [RakuPM] ok 7 - 不再广播 RAKUPM_NO_LOCK —— 那是用户逃生舱，程序不该代按（H6）
  [RakuPM] ok 8 - block 结束后凭证被作废（不能污染后续命令）
  [RakuPM] ok 9 - --no-lock 时不会崩（LEAVE 里 $lock 还没赋值）
  [RakuPM] ok 10 - --no-lock 时 block 照常执行
  [RakuPM] 1..10
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/conflict-msg.t
  [RakuPM] ok 1 - 间接冲突报「依赖冲突」
  [RakuPM] ok 2 - 报错点名了冲突模块 Foo
  [RakuPM] ok 3 - 提示已选定的版本
  [RakuPM] ok 4 - 链路里能看到请求人 A
  [RakuPM] ok 5 - 链路里能看到请求人 B
  [RakuPM] ok 6 - A 要的版本写全了
  [RakuPM] ok 7 - B 要的版本写全了
  [RakuPM] ok 8 - 两个版本号都出现
  [RakuPM] ok 9 - 间接冲突时请求人是发行版名而非 <top-level>
  [RakuPM] ok 10 - 冲突清单恰好两行（得到 2 行）
  [RakuPM] ok 11 - 行尾干净：    A → Foo 0.0.25
  [RakuPM] ok 12 - 行尾干净：    B → Foo 0.0.24
  [RakuPM] ok 13 - 顶层互斥约束也报冲突
  [RakuPM] ok 14 - 顶层请求人显示为 <top-level>
  [RakuPM] ok 15 - '*' 与 '0.0.24' 交集非空 —— 不报冲突（多约束求交集）
  [RakuPM] ok 16 - 改选到交集中的 0.0.24（不是误报冲突，也不是死守最新的 0.0.25）
  [RakuPM] ok 17 - 依赖里的 Rakudo（编译器本身）被跳过，不进安装列表也不去下载
  [RakuPM] ok 18 - 编译器版本不满足时明确报错（要求 2027，当前更旧）
  [RakuPM] ok 19 - 报错里带上当前编译器版本，便于用户决定要不要升级
  [RakuPM] ok 20 - 依赖核心模块 NativeCall（由 Rakudo 提供）：跳过编译器，其余照常装
  [RakuPM] ok 21 - 无冲突时正常解析，不误报
  [RakuPM] ok 22 - 与顶层互斥时仍列出 A 的完整约束
  [RakuPM] 1..22
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/depends.t
  [RakuPM] 1..28
  [RakuPM] ok 1 - 数组形式：所有元素都被展开
  [RakuPM] ok 2 - 数组元素无约束默认为 *
  [RakuPM] ok 3 - 数组元素内 :ver<0.2+> 被提取
  [RakuPM] ok 4 - 数组内 Hash 元素：ver 被提取
  [RakuPM] ok 5 - 数组内 Hash 元素：仅 auth 时约束为 *
  [RakuPM] ok 6 - 平铺 Hash：约束保留
  [RakuPM] ok 7 - 平铺 Hash：通配符
  [RakuPM] ok 8 - 分阶段：只取 runtime.requires
  [RakuPM] ok 9 - 0.2+ 满足 0.3
  [RakuPM] ok 10 - 0.2+ 满足 0.2
  [RakuPM] ok 11 - 0.2+ 不满足 0.1
  [RakuPM] ok 12 - native 依赖被排除出 raku 依赖表
  [RakuPM] ok 13 - native 依赖按出现顺序去重收集到 native-libs
  [RakuPM] ok 14 - Hash 形式：普通依赖进入 raku 依赖
  [RakuPM] ok 15 - Hash 形式：from<native> 进入 native-libs
  [RakuPM] ok 16 - 发行版对象可读出 native-libs
  [RakuPM] ok 17 - raku 依赖仍正确解析
  [RakuPM] ok 18 - sqlite3 不在 raku 依赖里
  [RakuPM] ok 19 - Foo:ver<1.0>:from<native> → 进 native 列表（不被误判为 raku）
  [RakuPM] ok 20 - Foo 不应出现在 raku 依赖表
  [RakuPM] ok 21 - Bar:from<native>:ver<2.0> → 仍进 native 列表
  [RakuPM] ok 22 - Baz:ver<3.0> → raku 依赖表，约束 3.0
  [RakuPM] ok 23 - Foo:ver<>=0.1.0> → 约束 >=0.1.0（不再被截成空串）
  [RakuPM] ok 24 - Foo:ver<>0.1.0> → 约束 >0.1.0
  [RakuPM] ok 25 - Foo:ver<>=1.0, <2.0> → 区间左界 >= 正确、右界不丢
  [RakuPM] ok 26 - ver<>=0.1.0> + from<native>：不进 raku 依赖表
  [RakuPM] ok 27 - ver<>=0.1.0> + from<native>：仍归入 native-libs
  [RakuPM] # Subtest: 损坏 JSON：from-meta-file 报错含文件名，而非底层 Malformed JSON 栈
  [RakuPM]     1..3
  [RakuPM]     ok 1 - code dies
  [RakuPM]     ok 2 - right exception type (Exception)
  [RakuPM]     ok 3 - .message matches /'META 文件'/
  [RakuPM] ok 28 - 损坏 JSON：from-meta-file 报错含文件名，而非底层 Malformed JSON 栈
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/deps-only.t
  [RakuPM] 1..7
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-687397-1797120193/t1-target/raku-pm.lock
  [RakuPM] ok 1 - install-from-dir --deps-only：依赖装上了
  [RakuPM] ok 2 - install-from-dir --deps-only：目标包没装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-687397-1797120193/t2-target/raku-pm.lock
  [RakuPM] ok 3 - install --deps-only（仓库解析）：依赖装上了
  [RakuPM] ok 4 - install --deps-only（仓库解析）：目标包没装
  [RakuPM] 将安装 2 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM]   · App:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-deps-only-687397-1797120193/app3-src/App
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ==> 存入存储：App 1.0 (930f6347)
  [RakuPM] ==> 已暂存 App 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-687397-1797120193/t3-target/raku-pm.lock
  [RakuPM] ok 5 - 对照组：依赖和目标都装了（证明差异来自 --deps-only）
  [RakuPM] ok 6 - 对照组：依赖以 dependency 落账（autoremove 可回收）
  [RakuPM] ok 7 - 对照组：目标以 explicit 落账（autoremove 不会误回收）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/dist-cmdline.t
  [RakuPM] 1..10
  [RakuPM] ok 1 - 少量参数长度合理（73）
  [RakuPM] ok 2 - 800 个长名文件超过 32767（47965）
  [RakuPM] ok 3 - 未超限返回空串
  [RakuPM] ok 4 - 诊断说明是命令行过长
  [RakuPM] ok 5 - 诊断带上上限数值
  [RakuPM] ok 6 - 诊断给出 .distignore 建议
  [RakuPM] ok 7 - 诊断列出占用最多的顶层目录
  [RakuPM] ok 8 - 提醒 dist 不读 .gitignore
  [RakuPM] ok 9 - 不再误报成 tar 未安装
  [RakuPM] ok 10 - 可注入小 limit 触发诊断（便于跨平台单测）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/distribution-fields.t
  [RakuPM] ok 1 - Distribution 至少 13 个属性（实得 13）
  [RakuPM] ok 2 - 属性表含 resources（守护有实义）
  [RakuPM] ok 3 - 属性表含 builder（守护有实义）
  [RakuPM] ok 4 - 属性表含 test-depends（守护有实义）
  [RakuPM] ok 5 - 属性表含 native-libs（守护有实义）
  [RakuPM] ok 6 - clone-with 原样保留 auth
  [RakuPM] ok 7 - clone-with 原样保留 build-depends
  [RakuPM] ok 8 - clone-with 原样保留 builder
  [RakuPM] ok 9 - clone-with 原样保留 depends
  [RakuPM] ok 10 - clone-with 原样保留 description
  [RakuPM] ok 11 - clone-with 原样保留 external-deps
  [RakuPM] ok 12 - clone-with 原样保留 git-deps
  [RakuPM] ok 13 - clone-with 原样保留 name
  [RakuPM] ok 14 - clone-with 原样保留 native-libs
  [RakuPM] ok 15 - clone-with 原样保留 provides
  [RakuPM] ok 16 - clone-with 原样保留 resources
  [RakuPM] ok 17 - clone-with 原样保留 test-depends
  [RakuPM] ok 18 - clone-with 原样保留 version
  [RakuPM] ok 19 - clone-with 覆盖 version
  [RakuPM] ok 20 - clone-with 覆盖 auth
  [RakuPM] ok 21 - clone-with 不原地修改原对象（version）
  [RakuPM] ok 22 - clone-with 覆盖部分字段时其余字段仍完整保留
  [RakuPM] ok 23 - clone-with 覆盖部分字段时 resources 仍完整保留
  [RakuPM] ok 24 - from-index-row：name
  [RakuPM] ok 25 - from-index-row：version
  [RakuPM] ok 26 - from-index-row：auth（顶层优先）
  [RakuPM] ok 27 - from-index-row：description
  [RakuPM] ok 28 - from-index-row：provides（Hash 形态取键）
  [RakuPM] ok 29 - from-index-row：depends 只含 Raku 依赖
  [RakuPM] ok 30 - from-index-row：depends 约束值
  [RakuPM] ok 31 - from-index-row：native-libs（从 :from<native> 提取）
  [RakuPM] ok 32 - from-index-row：external-deps（从 :from<bin> 提取）
  [RakuPM] ok 33 - from-index-row：git-deps（裸 URL 提取）
  [RakuPM] ok 34 - from-index-row：resources
  [RakuPM] ok 35 - from-index-row：builder（漏了构建会被整个跳过）
  [RakuPM] ok 36 - from-index-row：build-depends
  [RakuPM] ok 37 - from-index-row：test-depends
  [RakuPM] ok 38 - from-index-row：顶层无 auth 时从 dist 串兜底
  [RakuPM] ok 39 - from-index-row：都取不到时给 unknown
  [RakuPM] 1..39
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/eco-conditional-get.t
  [RakuPM] 1..8
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 1 - 第一次刷新走条件 GET（200）
  [RakuPM] ok 2 - 首次加载使用拉取到的行
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 3 - 第二次刷新仍走条件 GET
  [RakuPM] ok 4 - 把上次存的 ETag 透传进 If-None-Match
  [RakuPM] ok 5 - 304 命中：复用本地缓存行（未重新拉取，fez 仍在）
  [RakuPM] ok 6 - 304 复用缓存：Multi 也在
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 7 - 无 get-text-conditional 的后端退化为普通 GET
  [RakuPM] ok 8 - 退化路径同样正确加载索引
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/eco-memory-index.t
  [RakuPM] 1..16
  [RakuPM] ==> 拉取生态索引 [test]：https://test.example/meta.json
  [RakuPM] ok 1 - find-providers 按 provides 模块名命中
  [RakuPM] ok 2 - find-providers 按【发行名】也能命中（fez 案例）
  [RakuPM] ok 3 - find-providers 命中多版本发行
  [RakuPM] ok 4 - 数组式 provides 也进反向索引
  [RakuPM] ok 5 - available-versions 返回该发行全部版本
  [RakuPM] ok 6 - available-versions 单版本
  [RakuPM] ok 7 - all-distributions 返回全部发行名
  [RakuPM] ok 8 - versions-providing(模块名, 发行名) 命中
  [RakuPM] ok 9 - versions-providing 返回该发行全部版本
  [RakuPM] ok 10 - fetch-distribution: name
  [RakuPM] ok 11 - fetch-distribution: version
  [RakuPM] ok 12 - fetch-distribution: provides 含 Fez
  [RakuPM] ok 13 - fetch-distribution 找不到版本时抛错
  [RakuPM] ok 14 - search-rows 模糊命中发行名
  [RakuPM] ok 15 - available-versions 对未知发行返回空
  [RakuPM] ok 16 - 反向索引对同名发行去重
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/external-deps.t
  [RakuPM] ok 1 - :from<bin> 不进 Raku 依赖，普通依赖照常保留
  [RakuPM] ok 2 - :from<bin> 收集到 external 列表
  [RakuPM] ok 3 - :from<bin> 不会被误当本地库
  [RakuPM] ok 4 - :from<Perl5> 不进 Raku 依赖
  [RakuPM] ok 5 - :from<Perl5> 收集到 external 列表
  [RakuPM] ok 6 - :from<native> 仍进 native-libs
  [RakuPM] ok 7 - :from<native> 不进 external 列表
  [RakuPM] ok 8 - :from<native> 不进 Raku 依赖
  [RakuPM] ok 9 - Hash 形态：from=bin 不算 Raku 依赖
  [RakuPM] ok 10 - Hash 形态：from=bin 进 external 列表
  [RakuPM] ok 11 - any 里全是外部命令 → 不产生 Raku 依赖
  [RakuPM] ok 12 - any 里的外部命令仍被记录下来
  [RakuPM] ok 13 - any 里有 Raku 模块时取它作依赖
  [RakuPM] ok 14 - META6 文件解析出 external-deps
  [RakuPM] ok 15 - META6 文件：Raku 依赖不含外部命令
  [RakuPM] ok 16 - external 依赖去重并排序后汇总
  [RakuPM] ok 17 - 汇总结果条数正确
  [RakuPM] 1..17
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/file-lock-token.t
  [RakuPM] 1..20
  [RakuPM] ok 1 - 持锁期间下发凭证（环境变量）
  [RakuPM] ok 2 - 凭证同时落到锁旁的 .token 文件（子进程据此核对）
  [RakuPM] ok 3 - 盘上凭证与环境变量一致
  [RakuPM] ok 4 - Client 持锁期间不广播 RAKUPM_NO_LOCK（用户逃生舱不该由程序代按）
  [RakuPM] ok 5 - 释放后环境变量里的凭证作废
  [RakuPM] ok 6 - 释放后凭证文件被清除
  [RakuPM] ok 7 - 持锁进程自己不走旁路（否则内层会绕过引用计数、提前放锁）
  [RakuPM] ok 8 - 内层持锁不重发凭证（沿用外层）
  [RakuPM] ok 9 - 内层释放后锁仍在本进程手里（计数未归零）
  [RakuPM] ok 10 - 外层释放后凭证才作废
  [RakuPM] ok 11 - 另一个进程持锁时盘上有凭证
  [RakuPM] ok 12 - （前提）锁确被另一个进程占着
  [RakuPM] ok 13 - ① 无凭证 → 不放行
  [RakuPM] ok 14 - ② 伪造凭证 → 不放行（光设变量进不了门）
  [RakuPM] ok 15 - ③ 正确凭证 + 锁被占 → 放行
  [RakuPM] ok 16 - ④ 带父进程凭证的子进程直接执行（Build.pm 里再调 raku-pm 不自锁）
  [RakuPM] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [RakuPM] Could not obtain non-blocking, exclusive lock: Failed to lock filehandle: 11
  [RakuPM]   in method held-by-other at /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz/lib/RakuPM/FileLock.rakumod (RakuPM::FileLock) line 217
  [RakuPM]   in block <unit> at t/file-lock-token.t line 99
  [RakuPM] ok 17 - ⑤ 伪造凭证的子进程被挡（排队，不放行）—— 相对旧机制的关键修复
  [RakuPM] ok 18 - 父进程释放后凭证文件被清除
  [RakuPM] ok 19 - ⑥ 过期凭证不放行（父进程已放锁）
  [RakuPM] ok 20 - ⑦ 凭证对应的锁没被占 → 不放行
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/find-providers.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - find-providers(Log::Async) 非空
  [RakuPM] ok 2 - find-providers 每个元素都是 Str（无嵌套数组）
  [RakuPM] ok 3 - find-providers(Log::Async::Logger) 命中发行版 Log::Async
  [RakuPM] ok 4 - versions-providing 能消费 find-providers 的结果（无 Array 类型错误）
  [RakuPM] ok 5 - 结果含正主发行版 Log::Async
  [RakuPM] ok 6 - 结果含漂移发行版 Some::Other
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ghost-provides.t
  [RakuPM] ok 1 - provides-from-disk：有声明且磁盘上找得到 → 用声明（既有行为不变）
  [RakuPM] ok 2 - provides-from-disk：无声明 → 按磁盘 lib/ 反推（F2 的主路径）
  [RakuPM] ok 3 - provides-from-disk：声明的模块在磁盘上都不存在 → 反推（而不是写一份空声明）
  [RakuPM] ok 4 - provides-from-disk：lib/ 里没有可识别模块 → 空 Hash（交给护栏拒绝）
  [RakuPM] ok 5 - module-extensions：唯一口径，且含 .pm（老包用 .pm / .pm6）
  [RakuPM] ok 6 - scan-provides：.rakumod / .pm6 / .pm 都算模块源
  [RakuPM] ok 7 - provides-with-paths：三条路径都能反推到（.pm 不再漏）
  [RakuPM] ok 8 - lib/ 里没有别处再内联扩展名清单（都走 @MODULE-EXTS / module-extensions）：无
  [RakuPM] ok 9 - 端到端（NoProv）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 10 - 端到端（NoProv）：store 的 META6.json 声明了 NoProv
  [RakuPM] ok 11 - 端到端（NoProv）：store 的 META.json 也记生效 provides
  [RakuPM] ok 12 - 端到端（NoProv）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 13 - 端到端（NoProv）：外部 raku 进程真的 `use NoProv` 成功（幽灵安装已消除）
  [RakuPM] ok 14 - 端到端（NoProv）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 15 - 端到端（ProvStr）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 16 - 端到端（ProvStr）：store 的 META6.json 声明了 ProvStr
  [RakuPM] ok 17 - 端到端（ProvStr）：store 的 META.json 也记生效 provides
  [RakuPM] ok 18 - 端到端（ProvStr）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 19 - 端到端（ProvStr）：外部 raku 进程真的 `use ProvStr` 成功（幽灵安装已消除）
  [RakuPM] ok 20 - 端到端（ProvStr）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 21 - 端到端（PmOnly）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 22 - 端到端（PmOnly）：store 的 META6.json 声明了 FindBin::libs
  [RakuPM] ok 23 - 端到端（PmOnly）：store 的 META.json 也记生效 provides
  [RakuPM] ok 24 - 端到端（PmOnly）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 25 - 端到端（PmOnly）：外部 raku 进程真的 `use FindBin::libs` 成功（幽灵安装已消除）
  [RakuPM] ok 26 - 端到端（PmOnly）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 27 - 负控：lib/ 里只有非模块文件 → 安装明确失败（不再静默成功）
  [RakuPM] ok 28 - 负控：错误信息点名「拒绝入库」与 lib/，而不是甩底层异常：拒绝入库：发行版 GhostText 1.0.0 的 lib/ 下有文件，但没有一个能被当作模块（认得的扩展名：.rakumod, .pm6, .pm）。这样的包存进 store 只会装出一个 `use` 不到任何东西的空包
  [RakuPM] ok 29 - 负控：store 里连目录都不建（判定在落盘之前）
  [RakuPM] ok 30 - 负控：账本里没有该条目（不会被 installed 列出来骗人）
  [RakuPM] ok 31 - 事务性先决条件：正常包已记进账本
  [RakuPM] ok 32 - 事务性：后一次安装失败不会抹掉账本里已有的记录
  [RakuPM] ok 33 - 事务性：失败的包没有混进账本
  [RakuPM] ok 34 - verify：历史幽灵条目被查出（0.87.1 之前装的包不再是盲区）
  [RakuPM] ok 35 - verify：报出的正是那条幽灵条目
  [RakuPM] ok 36 - verify：给出可执行的修复建议（重装），而不是只说「有问题」
  [RakuPM] ok 37 - verify 正控：健康条目（META6 声明了模块）不会被误报成幽灵
  [RakuPM] 1..37
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/git-cache-key-safety.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - https 地址 → host/path，逐字节不变
  [RakuPM] ok 2 - git@ 形态 → host/path（冒号换斜杠）
  [RakuPM] ok 3 - git:// 形态同样规整（真实链路里 normalize-git-url 会先把它升级成 https）
  [RakuPM] ok 4 - 含 `..` 的地址：key 里不再残留 `..` 段
  [RakuPM] ok 5 - 上溯到顶后剩余段就是 key（本该逃到 git-cache 外的那一层被吃掉了）
  [RakuPM] ok 6 - 越界的 `..` 被静默丢弃而不是 die（本地路径 `--from ../../repo` 依赖这一点）
  [RakuPM] ok 7 - ★ 目录建在 git-cache/tmp 内（净化后确实还在缓存根下）
  [RakuPM] ok 8 - ★ 没有建到 git-cache 之外（上溯三层本该落到 target/tmp）—— 逃逸已堵死
  [RakuPM] ok 9 - ★ target 下只有 git-cache 一个目录（这条与上溯层数无关，兜底）
  [RakuPM] ok 10 - 本地路径仍走 local/ 前缀（不与 host 段撞名）
  [RakuPM] ok 11 - 本地路径里的 `..` 同样被吸收（不再是"合法可穿越"）
  [RakuPM] ok 12 - Windows 保留字符仍走 path-component 的百分号编码（净化的既有语义没被绕过）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/help.t
  [RakuPM] ok 1 - summary：首行是用法说明
  [RakuPM] ok 2 - summary：紧凑到一屏内（实际 27 行）
  [RakuPM] ok 3 - summary：列出全部规范命令（漏：无）
  [RakuPM] ok 4 - summary：列出全部别名（漏：无）
  [RakuPM] ok 5 - summary：幂等（两次字节一致）
  [RakuPM] ok 6 - summary：作者侧有「这组要不要看」的注记
  [RakuPM] ok 7 - summary：给出分组总览的入口提示
  [RakuPM] ok 8 - help-group：author 有内容
  [RakuPM] ok 9 - help-group：标题用中文组名
  [RakuPM] ok 10 - help-group：说清这组是发布/打包用的
  [RakuPM] ok 11 - help-group：author 总览列出全部组内命令（漏：无）
  [RakuPM] ok 12 - help-group：中文标题与英文组名等价
  [RakuPM] ok 13 - help-group：幂等（两次字节一致）
  [RakuPM] ok 14 - help-group：未知分组返回空
  [RakuPM] ok 15 - help-group：packages 也有总览（不是只给 author 特判）
  [RakuPM] ok 16 - help-command：install 有内容
  [RakuPM] ok 17 - help-command：install 详情含命令名
  [RakuPM] ok 18 - help-command：install 是详细用法（多行）
  [RakuPM] ok 19 - help-command：别名 rdep 归一到 rdepends
  [RakuPM] ok 20 - help-command：别名 i 归一到 install
  [RakuPM] ok 21 - help-command：未知命令返回空
  [RakuPM] ok 22 - known-command：认得 install
  [RakuPM] ok 23 - known-command：认得别名 rdep
  [RakuPM] ok 24 - known-command：不认得 nope
  [RakuPM] ok 25 - help-all：含 summary 段
  [RakuPM] ok 26 - help-all：含总览主题（锁文件）
  [RakuPM] ok 27 - help-all：含环境变量主题
  [RakuPM] ok 28 - help-all：是完整手册（实际 388 行）
  [RakuPM] 1..28
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-debug.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 默认关：get-text 不产生 http: debug 行（不刷屏）
  [RakuPM] ok 2 - debug：报出 GET 目标
  [RakuPM] ok 3 - debug：报出实际使用的后端（注入替身的类名）
  [RakuPM] ok 4 - debug：条件 GET 命中缓存统一为「304 命中本地缓存（不重新下载）」
  [RakuPM] ok 5 - debug：离线时明确报出 离线=ON（绝不静默改成联网）
  [RakuPM] ok 6 - 离线模式：get-text 被 assert-online 硬拦（行为不变）
  [RakuPM] ok 7 - debug：请求失败时仍报出所用后端（便于定位）
  [RakuPM] ok 8 - debug：download 报出 DOWNLOAD 目标
  [RakuPM] ok 9 - RAKUPM_HTTP_DEBUG=1：不开 :debug 也能打开排障（不改动调用点）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-post-json.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - post-json 模拟成功（ok=True）
  [RakuPM] ok 2 - post-json 模拟状态码 200
  [RakuPM] ok 3 - 命令行含 -H Content-Type: application/json
  [RakuPM] ok 4 - 命令行不含 -F（不是 multipart）
  [RakuPM] ok 5 - 命令行含 -d（JSON 请求体）
  [RakuPM] ok 6 - JSON 体可被解析为对象
  [RakuPM] ok 7 - JSON 体含 username=u1
  [RakuPM] ok 8 - JSON 体含 password=p1
  [RakuPM] ok 9 - 带 auth 时命令行含 -H Authorization: Zef <key>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-wire.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - Tinyish：If-None-Match 真的出现在请求头里（不能塞进 .new）
  [RakuPM] ok 2 - Tinyish：304 被识别为「未修改」
  [RakuPM] ok 3 - Tinyish：停流时 2s 超时生效（实测 2.1s，未无限挂）
  [RakuPM] ok 4 - Tinyish：超时后后端按失败处理（不是静默成功）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-build-warning.t
  [RakuPM] ok 1 - NoRes：install 主动提示「构建痕迹」
  [RakuPM] ok 2 - NoRes：告警点名缺失的资源 libraries/ghost
  [RakuPM] ok 3 - NoRes：consistency-issues 仍能报出（抽取未破坏）
  [RakuPM] ok 4 - Skipped：install 提示被 --no-build 跳过
  [RakuPM] ok 5 - PlainY：正常包 install 不刷构建噪音
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-git-url-heuristic.t
  [RakuPM] ok 1 - A3: 本地 .git 目录未被误当 git URL 去 clone
  [RakuPM] ok 2 - A3: 本地 .git 目录被当本地安装（install-from-dir）
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-options.t
  [RakuPM] 1..13
  [RakuPM] ok 1 - test-timeout 默认 0
  [RakuPM] ok 2 - pins 默认空
  [RakuPM] ok 3 - recursive 默认 False
  [RakuPM] ok 4 - keep-store 默认 False
  [RakuPM] ok 5 - deps-only 默认 False
  [RakuPM] ok 6 - 全默认时 describe 返回 (默认)
  [RakuPM] ok 7 - with 改 pins 生效
  [RakuPM] ok 8 - 原对象不被污染（不可变）
  [RakuPM] ok 9 - describe 含 test-timeout
  [RakuPM] ok 10 - describe 含 recursive
  [RakuPM] ok 11 - describe 含 keep-store
  [RakuPM] ok 12 - describe 含 pins 计数
  [RakuPM] ok 13 - describe 含 deps-only
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/installer-generations.t
  [RakuPM] ok 1 - 没有世代时 current 是空串
  [RakuPM] ok 2 - 没有世代时 list 为空
  [RakuPM] ok 3 - 目录还不存在时 next-id 也返回 000001（不炸）
  [RakuPM] ok 4 - begin 分配 000001
  [RakuPM] ok 5 - begin 建了世代目录
  [RakuPM] ok 6 - begin 写了 before.json（回滚的真值来源）
  [RakuPM] ok 7 - begin 不动 current —— 只有提交才算数
  [RakuPM] ok 8 - finish 把该世代设为 current
  [RakuPM] ok 9 - finish 后有 1 个世代
  [RakuPM] ok 10 - meta.json 记下本次装了 A 1.0（"name version" 形式）
  [RakuPM] ok 11 - list 标出当前世代
  [RakuPM] ok 12 - finish 写了 manifest.json（提交后的账本）
  [RakuPM] ok 13 - 第二个世代 id 递增
  [RakuPM] ok 14 - discard 删掉了半成品世代
  [RakuPM] ok 15 - discard 不影响已有世代
  [RakuPM] ok 16 - discard 掉的 id 被复用（不留空洞）
  [RakuPM] ok 17 - 累计 4 个世代（000001..000004）
  [RakuPM] ok 18 - 当前世代是最新的
  [RakuPM] ok 19 - prune(3) 只留 3 个
  [RakuPM] ok 20 - 当前世代永不被裁掉
  [RakuPM] ok 21 - 留下的是最新的 3 个（id 是零填充十进制，字典序 == 数值序）
  [RakuPM] ok 22 - generation-dir 能定位到某个世代
  [RakuPM] ok 23 - 被裁掉的世代目录真的没了
  [RakuPM] 1..23
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/installer-shell-templates.t
  [RakuPM] ok 1 - bash：以 shebang 开头（否则 exec 不了）
  [RakuPM] ok 2 - bash：必须是 LF（带 CR 会让 Unix 上的 exec 失败）
  [RakuPM] ok 3 - bash：内嵌 store 绝对路径（不靠符号链接解析）
  [RakuPM] ok 4 - bash：设 RAKULIB 且带 inst \# 前缀（少了它 Rakudo 读不出多版本元数据）
  [RakuPM] ok 5 - bash：入口写死为安装时的版本（0.78.0 起免掉每次调用 ls|sort -V 的外部进程开销）
  [RakuPM] ok 6 - bash：写死入口不在时才退回探测最新版本（fallback）
  [RakuPM] ok 7 - bash：fallback 里优先用 GNU sort -V 挑最新版本
  [RakuPM] ok 8 - bash：fallback 里 BSD sort 没有 -V 时退回字典序
  [RakuPM] ok 9 - bash：优先用 PATH 上的 raku（跟系统更新走）
  [RakuPM] ok 10 - bash：PATH 找不到 raku 时兜底到安装时的绝对路径（zef install 场景实测 exit 127）
  [RakuPM] ok 11 - bash：显式把前缀传给 CLI（--target），wrapper 属于哪个前缀就动哪个前缀
  [RakuPM] ok 12 - .bat：用 CRLF（cmd 的传统行尾）
  [RakuPM] ok 13 - .bat：设 RAKULIB
  [RakuPM] ok 14 - .bat：注释里带生成时的版本号
  [RakuPM] ok 15 - .bat：入口写死绝对路径（cmd 没有 semver sort，做不到运行时挑最新）
  [RakuPM] ok 16 - .bat：有 fallback 分支（raku 不在 PATH 时用绝对路径）
  [RakuPM] ok 17 - .bat：注释明确禁止在前面用 where 探测（where 不认 Git Bash 的 /c/... 路径，会误判找不到）
  [RakuPM] ok 18 - .bat：显式传前缀（整段加双引号，带空格的路径才传得完整）
  [RakuPM] ok 19 - .ps1：CRLF（仅为与 .bat 对齐，PowerShell 本身不挑）
  [RakuPM] ok 20 - .ps1：设 RAKULIB
  [RakuPM] ok 21 - .ps1：用 @args 传参（绕开 cmd 的二次解析）
  [RakuPM] ok 22 - .ps1：有 try 块
  [RakuPM] ok 23 - .ps1：捕获 Win32Exception —— raku 不在 PATH 时 & 抛的就是它
  [RakuPM] ok 24 - .ps1：显式传前缀（单引号串，不做插值）
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-failure-nojson.t
  [RakuPM] ok 1 - JSON 缺失时，内置兜底规则仍识别 Log::Async 12-context（Windows）
  [RakuPM] ok 2 - JSON 缺失时，非 Log::Async 包仍不识别
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-test-failure.t
  [RakuPM] ok 1 - Log::Async 12-context 的 Windows 失败特征被正确识别（真实双反斜杠形态，仅 Windows）
  [RakuPM] ok 2 - Log::Async 12-context（理想单反斜杠形态）也能识别
  [RakuPM] ok 3 - 非 12-context 测试文件不识别
  [RakuPM] ok 4 - 非 Log::Async 包不识别
  [RakuPM] ok 5 - 通用语法错误不识别为已知失败
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-windows-failures-data.t
  [RakuPM] ok 1 - 数据文件存在且可读
  [RakuPM] ok 2 - 规则数组非空
  [RakuPM] ok 3 - 含 Log::Async 规则
  [RakuPM] ok 4 - Log::Async 规则按测试文件名前缀 12-context 过滤
  [RakuPM] ok 5 - Log::Async 规则含失败特征子串列表
  [RakuPM] ok 6 - 含 Windows 反斜杠形态
  [RakuPM] ok 7 - 含正斜杠形态
  [RakuPM] ok 8 - 规则 Log::Async 有 name
  [RakuPM] ok 9 - 规则 Log::Async 有 contains 子串列表
  [RakuPM] 1..9
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ledger.t
  [RakuPM] ok 1 - 未写入前 exists 为假
  [RakuPM] ok 2 - 不存在时 entries 返回空
  [RakuPM] ok 3 - 未装过的包版本列表为空
  [RakuPM] ok 4 - 未装过的包激活版本是 Str 空值
  [RakuPM] ok 5 - 未装过的包提交号为空串
  [RakuPM] ok 6 - modify 在条目不存在时新建
  [RakuPM] ok 7 - 新建条目的激活版本正确
  [RakuPM] ok 8 - modify 对已存在条目是就地更新（不新增）
  [RakuPM] ok 9 - 更新后激活版本跟着变
  [RakuPM] ok 10 - 第二个包被追加
  [RakuPM] ok 11 - modify-existing 对不存在的条目返回 False
  [RakuPM] ok 12 - modify-existing 不会凭空造出条目
  [RakuPM] ok 13 - modify-existing 对已存在条目返回 True
  [RakuPM] ok 14 - modify-existing 的修改已落盘
  [RakuPM] ok 15 - installed-versions 按 semver 升序（0.9.2 在 0.13.0 之前）
  [RakuPM] ok 16 - installed-version 取 semver 最高（不是字典序最高 0.9.2）
  [RakuPM] ok 17 - versions-of(%entry) 同样走 semver 排序
  [RakuPM] ok 18 - versions-of 兼容只有 version 字段的老条目
  [RakuPM] ok 19 - git 提交号可写可读
  [RakuPM] ok 20 - remove(:version) 只去掉指定版本
  [RakuPM] ok 21 - 去掉低版本后激活版本仍是 2.0
  [RakuPM] ok 22 - 版本全被去掉后整条移除
  [RakuPM] ok 23 - remove 无版本参数时整包移除
  [RakuPM] ok 24 - remove 不误伤别的包
  [RakuPM] ok 25 - 账本落盘是 JSON 对象行
  [RakuPM] ok 26 - 落盘内容含预期字段
  [RakuPM] ok 27 - 损坏账本报「解析失败」（可读）
  [RakuPM] ok 28 - 报错里带上账本路径（便于定位）
  [RakuPM] ok 29 - modify 自动写死主键 name（调用方漏设也不会写出无主键条目）
  [RakuPM] ok 30 - 再次 modify 同名校验为主键命中，不产生重影条目
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-index-cache.t
  [RakuPM] ok 1 - 首次查询：仓库里有 Alpha
  [RakuPM] ok 2 - Alpha 版本正确
  [RakuPM] ok 3 - （前置）磁盘上已放入 Beta 目录
  [RakuPM] ok 4 - 缓存生效：新增的 Beta 在 refresh 之前不可见
  [RakuPM] ok 5 - 缓存里的 Alpha 仍在
  [RakuPM] ok 6 - refresh 之后 Beta 可见（缓存被清掉重扫）
  [RakuPM] ok 7 - refresh 之后 Alpha 仍在
  [RakuPM] ok 8 - Beta 版本正确
  [RakuPM] ok 9 - find-providers 能找到 Beta
  [RakuPM] ok 10 - source-dir-for 能给出 Beta 的源码目录
  [RakuPM] ok 11 - 重复查询返回相同结果（缓存幂等）
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-repo.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 传目录 → 识别为本地仓库（已添加本地仓库 'my-dists' → /tmp/rakupm-localrepo-691612-1797120291/my-dists（优先级  \#4）
  [RakuPM] #   目录即索引：往里放「含 META6.json 的子目录」就等于收录一个发行版）
  [RakuPM] ok 2 - 配置里写入了 1 条该目录的 local 条目
  [RakuPM] ok 3 - 名字默认取目录 basename
  [RakuPM] ok 4 - 本地仓库路径存为绝对路径
  [RakuPM] ok 5 - --name 可自定义本地仓库名字
  [RakuPM] ok 6 - 重复添加会被挡住（本地仓库 'my-dists' 已在列表中（/tmp/rakupm-localrepo-691612-1797120291/my-dists））
  [RakuPM] ok 7 - 重复添加后仍然只有 1 条
  [RakuPM] ok 8 - 按路径可移除本地仓库（已移除仓库 'my-dists'）
  [RakuPM] ok 9 - 移除后条目已消失
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-skip-bad-meta.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - 坏 META 文件被跳过，正常包 Good::Pkg 仍被索引
  [RakuPM] ok 2 - 根目录坏 META 数组未被当成发行版
  [RakuPM] ok 3 - 子目录坏 META 数组未被当成发行版
  [RakuPM] ok 4 - find-providers(Good::Pkg) 命中 Good::Pkg
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/lock-file.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-691843-1797120297/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-691843-1797120297/proj.lock
  [RakuPM] ok 1 - override: install-from-dir 不抛异常
  [RakuPM] ok 2 - override: 锁落到显式 lock-path
  [RakuPM] ok 3 - override: target 内不再生成 raku-pm.lock（已外置到项目路径）
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-691843-1797120297/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-691843-1797120297/target-default/raku-pm.lock
  [RakuPM] ok 4 - default: install-from-dir 不抛异常
  [RakuPM] ok 5 - default: 锁仍在 target/raku-pm.lock
  [RakuPM] ok 6 - default: lock-path 默认等于 target/raku-pm.lock（库调用方行为不变）
  [RakuPM] ok 7 - CLI --lock-file: 退出码 0
  [RakuPM] ok 8 - CLI --lock-file: 锁落到指定路径
  [RakuPM] ok 9 - CLI --lock-file: target 内不生成锁
  [RakuPM] ok 10 - CLI cwd 默认: 退出码 0
  [RakuPM] ok 11 - CLI cwd 默认: 锁落到当前工作目录 raku-pm.lock（可提交）
  [RakuPM] ok 12 - CLI cwd 默认: target 内不生成锁
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/match.t
  [RakuPM] 1..17
  [RakuPM] ok 1 - 发行名精确 → 0
  [RakuPM] ok 2 - 发行名前缀 → 1
  [RakuPM] ok 3 - 发行名子串 → 2
  [RakuPM] ok 4 - 模块名精确 → 3
  [RakuPM] ok 5 - 模块名前缀 → 4
  [RakuPM] ok 6 - 模块名子串 → 5
  [RakuPM] ok 7 - 无命中 → 未定义（Nil）
  [RakuPM] ok 8 - 空名 + 空模块表 → 未定义（不崩）
  [RakuPM] ok 9 - 大小写不敏感
  [RakuPM] ok 10 - 名字档优先于模块名档（取最优/最小）
  [RakuPM] ok 11 - 不匹配描述文本/方法名（method）——匹配只看发行名与模块名
  [RakuPM] ok 12 - match-exact 精确发行名 → True
  [RakuPM] ok 13 - match-exact 精确模块名 → True（目录名 Web-App ≠ 模块名 Web::App）
  [RakuPM] ok 14 - match-exact 子串不命中（子串留给 search）
  [RakuPM] ok 15 - match-exact 模块名前缀不命中
  [RakuPM] ok 16 - match-any 子串命中 → True
  [RakuPM] ok 17 - match-any 无命中 → False
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/md5.t
  [RakuPM] ok 1 - RFC 1321 向量：「」
  [RakuPM] ok 2 - RFC 1321 向量：「a」
  [RakuPM] ok 3 - RFC 1321 向量：「abc」
  [RakuPM] ok 4 - RFC 1321 向量：「message digest」
  [RakuPM] ok 5 - RFC 1321 向量：「abcdefghijklmnopqrst…」
  [RakuPM] ok 6 - RFC 1321 向量：「12345678901234567890…」
  [RakuPM] ok 7 - Blob 入口与 Str 入口结果一致
  [RakuPM] ok 8 - 同输入两次结果稳定
  [RakuPM] ok 9 - native-md5-available 返回 Bool（不抛错）
  [RakuPM] ok 10 - 原生与纯 Raku 结果一致：（空串）
  [RakuPM] ok 11 - 原生与纯 Raku 结果一致：a
  [RakuPM] ok 12 - 原生与纯 Raku 结果一致：abc
  [RakuPM] ok 13 - 原生与纯 Raku 结果一致：message digest
  [RakuPM] ok 14 - 原生与纯 Raku 结果一致：raku-pmraku-pmra…
  [RakuPM] ok 15 - 原生与纯 Raku 结果一致：中文内容 · 测试
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/message.t
  [RakuPM] ok 1 - EXIT-OK = 0（成功；含无参数打印帮助这种纯查询）
  [RakuPM] ok 2 - EXIT-FAIL = 1（业务失败与用法错共用 —— 勿轻改成 2）
  [RakuPM] ok 3 - usage-die 抛出的 message 与传入逐字一致
  [RakuPM] ok 4 - fail-die 抛出的 message 与传入逐字一致
  [RakuPM] ok 5 - 环境噪音过滤：没有噪音时逐字节原样保留（过滤不是"顺手清屏"）
  [RakuPM] ok 6 - 环境噪音过滤：剥掉 rakudo 的 .pm 提示块（噪音在产品输出之后）
  [RakuPM] ok 7 - 环境噪音过滤：噪音在产品输出之前同样剥掉
  [RakuPM] ok 8 - 环境噪音过滤【不放松】：产品自己多写的一行不许被当作噪音丢掉（负面断言）
  [RakuPM] ok 9 - msg-* 不改变退出码（正常结束为 0）
  [RakuPM] ok 10 - msg-* 不写 stdout —— 正常输出流不被报错污染
  [RakuPM] ok 11 - msg-error/warn/hint 各写一行到 stderr，且【不加任何前缀】（rakudo 自身的 RAKULIB 提示已按上面的边界剥离）
  [RakuPM] ok 12 - Message 的输出不含任何 ANSI 转义（上色归 RakuPM::UI 管）
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta-definedness.t
  [RakuPM] ok 1 - 不加守卫时确实喷 string-context 警告（这就是要防的坑）
  [RakuPM] ok 2 - 警告不影响退出码（所以它很容易被忽略，只在 stderr 上刷一行）
  [RakuPM] ok 3 - 不加守卫时语义仍正确（只是吵）
  [RakuPM] ok 4 - 加上 // 兜底后完全没有 string-context 警告
  [RakuPM] ok 5 - 加了守卫仍正常退出
  [RakuPM] ok 6 - 加了守卫语义不变
  [RakuPM] ok 7 - 两种写法的判定结果一致
  [RakuPM] ok 8 - 没有任何 meta<...> 直接做字符串比较的地方（都必须先 // 兜 undefined）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta-type-errors.t
  [RakuPM] ok 1 - 正控：合法的 META6 解析成功
  [RakuPM] ok 2 - version 是数字（最常见的笔误）：抛错（JSON 里版本号忘了加引号）
  [RakuPM] ok 3 -   「version 是数字（最常见的笔误）」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 4 -   「version 是数字（最常见的笔误）」报错含「「version」」
  [RakuPM] ok 5 -   「version 是数字（最常见的笔误）」报错含「期望字符串」
  [RakuPM] ok 6 -   「version 是数字（最常见的笔误）」报错含「Rat」
  [RakuPM] ok 7 - name 是数字：抛错（名字写成了数字）
  [RakuPM] ok 8 -   「name 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 9 -   「name 是数字」报错含「「name」」
  [RakuPM] ok 10 -   「name 是数字」报错含「期望字符串」
  [RakuPM] ok 11 -   「name 是数字」报错含「Int」
  [RakuPM] ok 12 - version 是数组：抛错（照抄了别处的数组格式）
  [RakuPM] ok 13 -   「version 是数组」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 14 -   「version 是数组」报错含「「version」」
  [RakuPM] ok 15 -   「version 是数组」报错含「期望字符串」
  [RakuPM] ok 16 -   「version 是数组」报错含「Array」
  [RakuPM] ok 17 - description 是数字：抛错（描述写成数字）
  [RakuPM] ok 18 -   「description 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 19 -   「description 是数字」报错含「「description」」
  [RakuPM] ok 20 -   「description 是数字」报错含「期望字符串」
  [RakuPM] ok 21 -   「description 是数字」报错含「Int」
  [RakuPM] ok 22 - builder 是数字：抛错（builder 写成数字）
  [RakuPM] ok 23 -   「builder 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 24 -   「builder 是数字」报错含「「builder」」
  [RakuPM] ok 25 -   「builder 是数字」报错含「期望字符串」
  [RakuPM] ok 26 -   「builder 是数字」报错含「Int」
  [RakuPM] ok 27 - 缺 name：抛错（不是裸的 Type check failed）
  [RakuPM] ok 28 -   「缺 name」报错说明是「缺少必填字段」
  [RakuPM] ok 29 -   「缺 name」报错点名缺失的是「name」
  [RakuPM] ok 30 - 缺 version：抛错（不是裸的 Type check failed）
  [RakuPM] ok 31 -   「缺 version」报错说明是「缺少必填字段」
  [RakuPM] ok 32 -   「缺 version」报错点名缺失的是「version」
  [RakuPM] ok 33 - version 是 null：抛错（不是裸的 Type check failed）
  [RakuPM] ok 34 -   「version 是 null」报错说明是「缺少必填字段」
  [RakuPM] ok 35 -   「version 是 null」报错点名缺失的是「version」
  [RakuPM] ok 36 - （前提）version 写成 1.0 会抛错
  [RakuPM] ok 37 - 数值分支不回显会改变语义的字面量（1.0 的 gist 是 1，照抄会把版本改成 1）
  [RakuPM] ok 38 -   改为给出方法性提示（加一对引号），而不是让用户照抄一个值
  [RakuPM] ok 39 - 生态索引行：version 是数字同样给可读报错（不抛裸 Type check failed）
  [RakuPM] ok 40 -   报错点名数据来源（生态索引行）与条目名（便于定位到具体索引行）
  [RakuPM] ok 41 - 端到端：安装「版本号类型写错」的包 → 退出码 1
  [RakuPM] ok 42 -   stderr 里能找到出问题的文件名
  [RakuPM] ok 43 -   stderr 里能找到出问题的字段名
  [RakuPM] ok 44 -   不再把裸的 Raku 内部异常（Type check failed）甩给用户
  [RakuPM] ok 45 - resources 里的 null 元素被滤掉（不留下空串资源名）
  [RakuPM] ok 46 - 不喷 "Use of uninitialized value" 警告（修复前 Config 1.3.0 会喷）
  [RakuPM] ok 47 - （顺带）该行其余字段照常解析
  [RakuPM] ok 48 - auth 是数组形态（实测 Text::Sift4）：能解析（不回退成裸异常）
  [RakuPM] ok 49 - auth 是数组形态（实测 Text::Sift4） → 归一成「github:titsuki」
  [RakuPM] ok 50 - auth 是null 形态（实测 58 行是 "auth": null）：能解析（不回退成裸异常）
  [RakuPM] ok 51 - auth 是null 形态（实测 58 行是 "auth": null） → 归一成「unknown」
  [RakuPM] 1..51
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta6-local.t
  [RakuPM] 1..14
  [RakuPM] ok 1 - name
  [RakuPM] ok 2 - version
  [RakuPM] ok 3 - auth
  [RakuPM] ok 4 - provides 平铺为模块名列表
  [RakuPM] ok 5 - provides-module 命中
  [RakuPM] ok 6 - depends 平铺为 name => constraint
  [RakuPM] ok 7 - ver<> 内约束被正确提取
  [RakuPM] ok 8 - 无约束默认为 *
  [RakuPM] ok 9 - Local repo 识别 META6.json
  [RakuPM] ok 10 - 发行版名字取自 META6
  [RakuPM] ok 11 - 0.37.0 起 META.json 不再被当发行版识别（只有 META6.json 算数）
  [RakuPM] ok 12 - auth 写成数组时归一成字符串（不再类型检查失败）
  [RakuPM] ok 13 - 数组形态的 auth 正常参与 identity 拼接
  [RakuPM] ok 14 - depends 写成数组（含 URI:ver<0.3.8> 约束）也能解析出每个依赖
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/multi-version.t
  [RakuPM] ok 1 - store 里两个版本共存
  [RakuPM] ok 2 - store 写了 raku-pm 的 META.json
  [RakuPM] ok 3 - store 也写了 Raku 标准的 META6.json
  [RakuPM] ok 4 - META6.json 的 provides 是 模块名=>相对路径（由 lib/ 反推）
  [RakuPM] ok 5 - 路径用正斜杠（Windows 的反斜杠会让 Distribution::Path 拼错）
  [RakuPM] ok 6 - META6.json 记了发行版名
  [RakuPM] ok 7 - META6.json 记了版本
  [RakuPM] ok 8 - 加了 META6.json 后指纹校验仍通过
  [RakuPM] ok 9 - 真实存在的模块进了 provides
  [RakuPM] ok 10 - 文件不存在的模块被跳过
  [RakuPM] ok 11 - 两个版本都记为已安装
  [RakuPM] ok 12 - installed-version 取最高的那个
  [RakuPM] ok 13 - 同一发行版的多版本只占一条记录
  [RakuPM] ok 14 - 存在 CUR::Installation 的 prefix 目录
  [RakuPM] ok 15 - RAKULIB 条目带 inst \# 前缀（少了它读不到版本元数据）
  [RakuPM] ok 16 - use :ver<1.1.0> 真的拿到 1.1.0（关键：不是被激活的 2.0.0）
  [RakuPM] ok 17 - use :ver<2.0.0> 拿到 2.0.0
  [RakuPM] ok 18 - 不指定版本时拿到最高的那个
  [RakuPM] ok 19 - 范围约束 :ver<1.1+> 匹配到 2.0.0
  [RakuPM] ok 20 - 范围约束 :ver<1.0+> 匹配到 2.0.0
  [RakuPM] ok 21 - 要一个没装的版本会失败
  [RakuPM] ok 22 - 且报的是「找不到」，而不是加载了别的版本
  [RakuPM] ok 23 - 按版本卸载前：1.1.0 与 2.0.0 都在
  [RakuPM] ok 24 - 按版本卸载：2.0.0 被清掉，1.1.0 保留
  [RakuPM] ok 25 - 激活版本回落到剩余里最高的 1.1.0
  [RakuPM] ok 26 - 账本条目仍在（整包没被连根拔起）
  [RakuPM] ok 27 - 卸掉最高的 2.0.0 后，无约束 use 改加载 1.1.0
  [RakuPM] ok 28 - 不给 version：整包卸载后账本为空
  [RakuPM] ok 29 - 整包卸载后查不到任何版本
  [RakuPM] ok 30 - 卸载后 use 该模块会失败
  [RakuPM] ok 31 - 老账本（无 versions 字段）也能读出版本
  [RakuPM] ok 32 - 老账本的 installed-version 正常
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/named-arg-check.t
  [RakuPM] 1..13
  [RakuPM] ok 1 - ① 抓到 :ver（形参其实叫 :version）
  [RakuPM] ok 2 - ② 正确名字不报
  [RakuPM] ok 3 - ③ 属性名算已声明（has $.path / has $!token）
  [RakuPM] ok 4 - ④ 核心 API（run 的 :out/:err/:cwd）在白名单里
  [RakuPM] ok 5 - ⑤ Mu:D / Str:D 类型笑脸不算 colonpair
  [RakuPM] ok 6 - ⑥ RakuPM::Foo::Bar 的 :: 不算 colonpair
  [RakuPM] ok 7 - ⑦ %( ... ) 里的键豁免（Hash 字面量）
  [RakuPM] ok 8 - ⑧ 行注释里的 :ver 不报
  [RakuPM] ok 9 - ⑨ heredoc 内容里的 :nope 不报
  [RakuPM] ok 10 - ⑩ heredoc 结束后代码恢复正常（遮蔽没一路吞掉后面）
  [RakuPM] ok 11 - ⑪ 跨行签名的形参收全（:alpha/:beta 都认）
  [RakuPM] ok 12 - ⑫ 结束标记不存在时不当作 heredoc（否则会静默吞掉后面整段代码）
  [RakuPM] ok 13 - ⑬ 项目自身 0 嫌疑（工具对自己也要成立）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/named-arg-wiring.t
  [RakuPM] ok 1 - 前提：两个版本都已装
  [RakuPM] 已卸载 Wire 2.0.0
  [RakuPM] 以下 1 个包不再被任何已装包依赖（当初是作为依赖装进来的）：
  [RakuPM]   · Wire 1.1.0
  [RakuPM]   raku-pm autoremove        可以把它们一起清掉
  [RakuPM]   raku-pm autoremove --dry  只看不动
  [RakuPM] ok 2 - 按版本卸载：只清掉 2.0.0，1.1.0 保留（修复前 `:$ver` 被静默丢弃 → 两个版本全被删掉）
  [RakuPM] ok 3 - 账本条目仍在（不是把整包连根拔起）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-lib-scan.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 真实声明（注释前）被识别：zzz-real
  [RakuPM] ok 2 - 真实声明（独立行）被识别：another-real
  [RakuPM] ok 3 - POD 之后的真实声明仍被识别：after-real（状态复位）
  [RakuPM] ok 4 - 注释里的 is native('foo') 样板被忽略
  [RakuPM] ok 5 - 注释里的 is native('duckdb') 样板被忽略
  [RakuPM] ok 6 - 注释里的 is native('...') 样板被忽略
  [RakuPM] ok 7 - 行尾注释里的样板被忽略：commented-out
  [RakuPM] ok 8 - POD =begin 块里的样例被忽略：pod-foo
  [RakuPM] ok 9 - POD =begin 块里的样例被忽略：pod-duckdb
  [RakuPM] ok 10 - POD =for 缩写块里的样例被忽略：pod-bar
  [RakuPM] ok 11 - heredoc 之后（无空行）的真实声明仍被识别：heredoc-real
  [RakuPM] ok 12 - heredoc 正文里的 is native(...) 样板被忽略：heredoc-fake
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-lib.t
  [RakuPM] 1..50
  [RakuPM] ok 1 - 强制 win32
  [RakuPM] ok 2 - 强制 darwin
  [RakuPM] ok 3 - 强制 linux
  [RakuPM] ok 4 - 不指定时自动探测出三者之一
  [RakuPM] ok 5 - os-label：Windows
  [RakuPM] ok 6 - os-label：macOS
  [RakuPM] ok 7 - os-label：Linux/Unix
  [RakuPM] ok 8 - Windows：sqlite3 → sqlite3.dll（无 lib 前缀）
  [RakuPM] ok 9 - macOS：sqlite3 → libsqlite3.dylib
  [RakuPM] ok 10 - Linux：sqlite3 → libsqlite3.so
  [RakuPM] ok 11 - sqlite3 在三套系统上确实是三个不同的文件名
  [RakuPM] ok 12 - 未知库 Windows：优先不带 lib 前缀
  [RakuPM] ok 13 - 未知库 macOS：优先带 lib 前缀
  [RakuPM] ok 14 - 未知库 Linux：优先带 lib 前缀
  [RakuPM] ok 15 - 带 .so.N 的原样返回
  [RakuPM] ok 16 - 带 .dll 的原样返回
  [RakuPM] ok 17 - 空字符串没有候选
  [RakuPM] ok 18 - 纯空白没有候选
  [RakuPM] ok 19 - Ubuntu → debian 族（apt）
  [RakuPM] ok 20 - Fedora → rhel 族（dnf）
  [RakuPM] ok 21 - Arch → arch 族（pacman）
  [RakuPM] ok 22 - Alpine → alpine 族（apk）
  [RakuPM] ok 23 - openSUSE → suse 族（zypper）
  [RakuPM] ok 24 - 认不出的发行版退回泛用 linux
  [RakuPM] ok 25 - Windows 直接按系统给命令，不细分发行版
  [RakuPM] ok 26 - Linux 认不出发行版时列出各家族命令
  [RakuPM] ok 27 - 且不会误给 Windows 的安装命令
  [RakuPM] ok 28 - Windows 提示 vcpkg/choco
  [RakuPM] ok 29 - macOS 提示 brew
  [RakuPM] ok 30 - Ubuntu 提示 apt
  [RakuPM] ok 31 - Fedora 上给的是 dnf 命令而不是 apt
  [RakuPM] ok 32 - 未知库不瞎编安装命令
  [RakuPM] ok 33 - Windows 有搜索路径
  [RakuPM] ok 34 - macOS 有搜索路径
  [RakuPM] ok 35 - Linux 有搜索路径
  [RakuPM] ok 36 - Windows 搜索路径里含盘符或 Windows 系统目录
  [RakuPM] ok 37 - macOS 搜索路径是 Unix 风格绝对路径
  [RakuPM] ok 38 - Linux 搜索路径是 Unix 风格绝对路径
  [RakuPM] ok 39 - Linux 搜索路径含 Debian 系的多架构目录
  [RakuPM] ok 40 - 过滤掉长度不足的无效 PATH 条目
  [RakuPM] ok 41 - 能在搜索路径里找到库（按本系统文件名规则拼出名字）
  [RakuPM] ok 42 - installed 返回 True
  [RakuPM] ok 43 - 找不到的库返回 False
  [RakuPM] ok 44 - find 找不到时返回未定义的 IO::Path
  [RakuPM] ok 45 - check 返回每项一个结果
  [RakuPM] ok 46 - check：存在的库 found=True
  [RakuPM] ok 47 - check：缺失的库 found=False
  [RakuPM] ok 48 - check：缺失的库带安装提示
  [RakuPM] ok 49 - Distribution.native-libs 直接喂给 check
  [RakuPM] ok 50 - Windows 上两条 native 依赖都解析成 .dll 文件名
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-normalize.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - Linux：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 2 - Linux：macOS/Windows 候选被丢弃
  [RakuPM] ok 3 - macOS：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 4 - macOS：Linux/Windows 候选被丢弃
  [RakuPM] ok 5 - Windows：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 6 - Windows：Linux/macOS 候选被丢弃
  [RakuPM] ok 7 - 未知/无扩展名库原样保留，不被误并
  [RakuPM] ok 8 - 单一平台无关库名保持不变
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-search-path.t
  [RakuPM] ok 1 - 搜索路径非空
  [RakuPM] ok 2 - 搜索路径没有重复项
  [RakuPM] ok 3 - 搜索路径没有以分隔符结尾的（避免拼出双斜杠）
  [RakuPM] ok 4 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] ok 5 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/p1-readonly-cmds.t
  [RakuPM] ok 1 - outdated 退出码 0
  [RakuPM] ok 2 - outdated 在空前缀下给出明确结论
  [RakuPM] ok 3 - doctor 退出码 0
  [RakuPM] ok 4 - doctor 含小节：〔1/7〕RAKULIB
  [RakuPM] ok 5 - doctor 含小节：〔2/7〕PATH
  [RakuPM] ok 6 - doctor 含小节：〔3/7〕残留暂存
  [RakuPM] ok 7 - doctor 含小节：〔4/7〕账本
  [RakuPM] ok 8 - doctor 含小节：〔5/7〕运行环境
  [RakuPM] ok 9 - doctor 含小节：〔6/7〕锁文件
  [RakuPM] ok 10 - doctor 含小节：〔7/7〕作者侧凭据
  [RakuPM] ok 11 - doctor 含小节：总评
  [RakuPM] ok 12 - completions bash 退出码 0
  [RakuPM] ok 13 - bash 补全含 _raku_pm 函数
  [RakuPM] ok 14 - bash 补全含三个新命令
  [RakuPM] ok 15 - bash 补全含 update（B1：补全脚本与 %CMD_FLAGS 同一来源）
  [RakuPM] ok 16 - completions fish 退出码 0
  [RakuPM] ok 17 - fish 补全含 complete -c raku-pm
  [RakuPM] ok 18 - completions zsh 退出码 0
  [RakuPM] ok 19 - zsh 补全含 bashcompinit 引导
  [RakuPM] ok 20 - completions pwsh 退出码 0
  [RakuPM] ok 21 - pwsh 补全含 Register-ArgumentCompleter
  [RakuPM] ok 22 - completions 不支持的 shell 非 0 退出
  [RakuPM] ok 23 - 报错说明不支持的 shell
  [RakuPM] ok 24 - 别名 e 退出码 0（= env）
  [RakuPM] ok 25 - 别名 e 真的派发到 env（输出环境赋值）
  [RakuPM] ok 26 - 别名 doc 退出码 0（= doctor）
  [RakuPM] ok 27 - 别名 doc 真的派发到 doctor
  [RakuPM] ok 28 - 别名 un 无参数非 0 退出（= uninstall 的用法校验）
  [RakuPM] ok 29 - 别名 un 派发到 uninstall 的报错分支
  [RakuPM] ok 30 - bash 补全含简写别名 i / rm
  [RakuPM] ok 31 - help upgrade 退出码 0
  [RakuPM] ok 32 - help upgrade 段强调可复现提示（A8）
  [RakuPM] ok 33 - help 退出码 0（A7）
  [RakuPM] ok 34 - help 别名表列出 rdeps（= rdepends，A7）
  [RakuPM] ok 35 - help 别名表列出 gens（= generations，A7）
  [RakuPM] 1..35
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/path-safety.t
  [RakuPM] 1..85
  [RakuPM] ok 1 - 合法分量「v0.2.0」→「v0.2.0」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 2 - 合法分量「foo-bar」→「foo-bar」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 3 - 合法分量「RakuPM」→「RakuPM」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 4 - 合法分量「0.2」→「0.2」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 5 - 合法分量「A::B::C」→「A-B-C」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 6 - 合法分量「1.0.0+meta」→「1.0.0+meta」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 7 - 合法分量「JSON::Fast」→「JSON-Fast」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 8 - 合法分量「File::Temp」→「File-Temp」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 9 - 合法分量「2026.08」→「2026.08」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 10 - 单个冒号也归一到 -（避开 Windows ADS）
  [RakuPM] ok 11 - 同上（第二个真实样本）
  [RakuPM] ok 12 - 拒绝「../../evil」（相对穿越（本漏洞的原始载荷））
  [RakuPM] ok 13 -   错误信息点名原因（含「路径分隔符」）：路径分量「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 14 - 拒绝「..」（分量恰为 ..）
  [RakuPM] ok 15 -   错误信息点名原因（含「. 或 ..」）：路径分量「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 16 - 拒绝「.」（分量恰为 .）
  [RakuPM] ok 17 -   错误信息点名原因（含「. 或 ..」）：路径分量「.」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 18 - 拒绝「a/b」（内嵌正斜杠）
  [RakuPM] ok 19 -   错误信息点名原因（含「路径分隔符」）：路径分量「a/b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 20 - 拒绝「a\b」（内嵌反斜杠（Windows 分隔符））
  [RakuPM] ok 21 -   错误信息点名原因（含「路径分隔符」）：路径分量「a\b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 22 - 拒绝「C:/Windows/x」（盘符 + 绝对路径）
  [RakuPM] ok 23 -   错误信息点名原因（含「路径分隔符」）：路径分量「C:/Windows/x」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 24 - 拒绝「../../../../x/y」（多层穿越 + 嵌套）
  [RakuPM] ok 25 -   错误信息点名原因（含「路径分隔符」）：路径分量「../../../../x/y」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 26 - 拒绝「trail.」（结尾点（Windows 会静默剥掉 → 与 trail 撞车））
  [RakuPM] ok 27 -   错误信息点名原因（含「以点结尾」）：路径分量「trail.」以点结尾（Windows 会静默剥掉，与同名前缀目录冲突），拒绝
  [RakuPM] ok 28 - 拒绝「」（空串）
  [RakuPM] ok 29 -   错误信息点名原因（含「为空」）：路径分量 为空，不能作为路径分量
  [RakuPM] ok 30 - 拒绝「   」（纯空白）
  [RakuPM] ok 31 -   错误信息点名原因（含「为空」）：路径分量 为空，不能作为路径分量
  [RakuPM] ok 32 - Windows 保留字符「>」编码成「%3E」（不拒绝，理由见上）
  [RakuPM] ok 33 - Windows 保留字符「%」编码成「%25」（不拒绝，理由见上）
  [RakuPM] ok 34 - Windows 保留字符「<」编码成「%3C」（不拒绝，理由见上）
  [RakuPM] ok 35 - Windows 保留字符「"」编码成「%22」（不拒绝，理由见上）
  [RakuPM] ok 36 - Windows 保留字符「?」编码成「%3F」（不拒绝，理由见上）
  [RakuPM] ok 37 - Windows 保留字符「|」编码成「%7C」（不拒绝，理由见上）
  [RakuPM] ok 38 - Windows 保留字符「*」编码成「%2A」（不拒绝，理由见上）
  [RakuPM] ok 39 - 版本占位符 1.0* → 1.0%2A
  [RakuPM] ok 40 - v<1> → v%3C1%3E
  [RakuPM] ok 41 - 多个保留字符逐个编码
  [RakuPM] ok 42 - 单射性：上述 12 个不同输入没有任何一对撞车（含 `_` 类样本）
  [RakuPM] ok 43 - 输出个数 == 输入个数（编码没有把两个输入合并成一个）
  [RakuPM] ok 44 - 「*」与字面量「%2A」映射到不同结果（这就是 % 必须一起编码的原因）
  [RakuPM] ok 45 - assert-under：子路径在根内 → 通过
  [RakuPM] ok 46 - assert-under：等于根本身 → 通过
  [RakuPM] ok 47 - assert-under：根之外的路径 → die
  [RakuPM] ok 48 - assert-under：同前缀兄弟目录（contain-elsewhere vs contain）→ die（不能只比裸前缀）
  [RakuPM] ok 49 - 正控：合法 name/version（Legit::Mod 1.0.0）安装成功
  [RakuPM] ok 50 - 正控：内容确实落进了 <target>/store/<name>/<version>（证明安装链走到了拼路径那一步）
  [RakuPM] ok 51 - 正控：只有预期的目录，父目录无额外条目
  [RakuPM] ok 52 - 版本号是占位符 `*` 的发行版装得成（修复前在 Windows 上报 Invalid argument）
  [RakuPM] ok 53 - 它落在编码后的目录 store/WinStar/%2A 下，且 store 里没有别的版本目录
  [RakuPM] ok 54 - 发行版内容确实落进了那个编码目录（lib/ + META.json 都在，不是只建了个空壳）
  [RakuPM] ok 55 - 端到端拒绝：name 相对穿越（../../evil / 1.0.0）
  [RakuPM] ok 56 -   拒绝原因可读（不是内部异常）：发行版名「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 57 -   旧实现的逃逸落点不存在：e2e/n-rel/evil（name 相对穿越）
  [RakuPM] ok 58 - 端到端拒绝：name 恰为 ..（.. / 1.0.0）
  [RakuPM] ok 59 -   拒绝原因可读（不是内部异常）：发行版名「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 60 -   旧实现的逃逸落点不存在：e2e/n-dot/tgt/1.0.0（name 恰为 ..）
  [RakuPM] ok 61 - 端到端拒绝：name 内嵌 /（嵌套目录）（a/b / 1.0.0）
  [RakuPM] ok 62 -   拒绝原因可读（不是内部异常）：发行版名「a/b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 63 -   旧实现的逃逸落点不存在：e2e/n-slash/tgt/store/a（name 内嵌 /（嵌套目录））
  [RakuPM] ok 64 - 端到端拒绝：name 多层穿越（../../../../deep / 1.0.0）
  [RakuPM] ok 65 -   拒绝原因可读（不是内部异常）：发行版名「../../../../deep」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 66 -   旧实现的逃逸落点不存在：deep（name 多层穿越）
  [RakuPM] ok 67 - 端到端拒绝：name 盘符 + 绝对路径（C:/evil / 1.0.0）
  [RakuPM] ok 68 -   拒绝原因可读（不是内部异常）：发行版名「C:/evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 69 -   旧实现的逃逸落点不存在：e2e/n-drv/tgt/store/C-/evil（name 盘符 + 绝对路径）
  [RakuPM] ok 70 - 端到端拒绝：version 相对穿越（Victim / ../../evil）
  [RakuPM] ok 71 -   拒绝原因可读（不是内部异常）：版本号「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 72 -   旧实现的逃逸落点不存在：e2e/v-rel/tgt/evil（version 相对穿越）
  [RakuPM] ok 73 - 端到端拒绝：version 多层穿越（Victim / ../../../../vdeep）
  [RakuPM] ok 74 -   拒绝原因可读（不是内部异常）：版本号「../../../../vdeep」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 75 -   旧实现的逃逸落点不存在：e2e/vdeep（version 多层穿越）
  [RakuPM] ok 76 - 端到端拒绝：version 恰为 ..（Victim / ..）
  [RakuPM] ok 77 -   拒绝原因可读（不是内部异常）：版本号「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 78 -   旧实现的逃逸落点不存在：e2e/v-dot/tgt/store/META.json（version 恰为 ..）
  [RakuPM] ok 79 - 所有推算出的逃逸落点都不存在（祖先目录未被污染）
  [RakuPM] ok 80 - Store.path-for(name) 净化 → 恶意 name 直接 die
  [RakuPM] ok 81 -   报错点名路径穿越：发行版名「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 82 - Store.path-for(version) 也净化（修复前 version 完全没处理）
  [RakuPM] ok 83 -   报错点名是【版本号】这个分量：版本号「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 84 - Store.path-for 对合法输入映射不变（历史条目路径不变）
  [RakuPM] ok 85 - lib/ 里没有 `subst('::', '-')` 直接拼路径的旧惯用法（一切路径分量必须走 path-component）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/pin.t
  [RakuPM] ok 1 - 不 pin 时传递依赖 Foo 取最新 2.0
  [RakuPM] ok 2 - pin 让传递依赖 Foo 选到非最新版 1.0
  [RakuPM] ok 3 - 顶层 pin 让 Foo 选到 1.0 而非最新 2.0
  [RakuPM] ok 4 - 依赖方要 2.0 时，pin 1.0 仍然优先（钉版优先级最高）
  [RakuPM] ok 5 - pin 到不存在的版本 → 报错找不到该模块
  [RakuPM] ok 6 - 报错点名模块 Foo
  [RakuPM] ok 7 - 报错带上被钉的版本 9.9
  [RakuPM] ok 8 - A(要3.0) 与 B(要4.0) 不 pin 时冲突
  [RakuPM] ok 9 - pin 统一互斥约束：两条都被覆盖成 =2.0，选到 2.0、不冲突
  [RakuPM] ok 10 - pin 格式错误导致非 0 退出
  [RakuPM] ok 11 - pin 格式错误给出明确报错
  [RakuPM] ok 12 - pin 用在不支持的命令上被拒
  [RakuPM] ok 13 - pin 用在不支持的命令上提示未知选项
  [RakuPM] 1..13
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/platform-centralized.t
  [RakuPM] ok 1 - lib/ 里除 Platform 外没有直接使用 $*DISTRO / $*KERNEL 的地方
  [RakuPM] ok 2 - RakuPM::Platform 存在
  [RakuPM] ok 3 - Platform 自己确实在读 $*DISTRO（否则本检查形同虚设）
  [RakuPM] ok 4 - Platform 也在读 $*KERNEL（by-kernel.name 用）
  [RakuPM] ok 5 - NativeLib 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 6 - Client 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 7 - Distribution 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 8 - Installer 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 9 - Client/Tester 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 10 - Client/Query 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 11 - Client/SelfManager 通过 use RakuPM::Platform 取平台信息
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/platform.t
  [RakuPM] ok 1 - 遮蔽 $*DISTRO 生效：name=win32（不生效则本文件全部假绿）
  [RakuPM] ok 2 - os-key() 跟随遮蔽 → win32
  [RakuPM] ok 3 - 遮蔽 $*DISTRO 生效：name=darwin（不生效则本文件全部假绿）
  [RakuPM] ok 4 - os-key() 跟随遮蔽 → darwin
  [RakuPM] ok 5 - 遮蔽 $*DISTRO 生效：name=linux（不生效则本文件全部假绿）
  [RakuPM] ok 6 - os-key() 跟随遮蔽 → linux
  [RakuPM] ok 7 - [win32] os-label()
  [RakuPM] ok 8 - [win32] 环境变量目录分隔符
  [RakuPM] ok 9 - [win32] exec-suffixes 按 PATHEXT 给出多个候选
  [RakuPM] ok 10 - [win32] exec-suffixes 不含无扩展名（cmd 不会执行这种文件）
  [RakuPM] ok 11 - [win32] 通用库文件名规则
  [RakuPM] ok 12 - [win32] is-windows()
  [RakuPM] ok 13 - [win32] is-macos()
  [RakuPM] ok 14 - [win32] is-linux()
  [RakuPM] ok 15 - [win32] which/where
  [RakuPM] ok 16 - [win32] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 17 - [win32] 库搜索路径非空
  [RakuPM] ok 18 - [win32] 搜索路径含 C:/Windows/System32（完全相等）
  [RakuPM] ok 19 - [win32] 搜索路径无垃圾条目
  [RakuPM] ok 20 - [win32] 搜索路径已去重
  [RakuPM] ok 21 - [win32] 搜索路径已去尾部斜杠
  [RakuPM] ok 22 - [win32] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 23 - [win32] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 24 - [win32] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 25 - [win32] NativeLib.search-paths 非空
  [RakuPM] ok 26 - [darwin] os-label()
  [RakuPM] ok 27 - [darwin] 环境变量目录分隔符
  [RakuPM] ok 28 - [darwin] exec-suffixes 只有无扩展名
  [RakuPM] ok 29 - [darwin] 通用库文件名规则
  [RakuPM] ok 30 - [darwin] is-windows()
  [RakuPM] ok 31 - [darwin] is-macos()
  [RakuPM] ok 32 - [darwin] is-linux()
  [RakuPM] ok 33 - [darwin] which/where
  [RakuPM] ok 34 - [darwin] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 35 - [darwin] 库搜索路径非空
  [RakuPM] ok 36 - [darwin] 搜索路径含 /opt/homebrew/lib（完全相等）
  [RakuPM] ok 37 - [darwin] 搜索路径无垃圾条目
  [RakuPM] ok 38 - [darwin] 搜索路径已去重
  [RakuPM] ok 39 - [darwin] 搜索路径已去尾部斜杠
  [RakuPM] ok 40 - [darwin] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 41 - [darwin] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 42 - [darwin] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 43 - [darwin] NativeLib.search-paths 非空
  [RakuPM] ok 44 - [linux] os-label()
  [RakuPM] ok 45 - [linux] 环境变量目录分隔符
  [RakuPM] ok 46 - [linux] exec-suffixes 只有无扩展名
  [RakuPM] ok 47 - [linux] 通用库文件名规则
  [RakuPM] ok 48 - [linux] is-windows()
  [RakuPM] ok 49 - [linux] is-macos()
  [RakuPM] ok 50 - [linux] is-linux()
  [RakuPM] ok 51 - [linux] which/where
  [RakuPM] ok 52 - [linux] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 53 - [linux] 库搜索路径非空
  [RakuPM] ok 54 - [linux] 搜索路径含 /usr/lib（完全相等）
  [RakuPM] ok 55 - [linux] 搜索路径无垃圾条目
  [RakuPM] ok 56 - [linux] 搜索路径已去重
  [RakuPM] ok 57 - [linux] 搜索路径已去尾部斜杠
  [RakuPM] ok 58 - [linux] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 59 - [linux] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 60 - [linux] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 61 - [linux] NativeLib.search-paths 非空
  [RakuPM] ok 62 - 显式 --os=linux 覆盖当前平台
  [RakuPM] ok 63 - --os=linux --distro=ubuntu → debian 族
  [RakuPM] ok 64 - 显式 os 决定分隔符
  [RakuPM] ok 65 - 显式 os=win32 → 分号
  [RakuPM] ok 66 - 误传 Promise（没有 .kill）立刻抛错，不会被静默吞掉
  [RakuPM] ok 67 - Unix 分支调 Proc.kill(9)（SIGKILL）
  [RakuPM] ok 68 - Windows 分支不调 Proc.kill（走 taskkill）
  [RakuPM] ok 69 - 拿到子进程 PID（kill-tree 的 Windows 分支要用）
  [RakuPM] ok 70 - 长睡子进程被杀掉了（20 秒内退出）
  [RakuPM] ok 71 - kill-tree 见效很快（0s，远小于 3600s）
  [RakuPM] ok 72 - Windows → win32
  [RakuPM] ok 73 - macOS → darwin
  [RakuPM] ok 74 - osx → darwin
  [RakuPM] ok 75 - linux → linux
  [RakuPM] ok 76 - auto → 交回自动探测
  [RakuPM] ok 77 - 不认识 → 交回自动探测
  [RakuPM] ok 78 - 不认识的值回落到本机（不静默判错）
  [RakuPM] ok 79 - 全部遮蔽块结束后，os-key() 回到本机真实平台
  [RakuPM] ok 80 - 已知库 sqlite3 有 win32 候选
  [RakuPM] ok 81 - 已知库 sqlite3 有 darwin 候选
  [RakuPM] ok 82 - 已知库 sqlite3 有 linux 候选
  [RakuPM] ok 83 - 已知库 openssl 有 win32 候选
  [RakuPM] ok 84 - 已知库 openssl 有 darwin 候选
  [RakuPM] ok 85 - 已知库 openssl 有 linux 候选
  [RakuPM] ok 86 - 已知库 zlib 有 win32 候选
  [RakuPM] ok 87 - 已知库 zlib 有 darwin 候选
  [RakuPM] ok 88 - 已知库 zlib 有 linux 候选
  [RakuPM] ok 89 - Windows：exec-suffixes 给出多个候选
  [RakuPM] ok 90 - Windows：候选里【不含】无扩展名（cmd 不会执行这种文件）
  [RakuPM] ok 91 - Windows：.exe 优先于 .bat（按 PATHEXT）
  [RakuPM] ok 92 - Unix：只有无扩展名一种候选
  [RakuPM] ok 93 - Windows：三份并存时选 .exe（这解释「升级了却还是旧版」）
  [RakuPM] ok 94 - Unix：选无扩展名那份（bash wrapper）
  [RakuPM] ok 95 - Windows：没有 .exe 时落到 .bat
  [RakuPM] ok 96 - 临时目录已清理
  [RakuPM] 1..96
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prefix-isolation.t
  [RakuPM] 1..20
  [RakuPM] ok 1 - 自定义前缀：promote-bin 自动为假（不会往全局 site/bin 写）
  [RakuPM] ok 2 - 自定义前缀：这个判定真的传到了 Installer（不只是 Client 上的一个字段）
  [RakuPM] ok 3 - 显式 :promote-bin(True) 能覆盖自动判定（否则就没法回到 zef 行为）
  [RakuPM] ok 4 - 默认前缀 + 显式关：同样尊重显式值（--no-promote-bin 那条路）
  [RakuPM] ok 5 - 自定义前缀 + 写命令：正常执行（提示不阻断）
  [RakuPM] ok 6 - 如实告知「前缀非默认」
  [RakuPM] ok 7 - 告知该把哪个 bin 目录放进 PATH（给的是前缀自己的，不是全局 site/bin）
  [RakuPM] ok 8 - 告知想回到 zef 行为该加什么旗标（不让人猜）
  [RakuPM] ok 9 - --no-promote-bin 被接受
  [RakuPM] ok 10 - 用户显式要求关掉时不再重复提示（同一件事说第二遍是噪音）
  [RakuPM] ok 11 - 两个互斥旗标同时给 → 非 0 退出
  [RakuPM] ok 12 - 报错说明「互斥」（而不是静默挑一个）
  [RakuPM] ok 13 - --target 不带值 → 非 0 退出（不静默回落默认前缀）
  [RakuPM] ok 14 - 报错给出正确写法
  [RakuPM] ok 15 - env 带 ~ 前缀正常执行
  [RakuPM] ok 16 - 拿到 RAKULIB 那一行
  [RakuPM] ok 17 - ~ 已展开（没有残留字面 `~`）
  [RakuPM] ok 18 - 展开成了 $HOME 下的路径
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · PromoProbe:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-prefix-iso-703580/src
  [RakuPM] ==> 存入存储：PromoProbe 1.0 (54a31fd7)
  [RakuPM] ==> 已暂存 PromoProbe 1.0（待整链通过后晋升）
  [RakuPM] ==> bin/rakupm-promo-probe-703580 ← 复制
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-prefix-iso-703580/tgt-real/raku-pm.lock
  [RakuPM] ok 19 - 正控：bin wrapper 确实落进了自己的前缀 <前缀>/bin/
  [RakuPM] ok 20 - 自定义前缀装包后，全局 site/bin（/tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/share/perl6/site/bin）里没有该 wrapper
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prefix.t
  [RakuPM] 1..21
  [RakuPM] ok 1 - 默认前缀 = ~/.raku-pm
  [RakuPM] ok 2 - 默认前缀被判为「默认」（自反）
  [RakuPM] ok 3 - 临时目录不是默认前缀
  [RakuPM] ok 4 - 尾部多一个斜杠仍算默认前缀
  [RakuPM] ok 5 - 分隔符写成正斜杠仍算默认前缀
  [RakuPM] ok 6 - Unix：大小写不同是不同前缀
  [RakuPM] ok 7 - 都不给 → 默认前缀
  [RakuPM] ok 8 - 空串等同没给（不会解析成当前目录）
  [RakuPM] ok 9 - 纯空白同样等同没给
  [RakuPM] ok 10 - 只给 RAKUPM_TARGET → 用它
  [RakuPM] ok 11 - --target 优先于 RAKUPM_TARGET
  [RakuPM] ok 12 - --target=~/x 展开成 $HOME/x（修复前会建一个字面叫 `~` 的目录）
  [RakuPM] ok 13 - 展开结果里不该再残留 `~`
  [RakuPM] ok 14 - 默认前缀 → 装完写全局 site/bin（保持 zef 同款「装完即用」）
  [RakuPM] ok 15 - 自定义前缀 → 不写全局 site/bin（不污染整机环境）
  [RakuPM] ok 16 - canonical 折掉多余与尾部斜杠
  [RakuPM] ok 17 - 根 / 被认出
  [RakuPM] ok 18 - 多个斜杠同样认作根（canonical 折叠后是 /）
  [RakuPM] ok 19 - Windows 盘根 C:\ 被认出
  [RakuPM] ok 20 - 裸盘符 c: 被认出 —— 必须在 normalize 之前判，否则会被绝对化成 <cwd>/c: 而漏掉
  [RakuPM] ok 21 - 正常前缀目录不是根
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/provides-scan.t
  [RakuPM] ok 1 - scan-provides：扫出全部模块（含多级目录与 .pm6 / .pm 老包），顺序稳定
  [RakuPM] ok 2 - scan-provides：.rakudoc 是文档，不算模块
  [RakuPM] ok 3 - scan-provides：跳过 .precomp（Rakudo 加载时生成的派生字节码）
  [RakuPM] ok 4 - scan-provides：跳过以 . 开头的目录段（.hidden）
  [RakuPM] ok 5 - scan-provides：非模块扩展名（README.md）不算
  [RakuPM] ok 6 - provides-with-paths：Foo → lib/Foo.rakumod
  [RakuPM] ok 7 - provides-with-paths：Foo::Bar → lib/Foo/Bar.rakumod
  [RakuPM] ok 8 - provides-with-paths：.pm6 老包也认
  [RakuPM] ok 9 - provides-with-paths：.pm 老包也认（0.87.1 补的第三个扩展名）
  [RakuPM] ok 10 - provides-with-paths：多级目录用正斜杠
  [RakuPM] ok 11 - provides-with-paths：.rakudoc 不进 provides（0.37.3 的 C 修复规则没丢）
  [RakuPM] ok 12 - provides-with-paths：文件不存在的模块直接跳过
  [RakuPM] ok 13 - 往返一致：scan-provides 的每个模块都能在 provides-with-paths 里找到路径
  [RakuPM] ok 14 - scan-provides：lib/ 不存在 → 空列表（不崩）
  [RakuPM] ok 15 - provides-with-paths：lib/ 不存在 → 空 Hash（不崩）
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prune-other-versions.t
  [RakuPM] ok 1 - prune 前：三个版本都记为已安装
  [RakuPM] ok 2 - prune 前：1.0.0 可加载
  [RakuPM] ok 3 - prune 前：2.0.0 可加载
  [RakuPM] ok 4 - prune 前：3.0.0 可加载
  [RakuPM] ok 5 - prune 后：账本 versions[] 只剩 keep 版本 3.0.0
  [RakuPM] ok 6 - prune 后：激活版本字段同步为 3.0.0
  [RakuPM] ok 7 - store：1.0.0 快照已删除
  [RakuPM] ok 8 - store：2.0.0 快照已删除
  [RakuPM] ok 9 - store：3.0.0 快照保留
  [RakuPM] ok 10 - prune 后：无约束 use 拿到 3.0.0
  [RakuPM] ok 11 - prune 后：use :ver<1.0.0> 失败（已从 CUR 摘掉）
  [RakuPM] ok 12 - prune 后：1.0.0 报「找不到」
  [RakuPM] ok 13 - prune 后：use :ver<2.0.0> 失败（已从 CUR 摘掉）
  [RakuPM] ok 14 - 已无旧版本时再调用 prune 是 no-op 不报错
  [RakuPM] 1..14
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/query-commands.t
  [RakuPM] 1..14
  [RakuPM] Demo-Pkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] +------+-------------------------+
  [RakuPM] | 描述 | 演示包，依赖 JSON::Fast |
  [RakuPM] | 作者 | demo:raku               |
  [RakuPM] +------+-------------------------+
  [RakuPM] 提供模块（1）：
  [RakuPM]   · Demo::Pkg
  [RakuPM] 运行时依赖（1）：
  [RakuPM]   · JSON::Fast
  [RakuPM] （要看源码目录：raku-pm look Demo-Pkg；要开浏览器：raku-pm browse Demo-Pkg）
  [RakuPM] ok 1 - show-info 正常执行、不抛异常
  [RakuPM] ok 2 - info 打印身份
  [RakuPM] ok 3 - info 打印提供的模块
  [RakuPM] ok 4 - info 打印依赖段
  [RakuPM] ok 5 - info 打印具体依赖 JSON::Fast
  [RakuPM] ok 6 - info(MetaPkg) 打印身份
  [RakuPM] ok 7 - info 打印许可证（来自 raw-row）
  [RakuPM] ok 8 - info 打印 source-url（来自 raw-row）
  [RakuPM] ok 9 - info 打印 support.source（来自 raw-row）
  [RakuPM] ok 10 - browse 对缺 source-url 的包明确说明无法打开（不静默、不崩）
  [RakuPM] ok 11 - locate 对不存在的模块明确说明找不到（不崩）
  [RakuPM] ok 12 - smoke 打印汇总行
  [RakuPM] ok 13 - smoke 统计到通过的包
  [RakuPM]   ⊘ 跳过 仓库里根本没有的包::ZZZ（仓库里找不到，无法取源码）
  [RakuPM] ok 14 - smoke 对取不到源码的包跳过并正常汇总（不崩）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/query-installed-store.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.9.2>:auth<demo>   ← 本地目录: /tmp/rakupm-query-705697-1797120485/Dual-0.9.2-src
  [RakuPM] ==> 存入存储：Dual 0.9.2 (f135bec6)
  [RakuPM] ==> 已暂存 Dual 0.9.2（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-705697-1797120485/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.13.0>:auth<demo>   ← 本地目录: /tmp/rakupm-query-705697-1797120485/Dual-0.13.0-src
  [RakuPM] ==> 存入存储：Dual 0.13.0 (148562cd)
  [RakuPM] ==> 已暂存 Dual 0.13.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-705697-1797120485/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Lone:ver<1.2.3>:auth<demo>   ← 本地目录: /tmp/rakupm-query-705697-1797120485/Lone-1.2.3-src
  [RakuPM] ==> 存入存储：Lone 1.2.3 (57126e46)
  [RakuPM] ==> 已暂存 Lone 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-705697-1797120485/t/raku-pm.lock
  [RakuPM] ok 1 - installed 退出码 0
  [RakuPM] ok 2 - installed：列出 Dual 0.13.0
  [RakuPM] ok 3 - installed：列出 Dual 0.9.2（多版本全列）
  [RakuPM] ok 4 - installed：列出 Lone
  [RakuPM] ok 5 - installed <模块> 退出码 0
  [RakuPM] ok 6 - installed <模块>：只查 Dual
  [RakuPM] ok 7 - installed <模块>：激活版本（最高）标 *
  [RakuPM] ok 8 - installed <模块>：两个版本都列出
  [RakuPM] ok 9 - installed <模块>：不列出其它包
  [RakuPM] ok 10 - installed <模块>：显示来源列
  [RakuPM] ok 11 - installed <不存在> 退出码 0
  [RakuPM] ok 12 - installed <不存在>：提示未安装
  [RakuPM] ok 13 - store 退出码 0
  [RakuPM] ok 14 - store：列出 Dual 0.13.0
  [RakuPM] ok 15 - store：列出 Dual 0.9.2
  [RakuPM] ok 16 - store：显示版本目录完整路径（/tmp/rakupm-query-705697-1797120485/t/store/Dual/0.13.0）
  [RakuPM] ok 17 - store <模块> 退出码 0
  [RakuPM] ok 18 - store <模块>：标题带模块名
  [RakuPM] ok 19 - store <模块>：列出低版本
  [RakuPM] ok 20 - store <模块>：激活版本标 *
  [RakuPM] ok 21 - store <模块>：不列出其它包
  [RakuPM] ok 22 - store <模块>：低版本也带完整路径
  [RakuPM] ok 23 - store <不存在> 退出码 0
  [RakuPM] ok 24 - store <不存在>：提示没有
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/rakulib-shadow.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - 1) 链上无 RakuPM：静默
  [RakuPM] ok 2 - 2) 单一版本：静默
  [RakuPM] ok 3 - 3) 同版散落多仓库：静默
  [RakuPM] ok 4 - 4) 跨仓库多版本：打印警告
  [RakuPM] ok 5 - 4) 警告含当前版本号
  [RakuPM] ok 6 - 4) 警告含被遮蔽的旧版本号
  [RakuPM] ok 7 - 5) FileSystem 仓库被排除，不误报
  [RakuPM] ok 8 - 6) 单仓库内多版本：静默（CUR 取最高，无害）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/reinstall.t
  [RakuPM] 1..21
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] ok 1 - install RePkg 成功（不抛）
  [RakuPM] ok 2 - 装完后账本里 RePkg 恰一条
  [RakuPM] ok 3 - 装上的版本是 1.0.0
  [RakuPM] ==> 重装 RePkg:ver<1.0.0>
  [RakuPM] 已卸载 RePkg 1.0.0
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] ✓ 重装完成：RePkg（1 个版本）
  [RakuPM] ok 4 - reinstall 已装包不抛异常
  [RakuPM] ok 5 - reinstall 后账本仍恰一条 RePkg
  [RakuPM] ok 6 - reinstall 后版本仍是 1.0.0（未被解析成升级）
  [RakuPM] ok 7 - reinstall --dry 不抛异常
  [RakuPM] ok 8 - reinstall --dry 打印重装计划（含「重装」字样）
  [RakuPM] ok 9 - reinstall --dry 后仍已装（dry 没真正卸载）
  [RakuPM] ok 10 - FreshPkg 起初未安装
  [RakuPM] FreshPkg 当前未安装 —— 退化为一次全新安装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · FreshPkg:ver<0.5.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：FreshPkg 0.5.0 (fdcd1665)
  [RakuPM]   · 运行测试：FreshPkg 0.5.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 FreshPkg 0.5.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] ok 11 - reinstall 未装包退化为 install 不抛异常
  [RakuPM] ok 12 - 退化 install 后 FreshPkg 落入账本
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 1.0.0 (e77ef466)
  [RakuPM]   · 运行测试：DuoPkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<2.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 2.0.0 (71fe69c9)
  [RakuPM]   · 运行测试：DuoPkg 2.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 2.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] ok 13 - DuoPkg 两个版本都装好
  [RakuPM] ok 14 - reinstall :ver<2.0.0> 重装了 2.0.0
  [RakuPM] ok 15 - B2 修复后：reinstall :ver<2.0.0> 不再重装 1.0.0（之前会全部重装）
  [RakuPM] ok 16 - reinstall 后两个版本仍在（只重装匹配的）
  [RakuPM] ok 17 - FreshPkg2 起初未安装
  [RakuPM] FreshPkg2 当前未安装 —— 退化为一次全新安装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · FreshPkg2:ver<0.6.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：FreshPkg2 0.6.0 (6df4878b)
  [RakuPM]   · 运行测试：FreshPkg2 0.6.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 FreshPkg2 0.6.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-707244-1797120505/target/raku-pm.lock
  [RakuPM] ok 18 - reinstall 未装包 + :version("")（CLI 修复前的兜底形态）不抛异常
  [RakuPM] ok 19 - 空串 version 走退化 install 后仍落入账本
  [RakuPM] ok 20 - 装的是仓库里那个版本（修复前会因"= "约束而报「找不到模块」）
  [RakuPM] ok 21 - 调 install/reinstall 时 version 的兜底值不是空串（须与 install 一致用未定义 Str）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/repositories-default.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 默认索引为 zef + cpan + rea + 本地
  [RakuPM] ok 2 - zef 是第一个默认索引
  [RakuPM] ok 3 - local 在默认列表末尾
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resolve-provides.t
  [RakuPM] 1..24
  [RakuPM] ok 1 - MemRepo：只挑真正提供该模块的版本（DBIish 0.6.8 被排除）
  [RakuPM] ok 2 - MemRepo：正主发行版胜出
  [RakuPM] ok 3 - MemRepo：无约束时也不会被别家的 0.6.8 骗走
  [RakuPM] ok 4 - MemRepo：正主版本不满足时才退让给其他发行版
  [RakuPM] ok 5 - MemRepo：0.10 > 0.9（不是字符串比较）
  [RakuPM] ok 6 - MemRepo：互相依赖不再被判成环
  [RakuPM] ok 7 - MemRepo：自环不会让包从结果里消失
  [RakuPM] ok 8 - MemRepo：版本冲突仍然报「依赖冲突」
  [RakuPM] ok 9 - MemRepo：发行版名依赖能解析（fez 38+ → fez 43）
  [RakuPM] ok 10 - MemRepo：命中发行版 fez
  [RakuPM] ok 11 - MemRepo：版本满足 38+
  [RakuPM] ok 12 - MemRepo：依赖先于被依赖者（C<A<Root）
  [RakuPM] ok 13 - IndexedRepo：只挑真正提供该模块的版本（DBIish 0.6.8 被排除）
  [RakuPM] ok 14 - IndexedRepo：正主发行版胜出
  [RakuPM] ok 15 - IndexedRepo：无约束时也不会被别家的 0.6.8 骗走
  [RakuPM] ok 16 - IndexedRepo：正主版本不满足时才退让给其他发行版
  [RakuPM] ok 17 - IndexedRepo：0.10 > 0.9（不是字符串比较）
  [RakuPM] ok 18 - IndexedRepo：互相依赖不再被判成环
  [RakuPM] ok 19 - IndexedRepo：自环不会让包从结果里消失
  [RakuPM] ok 20 - IndexedRepo：版本冲突仍然报「依赖冲突」
  [RakuPM] ok 21 - IndexedRepo：发行版名依赖能解析（fez 38+ → fez 43）
  [RakuPM] ok 22 - IndexedRepo：命中发行版 fez
  [RakuPM] ok 23 - IndexedRepo：版本满足 38+
  [RakuPM] ok 24 - IndexedRepo：依赖先于被依赖者（C<A<Root）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resolver-core-modules.t
  [RakuPM] ok 1 - resolve(Test): 核心模块不被物化
  [RakuPM] ok 2 - resolve(Test) 不报错（无仓库也不应 die）
  [RakuPM] ok 3 - test-depends={Test} 解析后无任何待安装项
  [RakuPM] ok 4 - resolve-all( test-depends 含 Test ) 不报错
  [RakuPM] # Subtest: 找不到真实模块仍报错（核心模块跳过是精确作用）
  [RakuPM]     1..2
  [RakuPM]     ok 1 - code dies
  [RakuPM]     ok 2 - right exception type (X::AdHoc)
  [RakuPM] ok 5 - 找不到真实模块仍报错（核心模块跳过是精确作用）
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resources.t
  [RakuPM] ok 1 - 解析出的资源清单与 META6.json 一致
  [RakuPM] ok 2 - store 复制了 resources/data.txt
  [RakuPM] ok 3 - store 复制了嵌套的 resources/native/libres.bin
  [RakuPM] ok 4 - 复制的资源内容正确
  [RakuPM] ok 5 - 指纹覆盖 resources/ 后校验仍通过
  [RakuPM] ok 6 - store 的 META6.json 声明了 resources
  [RakuPM] ok 7 - 资源路径是正斜杠（反斜杠会让 CUR::Installation 拼错）
  [RakuPM] ok 8 - 安装记录正常
  [RakuPM] ok 9 - 资源内容真实落在 site/resources/ 下（物理文件存在）
  [RakuPM] ok 10 - 装完后 %?RESOURCES 能读到 data.txt 与嵌套的 libres.bin 的内容
  [RakuPM] ok 11 - 卸载后账本为空
  [RakuPM] ok 12 - 卸载后 use ResDemo 失败
  [RakuPM] ok 13 - 索引条目里的 resources 传进了 Distribution（丢了会导致激活阶段 %?RESOURCES 崩）
  [RakuPM] ok 14 - 构造出的 Distribution 上 resources 为空（模拟索引漏字段）
  [RakuPM] ok 15 - Distribution 上 resources 为空时，入库仍从源码 META6.json 补回资源声明
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/run-suite-docs.t
  [RakuPM] 1..7
  [RakuPM] ok 1 - tools/run-suite.raku 存在（回归门禁脚本不许被删）
  [RakuPM] ok 2 - 发布包内容纪律检查（check-shipped-docs）仍作为独立一行接在 check-docs 上
  [RakuPM] ok 3 - 文档纪律校验通过（退出码 0）
  [RakuPM] ok 4 - 文档纪律校验没有 FAIL 项（版本号三处一致 / provides 与 lib 互为全集）
  [RakuPM] ok 5 - 耗时小结（print-timings）仍作为独立一行被调用
  [RakuPM] ok 6 - --no-timings 既在帮助文本里、也在参数解析里（两处缺一都是坑）
  [RakuPM] ok 7 - 防漏跑检查仍作为独立一行留在调度里（未执行的用例不许变成绿灯）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-ecosystem.t
  [RakuPM] 1..5
  [RakuPM] ==> 拉取生态索引 [cpan1]：https://example.com/cpan1.json
  [RakuPM] ok 1 - search-rows 按发行名找到 Terminal::Spinners（自加载索引）
  [RakuPM] ok 2 - search-rows 大小写不敏感
  [RakuPM] ok 3 - search-rows 按发行名子串命中 JSON::Fast
  [RakuPM] ok 4 - search-rows 不按 description 命中（太广问题已修）
  [RakuPM] ok 5 - find-providers 自加载索引后按发行名反向命中
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-local.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - Local 仓库必须实现 search-rows（否则 Client.search 会静默跳过本地仓库）
  [RakuPM] ok 2 - 按发行版名能搜到本地包
  [RakuPM] ok 3 - 搜到的版本正确
  [RakuPM] ok 4 - 按 provides 的模块名也能搜到（目录名 Web-App / 模块 Web::App）
  [RakuPM] ok 5 - search 不按 description 命中（方法名被误匹配的问题已修）
  [RakuPM] ok 6 - 搜索大小写不敏感
  [RakuPM] ok 7 - 搜不到时返回空列表
  [RakuPM] ok 8 - 返回的记录含 Client.search 需要的全部字段（含相关度 _score）
  [RakuPM] ok 9 - 仓库根上的 META6.json 也被收录（单包布局）
  [RakuPM] ok 10 - 单包布局下 search 能搜到自己
  [RakuPM] ok 11 - 搜到的是根上 META6.json 的版本
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-rank.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - foo 命中全部 6 个包（名 3 档 + 模块名 3 档）
  [RakuPM] ok 2 - search 按相关度排序：名精确(0) < 名前缀(1) < 名子串(2) < 模块精确(3) < 模块前缀(4) < 模块子串(5)
  [RakuPM] ok 3 - Foo 名精确 _score=0
  [RakuPM] ok 4 - Foobar 名前缀 _score=1
  [RakuPM] ok 5 - Barfoo 名子串 _score=2
  [RakuPM] ok 6 - Qux 模块名精确 _score=3
  [RakuPM] ok 7 - Quux 模块名前缀 _score=4
  [RakuPM] ok 8 - Corge 模块名子串 _score=5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/shell-env.t
  [RakuPM] ok 1 - bash: 退出码 0
  [RakuPM] ok 2 - bash: 恰好两行赋值（无注释 / 无多余输出）
  [RakuPM] ok 3 - bash: 第 1 行是 export RAKULIB
  [RakuPM] ok 4 - bash: RAKULIB 指向 <target>/site
  [RakuPM] ok 5 - bash: 第 2 行是 export PATH
  [RakuPM] ok 6 - bash: PATH 含 <target>/bin
  [RakuPM] ok 7 - bash: PATH 把原 $PATH 接在后面
  [RakuPM] ok 8 - fish: 退出码 0
  [RakuPM] ok 9 - fish: 恰好两行赋值
  [RakuPM] ok 10 - fish: 第 1 行 set -gx RAKULIB
  [RakuPM] ok 11 - fish: RAKULIB 指向 <target>/site
  [RakuPM] ok 12 - fish: 第 2 行 set -gx PATH
  [RakuPM] ok 13 - fish: PATH 含 <target>/bin
  [RakuPM] ok 14 - pwsh: 退出码 0
  [RakuPM] ok 15 - pwsh: 恰好两行赋值
  [RakuPM] ok 16 - pwsh: 第 1 行 $env:RAKULIB
  [RakuPM] ok 17 - pwsh: RAKULIB 指向 <target>/site
  [RakuPM] ok 18 - pwsh: 第 2 行 $env:PATH
  [RakuPM] ok 19 - pwsh: PATH 含 <target>/bin
  [RakuPM] ok 20 - pwsh: PATH 把原 $env:PATH 接在后面
  [RakuPM] ok 21 - cmd: 退出码 0
  [RakuPM] ok 22 - cmd: 恰好两行赋值
  [RakuPM] ok 23 - cmd: 第 1 行 set RAKULIB
  [RakuPM] ok 24 - cmd: RAKULIB 指向 <target>/site
  [RakuPM] ok 25 - cmd: 第 2 行 set PATH
  [RakuPM] ok 26 - cmd: PATH 含 <target>/bin
  [RakuPM] ok 27 - cmd: PATH 把原 %PATH% 接在后面
  [RakuPM] ok 28 - 默认(自动识别): 退出码 0
  [RakuPM] ok 29 - 默认: 有输出
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/site-install.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · SubPkg:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-site-711049-1797120600/subdir-src
  [RakuPM] ==> 存入存储：SubPkg 1.0 (becf4af1)
  [RakuPM] ==> 已暂存 SubPkg 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-site-711049-1797120600/subdir-target/raku-pm.lock
  [RakuPM] ok 1 - CUR::Installation 认得 SubPkg（provides 路径生效）
  [RakuPM] ok 2 - CUR::Installation 里 SubPkg 的 provides 包含 Sub::Child（嵌套 hash）
  [RakuPM] ok 3 - raku -I <lib-spec> 能 use Sub::Child 并调 ping()
  [RakuPM] ok 4 - 子进程成功退出（不在编译时报"找不到模块"）
  [RakuPM] ok 5 - use 不存在的模块确实会失败（防假阳性）
  [RakuPM] ok 6 - lib/ 下所有 .rakumod 都在 META6 provides 里（缺失: 无）
  [RakuPM] 1..6
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/spec.t
  [RakuPM] ok 1 - parse(Foo::Bar)：module = Foo::Bar（不带版本）
  [RakuPM] ok 2 - parse(Foo::Bar)：ver = ''
  [RakuPM] ok 3 - parse(Foo::Bar)：auth = ''
  [RakuPM] ok 4 - parse(Foo::Bar)：api = ''
  [RakuPM] ok 5 - parse(JSON::Fast:ver<1.2.3>)：module = JSON::Fast（:ver 精确）
  [RakuPM] ok 6 - parse(JSON::Fast:ver<1.2.3>)：ver = '1.2.3'
  [RakuPM] ok 7 - parse(JSON::Fast:ver<1.2.3>)：auth = ''
  [RakuPM] ok 8 - parse(JSON::Fast:ver<1.2.3>)：api = ''
  [RakuPM] ok 9 - parse(JSON::Fast:ver<1.2.3+>)：module = JSON::Fast（:ver at-least（zef 的 +））
  [RakuPM] ok 10 - parse(JSON::Fast:ver<1.2.3+>)：ver = '1.2.3+'
  [RakuPM] ok 11 - parse(JSON::Fast:ver<1.2.3+>)：auth = ''
  [RakuPM] ok 12 - parse(JSON::Fast:ver<1.2.3+>)：api = ''
  [RakuPM] ok 13 - parse(Foo:ver<1.2.3>:auth<zef:x>)：module = Foo（ver + auth）
  [RakuPM] ok 14 - parse(Foo:ver<1.2.3>:auth<zef:x>)：ver = '1.2.3'
  [RakuPM] ok 15 - parse(Foo:ver<1.2.3>:auth<zef:x>)：auth = 'zef:x'
  [RakuPM] ok 16 - parse(Foo:ver<1.2.3>:auth<zef:x>)：api = ''
  [RakuPM] ok 17 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：module = Foo（ver + auth + api）
  [RakuPM] ok 18 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：ver = '1.2.3'
  [RakuPM] ok 19 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：auth = 'zef:x'
  [RakuPM] ok 20 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：api = '1'
  [RakuPM] ok 21 - parse(Foo@1.2.3)：module = Foo（@ 简写）
  [RakuPM] ok 22 - parse(Foo@1.2.3)：ver = '1.2.3'
  [RakuPM] ok 23 - parse(Foo@1.2.3)：auth = ''
  [RakuPM] ok 24 - parse(Foo@1.2.3)：api = ''
  [RakuPM] ok 25 - parse(Foo::Bar@1.0)：module = Foo::Bar（@ 简写 + 模块名带 ::）
  [RakuPM] ok 26 - parse(Foo::Bar@1.0)：ver = '1.0'
  [RakuPM] ok 27 - parse(Foo::Bar@1.0)：auth = ''
  [RakuPM] ok 28 - parse(Foo::Bar@1.0)：api = ''
  [RakuPM] ok 29 - parse(Foo@1.0+)：module = Foo（@ 简写 + at-least）
  [RakuPM] ok 30 - parse(Foo@1.0+)：ver = '1.0+'
  [RakuPM] ok 31 - parse(Foo@1.0+)：auth = ''
  [RakuPM] ok 32 - parse(Foo@1.0+)：api = ''
  [RakuPM] ok 33 - parse(Foo@1.2.3 \#zef:x)：module = Foo（@ver +  \#auth（Windows cmd 安全写法））
  [RakuPM] ok 34 - parse(Foo@1.2.3 \#zef:x)：ver = '1.2.3'
  [RakuPM] ok 35 - parse(Foo@1.2.3 \#zef:x)：auth = 'zef:x'
  [RakuPM] ok 36 - parse(Foo@1.2.3 \#zef:x)：api = ''
  [RakuPM] ok 37 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：module = Foo::Bar（@ver \#auth + 模块名带 :: + 复合 author）
  [RakuPM] ok 38 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：ver = '1.2.3'
  [RakuPM] ok 39 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：auth = 'cpan:JNTHN'
  [RakuPM] ok 40 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：api = ''
  [RakuPM] ok 41 - parse(Foo@1.0+ \#zef:x)：module = Foo（@ver \#auth + at-least 组合）
  [RakuPM] ok 42 - parse(Foo@1.0+ \#zef:x)：ver = '1.0+'
  [RakuPM] ok 43 - parse(Foo@1.0+ \#zef:x)：auth = 'zef:x'
  [RakuPM] ok 44 - parse(Foo@1.0+ \#zef:x)：api = ''
  [RakuPM] ok 45 - parse(Foo:api<2>)：module = Foo（只给 api）
  [RakuPM] ok 46 - parse(Foo:api<2>)：ver = ''
  [RakuPM] ok 47 - parse(Foo:api<2>)：auth = ''
  [RakuPM] ok 48 - parse(Foo:api<2>)：api = '2'
  [RakuPM] ok 49 - parse(Foo:ver<>)：module = Foo（:ver 空值 = 不指定版本）
  [RakuPM] ok 50 - parse(Foo:ver<>)：ver = ''
  [RakuPM] ok 51 - parse(Foo:ver<>)：auth = ''
  [RakuPM] ok 52 - parse(Foo:ver<>)：api = ''
  [RakuPM] ok 53 - parse(Foo:ver<>=1.0>)：module = Foo（:ver >= 运算符不被截断）
  [RakuPM] ok 54 - parse(Foo:ver<>=1.0>)：ver = '>=1.0'
  [RakuPM] ok 55 - parse(Foo:ver<>=1.0>)：auth = ''
  [RakuPM] ok 56 - parse(Foo:ver<>=1.0>)：api = ''
  [RakuPM] ok 57 - parse(Foo:ver<>1.0>)：module = Foo（:ver > 运算符不被截断）
  [RakuPM] ok 58 - parse(Foo:ver<>1.0>)：ver = '>1.0'
  [RakuPM] ok 59 - parse(Foo:ver<>1.0>)：auth = ''
  [RakuPM] ok 60 - parse(Foo:ver<>1.0>)：api = ''
  [RakuPM] ok 61 - parse(Foo:ver<>=1.0, <2.0>)：module = Foo（区间左界用 >= 也正确）
  [RakuPM] ok 62 - parse(Foo:ver<>=1.0, <2.0>)：ver = '>=1.0, <2.0'
  [RakuPM] ok 63 - parse(Foo:ver<>=1.0, <2.0>)：auth = ''
  [RakuPM] ok 64 - parse(Foo:ver<>=1.0, <2.0>)：api = ''
  [RakuPM] ok 65 - parse(  JSON::Fast:ver<1.0+>  )：module = JSON::Fast（首尾空白被 trim）
  [RakuPM] ok 66 - parse(  JSON::Fast:ver<1.0+>  )：ver = '1.0+'
  [RakuPM] ok 67 - parse(  JSON::Fast:ver<1.0+>  )：auth = ''
  [RakuPM] ok 68 - parse(  JSON::Fast:ver<1.0+>  )：api = ''
  [RakuPM] ok 69 - parse：:: 后跟非 alnum 不吃掉模块名
  [RakuPM] ok 70 - parse：未知 phaser 不吞模块名
  [RakuPM] ok 71 - parse：未知 phaser 不进结果
  [RakuPM] ok 72 - parse：未知 phaser 之后的 :ver 照常解析
  [RakuPM] ok 73 - parse：ver<>=0.1.0> 的闭合括号不与 :auth 串味
  [RakuPM] ok 74 - parse：ver 含 > 时后续 phaser 仍照常解析
  [RakuPM] ok 75 - parse：ver 含 > 时模块名仍正确
  [RakuPM] ok 76 - close-bracket-index：缺闭合括号返回未定义
  [RakuPM] ok 77 - close-bracket-index：空值仍定位到正确的 >
  [RakuPM] ok 78 - constraint-valid('1.0')：合法
  [RakuPM] ok 79 - constraint-valid('1.2.3')：合法
  [RakuPM] ok 80 - constraint-valid('0.13.0')：合法
  [RakuPM] ok 81 - constraint-valid('>=1.0')：合法
  [RakuPM] ok 82 - constraint-valid('>1.0')：合法
  [RakuPM] ok 83 - constraint-valid('<=2.0')：合法
  [RakuPM] ok 84 - constraint-valid('<2.0')：合法
  [RakuPM] ok 85 - constraint-valid('>=1.0, <2.0')：合法
  [RakuPM] ok 86 - constraint-valid('1.0+')：合法
  [RakuPM] ok 87 - constraint-valid('v1.2')：合法
  [RakuPM] ok 88 - constraint-valid('= 1.2.3')：合法
  [RakuPM] ok 89 - constraint-valid('*')：合法
  [RakuPM] ok 90 - constraint-valid('')：非法
  [RakuPM] ok 91 - constraint-valid('bar')：非法
  [RakuPM] ok 92 - constraint-valid('1.0.x')：非法
  [RakuPM] ok 93 - constraint-valid('>=abc')：非法
  [RakuPM] ok 94 - constraint-valid('foo bar')：非法
  [RakuPM] ok 95 - constraint-valid('>=')：非法
  [RakuPM] ok 96 - Distribution.parse-spec('Foo::Bar') 与 Spec.parse 委托等价
  [RakuPM] ok 97 - Distribution.parse-spec('JSON::Fast:ver<1.2.3>') 与 Spec.parse 委托等价
  [RakuPM] ok 98 - Distribution.parse-spec('Foo@1.0') 与 Spec.parse 委托等价
  [RakuPM] ok 99 - Distribution.parse-spec('Foo:ver<1.0+>:auth<zef:x>:api<1>') 与 Spec.parse 委托等价
  [RakuPM] 1..99
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-depends-fidelity.t
  [RakuPM] ok 1 - runtime.requires 结构的 depends 原样保留 ver+auth 约束
  [RakuPM] ok 2 - 反向解析 store META6：依赖版本约束正确（不是 *）
  [RakuPM] ok 3 - 数组形式 depends 原样保留完整规格串（含 auth）
  [RakuPM] ok 4 - 数组形式 depends 第二个元素保留 ver 约束
  [RakuPM] ok 5 - depends 不含裸模块名（必须带 ver 约束）
  [RakuPM] ok 6 - build-depends 原样保留完整规格串（含 ver+auth）
  [RakuPM] ok 7 - 反向解析 store META6：build-depends 版本约束正确
  [RakuPM] ok 8 - test-depends 原样保留完整规格串（含 ver+auth）
  [RakuPM] ok 9 - 反向解析 store META6：test-depends 版本约束正确
  [RakuPM] ok 10 - 嵌套 depends.build.requires 原样保留
  [RakuPM] ok 11 - 顶层 build-depends 与嵌套结构并存时各自保真
  [RakuPM] ok 12 - 顶层 test-depends 与嵌套结构并存时各自保真
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-lock.t
  [RakuPM] 1..16
  [RakuPM] ok 1 - store 多版本共存
  [RakuPM] ok 2 - 未篡改时校验通过
  [RakuPM] ok 3 - 指纹是 32 位十六进制
  [RakuPM] ok 4 - 安装 1.0.0 并激活
  [RakuPM] ok 5 - 切换到 2.0.0
  [RakuPM] ok 6 - 重复安装不产生重复条目（回归 bug）
  [RakuPM] ok 7 - 卸载后无记录
  [RakuPM] ok 8 - 卸载后模块文件被清除
  [RakuPM] ok 9 - 锁文件已生成
  [RakuPM] ok 10 - 锁文件记录精确版本
  [RakuPM] ok 11 - 锁与实际解析不一致时报错
  [RakuPM] ok 12 - 锁里没有的包在 --locked 下也算冲突
  [RakuPM] ok 13 - ensure-entry 补记新条目
  [RakuPM] ok 14 - ensure-entry 不覆盖已有条目
  [RakuPM] ok 15 - E: 锁 1.0.0 与解析 1.0 视为同一版本（不误报冲突）
  [RakuPM] ok 16 - E: 锁 1.0.0 与解析 1.5.0 仍报冲突
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-precomp.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - store 条目里不含 .precomp（否则指纹计算会慢十几倍）
  [RakuPM] ok 3 - 真正的源码文件仍然收进了 store
  [RakuPM] ok 4 - META.json 仍然写进了 store
  [RakuPM] ok 5 - 新条目的指纹与自身内容一致（verify 通过）
  [RakuPM] ok 6 - 源码目录自己的 .precomp 没有被破坏（只影响 store 副本）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-provides-ext.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - .rakumod 模块 Foo::Bar 仍然被识别进 META6 provides
  [RakuPM] ok 3 - .pm6 模块 Qux 仍然被识别进 META6 provides（没把有效扩展名一并误删）
  [RakuPM] ok 4 - .rakudoc 文档 Foo::Baz 不计入 META6 provides（C 修复：文档不是模块）
  [RakuPM] ok 5 - META6.json provides 的值里不含任何 .rakudoc 路径
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-verify.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 初次入库后 verify 通过
  [RakuPM] ok 2 - store 里有了 .precomp 后 verify 仍通过（不误报篡改）
  [RakuPM] ok 3 - 篡改源码内容 → verify 判 False
  [RakuPM] ok 4 - 缺少 .digest → verify 判 False
  [RakuPM] ok 5 - 新条目（独立场景）入库后 verify 通过
  [RakuPM] ok 6 - 入库即生成校验清单旁车 .files.json
  [RakuPM] ok 7 - 清单可解析且带格式版本号
  [RakuPM] ok 8 - 清单命中（size+mtime 未变）→ 复用上次 md5、判「完好」——这是换速度的取舍
  [RakuPM] ok 9 - RAKUPM_VERIFY_NOCACHE=1 强制全量哈希 → 同一状态被正确判为「已修改」
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/test-cwd-relative.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 测试文件的调用路径按 zef 语义计算为 t/ 相对形式
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RelProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-relpath-711999-1797120622/relsrc
  [RakuPM] ==> 存入存储：RelProbe 0.1.0 (75aae8cf)
  [RakuPM]   · 运行测试：RelProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-rel.rakutest
  [RakuPM] ==> 已暂存 RelProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-relpath-711999-1797120622/target/raku-pm.lock
  [RakuPM] ok 2 - 夹具测试记录 $?FILE 并断言调用形态 → 安装不炸
  [RakuPM] ok 3 - marker 记录路径以 t/01-rel.rakutest 结尾（zef 语义的相对调用），实际：/tmp/rakupm-relpath-711999-1797120622/relsrc/t/01-rel.rakutest
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/test-depends.t
  [RakuPM] ok 1 - 顶层 test-depends（数组）归一为 {模块 => 约束}
  [RakuPM] ok 2 - 顶层 test-depends（Hash 带约束）归一
  [RakuPM] ok 3 - 顶层 test-depends 为空数组时回退到 depends.test.requires
  [RakuPM] ok 4 - 无 test-depends → 空 Hash
  [RakuPM] ok 5 - from-meta-file 保留 test-depends
  [RakuPM] ok 6 - phase-depends-from(test) 等价于 test-depends-from
  [RakuPM] ok 7 - phase-depends-from(build) 归一顶层 build-depends
  [RakuPM] ok 8 - phase-depends-from(build) 等价于 build-depends-from
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/tester-log.t
  [RakuPM] 1..2
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · LogProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-tlog-712246-1797120628/logsrc
  [RakuPM] ==> 存入存储：LogProbe 0.1.0 (4e765b34)
  [RakuPM]   · 运行测试：LogProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-basic.rakutest
  [RakuPM] ==> 已暂存 LogProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-tlog-712246-1797120628/target/raku-pm.lock
  [RakuPM] ok 1 - 夹具测试通过 → 安装不炸（异步 tester 跑通）
  [RakuPM] ok 2 - 测试完整输出已落日志 <target>/log/<包>/<版本>/<测试>.log
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ui.t
  [RakuPM] ok 1 - 纯 ASCII：每字符 1 列
  [RakuPM] ok 2 - 中文（East_Asian_Width=W）：每字 2 列
  [RakuPM] ok 3 - 全角标点（F）：2 列
  [RakuPM] ok 4 - 全角括号（F）：2 列
  [RakuPM] ok 5 - 混合：1+2+1
  [RakuPM] ok 6 - 空串 0 列
  [RakuPM] ok 7 - ANSI 转义序列不计入显示宽度
  [RakuPM] ok 8 - 左对齐填充到指定显示宽度
  [RakuPM] ok 9 - 中文按 2 列算 → 补 2 个空格
  [RakuPM] ok 10 - 右对齐填充
  [RakuPM] ok 11 - 已超宽不截断（宁可溢出也不丢内容）
  [RakuPM] ok 12 - 未超上限：原样返回
  [RakuPM] ok 13 - 超上限：从头部省略，以 … 开头
  [RakuPM] ok 14 - 超上限：保留尾部（目录名信息量最大）
  [RakuPM] ok 15 - 省略后不超过上限（按显示宽度）
  [RakuPM] ok 16 - 显式关闭后 ui-rich 返回 False
  [RakuPM] ok 17 - 非富文本：ui-red 不包裹转义码
  [RakuPM] ok 18 - 非富文本：ui-green 同
  [RakuPM] ok 19 - 非富文本：ui-bold 同
  [RakuPM] ok 20 - 非富文本：表格用 ASCII 边框
  [RakuPM] ok 21 - 非富文本：不含 Unicode 制表符
  [RakuPM] ok 22 - 非富文本：不含任何 ANSI 转义
  [RakuPM] ok 23 - 表头行
  [RakuPM] ok 24 - 单行数据不被展平（回归：Raku [..] 构造器坑）
  [RakuPM] ok 25 - 中文表头按显示宽度补齐 → 列对齐
  [RakuPM] ok 26 - 数据行同样按显示宽度补齐
  [RakuPM] ok 27 - 键值表：长键原样占满
  [RakuPM] ok 28 - 键值表：短键右对齐补齐
  [RakuPM] ok 29 - 键值表：不渲染表头
  [RakuPM] ok 30 - 键值表：单行也对（回归）
  [RakuPM] ok 31 - 长描述被折成多行（含续行）
  [RakuPM] ok 32 - 折行后每个数据行（含续行）都首尾带完整边框
  [RakuPM] ok 33 - 续行在标签列留白、对齐值列
  [RakuPM] ok 34 - 折行后内容未丢失
  [RakuPM] ok 35 - ui-wrap 不丢字符（拼接还原原文）
  [RakuPM] ok 36 - ui-wrap 每段不超过目标宽度
  [RakuPM] ok 37 - ui-wrap 优先在标点后断开
  [RakuPM] ok 38 - ui-wrap：URL 折行不丢字符
  [RakuPM] ok 39 - ui-wrap：URL 每段不超过目标宽度
  [RakuPM] ok 40 - ui-wrap：无断点文本整段硬断，而非逐字符竖排（1.0.2 回归）
  [RakuPM] ok 41 - 显式开启后 ui-rich 返回 True
  [RakuPM] ok 42 - 富文本：ui-red 带 ANSI 颜色码
  [RakuPM] ok 43 - 富文本：ui-green 带 ANSI 颜色码
  [RakuPM] ok 44 - 富文本：表格用 Unicode 边框
  [RakuPM] ok 45 - 复位后回到非富文本
  [RakuPM] ok 46 - 非富文本：横幅为空串（不污染管道/测试的纯文本）
  [RakuPM] ok 47 - 富文本：横幅非空
  [RakuPM] ok 48 - 富文本：横幅带青色
  [RakuPM] ok 49 - 富文本：横幅带一行提示
  [RakuPM] ok 50 - 横幅艺术字 6 行
  [RakuPM] ok 51 - 6 行全是艺术字块
  [RakuPM] ok 52 - 横幅艺术字每行显示宽度一致（终端里不会歪）
  [RakuPM] ok 53 - 非富文本：help 高亮原样返回（逐字节不变）
  [RakuPM] ok 54 - 富文本：命令名染成粗体绿
  [RakuPM] ok 55 - 富文本：旗标染黄
  [RakuPM] ok 56 - 富文本：行首旗标也染黄
  [RakuPM] ok 57 - 富文本：占位符染品红
  [RakuPM] ok 58 - 富文本：上色不吞字符（文本都在）
  [RakuPM] ok 59 - 高亮后显示宽度不变（ANSI 不计宽）
  [RakuPM] ok 60 - 非富文本：树连接符 ASCII（非末项）
  [RakuPM] ok 61 - 非富文本：树连接符 ASCII（末项）
  [RakuPM] ok 62 - 非富文本：树子前缀 ASCII
  [RakuPM] ok 63 - 富文本：树连接符 Unicode（非末项）
  [RakuPM] ok 64 - 富文本：树连接符 Unicode（末项）
  [RakuPM] ok 65 - 富文本：树子前缀 Unicode
  [RakuPM] ok 66 - 最后复位，不泄漏给同进程后续断言
  [RakuPM] 1..66
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-missing.t
  [RakuPM] ok 1 - 前提：UnTop 安装成功
  [RakuPM] ok 2 - 前提：UnTop 已装
  [RakuPM] ok 3 - 前提：依赖 UnMid 已装
  [RakuPM] ok 4 - 前提：依赖 UnLeaf 已装
  [RakuPM] ok 5 - ① 卸载没装的包：抛错（CLI 里即 rc=1）
  [RakuPM] ok 6 - ① 错误信息说明「没有安装」，而不是抛内部异常
  [RakuPM] ok 7 - ① 不再谎报「已卸载」（这正是修复前的症状）
  [RakuPM] ok 8 - ② 卸载不存在的版本：抛错
  [RakuPM] ok 9 - ② 错误信息点出用户给的那个版本串（好定位）
  [RakuPM] ok 10 - ② 错误信息同时列出实际已装版本（好对照改正）
  [RakuPM] ok 11 - ② 不再谎报「已卸载」
  [RakuPM] ok 12 - ③ 范围没匹配到任何版本：抛错
  [RakuPM] ok 13 - ③ 错误信息带上用户给的范围串
  [RakuPM] ok 14 - ③ 不再谎报「已卸载」
  [RakuPM] ok 15 - ④ 反向依赖拒绝卸载：抛错（修复前是 msg-warn + return → rc=0）
  [RakuPM] ok 16 - ④ 错误信息说清是「被依赖」而拒绝
  [RakuPM] ok 17 - ④ 给出两条出路（--recursive 一并卸 / --force 强行卸）
  [RakuPM] ok 18 - ④ 不再谎报「已卸载」
  [RakuPM] ok 19 - 四次失败后 UnTop 仍在（失败的卸载无副作用）
  [RakuPM] ok 20 - ……UnMid 仍在
  [RakuPM] ok 21 - ……UnLeaf 仍在
  [RakuPM] ok 22 - 端到端：卸载没装的包 → 退出码 1（修复前 0，脚本会被骗过）
  [RakuPM] ok 23 - 端到端：卸载不存在的版本 → 退出码 1
  [RakuPM] ok 24 - 端到端：被依赖而拒绝卸载 → 退出码 1（修复前打印提示后 rc=0）
  [RakuPM] ok 25 - 端到端正控：正常卸载 → 退出码 0（别把成功路径也一并弄坏）
  [RakuPM] ok 26 - 端到端正控：UnTop 确实被卸掉了（不是只报个 rc）
  [RakuPM] ok 27 - Installer.uninstall：什么都没摘到时返回空列表（Client 据此判失败）
  [RakuPM] ok 28 - Installer.uninstall：真摘掉时返回被摘的版本串
  [RakuPM] ok 29 - ……且 UnLeaf 确实没了
  [RakuPM] 1..29
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-range.t
  [RakuPM] ok 1 - 前提：四版快照都在
  [RakuPM] ok 2 - 前提：账本记下四个版本
  [RakuPM] ok 3 - 范围 <1.0 只卸掉 0.9.0（账本留 1.0.0/1.5.0/2.0.0）
  [RakuPM] ok 4 - 范围 <1.0：0.9.0 的 store 快照被清
  [RakuPM] ok 5 - 范围 <1.0：其余版本 store 快照不受影响
  [RakuPM] ok 6 - 范围 ^1.0 卸掉 1.0.0/1.5.0，留 2.0.0
  [RakuPM] ok 7 - ^1.0：被卸版本的 store 快照清掉
  [RakuPM] ok 8 - ^1.0：2.0.0 store 快照保留
  [RakuPM] ok 9 - 范围 * 卸掉剩余全部版本（整包清空）
  [RakuPM] ok 10 - *：最后版本 store 快照也清掉
  [RakuPM] ok 11 - --keep-store+<1.0：账本只留 1.0.0
  [RakuPM] ok 12 - --keep-store+<1.0：0.9.0 的 store 快照保留（供秒级重装）
  [RakuPM] ok 13 - 前提：~1.2 用例装好四个版本
  [RakuPM] ok 14 - ~1.2 只卸 1.2.x（锁 minor）；上界若算成 <2.0.0 会连 1.3.0/1.9.0 一起卸
  [RakuPM] ok 15 - ~1.2：1.2.0 的 store 快照被清
  [RakuPM] ok 16 - ~1.2：1.2.9 的 store 快照被清
  [RakuPM] ok 17 - ~1.2：1.3.0/1.9.0 快照保留（上界算宽就会把它们一并清掉）
  [RakuPM] 1..17
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-store.t
  [RakuPM] ok 1 - 前提：store 里两版快照都在
  [RakuPM] ok 2 - 整包卸载默认清掉 1.0.0 的 store 快照
  [RakuPM] ok 3 - 整包卸载默认清掉 2.0.0 的 store 快照
  [RakuPM] ok 4 - store 目录也一并清掉（不用再 clean）
  [RakuPM] ok 5 - --keep-store 时 store 快照保留
  [RakuPM] ok 6 - store 目录还在
  [RakuPM] ok 7 - 按 --version 卸载只清那一版的 store
  [RakuPM] ok 8 - 另一版 store 快照不受影响（仍留着）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/upgrade-mass-warning.t
  [RakuPM] ok 1 - upgrade 不带名时打印「升级全部」醒目提示（A2）
  [RakuPM] ok 2 - 提示里引导用户显式指定包名（A2）
  [RakuPM] ok 3 - upgrade --dry 不带名时不打印升级全部提示（A2）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/verify-consistency.t
  [RakuPM] ok 1 - 干净安装没有任何不一致
  [RakuPM] ok 2 - CUR 有、账本没记 → 报 missing-in-ledger
  [RakuPM] ok 3 - 这类问题标记为可自动修复
  [RakuPM] ok 4 - --fix 补记了 1 条
  [RakuPM] ok 5 - 补记后账本里有 Plain 1.0
  [RakuPM] ok 6 - 补记后没有不一致了
  [RakuPM] ok 7 - 账本记着 9.9 但 CUR 没有 → 报 missing-in-cur
  [RakuPM] ok 8 - store 里也没有 → 报 missing-in-store
  [RakuPM] ok 9 - 这类不可自动修复（需重装）
  [RakuPM] ok 10 - 资源文件在 → 不报（且能认本平台的库文件形状）
  [RakuPM] ok 11 - 入库时声明过的资源文件后来没了 → 报 missing-resource
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/version.t
  [RakuPM] ok 1 - major
  [RakuPM] ok 2 - minor
  [RakuPM] ok 3 - patch
  [RakuPM] ok 4 - >= 满足
  [RakuPM] ok 5 - 区间约束
  [RakuPM] ok 6 - 不满足 >=
  [RakuPM] ok 7 - 通配符
  [RakuPM] ok 8 - pick-best 选最高满足版本
  [RakuPM] ok 9 - v 前缀：major
  [RakuPM] ok 10 - v 前缀：minor
  [RakuPM] ok 11 - v 前缀：patch
  [RakuPM] ok 12 - 非数字尾巴退化为该段数字
  [RakuPM] ok 13 - 空串不抛异常
  [RakuPM] ok 14 - v 前缀版本照常参与约束匹配
  [RakuPM] ok 15 - pick-best 返回原始版本串
  [RakuPM] ok 16 - 纯模块名：module 原样
  [RakuPM] ok 17 - 纯模块名：ver 为空
  [RakuPM] ok 18 - :ver<>：模块名不带 phaser
  [RakuPM] ok 19 - :ver<>：版本取到
  [RakuPM] ok 20 - :ver<>：zef 的 + 后缀（至少）保留下来
  [RakuPM] ok 21 - 多个 phaser：ver 对
  [RakuPM] ok 22 - 多个 phaser：auth 对
  [RakuPM] ok 23 - 三个 phaser：auth 对
  [RakuPM] ok 24 - 三个 phaser：api 对
  [RakuPM] ok 25 - @ 简写：模块名对
  [RakuPM] ok 26 - @ 简写：等价于 :ver<1.2.3>
  [RakuPM] ok 27 - @ 简写：+ 后缀保留
  [RakuPM] ok 28 - 只给 auth：模块名对
  [RakuPM] ok 29 - 只给 auth：ver 为空
  [RakuPM] ok 30 - 只给 auth：auth 对
  [RakuPM] ok 31 - 深层模块名 :: 不会被误判成 phaser
  [RakuPM] ok 32 - 深层模块名 + :ver<> 正常
  [RakuPM] ok 33 - sort-versions 按 semver 升序（不是字典序）
  [RakuPM] ok 34 - 取末位得到 semver 最高版本（字典序会错成 0.9.2）
  [RakuPM] ok 35 - sort-versions 去重并去掉空版本串
  [RakuPM] ok 36 - 单元素正常
  [RakuPM] ok 37 - 空输入返回空列表
  [RakuPM] ok 38 - expand-sugar 逐字展开：^1.2.3 → >= 1.2.3, <2.0.0>
  [RakuPM] ok 39 - ^1.2.3 含 1.9.9
  [RakuPM] ok 40 - ^1.2.3 不含 2.0.0（上界开）
  [RakuPM] ok 41 - expand-sugar 逐字展开：^0.2.3 → >= 0.2.3, <0.3.0>
  [RakuPM] ok 42 - ^0.2.3 含 0.2.9
  [RakuPM] ok 43 - ^0.2.3 不含 0.3.0（上界开）
  [RakuPM] ok 44 - expand-sugar 逐字展开：^0.0.3 → >= 0.0.3, <0.0.4>
  [RakuPM] ok 45 - ^0.0.3 含 0.0.3
  [RakuPM] ok 46 - ^0.0.3 不含 0.0.4（上界开）
  [RakuPM] ok 47 - expand-sugar 逐字展开：^1 → >= 1, <2.0.0>
  [RakuPM] ok 48 - ^1 含 1.9.9
  [RakuPM] ok 49 - ^1 不含 2.0.0（上界开）
  [RakuPM] ok 50 - expand-sugar 逐字展开：^0 → >= 0, <1.0.0>
  [RakuPM] ok 51 - ^0 含 0.9.9
  [RakuPM] ok 52 - ^0 不含 1.0.0（上界开）
  [RakuPM] ok 53 - expand-sugar 逐字展开：^0.0 → >= 0.0, <0.1.0>
  [RakuPM] ok 54 - ^0.0 含 0.0.9
  [RakuPM] ok 55 - ^0.0 不含 0.1.0（上界开）
  [RakuPM] ok 56 - expand-sugar 逐字展开：^0.0.0 → >= 0.0.0, <0.0.1>
  [RakuPM] ok 57 - ^0.0.0 含 0.0.0
  [RakuPM] ok 58 - ^0.0.0 不含 0.0.1（上界开）
  [RakuPM] ok 59 - expand-sugar 逐字展开：~1.2.3 → >= 1.2.3, <1.3.0>
  [RakuPM] ok 60 - ~1.2.3 含 1.2.9
  [RakuPM] ok 61 - ~1.2.3 不含 1.3.0（上界开）
  [RakuPM] ok 62 - expand-sugar 逐字展开：~1.2 → >= 1.2, <1.3.0>
  [RakuPM] ok 63 - ~1.2 含 1.2.9
  [RakuPM] ok 64 - ~1.2 不含 1.3.0（上界开）
  [RakuPM] ok 65 - expand-sugar 逐字展开：~1 → >= 1, <2.0.0>
  [RakuPM] ok 66 - ~1 含 1.9.9
  [RakuPM] ok 67 - ~1 不含 2.0.0（上界开）
  [RakuPM] ok 68 - expand-sugar 逐字展开：~0.1 → >= 0.1, <0.2.0>
  [RakuPM] ok 69 - ~0.1 含 0.1.9
  [RakuPM] ok 70 - ~0.1 不含 0.2.0（上界开）
  [RakuPM] ok 71 - expand-sugar 逐字展开：~0.0 → >= 0.0, <0.1.0>
  [RakuPM] ok 72 - ~0.0 含 0.0.9
  [RakuPM] ok 73 - ~0.0 不含 0.1.0（上界开）
  [RakuPM] ok 74 - ^1.0 含下界 1.0.0（下界闭）
  [RakuPM] ok 75 - ^1.0 不含 0.9.0
  [RakuPM] ok 76 - ~1.2.3 含下界（下界闭）
  [RakuPM] ok 77 - <1.0 含 0.9.0
  [RakuPM] ok 78 - <1.0 不含 1.0.0（开区间）
  [RakuPM] ok 79 - 区间 >=1.0,<2.0 含 1.2.0
  [RakuPM] ok 80 - 区间不含上界 2.0.0
  [RakuPM] ok 81 - cmp(1.0.0-alpha, 1.0.0-beta) = Less
  [RakuPM] ok 82 - cmp(1.0.0-beta, 1.0.0-rc1) = Less
  [RakuPM] ok 83 - cmp(1.0.0-rc1, 1.0.0) = Less
  [RakuPM] ok 84 - cmp(1.0.0-rc1, 1.0.0-beta) = More
  [RakuPM] ok 85 - cmp(1.0.0-alpha, 1.0.0-alpha) = Same
  [RakuPM] ok 86 - cmp(1.0.0-1, 1.0.0-alpha) = Less
  [RakuPM] ok 87 - cmp(1.0.0-2, 1.0.0-11) = Less
  [RakuPM] ok 88 - cmp(1.0.0-alpha, 1.0.0-alpha.1) = Less
  [RakuPM] ok 89 - cmp(1.0.0+build, 1.0.0) = Same
  [RakuPM] ok 90 - cmp(1.0.0-alpha+b1, 1.0.0-alpha) = Same
  [RakuPM] ok 91 - semver §11 示例序列严格升序：alpha < alpha.1 < alpha.beta < beta < beta.2 < beta.11 < rc.1 < 正式版
  [RakuPM] ok 92 - pick-best 取最高预发布版且与输入顺序无关（输入：1.0.0-alpha 1.0.0-beta 1.0.0-rc1）
  [RakuPM] ok 93 - pick-best 取最高预发布版且与输入顺序无关（输入：1.0.0-rc1 1.0.0-beta 1.0.0-alpha）
  [RakuPM] ok 94 - pick-best 在正式版与 rc 之间选正式版（semver：正式版 > 预发布）
  [RakuPM] ok 95 - pick-best 在正式版与 rc 之间选正式版（semver：正式版 > 预发布）
  [RakuPM] ok 96 - sort-versions：预发布按 semver 排在正式版之前，彼此也有序
  [RakuPM] ok 97 - 1.0.0-alpha 不满足 >= 1.0.0（semver：它低于 1.0.0）
  [RakuPM] ok 98 - 1.0.0-alpha 满足 >= 1.0.0-alpha（下界闭）
  [RakuPM] ok 99 - 1.0.0 满足 >= 1.0.0-alpha（正式版高于预发布）
  [RakuPM] 1..99
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/which-conflicts.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - 空 per 返回空数组
  [RakuPM] ok 2 - 单仓库只有一个片段
  [RakuPM] ok 3 - 按仓库序号升序（与 Hash 插入顺序无关）
  [RakuPM] ok 4 - 序号按数值排序，[10] 不会排到 [2] 前面
  [RakuPM] ok 5 - raku-pm which 真跑不崩
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/why.t
  [RakuPM] ok 1 - 单模块无约束：解析成功
  [RakuPM] ok 2 - 选中最高版本 0.0.25
  [RakuPM] ok 3 - 选中的来源仓库也带了出来
  [RakuPM] ok 4 - 无约束时有效约束为 *
  [RakuPM] ok 5 - 0.0.25 满足约束
  [RakuPM] ok 6 - 0.0.24 也满足约束（* 是任意）
  [RakuPM] ok 7 - 0.0.25 标注为选中
  [RakuPM] ok 8 - 0.0.24 标注「版本较低」
  [RakuPM] ok 9 - 带约束 0.0.24：解析成功
  [RakuPM] ok 10 - 约束 0.0.24 → 选 0.0.24
  [RakuPM] ok 11 - 有效约束透传为 0.0.24
  [RakuPM] ok 12 - 0.0.25 不满足约束 0.0.24
  [RakuPM] ok 13 - 0.0.25 标注「不满足约束」
  [RakuPM] ok 14 - 0.0.24 满足约束
  [RakuPM] ok 15 - A + B 一起解析：依赖冲突，ok=False
  [RakuPM] ok 16 - 冲突模块是 Foo
  [RakuPM] ok 17 - 冲突里记录了最后选定的版本 0.0.25
  [RakuPM] ok 18 - 冲突链含 A → Foo 0.0.25
  [RakuPM] ok 19 - 冲突链含 B → Foo 0.0.24
  [RakuPM] ok 20 - 冲突模块 Foo 的诊断细节也返回了
  [RakuPM] ok 21 - 冲突场景下 Foo 仍显示已选 0.0.25
  [RakuPM] ok 22 - Foo 的「谁要求了它」含 A、B 两条
  [RakuPM] ok 23 - 顶层给 Foo 两个互斥约束：冲突
  [RakuPM] ok 24 - 顶层请求人显示为 <top-level>
  [RakuPM] ok 25 - 另一条顶层约束也在
  [RakuPM] ok 26 - explain-all 之外，普通 resolve-all 行为不变
  [RakuPM] ok 27 - chosen-detail 给发行版名
  [RakuPM] ok 28 - chosen-detail 给版本
  [RakuPM] ok 29 - chosen-detail 给来源仓库
  [RakuPM] 1..29
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/wrapper-rakulib.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - bash：先把用户已有的 RAKULIB 存起来
  [RakuPM] ok 2 - bash：先设成 raku-pm 的 site（保持优先）
  [RakuPM] ok 3 - bash：原值非空才追加
  [RakuPM] ok 4 - bash：原值被追加在 site 之后
  [RakuPM] ok 5 - bat：先存原值
  [RakuPM] ok 6 - bat：原值非空才追加
  [RakuPM] ok 7 - ps1：先存原值
  [RakuPM] ok 8 - ps1：原值非空才追加
  [RakuPM] ok 9 - bash：显式传前缀（wrapper 属于哪个前缀就动哪个）
  [RakuPM] ok 10 - bat：显式传前缀
  [RakuPM] ok 11 - ps1：显式传前缀
  [RakuPM] ok 12 - bash：拼接顺序 = 「raku-pm 的 site 在前、用户的仓库在后」
  ===> Testing [OK] for RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  ===> Installing: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>

  1 bin/ script [raku-pm.raku] installed to:
  /tmp/wzFhJLyxNv/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 19min 11.680s
               CPU time consumed: 19min 7.393s
                     Memory peak: 1.7G (swap: 568.8M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p619842-i664401.service; invocation ID: 2eed52e0137a4ef7a37dd13ea6ef8429
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: RakuPM
  ===> Found: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [RakuPM] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797118796.619848.6318.042108058107/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz https://360.zef.pm/R/AK/RAKUPM/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Fetching [OK]: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797118796.619848.6318.042108058107/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  [RakuPM] Command: tar -t -f ./5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  [RakuPM] Command: tar -xvf ./5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz -C ../5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Extraction [OK]: RakuPM to /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz
  ===> Testing: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-bump-docs.t
  [RakuPM] 1..14
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ==> 文档版本示例同步：README.en.md×1、README.md×1、docs/guide.md×1
  [RakuPM] ok 1 - ① 返回旧版本
  [RakuPM] ok 2 - ① 返回新版本（默认 patch）
  [RakuPM] ok 3 - ① META6.json 版本已递增
  [RakuPM] ok 4 - ① README.md 的版本示例已同步为新版
  [RakuPM] ok 5 - ① README.en.md 的版本示例已同步（双语必须一起走）
  [RakuPM] ok 6 - ① docs/ 子目录的 .md 也在扫描范围内
  [RakuPM] ok 7 - ② 历史引用 Alpha:ver<0.0.9> 原样保留（只替换恰好等于旧版本的实例）
  [RakuPM] ok 8 - ② 旧版本的示例已被替换掉（不是两份都留）
  [RakuPM] ok 9 - ① Changes 顶部加了新版本头
  [RakuPM] ok 10 - ① 返回值列出 3 个被同步的文件（两份 README + docs/guide.md）
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 11 - ③ --no-sync-docs：README 保持旧版本示例（不同步）
  [RakuPM] ok 12 - ③ --no-sync-docs 只关文档同步，版本照样递增
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-12）
  [RakuPM] ==> [dry] 文档版本示例：README.md×1（Gamma:ver<0.1.0> → Gamma:ver<0.1.1>）
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 13 - ④ --dry：README 一个字节都没改
  [RakuPM] ok 14 - ④ --dry：META6 版本保持原样
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-bump.t
  [RakuPM] 1..12
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 1 - patch：0.1.0 → 0.1.1
  [RakuPM] ok 2 - patch：Changes 加了  \# \# 0.1.1
  [RakuPM] ok 3 - patch：旧版本头  \# \# 0.1.0 保留
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.2.0
  [RakuPM] ==> Changes 顶部加 ## 0.2.0 - 2026-12-12
  [RakuPM] ok 4 - minor：0.1.0 → 0.2.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 1.0.0
  [RakuPM] ==> Changes 顶部加 ## 1.0.0 - 2026-12-12
  [RakuPM] ok 5 - major：0.1.0 → 1.0.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 2.5.0
  [RakuPM] ==> Changes 顶部加 ## 2.5.0 - 2026-12-12
  [RakuPM] ok 6 - to：→ 2.5.0
  [RakuPM] ok 7 - star：当前版本 * 无法推断，bump 报错
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-12）
  [RakuPM] ==> [dry] 文档版本示例：找不到 Bump::Sample:ver<0.1.0>，无需同步
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 8 - dry：META6 未被改动
  [RakuPM] ok 9 - dry：返回目标版本 0.1.1
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 10 - nochanges：缺失 Changes 时创建并加版本头
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-12
  [RakuPM] ok 11 - headline：文件标题仍在最前面（没被新条目挤下去）
  [RakuPM] ok 12 - headline：新版本条目落在标题之后
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-check.t
  [RakuPM] 1..17
  [RakuPM] ==> 创建发行版骨架：/tmp/author-check-625248/Clean
  [RakuPM]   · META6.json
  [RakuPM]   · Changes
  [RakuPM]   · lib/Clean/Mod.rakumod
  [RakuPM]   · .gitignore
  [RakuPM]   · t/01-basic.rakutest
  [RakuPM]   ✓ 完成。下一步：cd /tmp/author-check-625248/Clean && raku-pm refresh && raku-pm install .
  [RakuPM] ==> 重建 META6.json 的 provides：/tmp/author-check-625248/Clean
  [RakuPM]     磁盘 lib/ 下扫到 1 个模块
  [RakuPM]   · 已与现有 provides 一致，未改动文件
  [RakuPM] ok 1 - 干净发行版 check 通过（ok=True）
  [RakuPM] ok 2 - 干净发行版无错误
  [RakuPM] ok 3 - version=* 时不通过
  [RakuPM] ok 4 - version=* 报错含「占位符」
  [RakuPM] ok 5 - auth 与 RAKUPM_AUTHOR_AUTH 不一致时不通过
  [RakuPM] ok 6 - auth 不一致报错含「不一致」
  [RakuPM] ok 7 - 同版本已发布（缝=True）时不通过
  [RakuPM] ok 8 - 已发布报错含「已发布」
  [RakuPM] ok 9 - 同版本未发布（缝=False）时通过
  [RakuPM] ok 10 - 联网未能确认（缝=Nil）时仍通过
  [RakuPM] ok 11 - 未能确认警告含「未能联网确认」
  [RakuPM] ok 12 - provides 声明磁盘上不存在的模块时不通过
  [RakuPM] ok 13 - 缺模块文件报错含「找不到文件」
  [RakuPM] ok 14 - bin 文件缺失时不通过
  [RakuPM] ok 15 - bin 缺失报错含「bin 声明的可执行文件」
  [RakuPM] ok 16 - license 缺失只是警告、仍通过
  [RakuPM] ok 17 - license 缺失警告含「license」
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-dist.t
  [RakuPM] 1..19
  [RakuPM] ok 1 - 场景1：tar 包已生成
  [RakuPM] ok 2 - 场景1：含 META6.json
  [RakuPM] ok 3 - 场景1：含 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：含 t/01-basic.rakutest
  [RakuPM] ok 5 - 场景1：返回 ok/name/version 正确
  [RakuPM] ok 6 - 场景1：正在生成的包自身被排除
  [RakuPM] ok 7 - 场景2：Build.pm 产物 generated.txt 进包
  [RakuPM] ok 8 - 场景3：--no-build 时构建产物不在包内
  [RakuPM] ok 9 - 场景4：version=* 预检不过，dist 拒打包
  [RakuPM] ==> [dry] 将打包 /tmp/rakupm-dist-test-1797118879/D-dry → /tmp/rakupm-dist-test-1797118879/Dist-Sample-0.1.0.tar.gz
  [RakuPM]   （未生成任何文件）
  [RakuPM] ok 10 - 场景5：--dry 未生成 tar 包且返回 ok
  [RakuPM] ok 11 - 场景6：常规文件照常进包
  [RakuPM] ok 12 - 场景6：.workbuddy/ 私有目录不进包
  [RakuPM] ok 13 - 场景6：.workflow/ 不进包
  [RakuPM] ok 14 - 场景6：根级 dot 文件不进包
  [RakuPM] ok 15 - 场景6：raku-pm.lock 锁文件不进包
  [RakuPM] ok 16 - 场景7：.distignore 列出的文件不进包
  [RakuPM] ok 17 - 场景7：第二条同样生效（行尾注释/空行不影响匹配）
  [RakuPM] ok 18 - 场景7：目录条目覆盖整棵子树
  [RakuPM] ok 19 - 场景7：常规文件照常进包，且 .distignore 自身不进包
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-publish.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 场景1：publish 返回 ok
  [RakuPM] ok 2 - 场景1：落点目录 <repo>/Dist-Sample-0.1.0/ 已创建
  [RakuPM] ok 3 - 场景1：落点含 META6.json 与 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：落点 META6 name 正确
  [RakuPM] ok 5 - 场景1：落点 META6 version 正确
  [RakuPM] ok 6 - 场景2：同版本已存在、无 --force → 拒绝
  [RakuPM] ok 7 - 场景3：--force 覆盖同版本目录，返回 ok
  [RakuPM] ok 8 - 场景3：覆盖后内容仍在
  [RakuPM] ==> [dry] 将把 sdist 解包到：/tmp/rakupm-publish-test-1797118882/repo4/Dist-Sample-0.1.0
  [RakuPM]   （未写入任何文件）
  [RakuPM] ok 9 - 场景4：--dry 返回 ok 且落点目录未创建
  [RakuPM] ok 10 - 场景5：--from 复用现成包，返回 ok
  [RakuPM] ok 11 - 场景5：复用包的落点含 META6.json
  [RakuPM] ok 12 - 场景6：version=* 预检不过，publish 拒发布
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-refresh.t
  [RakuPM] ok 1 - refresh 退出码 0
  [RakuPM] ok 2 - 「+ Demo::Extra」独占一行
  [RakuPM] ok 3 - 「+ Demo::Gone」独占一行（.pm6 老包也被扫到）
  [RakuPM] ok 4 - 「- Demo::Missing1」独占一行
  [RakuPM] ok 5 - 「- Demo::Missing2」独占一行
  [RakuPM] ok 6 - provides 含新增模块 Demo::Extra
  [RakuPM] ok 7 - 新增模块路径正确（正斜杠）
  [RakuPM] ok 8 - provides 含新增的 .pm6 老包 Demo::Gone
  [RakuPM] ok 9 - 老包路径保留 .pm6 扩展名
  [RakuPM] ok 10 - 磁盘上不存在的 Demo::Missing1 被剔除
  [RakuPM] ok 11 - 磁盘上不存在的 Demo::Missing2 被剔除
  [RakuPM] ok 12 - 原有正确条目保持不变
  [RakuPM] ok 13 - name 原样保留
  [RakuPM] ok 14 - version 原样保留
  [RakuPM] ok 15 - auth 原样保留
  [RakuPM] ok 16 - description 原样保留
  [RakuPM] ok 17 - tags 原样保留
  [RakuPM] ok 18 - source-url 原样保留
  [RakuPM] ok 19 - depends 原样保留
  [RakuPM] ok 20 - refresh（无改动）退出码 0
  [RakuPM] ok 21 - 无改动时明确提示「未改动文件」
  [RakuPM] ok 22 - 无改动时文件内容逐字未变
  [RakuPM] ok 23 - refresh --dry 退出码 0
  [RakuPM] ok 24 - --dry 明确提示未写入
  [RakuPM] ok 25 - --dry 也照常逐行报出将要加入的模块
  [RakuPM] ok 26 - --dry 不写文件（内容逐字未变）
  [RakuPM] ok 27 - refresh（写入）退出码 0
  [RakuPM] ok 28 - Demo::New 已写入 provides
  [RakuPM] ok 29 - 没有 META6.json 时非 0 退出
  [RakuPM] ok 30 - 报错说清了原因
  [RakuPM] ok 31 - 顶层是数组的 META6.json → 非 0 退出
  [RakuPM] ok 32 - 报错指出顶层不是对象（而不是底层的 Odd number of elements 栈）
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-remote.t
  [RakuPM] ok 1 - 场景1：login --api-key 返回 ok
  [RakuPM] ok 2 - 场景1：凭据文件已写入 RAKUPM_TARGET 下
  [RakuPM] ok 3 - 场景1：api-key 已存储
  [RakuPM] ok 4 - 场景1：host 已存储（默认上传端点）
  [RakuPM] ok 5 - 场景1b：凭据文件权限为 0600
  [RakuPM] ok 6 - 场景2：resolve-api-key 读到文件里的 key
  [RakuPM] ok 7 - 场景3：RAKUPM_API_KEY 优先于文件
  [RakuPM] ==> [dry] 将上传到真实生态：https://42.zef.pm/upload
  [RakuPM]     方法：POST   multipart 字段 dist
  [RakuPM]     认证：Authorization: Zef abc1…（key 已隐去）
  [RakuPM]     文件：/tmp/Dist-Sample-0.1.0.tar.gz
  [RakuPM]     （--dry：未发送任何请求、未写入本地仓库）
  [RakuPM] ok 8 - 场景4：publish --remote --dry 返回 ok
  [RakuPM] ok 9 - 场景4：--remote 标记为真
  [RakuPM] ok 10 - 场景4：endpoint 为规范上传端点
  [RakuPM] ok 11 - 场景4：remote --dry 未部署任何本地目录
  [RakuPM] ok 12 - 场景5：publish --remote 缺凭据报错
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/author-upload.t
  [RakuPM] 1..3
  [RakuPM] # Subtest: upload-multipart 发出正确 wire 格式
  [RakuPM]     1..5
  [RakuPM]     ok 1 - upload-multipart 返回 ok（mock 回 200）
  [RakuPM]     ok 2 - 上传请求带 Authorization: Zef <key> 头
  [RakuPM]     ok 3 - multipart 字段名为 dist
  [RakuPM]     ok 4 - dist 字段文件名正确
  [RakuPM]     ok 5 - 请求体含文件内容
  [RakuPM] ok 1 - upload-multipart 发出正确 wire 格式
  [RakuPM] # Subtest: login --username/--password 联网换 key（JSON 体）
  [RakuPM]     1..5
  [RakuPM]     ok 1 - login --username/--password 返回 ok
  [RakuPM]     ok 2 - login 已存 api-key（真实登录，非 M2 延迟路径）
  [RakuPM]     ok 3 - 凭据文件存的是服务端返回的 key
  [RakuPM]     ok 4 - 登录请求发 JSON 体（Content-Type）
  [RakuPM]     ok 5 - 登录请求的 JSON 体含 username / password 字段
  [RakuPM] ok 2 - login --username/--password 联网换 key（JSON 体）
  [RakuPM] # Subtest: publish --remote 真实上传
  [RakuPM]     1..4
  [RakuPM]     ok 1 - publish --remote 返回 ok（真实上传成功）
  [RakuPM]     ok 2 - publish --remote 标记为真
  [RakuPM]     ok 3 - 上传请求字段为 dist
  [RakuPM]     ok 4 - 上传的文件名是打包出的 sdist
  [RakuPM] ok 3 - publish --remote 真实上传
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/bin-path-order.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - win：两个目录各有一个候选
  [RakuPM] ok 2 - win：PATH 靠前的目录优先（即使后面的目录里有 .exe）
  [RakuPM] ok 3 - win：第二个候选来自后面的目录
  [RakuPM] ok 4 - win：同一目录只产生一个候选（只有它会被执行，其余都进不来）
  [RakuPM] ok 5 - win：同目录内 .exe 优先（PATHEXT）—— 这正是「升级了却还是旧版」的成因
  [RakuPM] ok 6 - win：位于 <target>/bin 下的候选被标记为 ours
  [RakuPM] ok 7 - linux：无扩展名的文件会被命中
  [RakuPM] ok 8 - linux：命中的就是文件本身（不拼后缀）
  [RakuPM] ok 9 - linux：只有 .bat/.exe 时零候选（Unix 不按扩展名解析命令名）
  [RakuPM] ok 10 - linux：PATH 靠前的目录优先
  [RakuPM] ok 11 - 空目录不产生候选（两个平台一致）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/build.t
  [RakuPM] ok 1 - 没有 Build 文件也没有 builder 字段 → 不构建
  [RakuPM] ok 2 - 三种文件名按 rakumod > pm6 > pm 的优先级取第一个存在的
  [RakuPM] ok 3 - 有 Build 文件 → 需要构建
  [RakuPM] ok 4 - 短名 MakeFromJSON 自动补全名（zef 同款兼容）
  [RakuPM] ok 5 - 全名原样保留
  [RakuPM] ok 6 - 没写 builder 字段 → 空串
  [RakuPM] ok 7 - build-depends 数组形式
  [RakuPM] ok 8 - build-depends 平铺 Hash 形式
  [RakuPM] ok 9 - build-depends 分阶段 Hash（取 build 相）
  [RakuPM] ok 10 - WithBuild：检测到 Build.pm
  [RakuPM]   · 构建：WithBuild 1.0（Build.pm）
  [RakuPM] ok 11 - Legacy Build.pm 执行成功
  [RakuPM] ok 12 - Build 生成的文件落在源码目录的 resources/ 下
  [RakuPM] ok 13 - build 返回 False → 构建（子进程 exit 1）失败
  [RakuPM] ok 14 - build 抛异常 → 构建失败
  [RakuPM] ok 15 - builder 字段解析进发行版对象
  [RakuPM] ok 16 - 只有 builder 字段（无 Build 文件）也要构建
  [RakuPM] ok 17 - builder 类执行成功
  [RakuPM] ok 18 - builder 类真的被调用并写出了构建产物
  [RakuPM] ok 19 - e2e 前再构建一次（静默）
  [RakuPM] ok 20 - store 的 META6 保留了无扩展名的 libraries/mydemo 声明（平台形状约定）
  [RakuPM] ok 21 - Build 产物被复制进 store
  [RakuPM] ok 22 - 装完后加载 WithBuild 成功
  [RakuPM] ok 23 - 装完后 %?RESOURCES<libraries/mydemo> 读到的是【构建产物】的内容
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · BuildApp:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-build-628428-1797119053/app
  [RakuPM]   · 先装构建依赖：BuildHelper
  [RakuPM] ==> 存入存储：BuildHelper 0.1 (25f56f78)
  [RakuPM] ==> 已暂存 BuildHelper 0.1（待整链通过后晋升）
  [RakuPM]   · 构建：BuildApp 1.0（Build.pm）
  [RakuPM] ==> 存入存储：BuildApp 1.0 (09b5d5e5)
  [RakuPM] ==> 已暂存 BuildApp 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-build-628428-1797119053/client-target/raku-pm.lock
  [RakuPM] ok 24 - build-depends 被先安装进 site
  [RakuPM] ok 25 - 目标包 BuildApp 安装成功
  [RakuPM] ok 26 - 构建产物（借助 build-depends 生成）被复制进 store
  [RakuPM] ok 27 - 装完后加载 BuildApp 成功
  [RakuPM] ok 28 - 装完后 %?RESOURCES<built.txt> 读到构建时写入的内容
  [RakuPM] ok 29 - Linux 形状（lib<名>.so）的资源声明不被误判为过时
  [RakuPM] ok 30 - store META6 保留 libraries/mydemo 声明（磁盘上是 libmydemo.so）
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/builder-field.t
  [RakuPM] ok 1 - META6 的 builder 字段被读进发行版对象
  [RakuPM] ok 2 - 构建依赖能从 depends.build.requires 取到（GDBM 的写法）
  [RakuPM] ok 3 - 构建依赖的版本约束被保留
  [RakuPM] ok 4 - resources 仍被读取
  [RakuPM] ok 5 - 索引行 build-depends 为空数组时回退到 depends.build.requires
  [RakuPM] ok 6 - 顶层 build-depends 数组仍被识别（不回归）
  [RakuPM] ok 7 - 只有 runtime 依赖时不产生构建依赖（不被误当成 build-depends）
  [RakuPM] ok 8 - 未声明 builder 的包 builder 为空（needs-build 不会误触发）
  [RakuPM] ok 9 - depends 为数组时不抛异常（不对 Array 做关联索引）
  [RakuPM] ok 10 - depends 为数组时不产生构建依赖
  [RakuPM] 1..10
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/builder-quote.t
  [RakuPM] ok 1 - 反斜杠被双写（含结尾反斜杠）
  [RakuPM] ok 2 - 单引号被转义成反斜杠+引号
  [RakuPM] ok 3 - 普通 Unix 路径原样返回
  [RakuPM] ok 4 - 转义结果含 \'（顺序正确：先 \ 后 '）
  [RakuPM] ok 5 - 转义后能编译且值不变："C:\\Users\\user\\"
  [RakuPM] ok 6 - 转义后能编译且值不变："C:\\Users\\user"
  [RakuPM] ok 7 - 转义后能编译且值不变："C:\\path\\with'single"
  [RakuPM] ok 8 - 转义后能编译且值不变："/home/user/pkg"
  [RakuPM] ok 9 - 转义后能编译且值不变："C:\\"
  [RakuPM] ok 10 - 反例：旧实现（不转义反斜杠）在结尾反斜杠路径上编译失败
  [RakuPM] ok 11 - 源码不再用 q|$bn| 做 builder 名分隔符（含 | 会被截断）
  [RakuPM] ok 12 - builder 名走单引号 + !quote 转义
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/by-distro-depends.t
  [RakuPM] ok 1 - 非 Windows 上这条依赖为空（不该去装 Win32::Registry）
  [RakuPM] ok 2 - 依赖表里没有含换行/制表符的畸形模块名
  [RakuPM] ok 3 - 命中当前 $*DISTRO.name 的分支
  [RakuPM] ok 4 - 未指定版本时约束为 *
  [RakuPM] ok 5 - 没有匹配平台且无兜底键 → 视为无依赖
  [RakuPM] ok 6 - 顶层形态：非 Windows 上为空
  [RakuPM] ok 7 - 顶层形态：非 Windows 上不引入 Foo::Bar
  [RakuPM] ok 8 - 纯数组依赖解析不变
  [RakuPM] ok 9 - META6 分阶段依赖仍只取 runtime
  [RakuPM] ok 10 - 平铺 Hash 依赖解析不变
  [RakuPM] ok 11 - :from<native> 仍不计入 raku 依赖
  [RakuPM] ok 12 - META6 文件：普通依赖照常解析
  [RakuPM] ok 13 - META6 文件：非 Windows 上条件依赖不生效
  [RakuPM] 1..13
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/clean.t
  [RakuPM] ok 1 - 账本里的版本受保护
  [RakuPM] ok 2 - 锁文件锁定的版本受保护
  [RakuPM] ok 3 - 没人认领的版本不在受保护集合里
  [RakuPM] ok 4 - 默认计划里有 store 旧版本
  [RakuPM] ok 5 - 只回收那一个没人认领的版本
  [RakuPM] ok 6 - 回收的正是 1.0.0（2.0.0/3.0.0 要留）
  [RakuPM] ok 7 - 识别出入库残骸
  [RakuPM] ok 8 - 识别出受保护条目里的 .precomp（派生产物）
  [RakuPM] ok 9 - 默认回收下载缓存 cache/dist
  [RakuPM] ok 10 - 默认回收原子写残留的 .tmp-*
  [RakuPM] ok 11 - 索引缓存默认【不】回收（重建要重新下载）
  [RakuPM] ok 12 - git 克隆缓存默认【不】回收（重建要重新 clone）
  [RakuPM] ok 13 - 算出了可回收空间（1256 字节）
  [RakuPM] ok 14 - 试算后 1.0.0 仍在（plan 不删任何东西）
  [RakuPM] ok 15 - 试算后下载缓存仍在
  [RakuPM] ok 16 - --all 时回收索引缓存
  [RakuPM] ok 17 - --all 时回收 git 克隆缓存
  [RakuPM] ok 18 - --name 时只回收该发行版的条目（dist/index 等不受影响）
  [RakuPM] ok 19 - --older-than=1 天时刚建的缓存不回收
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-632163-1797119095
  [RakuPM] 旧版本快照（1 项，1.1 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.1 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-632163-1797119095/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-632163-1797119095/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] 这是【试算】，没有删除任何文件。
  [RakuPM] 确认无误后执行：raku-pm clean --yes
  [RakuPM] ok 20 - run(:dry) 不删任何东西
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-632163-1797119095
  [RakuPM] 旧版本快照（1 项，1.1 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.1 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-632163-1797119095/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-632163-1797119095/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-632163-1797119095/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] ==> 删除 5 项……
  [RakuPM] ✓ 已释放 1.2 KB
  [RakuPM] ok 21 - 真删后 1.0.0 没了
  [RakuPM] ok 22 - 账本里的 2.0.0 还在
  [RakuPM] ok 23 - 锁定的 3.0.0 还在
  [RakuPM] ok 24 - .precomp 被清掉（受保护的条目本身还在）
  [RakuPM] ok 25 - 清 .precomp 没伤到条目本体
  [RakuPM] ok 26 - 残骸被清掉
  [RakuPM] ok 27 - 下载缓存被清掉
  [RakuPM] ok 28 - 索引缓存默认保留（没被顺手删了）
  [RakuPM] ok 29 - git 克隆缓存默认保留
  [RakuPM] ok 30 - 回收完再算：默认范围内没有可删的了
  [RakuPM] ok 31 - 回收完再算：--all 只剩索引与 git 缓存（这两个是刻意保留的）
  [RakuPM] ok 32 - 来源4：保留世代 manifest 引用的版本（1.0.0）受保护
  [RakuPM] ok 33 - 来源4：manifest 里没出现的版本不在保护集（仍可被回收）
  [RakuPM] ok 34 - 有世代引用时，1.0.0 不进 store 回收列表
  [RakuPM] ok 35 - 该场景下没有可回收的 store 版本（全部被保护）
  [RakuPM] ok 36 - 来源4 试算后 1.0.0 仍在
  [RakuPM] 1..36
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-flags.t
  [RakuPM] ok 1 - 拼错的旗标（命令之后）导致非 0 退出
  [RakuPM] ok 2 - 报错里说明是「未知选项」
  [RakuPM] ok 3 - 报错里点名拼错的旗标
  [RakuPM] ok 4 - 报错里列出正确的可用选项（便于对照）
  [RakuPM] ok 5 - 拼错的旗标（命令之前）同样非 0 退出
  [RakuPM] ok 6 - 命令之前的未知旗标给「未知选项」而不是 Rakudo 内部错误
  [RakuPM] ok 7 - 只有未知旗标时非 0 退出（不静默打印帮助）
  [RakuPM] ok 8 - 只有未知旗标时也说明是未知选项
  [RakuPM] ok 9 - 只带公共旗标 `--target=/tmp/xyz`（无命令）退出码 0
  [RakuPM] ok 10 - 只带公共旗标 `--target=/tmp/xyz`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 11 - 只带公共旗标 `--no-color`（无命令）退出码 0
  [RakuPM] ok 12 - 只带公共旗标 `--no-color`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 13 - 只带公共旗标 `--offline`（无命令）退出码 0
  [RakuPM] ok 14 - 只带公共旗标 `--offline`（无命令）显示帮助（wrapper 裸调用回归）
  [RakuPM] ok 15 - 每命令旗标 `--dry` 无命令时仍非 0 退出（不放行）
  [RakuPM] ok 16 - `--dry` 无命令时仍报「未知选项」
  [RakuPM] ok 17 - 合法旗标（命令之后）正常执行
  [RakuPM] ok 18 - 确实走到了 clean 命令
  [RakuPM] ok 19 - 合法旗标写在【命令之前】同样正常执行（修复前会被 MAIN 拦掉）
  [RakuPM] ok 20 - 命令之前的旗标确实生效（走到了 clean）
  [RakuPM] ok 21 - 帮助入口 `help` 退出码 0
  [RakuPM] ok 22 - 帮助入口 `help` 打印了用法
  [RakuPM] ok 23 - 帮助入口 `?` 退出码 0
  [RakuPM] ok 24 - 帮助入口 `?` 打印了用法
  [RakuPM] ok 25 - 帮助入口 `--help-` 退出码 0
  [RakuPM] ok 26 - 帮助入口 `--help-` 打印了用法
  [RakuPM] ok 27 - 帮助入口 `--help` 退出码 0
  [RakuPM] ok 28 - 帮助入口 `--help` 打印了用法
  [RakuPM] ok 29 - 帮助入口 `-h` 退出码 0
  [RakuPM] ok 30 - 帮助入口 `-h` 打印了用法
  [RakuPM] ok 31 - 未知命令非 0 退出
  [RakuPM] ok 32 - 未知命令报「未知命令」
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-spec.t
  [RakuPM] ok 1 - 命令表规模合理（51 条）
  [RakuPM] ok 2 - 命令名都非空（空的：无）
  [RakuPM] ok 3 - 别名不与任何规范命令名撞车（撞车：无）
  [RakuPM] ok 4 - 每个别名都指向存在的规范命令（悬空：无）
  [RakuPM] ok 5 - 别名 i → install
  [RakuPM] ok 6 - 别名 rm → uninstall
  [RakuPM] ok 7 - 别名 ls → list
  [RakuPM] ok 8 - 规范名原样返回
  [RakuPM] ok 9 - 未知名原样返回（交给后面报「未知命令」）
  [RakuPM] ok 10 - 别名 su → self-upgrade
  [RakuPM] ok 11 - 公共旗标非空（6 项）
  [RakuPM] ok 12 - 公共旗标都进了 install 的白名单（缺：无）
  [RakuPM] ok 13 - 公共旗标都进了 version 的白名单（缺：无）
  [RakuPM] ok 14 - 公共旗标都进了 clean 的白名单（缺：无）
  [RakuPM] ok 15 - install 自己的旗标在（--pin）
  [RakuPM] ok 16 - install 有 --deps-only
  [RakuPM] ok 17 - 别的命令的旗标不在（version 没有 --pin）
  [RakuPM] ok 18 - 拼错的旗标不在白名单 —— 这正是它能被拦下的依据
  [RakuPM] ok 19 - 每个命令都有分组（漏登：无）
  [RakuPM] ok 20 - install 会写前缀
  [RakuPM] ok 21 - self-upgrade 会写前缀
  [RakuPM] ok 22 - installed 是读命令，不算写前缀
  [RakuPM] ok 23 - which 是读命令，不算写前缀
  [RakuPM] ok 24 - install 可能联网
  [RakuPM] ok 25 - search 可能联网
  [RakuPM] ok 26 - installed 不联网
  [RakuPM] ok 27 - help 不联网
  [RakuPM] ok 28 - completion-script(bash) 非空
  [RakuPM] ok 29 - completion-script(zsh) 非空
  [RakuPM] ok 30 - completion-script(fish) 非空
  [RakuPM] ok 31 - completion-script(pwsh) 非空
  [RakuPM] ok 32 - bash 补全含函数名 _raku_pm
  [RakuPM] ok 33 - zsh 走 bashcompinit
  [RakuPM] ok 34 - fish 用 complete -c
  [RakuPM] ok 35 - pwsh 用 Register-ArgumentCompleter
  [RakuPM] ok 36 - pwsh 与 powershell 是同一个别名（输出一致）
  [RakuPM] 1..36
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/cli-version.t
  [RakuPM] ok 1 - bin/raku-pm.raku 存在
  [RakuPM] ok 2 - version 命令退出码 0
  [RakuPM] ok 3 - 报出版本号：raku-pm v1.2.0
  [RakuPM] ok 4 - 附带 raku 版本（排查环境问题用）
  [RakuPM] ok 5 - 查询未安装模块退出码 0
  [RakuPM] ok 6 - 未安装时明确提示
  [RakuPM] ok 7 - 查询已装模块退出码 0
  [RakuPM] ok 8 - 报出账本里的版本号
  [RakuPM] ok 9 - 标出激活版本
  [RakuPM] ok 10 - uninstall 不带包名时报错（而不是默默卸载 raku-pm 自身）
  [RakuPM] ok 11 - 报错里给出正确的用法示例
  [RakuPM] ok 12 - 并说明卸载自身需要显式写出名字
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/client-write-lock.t
  [RakuPM] ok 1 - with-write-lock 返回 block 的值
  [RakuPM] ok 2 - 锁文件在 target 下被创建
  [RakuPM] ok 3 - 持锁期间另一个进程拿不到锁
  [RakuPM] ok 4 - block 结束后锁被释放
  [RakuPM] ok 5 - 嵌套 with-write-lock 不死锁
  [RakuPM] ok 6 - 持锁期间下发凭证（Build.pm / 测试里再调 raku-pm 不会自锁）
  [RakuPM] ok 7 - 不再广播 RAKUPM_NO_LOCK —— 那是用户逃生舱，程序不该代按（H6）
  [RakuPM] ok 8 - block 结束后凭证被作废（不能污染后续命令）
  [RakuPM] ok 9 - --no-lock 时不会崩（LEAVE 里 $lock 还没赋值）
  [RakuPM] ok 10 - --no-lock 时 block 照常执行
  [RakuPM] 1..10
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/conflict-msg.t
  [RakuPM] ok 1 - 间接冲突报「依赖冲突」
  [RakuPM] ok 2 - 报错点名了冲突模块 Foo
  [RakuPM] ok 3 - 提示已选定的版本
  [RakuPM] ok 4 - 链路里能看到请求人 A
  [RakuPM] ok 5 - 链路里能看到请求人 B
  [RakuPM] ok 6 - A 要的版本写全了
  [RakuPM] ok 7 - B 要的版本写全了
  [RakuPM] ok 8 - 两个版本号都出现
  [RakuPM] ok 9 - 间接冲突时请求人是发行版名而非 <top-level>
  [RakuPM] ok 10 - 冲突清单恰好两行（得到 2 行）
  [RakuPM] ok 11 - 行尾干净：    A → Foo 0.0.25
  [RakuPM] ok 12 - 行尾干净：    B → Foo 0.0.24
  [RakuPM] ok 13 - 顶层互斥约束也报冲突
  [RakuPM] ok 14 - 顶层请求人显示为 <top-level>
  [RakuPM] ok 15 - '*' 与 '0.0.24' 交集非空 —— 不报冲突（多约束求交集）
  [RakuPM] ok 16 - 改选到交集中的 0.0.24（不是误报冲突，也不是死守最新的 0.0.25）
  [RakuPM] ok 17 - 依赖里的 Rakudo（编译器本身）被跳过，不进安装列表也不去下载
  [RakuPM] Cannot convert string to number: trailing characters after number in '2026.11<HERE>.87.g.0858.e.24191' (indicated by <HERE>)
  [RakuPM]   in block <unit> at t/conflict-msg.t line 127
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/depends.t
  [RakuPM] 1..28
  [RakuPM] ok 1 - 数组形式：所有元素都被展开
  [RakuPM] ok 2 - 数组元素无约束默认为 *
  [RakuPM] ok 3 - 数组元素内 :ver<0.2+> 被提取
  [RakuPM] ok 4 - 数组内 Hash 元素：ver 被提取
  [RakuPM] ok 5 - 数组内 Hash 元素：仅 auth 时约束为 *
  [RakuPM] ok 6 - 平铺 Hash：约束保留
  [RakuPM] ok 7 - 平铺 Hash：通配符
  [RakuPM] ok 8 - 分阶段：只取 runtime.requires
  [RakuPM] ok 9 - 0.2+ 满足 0.3
  [RakuPM] ok 10 - 0.2+ 满足 0.2
  [RakuPM] ok 11 - 0.2+ 不满足 0.1
  [RakuPM] ok 12 - native 依赖被排除出 raku 依赖表
  [RakuPM] ok 13 - native 依赖按出现顺序去重收集到 native-libs
  [RakuPM] ok 14 - Hash 形式：普通依赖进入 raku 依赖
  [RakuPM] ok 15 - Hash 形式：from<native> 进入 native-libs
  [RakuPM] ok 16 - 发行版对象可读出 native-libs
  [RakuPM] ok 17 - raku 依赖仍正确解析
  [RakuPM] ok 18 - sqlite3 不在 raku 依赖里
  [RakuPM] ok 19 - Foo:ver<1.0>:from<native> → 进 native 列表（不被误判为 raku）
  [RakuPM] ok 20 - Foo 不应出现在 raku 依赖表
  [RakuPM] ok 21 - Bar:from<native>:ver<2.0> → 仍进 native 列表
  [RakuPM] ok 22 - Baz:ver<3.0> → raku 依赖表，约束 3.0
  [RakuPM] ok 23 - Foo:ver<>=0.1.0> → 约束 >=0.1.0（不再被截成空串）
  [RakuPM] ok 24 - Foo:ver<>0.1.0> → 约束 >0.1.0
  [RakuPM] ok 25 - Foo:ver<>=1.0, <2.0> → 区间左界 >= 正确、右界不丢
  [RakuPM] ok 26 - ver<>=0.1.0> + from<native>：不进 raku 依赖表
  [RakuPM] ok 27 - ver<>=0.1.0> + from<native>：仍归入 native-libs
  [RakuPM] # Subtest: 损坏 JSON：from-meta-file 报错含文件名，而非底层 Malformed JSON 栈
  [RakuPM]     1..3
  [RakuPM]     ok 1 - code dies
  [RakuPM]     ok 2 - right exception type (Exception)
  [RakuPM]     ok 3 - .message matches /'META 文件'/
  [RakuPM] ok 28 - 损坏 JSON：from-meta-file 报错含文件名，而非底层 Malformed JSON 栈
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/deps-only.t
  [RakuPM] 1..7
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-635404-1797119135/t1-target/raku-pm.lock
  [RakuPM] ok 1 - install-from-dir --deps-only：依赖装上了
  [RakuPM] ok 2 - install-from-dir --deps-only：目标包没装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-635404-1797119135/t2-target/raku-pm.lock
  [RakuPM] ok 3 - install --deps-only（仓库解析）：依赖装上了
  [RakuPM] ok 4 - install --deps-only（仓库解析）：目标包没装
  [RakuPM] 将安装 2 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DepLib:ver<1.0>:auth<demo>
  [RakuPM]   · App:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-deps-only-635404-1797119135/app3-src/App
  [RakuPM] ==> 存入存储：DepLib 1.0 (6a40586d)
  [RakuPM] ==> 已暂存 DepLib 1.0（待整链通过后晋升）
  [RakuPM] ==> 存入存储：App 1.0 (930f6347)
  [RakuPM] ==> 已暂存 App 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-deps-only-635404-1797119135/t3-target/raku-pm.lock
  [RakuPM] ok 5 - 对照组：依赖和目标都装了（证明差异来自 --deps-only）
  [RakuPM] ok 6 - 对照组：依赖以 dependency 落账（autoremove 可回收）
  [RakuPM] ok 7 - 对照组：目标以 explicit 落账（autoremove 不会误回收）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/dist-cmdline.t
  [RakuPM] 1..10
  [RakuPM] ok 1 - 少量参数长度合理（73）
  [RakuPM] ok 2 - 800 个长名文件超过 32767（47965）
  [RakuPM] ok 3 - 未超限返回空串
  [RakuPM] ok 4 - 诊断说明是命令行过长
  [RakuPM] ok 5 - 诊断带上上限数值
  [RakuPM] ok 6 - 诊断给出 .distignore 建议
  [RakuPM] ok 7 - 诊断列出占用最多的顶层目录
  [RakuPM] ok 8 - 提醒 dist 不读 .gitignore
  [RakuPM] ok 9 - 不再误报成 tar 未安装
  [RakuPM] ok 10 - 可注入小 limit 触发诊断（便于跨平台单测）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/distribution-fields.t
  [RakuPM] ok 1 - Distribution 至少 13 个属性（实得 13）
  [RakuPM] ok 2 - 属性表含 resources（守护有实义）
  [RakuPM] ok 3 - 属性表含 builder（守护有实义）
  [RakuPM] ok 4 - 属性表含 test-depends（守护有实义）
  [RakuPM] ok 5 - 属性表含 native-libs（守护有实义）
  [RakuPM] ok 6 - clone-with 原样保留 auth
  [RakuPM] ok 7 - clone-with 原样保留 build-depends
  [RakuPM] ok 8 - clone-with 原样保留 builder
  [RakuPM] ok 9 - clone-with 原样保留 depends
  [RakuPM] ok 10 - clone-with 原样保留 description
  [RakuPM] ok 11 - clone-with 原样保留 external-deps
  [RakuPM] ok 12 - clone-with 原样保留 git-deps
  [RakuPM] ok 13 - clone-with 原样保留 name
  [RakuPM] ok 14 - clone-with 原样保留 native-libs
  [RakuPM] ok 15 - clone-with 原样保留 provides
  [RakuPM] ok 16 - clone-with 原样保留 resources
  [RakuPM] ok 17 - clone-with 原样保留 test-depends
  [RakuPM] ok 18 - clone-with 原样保留 version
  [RakuPM] ok 19 - clone-with 覆盖 version
  [RakuPM] ok 20 - clone-with 覆盖 auth
  [RakuPM] ok 21 - clone-with 不原地修改原对象（version）
  [RakuPM] ok 22 - clone-with 覆盖部分字段时其余字段仍完整保留
  [RakuPM] ok 23 - clone-with 覆盖部分字段时 resources 仍完整保留
  [RakuPM] ok 24 - from-index-row：name
  [RakuPM] ok 25 - from-index-row：version
  [RakuPM] ok 26 - from-index-row：auth（顶层优先）
  [RakuPM] ok 27 - from-index-row：description
  [RakuPM] ok 28 - from-index-row：provides（Hash 形态取键）
  [RakuPM] ok 29 - from-index-row：depends 只含 Raku 依赖
  [RakuPM] ok 30 - from-index-row：depends 约束值
  [RakuPM] ok 31 - from-index-row：native-libs（从 :from<native> 提取）
  [RakuPM] ok 32 - from-index-row：external-deps（从 :from<bin> 提取）
  [RakuPM] ok 33 - from-index-row：git-deps（裸 URL 提取）
  [RakuPM] ok 34 - from-index-row：resources
  [RakuPM] ok 35 - from-index-row：builder（漏了构建会被整个跳过）
  [RakuPM] ok 36 - from-index-row：build-depends
  [RakuPM] ok 37 - from-index-row：test-depends
  [RakuPM] ok 38 - from-index-row：顶层无 auth 时从 dist 串兜底
  [RakuPM] ok 39 - from-index-row：都取不到时给 unknown
  [RakuPM] 1..39
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/eco-conditional-get.t
  [RakuPM] 1..8
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 1 - 第一次刷新走条件 GET（200）
  [RakuPM] ok 2 - 首次加载使用拉取到的行
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 3 - 第二次刷新仍走条件 GET
  [RakuPM] ok 4 - 把上次存的 ETag 透传进 If-None-Match
  [RakuPM] ok 5 - 304 命中：复用本地缓存行（未重新拉取，fez 仍在）
  [RakuPM] ok 6 - 304 复用缓存：Multi 也在
  [RakuPM] ==> 拉取生态索引 [test]：https://t.example/m.json
  [RakuPM] ok 7 - 无 get-text-conditional 的后端退化为普通 GET
  [RakuPM] ok 8 - 退化路径同样正确加载索引
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/eco-memory-index.t
  [RakuPM] 1..16
  [RakuPM] ==> 拉取生态索引 [test]：https://test.example/meta.json
  [RakuPM] ok 1 - find-providers 按 provides 模块名命中
  [RakuPM] ok 2 - find-providers 按【发行名】也能命中（fez 案例）
  [RakuPM] ok 3 - find-providers 命中多版本发行
  [RakuPM] ok 4 - 数组式 provides 也进反向索引
  [RakuPM] ok 5 - available-versions 返回该发行全部版本
  [RakuPM] ok 6 - available-versions 单版本
  [RakuPM] ok 7 - all-distributions 返回全部发行名
  [RakuPM] ok 8 - versions-providing(模块名, 发行名) 命中
  [RakuPM] ok 9 - versions-providing 返回该发行全部版本
  [RakuPM] ok 10 - fetch-distribution: name
  [RakuPM] ok 11 - fetch-distribution: version
  [RakuPM] ok 12 - fetch-distribution: provides 含 Fez
  [RakuPM] ok 13 - fetch-distribution 找不到版本时抛错
  [RakuPM] ok 14 - search-rows 模糊命中发行名
  [RakuPM] ok 15 - available-versions 对未知发行返回空
  [RakuPM] ok 16 - 反向索引对同名发行去重
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/external-deps.t
  [RakuPM] ok 1 - :from<bin> 不进 Raku 依赖，普通依赖照常保留
  [RakuPM] ok 2 - :from<bin> 收集到 external 列表
  [RakuPM] ok 3 - :from<bin> 不会被误当本地库
  [RakuPM] ok 4 - :from<Perl5> 不进 Raku 依赖
  [RakuPM] ok 5 - :from<Perl5> 收集到 external 列表
  [RakuPM] ok 6 - :from<native> 仍进 native-libs
  [RakuPM] ok 7 - :from<native> 不进 external 列表
  [RakuPM] ok 8 - :from<native> 不进 Raku 依赖
  [RakuPM] ok 9 - Hash 形态：from=bin 不算 Raku 依赖
  [RakuPM] ok 10 - Hash 形态：from=bin 进 external 列表
  [RakuPM] ok 11 - any 里全是外部命令 → 不产生 Raku 依赖
  [RakuPM] ok 12 - any 里的外部命令仍被记录下来
  [RakuPM] ok 13 - any 里有 Raku 模块时取它作依赖
  [RakuPM] ok 14 - META6 文件解析出 external-deps
  [RakuPM] ok 15 - META6 文件：Raku 依赖不含外部命令
  [RakuPM] ok 16 - external 依赖去重并排序后汇总
  [RakuPM] ok 17 - 汇总结果条数正确
  [RakuPM] 1..17
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/file-lock-token.t
  [RakuPM] 1..20
  [RakuPM] ok 1 - 持锁期间下发凭证（环境变量）
  [RakuPM] ok 2 - 凭证同时落到锁旁的 .token 文件（子进程据此核对）
  [RakuPM] ok 3 - 盘上凭证与环境变量一致
  [RakuPM] ok 4 - Client 持锁期间不广播 RAKUPM_NO_LOCK（用户逃生舱不该由程序代按）
  [RakuPM] ok 5 - 释放后环境变量里的凭证作废
  [RakuPM] ok 6 - 释放后凭证文件被清除
  [RakuPM] ok 7 - 持锁进程自己不走旁路（否则内层会绕过引用计数、提前放锁）
  [RakuPM] ok 8 - 内层持锁不重发凭证（沿用外层）
  [RakuPM] ok 9 - 内层释放后锁仍在本进程手里（计数未归零）
  [RakuPM] ok 10 - 外层释放后凭证才作废
  [RakuPM] ok 11 - 另一个进程持锁时盘上有凭证
  [RakuPM] ok 12 - （前提）锁确被另一个进程占着
  [RakuPM] ok 13 - ① 无凭证 → 不放行
  [RakuPM] ok 14 - ② 伪造凭证 → 不放行（光设变量进不了门）
  [RakuPM] ok 15 - ③ 正确凭证 + 锁被占 → 放行
  [RakuPM] ok 16 - ④ 带父进程凭证的子进程直接执行（Build.pm 里再调 raku-pm 不自锁）
  [RakuPM] ok 17 - ⑤ 伪造凭证的子进程被挡（排队，不放行）—— 相对旧机制的关键修复
  [RakuPM] ok 18 - 父进程释放后凭证文件被清除
  [RakuPM] ok 19 - ⑥ 过期凭证不放行（父进程已放锁）
  [RakuPM] ok 20 - ⑦ 凭证对应的锁没被占 → 不放行
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/find-providers.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - find-providers(Log::Async) 非空
  [RakuPM] ok 2 - find-providers 每个元素都是 Str（无嵌套数组）
  [RakuPM] ok 3 - find-providers(Log::Async::Logger) 命中发行版 Log::Async
  [RakuPM] ok 4 - versions-providing 能消费 find-providers 的结果（无 Array 类型错误）
  [RakuPM] ok 5 - 结果含正主发行版 Log::Async
  [RakuPM] ok 6 - 结果含漂移发行版 Some::Other
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ghost-provides.t
  [RakuPM] ok 1 - provides-from-disk：有声明且磁盘上找得到 → 用声明（既有行为不变）
  [RakuPM] ok 2 - provides-from-disk：无声明 → 按磁盘 lib/ 反推（F2 的主路径）
  [RakuPM] ok 3 - provides-from-disk：声明的模块在磁盘上都不存在 → 反推（而不是写一份空声明）
  [RakuPM] ok 4 - provides-from-disk：lib/ 里没有可识别模块 → 空 Hash（交给护栏拒绝）
  [RakuPM] ok 5 - module-extensions：唯一口径，且含 .pm（老包用 .pm / .pm6）
  [RakuPM] ok 6 - scan-provides：.rakumod / .pm6 / .pm 都算模块源
  [RakuPM] ok 7 - provides-with-paths：三条路径都能反推到（.pm 不再漏）
  [RakuPM] ok 8 - lib/ 里没有别处再内联扩展名清单（都走 @MODULE-EXTS / module-extensions）：无
  [RakuPM] ok 9 - 端到端（NoProv）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 10 - 端到端（NoProv）：store 的 META6.json 声明了 NoProv
  [RakuPM] ok 11 - 端到端（NoProv）：store 的 META.json 也记生效 provides
  [RakuPM] ok 12 - 端到端（NoProv）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 13 - 端到端（NoProv）：外部 raku 进程真的 `use NoProv` 成功（幽灵安装已消除）
  [RakuPM] ok 14 - 端到端（NoProv）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 15 - 端到端（ProvStr）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 16 - 端到端（ProvStr）：store 的 META6.json 声明了 ProvStr
  [RakuPM] ok 17 - 端到端（ProvStr）：store 的 META.json 也记生效 provides
  [RakuPM] ok 18 - 端到端（ProvStr）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 19 - 端到端（ProvStr）：外部 raku 进程真的 `use ProvStr` 成功（幽灵安装已消除）
  [RakuPM] ok 20 - 端到端（ProvStr）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 21 - 端到端（PmOnly）：安装成功，不再因元数据畸形而失败
  [RakuPM] ok 22 - 端到端（PmOnly）：store 的 META6.json 声明了 FindBin::libs
  [RakuPM] ok 23 - 端到端（PmOnly）：store 的 META.json 也记生效 provides
  [RakuPM] ok 24 - 端到端（PmOnly）：账本记的是生效 provides（不是索引行的空声明）
  [RakuPM] ok 25 - 端到端（PmOnly）：外部 raku 进程真的 `use FindBin::libs` 成功（幽灵安装已消除）
  [RakuPM] ok 26 - 端到端（PmOnly）：子进程正常退出（不是「装上了却加载不了」）
  [RakuPM] ok 27 - 负控：lib/ 里只有非模块文件 → 安装明确失败（不再静默成功）
  [RakuPM] ok 28 - 负控：错误信息点名「拒绝入库」与 lib/，而不是甩底层异常：拒绝入库：发行版 GhostText 1.0.0 的 lib/ 下有文件，但没有一个能被当作模块（认得的扩展名：.rakumod, .pm6, .pm）。这样的包存进 store 只会装出一个 `use` 不到任何东西的空包
  [RakuPM] ok 29 - 负控：store 里连目录都不建（判定在落盘之前）
  [RakuPM] ok 30 - 负控：账本里没有该条目（不会被 installed 列出来骗人）
  [RakuPM] ok 31 - 事务性先决条件：正常包已记进账本
  [RakuPM] ok 32 - 事务性：后一次安装失败不会抹掉账本里已有的记录
  [RakuPM] ok 33 - 事务性：失败的包没有混进账本
  [RakuPM] ok 34 - verify：历史幽灵条目被查出（0.87.1 之前装的包不再是盲区）
  [RakuPM] ok 35 - verify：报出的正是那条幽灵条目
  [RakuPM] ok 36 - verify：给出可执行的修复建议（重装），而不是只说「有问题」
  [RakuPM] ok 37 - verify 正控：健康条目（META6 声明了模块）不会被误报成幽灵
  [RakuPM] 1..37
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/git-cache-key-safety.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - https 地址 → host/path，逐字节不变
  [RakuPM] ok 2 - git@ 形态 → host/path（冒号换斜杠）
  [RakuPM] ok 3 - git:// 形态同样规整（真实链路里 normalize-git-url 会先把它升级成 https）
  [RakuPM] ok 4 - 含 `..` 的地址：key 里不再残留 `..` 段
  [RakuPM] ok 5 - 上溯到顶后剩余段就是 key（本该逃到 git-cache 外的那一层被吃掉了）
  [RakuPM] ok 6 - 越界的 `..` 被静默丢弃而不是 die（本地路径 `--from ../../repo` 依赖这一点）
  [RakuPM] ok 7 - ★ 目录建在 git-cache/tmp 内（净化后确实还在缓存根下）
  [RakuPM] ok 8 - ★ 没有建到 git-cache 之外（上溯三层本该落到 target/tmp）—— 逃逸已堵死
  [RakuPM] ok 9 - ★ target 下只有 git-cache 一个目录（这条与上溯层数无关，兜底）
  [RakuPM] ok 10 - 本地路径仍走 local/ 前缀（不与 host 段撞名）
  [RakuPM] ok 11 - 本地路径里的 `..` 同样被吸收（不再是"合法可穿越"）
  [RakuPM] ok 12 - Windows 保留字符仍走 path-component 的百分号编码（净化的既有语义没被绕过）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/help.t
  [RakuPM] ok 1 - summary：首行是用法说明
  [RakuPM] ok 2 - summary：紧凑到一屏内（实际 27 行）
  [RakuPM] ok 3 - summary：列出全部规范命令（漏：无）
  [RakuPM] ok 4 - summary：列出全部别名（漏：无）
  [RakuPM] ok 5 - summary：幂等（两次字节一致）
  [RakuPM] ok 6 - summary：作者侧有「这组要不要看」的注记
  [RakuPM] ok 7 - summary：给出分组总览的入口提示
  [RakuPM] ok 8 - help-group：author 有内容
  [RakuPM] ok 9 - help-group：标题用中文组名
  [RakuPM] ok 10 - help-group：说清这组是发布/打包用的
  [RakuPM] ok 11 - help-group：author 总览列出全部组内命令（漏：无）
  [RakuPM] ok 12 - help-group：中文标题与英文组名等价
  [RakuPM] ok 13 - help-group：幂等（两次字节一致）
  [RakuPM] ok 14 - help-group：未知分组返回空
  [RakuPM] ok 15 - help-group：packages 也有总览（不是只给 author 特判）
  [RakuPM] ok 16 - help-command：install 有内容
  [RakuPM] ok 17 - help-command：install 详情含命令名
  [RakuPM] ok 18 - help-command：install 是详细用法（多行）
  [RakuPM] ok 19 - help-command：别名 rdep 归一到 rdepends
  [RakuPM] ok 20 - help-command：别名 i 归一到 install
  [RakuPM] ok 21 - help-command：未知命令返回空
  [RakuPM] ok 22 - known-command：认得 install
  [RakuPM] ok 23 - known-command：认得别名 rdep
  [RakuPM] ok 24 - known-command：不认得 nope
  [RakuPM] ok 25 - help-all：含 summary 段
  [RakuPM] ok 26 - help-all：含总览主题（锁文件）
  [RakuPM] ok 27 - help-all：含环境变量主题
  [RakuPM] ok 28 - help-all：是完整手册（实际 388 行）
  [RakuPM] 1..28
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-debug.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 默认关：get-text 不产生 http: debug 行（不刷屏）
  [RakuPM] ok 2 - debug：报出 GET 目标
  [RakuPM] ok 3 - debug：报出实际使用的后端（注入替身的类名）
  [RakuPM] ok 4 - debug：条件 GET 命中缓存统一为「304 命中本地缓存（不重新下载）」
  [RakuPM] ok 5 - debug：离线时明确报出 离线=ON（绝不静默改成联网）
  [RakuPM] ok 6 - 离线模式：get-text 被 assert-online 硬拦（行为不变）
  [RakuPM] ok 7 - debug：请求失败时仍报出所用后端（便于定位）
  [RakuPM] ok 8 - debug：download 报出 DOWNLOAD 目标
  [RakuPM] ok 9 - RAKUPM_HTTP_DEBUG=1：不开 :debug 也能打开排障（不改动调用点）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-post-json.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - post-json 模拟成功（ok=True）
  [RakuPM] ok 2 - post-json 模拟状态码 200
  [RakuPM] ok 3 - 命令行含 -H Content-Type: application/json
  [RakuPM] ok 4 - 命令行不含 -F（不是 multipart）
  [RakuPM] ok 5 - 命令行含 -d（JSON 请求体）
  [RakuPM] ok 6 - JSON 体可被解析为对象
  [RakuPM] ok 7 - JSON 体含 username=u1
  [RakuPM] ok 8 - JSON 体含 password=p1
  [RakuPM] ok 9 - 带 auth 时命令行含 -H Authorization: Zef <key>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/http-wire.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - Tinyish：If-None-Match 真的出现在请求头里（不能塞进 .new）
  [RakuPM] ok 2 - Tinyish：304 被识别为「未修改」
  [RakuPM] ok 3 - Tinyish：停流时 2s 超时生效（实测 2.1s，未无限挂）
  [RakuPM] ok 4 - Tinyish：超时后后端按失败处理（不是静默成功）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-build-warning.t
  [RakuPM] ok 1 - NoRes：install 主动提示「构建痕迹」
  [RakuPM] ok 2 - NoRes：告警点名缺失的资源 libraries/ghost
  [RakuPM] ok 3 - NoRes：consistency-issues 仍能报出（抽取未破坏）
  [RakuPM] ok 4 - Skipped：install 提示被 --no-build 跳过
  [RakuPM] ok 5 - PlainY：正常包 install 不刷构建噪音
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-git-url-heuristic.t
  [RakuPM] ok 1 - A3: 本地 .git 目录未被误当 git URL 去 clone
  [RakuPM] ok 2 - A3: 本地 .git 目录被当本地安装（install-from-dir）
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/install-options.t
  [RakuPM] 1..13
  [RakuPM] ok 1 - test-timeout 默认 0
  [RakuPM] ok 2 - pins 默认空
  [RakuPM] ok 3 - recursive 默认 False
  [RakuPM] ok 4 - keep-store 默认 False
  [RakuPM] ok 5 - deps-only 默认 False
  [RakuPM] ok 6 - 全默认时 describe 返回 (默认)
  [RakuPM] ok 7 - with 改 pins 生效
  [RakuPM] ok 8 - 原对象不被污染（不可变）
  [RakuPM] ok 9 - describe 含 test-timeout
  [RakuPM] ok 10 - describe 含 recursive
  [RakuPM] ok 11 - describe 含 keep-store
  [RakuPM] ok 12 - describe 含 pins 计数
  [RakuPM] ok 13 - describe 含 deps-only
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/installer-generations.t
  [RakuPM] ok 1 - 没有世代时 current 是空串
  [RakuPM] ok 2 - 没有世代时 list 为空
  [RakuPM] ok 3 - 目录还不存在时 next-id 也返回 000001（不炸）
  [RakuPM] ok 4 - begin 分配 000001
  [RakuPM] ok 5 - begin 建了世代目录
  [RakuPM] ok 6 - begin 写了 before.json（回滚的真值来源）
  [RakuPM] ok 7 - begin 不动 current —— 只有提交才算数
  [RakuPM] ok 8 - finish 把该世代设为 current
  [RakuPM] ok 9 - finish 后有 1 个世代
  [RakuPM] ok 10 - meta.json 记下本次装了 A 1.0（"name version" 形式）
  [RakuPM] ok 11 - list 标出当前世代
  [RakuPM] ok 12 - finish 写了 manifest.json（提交后的账本）
  [RakuPM] ok 13 - 第二个世代 id 递增
  [RakuPM] ok 14 - discard 删掉了半成品世代
  [RakuPM] ok 15 - discard 不影响已有世代
  [RakuPM] ok 16 - discard 掉的 id 被复用（不留空洞）
  [RakuPM] ok 17 - 累计 4 个世代（000001..000004）
  [RakuPM] ok 18 - 当前世代是最新的
  [RakuPM] ok 19 - prune(3) 只留 3 个
  [RakuPM] ok 20 - 当前世代永不被裁掉
  [RakuPM] ok 21 - 留下的是最新的 3 个（id 是零填充十进制，字典序 == 数值序）
  [RakuPM] ok 22 - generation-dir 能定位到某个世代
  [RakuPM] ok 23 - 被裁掉的世代目录真的没了
  [RakuPM] 1..23
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/installer-shell-templates.t
  [RakuPM] ok 1 - bash：以 shebang 开头（否则 exec 不了）
  [RakuPM] ok 2 - bash：必须是 LF（带 CR 会让 Unix 上的 exec 失败）
  [RakuPM] ok 3 - bash：内嵌 store 绝对路径（不靠符号链接解析）
  [RakuPM] ok 4 - bash：设 RAKULIB 且带 inst \# 前缀（少了它 Rakudo 读不出多版本元数据）
  [RakuPM] ok 5 - bash：入口写死为安装时的版本（0.78.0 起免掉每次调用 ls|sort -V 的外部进程开销）
  [RakuPM] ok 6 - bash：写死入口不在时才退回探测最新版本（fallback）
  [RakuPM] ok 7 - bash：fallback 里优先用 GNU sort -V 挑最新版本
  [RakuPM] ok 8 - bash：fallback 里 BSD sort 没有 -V 时退回字典序
  [RakuPM] ok 9 - bash：优先用 PATH 上的 raku（跟系统更新走）
  [RakuPM] ok 10 - bash：PATH 找不到 raku 时兜底到安装时的绝对路径（zef install 场景实测 exit 127）
  [RakuPM] ok 11 - bash：显式把前缀传给 CLI（--target），wrapper 属于哪个前缀就动哪个前缀
  [RakuPM] ok 12 - .bat：用 CRLF（cmd 的传统行尾）
  [RakuPM] ok 13 - .bat：设 RAKULIB
  [RakuPM] ok 14 - .bat：注释里带生成时的版本号
  [RakuPM] ok 15 - .bat：入口写死绝对路径（cmd 没有 semver sort，做不到运行时挑最新）
  [RakuPM] ok 16 - .bat：有 fallback 分支（raku 不在 PATH 时用绝对路径）
  [RakuPM] ok 17 - .bat：注释明确禁止在前面用 where 探测（where 不认 Git Bash 的 /c/... 路径，会误判找不到）
  [RakuPM] ok 18 - .bat：显式传前缀（整段加双引号，带空格的路径才传得完整）
  [RakuPM] ok 19 - .ps1：CRLF（仅为与 .bat 对齐，PowerShell 本身不挑）
  [RakuPM] ok 20 - .ps1：设 RAKULIB
  [RakuPM] ok 21 - .ps1：用 @args 传参（绕开 cmd 的二次解析）
  [RakuPM] ok 22 - .ps1：有 try 块
  [RakuPM] ok 23 - .ps1：捕获 Win32Exception —— raku 不在 PATH 时 & 抛的就是它
  [RakuPM] ok 24 - .ps1：显式传前缀（单引号串，不做插值）
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-failure-nojson.t
  [RakuPM] ok 1 - JSON 缺失时，内置兜底规则仍识别 Log::Async 12-context（Windows）
  [RakuPM] ok 2 - JSON 缺失时，非 Log::Async 包仍不识别
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-test-failure.t
  [RakuPM] ok 1 - Log::Async 12-context 的 Windows 失败特征被正确识别（真实双反斜杠形态，仅 Windows）
  [RakuPM] ok 2 - Log::Async 12-context（理想单反斜杠形态）也能识别
  [RakuPM] ok 3 - 非 12-context 测试文件不识别
  [RakuPM] ok 4 - 非 Log::Async 包不识别
  [RakuPM] ok 5 - 通用语法错误不识别为已知失败
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/known-windows-failures-data.t
  [RakuPM] ok 1 - 数据文件存在且可读
  [RakuPM] ok 2 - 规则数组非空
  [RakuPM] ok 3 - 含 Log::Async 规则
  [RakuPM] ok 4 - Log::Async 规则按测试文件名前缀 12-context 过滤
  [RakuPM] ok 5 - Log::Async 规则含失败特征子串列表
  [RakuPM] ok 6 - 含 Windows 反斜杠形态
  [RakuPM] ok 7 - 含正斜杠形态
  [RakuPM] ok 8 - 规则 Log::Async 有 name
  [RakuPM] ok 9 - 规则 Log::Async 有 contains 子串列表
  [RakuPM] 1..9
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ledger.t
  [RakuPM] ok 1 - 未写入前 exists 为假
  [RakuPM] ok 2 - 不存在时 entries 返回空
  [RakuPM] ok 3 - 未装过的包版本列表为空
  [RakuPM] ok 4 - 未装过的包激活版本是 Str 空值
  [RakuPM] ok 5 - 未装过的包提交号为空串
  [RakuPM] ok 6 - modify 在条目不存在时新建
  [RakuPM] ok 7 - 新建条目的激活版本正确
  [RakuPM] ok 8 - modify 对已存在条目是就地更新（不新增）
  [RakuPM] ok 9 - 更新后激活版本跟着变
  [RakuPM] ok 10 - 第二个包被追加
  [RakuPM] ok 11 - modify-existing 对不存在的条目返回 False
  [RakuPM] ok 12 - modify-existing 不会凭空造出条目
  [RakuPM] ok 13 - modify-existing 对已存在条目返回 True
  [RakuPM] ok 14 - modify-existing 的修改已落盘
  [RakuPM] ok 15 - installed-versions 按 semver 升序（0.9.2 在 0.13.0 之前）
  [RakuPM] ok 16 - installed-version 取 semver 最高（不是字典序最高 0.9.2）
  [RakuPM] ok 17 - versions-of(%entry) 同样走 semver 排序
  [RakuPM] ok 18 - versions-of 兼容只有 version 字段的老条目
  [RakuPM] ok 19 - git 提交号可写可读
  [RakuPM] ok 20 - remove(:version) 只去掉指定版本
  [RakuPM] ok 21 - 去掉低版本后激活版本仍是 2.0
  [RakuPM] ok 22 - 版本全被去掉后整条移除
  [RakuPM] ok 23 - remove 无版本参数时整包移除
  [RakuPM] ok 24 - remove 不误伤别的包
  [RakuPM] ok 25 - 账本落盘是 JSON 对象行
  [RakuPM] ok 26 - 落盘内容含预期字段
  [RakuPM] ok 27 - 损坏账本报「解析失败」（可读）
  [RakuPM] ok 28 - 报错里带上账本路径（便于定位）
  [RakuPM] ok 29 - modify 自动写死主键 name（调用方漏设也不会写出无主键条目）
  [RakuPM] ok 30 - 再次 modify 同名校验为主键命中，不产生重影条目
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-index-cache.t
  [RakuPM] ok 1 - 首次查询：仓库里有 Alpha
  [RakuPM] ok 2 - Alpha 版本正确
  [RakuPM] ok 3 - （前置）磁盘上已放入 Beta 目录
  [RakuPM] ok 4 - 缓存生效：新增的 Beta 在 refresh 之前不可见
  [RakuPM] ok 5 - 缓存里的 Alpha 仍在
  [RakuPM] ok 6 - refresh 之后 Beta 可见（缓存被清掉重扫）
  [RakuPM] ok 7 - refresh 之后 Alpha 仍在
  [RakuPM] ok 8 - Beta 版本正确
  [RakuPM] ok 9 - find-providers 能找到 Beta
  [RakuPM] ok 10 - source-dir-for 能给出 Beta 的源码目录
  [RakuPM] ok 11 - 重复查询返回相同结果（缓存幂等）
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-repo.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 传目录 → 识别为本地仓库（已添加本地仓库 'my-dists' → /tmp/rakupm-localrepo-637812-1797119192/my-dists（优先级  \#4）
  [RakuPM] #   目录即索引：往里放「含 META6.json 的子目录」就等于收录一个发行版）
  [RakuPM] ok 2 - 配置里写入了 1 条该目录的 local 条目
  [RakuPM] ok 3 - 名字默认取目录 basename
  [RakuPM] ok 4 - 本地仓库路径存为绝对路径
  [RakuPM] ok 5 - --name 可自定义本地仓库名字
  [RakuPM] ok 6 - 重复添加会被挡住（本地仓库 'my-dists' 已在列表中（/tmp/rakupm-localrepo-637812-1797119192/my-dists））
  [RakuPM] ok 7 - 重复添加后仍然只有 1 条
  [RakuPM] ok 8 - 按路径可移除本地仓库（已移除仓库 'my-dists'）
  [RakuPM] ok 9 - 移除后条目已消失
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/local-skip-bad-meta.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - 坏 META 文件被跳过，正常包 Good::Pkg 仍被索引
  [RakuPM] ok 2 - 根目录坏 META 数组未被当成发行版
  [RakuPM] ok 3 - 子目录坏 META 数组未被当成发行版
  [RakuPM] ok 4 - find-providers(Good::Pkg) 命中 Good::Pkg
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/lock-file.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-637883-1797119195/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-637883-1797119195/proj.lock
  [RakuPM] ok 1 - override: install-from-dir 不抛异常
  [RakuPM] ok 2 - override: 锁落到显式 lock-path
  [RakuPM] ok 3 - override: target 内不再生成 raku-pm.lock（已外置到项目路径）
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-637883-1797119195/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-637883-1797119195/target-default/raku-pm.lock
  [RakuPM] ok 4 - default: install-from-dir 不抛异常
  [RakuPM] ok 5 - default: 锁仍在 target/raku-pm.lock
  [RakuPM] ok 6 - default: lock-path 默认等于 target/raku-pm.lock（库调用方行为不变）
  [RakuPM] ok 7 - CLI --lock-file: 退出码 0
  [RakuPM] ok 8 - CLI --lock-file: 锁落到指定路径
  [RakuPM] ok 9 - CLI --lock-file: target 内不生成锁
  [RakuPM] ok 10 - CLI cwd 默认: 退出码 0
  [RakuPM] ok 11 - CLI cwd 默认: 锁落到当前工作目录 raku-pm.lock（可提交）
  [RakuPM] ok 12 - CLI cwd 默认: target 内不生成锁
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/match.t
  [RakuPM] 1..17
  [RakuPM] ok 1 - 发行名精确 → 0
  [RakuPM] ok 2 - 发行名前缀 → 1
  [RakuPM] ok 3 - 发行名子串 → 2
  [RakuPM] ok 4 - 模块名精确 → 3
  [RakuPM] ok 5 - 模块名前缀 → 4
  [RakuPM] ok 6 - 模块名子串 → 5
  [RakuPM] ok 7 - 无命中 → 未定义（Nil）
  [RakuPM] ok 8 - 空名 + 空模块表 → 未定义（不崩）
  [RakuPM] ok 9 - 大小写不敏感
  [RakuPM] ok 10 - 名字档优先于模块名档（取最优/最小）
  [RakuPM] ok 11 - 不匹配描述文本/方法名（method）——匹配只看发行名与模块名
  [RakuPM] ok 12 - match-exact 精确发行名 → True
  [RakuPM] ok 13 - match-exact 精确模块名 → True（目录名 Web-App ≠ 模块名 Web::App）
  [RakuPM] ok 14 - match-exact 子串不命中（子串留给 search）
  [RakuPM] ok 15 - match-exact 模块名前缀不命中
  [RakuPM] ok 16 - match-any 子串命中 → True
  [RakuPM] ok 17 - match-any 无命中 → False
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/md5.t
  [RakuPM] ok 1 - RFC 1321 向量：「」
  [RakuPM] ok 2 - RFC 1321 向量：「a」
  [RakuPM] ok 3 - RFC 1321 向量：「abc」
  [RakuPM] ok 4 - RFC 1321 向量：「message digest」
  [RakuPM] ok 5 - RFC 1321 向量：「abcdefghijklmnopqrst…」
  [RakuPM] ok 6 - RFC 1321 向量：「12345678901234567890…」
  [RakuPM] ok 7 - Blob 入口与 Str 入口结果一致
  [RakuPM] ok 8 - 同输入两次结果稳定
  [RakuPM] ok 9 - native-md5-available 返回 Bool（不抛错）
  [RakuPM] ok 10 - 原生与纯 Raku 结果一致：（空串）
  [RakuPM] ok 11 - 原生与纯 Raku 结果一致：a
  [RakuPM] ok 12 - 原生与纯 Raku 结果一致：abc
  [RakuPM] ok 13 - 原生与纯 Raku 结果一致：message digest
  [RakuPM] ok 14 - 原生与纯 Raku 结果一致：raku-pmraku-pmra…
  [RakuPM] ok 15 - 原生与纯 Raku 结果一致：中文内容 · 测试
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/message.t
  [RakuPM] ok 1 - EXIT-OK = 0（成功；含无参数打印帮助这种纯查询）
  [RakuPM] ok 2 - EXIT-FAIL = 1（业务失败与用法错共用 —— 勿轻改成 2）
  [RakuPM] ok 3 - usage-die 抛出的 message 与传入逐字一致
  [RakuPM] ok 4 - fail-die 抛出的 message 与传入逐字一致
  [RakuPM] ok 5 - 环境噪音过滤：没有噪音时逐字节原样保留（过滤不是"顺手清屏"）
  [RakuPM] ok 6 - 环境噪音过滤：剥掉 rakudo 的 .pm 提示块（噪音在产品输出之后）
  [RakuPM] ok 7 - 环境噪音过滤：噪音在产品输出之前同样剥掉
  [RakuPM] ok 8 - 环境噪音过滤【不放松】：产品自己多写的一行不许被当作噪音丢掉（负面断言）
  [RakuPM] ok 9 - msg-* 不改变退出码（正常结束为 0）
  [RakuPM] ok 10 - msg-* 不写 stdout —— 正常输出流不被报错污染
  [RakuPM] ok 11 - msg-error/warn/hint 各写一行到 stderr，且【不加任何前缀】（rakudo 自身的 RAKULIB 提示已按上面的边界剥离）
  [RakuPM] ok 12 - Message 的输出不含任何 ANSI 转义（上色归 RakuPM::UI 管）
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta-definedness.t
  [RakuPM] ok 1 - 不加守卫时确实喷 string-context 警告（这就是要防的坑）
  [RakuPM] ok 2 - 警告不影响退出码（所以它很容易被忽略，只在 stderr 上刷一行）
  [RakuPM] ok 3 - 不加守卫时语义仍正确（只是吵）
  [RakuPM] ok 4 - 加上 // 兜底后完全没有 string-context 警告
  [RakuPM] ok 5 - 加了守卫仍正常退出
  [RakuPM] ok 6 - 加了守卫语义不变
  [RakuPM] ok 7 - 两种写法的判定结果一致
  [RakuPM] ok 8 - 没有任何 meta<...> 直接做字符串比较的地方（都必须先 // 兜 undefined）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta-type-errors.t
  [RakuPM] ok 1 - 正控：合法的 META6 解析成功
  [RakuPM] ok 2 - version 是数字（最常见的笔误）：抛错（JSON 里版本号忘了加引号）
  [RakuPM] ok 3 -   「version 是数字（最常见的笔误）」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 4 -   「version 是数字（最常见的笔误）」报错含「「version」」
  [RakuPM] ok 5 -   「version 是数字（最常见的笔误）」报错含「期望字符串」
  [RakuPM] ok 6 -   「version 是数字（最常见的笔误）」报错含「Rat」
  [RakuPM] ok 7 - name 是数字：抛错（名字写成了数字）
  [RakuPM] ok 8 -   「name 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 9 -   「name 是数字」报错含「「name」」
  [RakuPM] ok 10 -   「name 是数字」报错含「期望字符串」
  [RakuPM] ok 11 -   「name 是数字」报错含「Int」
  [RakuPM] ok 12 - version 是数组：抛错（照抄了别处的数组格式）
  [RakuPM] ok 13 -   「version 是数组」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 14 -   「version 是数组」报错含「「version」」
  [RakuPM] ok 15 -   「version 是数组」报错含「期望字符串」
  [RakuPM] ok 16 -   「version 是数组」报错含「Array」
  [RakuPM] ok 17 - description 是数字：抛错（描述写成数字）
  [RakuPM] ok 18 -   「description 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 19 -   「description 是数字」报错含「「description」」
  [RakuPM] ok 20 -   「description 是数字」报错含「期望字符串」
  [RakuPM] ok 21 -   「description 是数字」报错含「Int」
  [RakuPM] ok 22 - builder 是数字：抛错（builder 写成数字）
  [RakuPM] ok 23 -   「builder 是数字」报错点名了文件（用户能定位到哪个文件）
  [RakuPM] ok 24 -   「builder 是数字」报错含「「builder」」
  [RakuPM] ok 25 -   「builder 是数字」报错含「期望字符串」
  [RakuPM] ok 26 -   「builder 是数字」报错含「Int」
  [RakuPM] ok 27 - 缺 name：抛错（不是裸的 Type check failed）
  [RakuPM] ok 28 -   「缺 name」报错说明是「缺少必填字段」
  [RakuPM] ok 29 -   「缺 name」报错点名缺失的是「name」
  [RakuPM] ok 30 - 缺 version：抛错（不是裸的 Type check failed）
  [RakuPM] ok 31 -   「缺 version」报错说明是「缺少必填字段」
  [RakuPM] ok 32 -   「缺 version」报错点名缺失的是「version」
  [RakuPM] ok 33 - version 是 null：抛错（不是裸的 Type check failed）
  [RakuPM] ok 34 -   「version 是 null」报错说明是「缺少必填字段」
  [RakuPM] ok 35 -   「version 是 null」报错点名缺失的是「version」
  [RakuPM] ok 36 - （前提）version 写成 1.0 会抛错
  [RakuPM] ok 37 - 数值分支不回显会改变语义的字面量（1.0 的 gist 是 1，照抄会把版本改成 1）
  [RakuPM] ok 38 -   改为给出方法性提示（加一对引号），而不是让用户照抄一个值
  [RakuPM] ok 39 - 生态索引行：version 是数字同样给可读报错（不抛裸 Type check failed）
  [RakuPM] ok 40 -   报错点名数据来源（生态索引行）与条目名（便于定位到具体索引行）
  [RakuPM] ok 41 - 端到端：安装「版本号类型写错」的包 → 退出码 1
  [RakuPM] ok 42 -   stderr 里能找到出问题的文件名
  [RakuPM] ok 43 -   stderr 里能找到出问题的字段名
  [RakuPM] ok 44 -   不再把裸的 Raku 内部异常（Type check failed）甩给用户
  [RakuPM] ok 45 - resources 里的 null 元素被滤掉（不留下空串资源名）
  [RakuPM] ok 46 - 不喷 "Use of uninitialized value" 警告（修复前 Config 1.3.0 会喷）
  [RakuPM] ok 47 - （顺带）该行其余字段照常解析
  [RakuPM] ok 48 - auth 是数组形态（实测 Text::Sift4）：能解析（不回退成裸异常）
  [RakuPM] ok 49 - auth 是数组形态（实测 Text::Sift4） → 归一成「github:titsuki」
  [RakuPM] ok 50 - auth 是null 形态（实测 58 行是 "auth": null）：能解析（不回退成裸异常）
  [RakuPM] ok 51 - auth 是null 形态（实测 58 行是 "auth": null） → 归一成「unknown」
  [RakuPM] 1..51
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/meta6-local.t
  [RakuPM] 1..14
  [RakuPM] ok 1 - name
  [RakuPM] ok 2 - version
  [RakuPM] ok 3 - auth
  [RakuPM] ok 4 - provides 平铺为模块名列表
  [RakuPM] ok 5 - provides-module 命中
  [RakuPM] ok 6 - depends 平铺为 name => constraint
  [RakuPM] ok 7 - ver<> 内约束被正确提取
  [RakuPM] ok 8 - 无约束默认为 *
  [RakuPM] ok 9 - Local repo 识别 META6.json
  [RakuPM] ok 10 - 发行版名字取自 META6
  [RakuPM] ok 11 - 0.37.0 起 META.json 不再被当发行版识别（只有 META6.json 算数）
  [RakuPM] ok 12 - auth 写成数组时归一成字符串（不再类型检查失败）
  [RakuPM] ok 13 - 数组形态的 auth 正常参与 identity 拼接
  [RakuPM] ok 14 - depends 写成数组（含 URI:ver<0.3.8> 约束）也能解析出每个依赖
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/multi-version.t
  [RakuPM] ok 1 - store 里两个版本共存
  [RakuPM] ok 2 - store 写了 raku-pm 的 META.json
  [RakuPM] ok 3 - store 也写了 Raku 标准的 META6.json
  [RakuPM] ok 4 - META6.json 的 provides 是 模块名=>相对路径（由 lib/ 反推）
  [RakuPM] ok 5 - 路径用正斜杠（Windows 的反斜杠会让 Distribution::Path 拼错）
  [RakuPM] ok 6 - META6.json 记了发行版名
  [RakuPM] ok 7 - META6.json 记了版本
  [RakuPM] ok 8 - 加了 META6.json 后指纹校验仍通过
  [RakuPM] ok 9 - 真实存在的模块进了 provides
  [RakuPM] ok 10 - 文件不存在的模块被跳过
  [RakuPM] ok 11 - 两个版本都记为已安装
  [RakuPM] ok 12 - installed-version 取最高的那个
  [RakuPM] ok 13 - 同一发行版的多版本只占一条记录
  [RakuPM] ok 14 - 存在 CUR::Installation 的 prefix 目录
  [RakuPM] ok 15 - RAKULIB 条目带 inst \# 前缀（少了它读不到版本元数据）
  [RakuPM] ok 16 - use :ver<1.1.0> 真的拿到 1.1.0（关键：不是被激活的 2.0.0）
  [RakuPM] ok 17 - use :ver<2.0.0> 拿到 2.0.0
  [RakuPM] ok 18 - 不指定版本时拿到最高的那个
  [RakuPM] ok 19 - 范围约束 :ver<1.1+> 匹配到 2.0.0
  [RakuPM] ok 20 - 范围约束 :ver<1.0+> 匹配到 2.0.0
  [RakuPM] ok 21 - 要一个没装的版本会失败
  [RakuPM] ok 22 - 且报的是「找不到」，而不是加载了别的版本
  [RakuPM] ok 23 - 按版本卸载前：1.1.0 与 2.0.0 都在
  [RakuPM] ok 24 - 按版本卸载：2.0.0 被清掉，1.1.0 保留
  [RakuPM] ok 25 - 激活版本回落到剩余里最高的 1.1.0
  [RakuPM] ok 26 - 账本条目仍在（整包没被连根拔起）
  [RakuPM] ok 27 - 卸掉最高的 2.0.0 后，无约束 use 改加载 1.1.0
  [RakuPM] ok 28 - 不给 version：整包卸载后账本为空
  [RakuPM] ok 29 - 整包卸载后查不到任何版本
  [RakuPM] ok 30 - 卸载后 use 该模块会失败
  [RakuPM] ok 31 - 老账本（无 versions 字段）也能读出版本
  [RakuPM] ok 32 - 老账本的 installed-version 正常
  [RakuPM] 1..32
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/named-arg-check.t
  [RakuPM] 1..13
  [RakuPM] ok 1 - ① 抓到 :ver（形参其实叫 :version）
  [RakuPM] ok 2 - ② 正确名字不报
  [RakuPM] ok 3 - ③ 属性名算已声明（has $.path / has $!token）
  [RakuPM] ok 4 - ④ 核心 API（run 的 :out/:err/:cwd）在白名单里
  [RakuPM] ok 5 - ⑤ Mu:D / Str:D 类型笑脸不算 colonpair
  [RakuPM] ok 6 - ⑥ RakuPM::Foo::Bar 的 :: 不算 colonpair
  [RakuPM] ok 7 - ⑦ %( ... ) 里的键豁免（Hash 字面量）
  [RakuPM] ok 8 - ⑧ 行注释里的 :ver 不报
  [RakuPM] ok 9 - ⑨ heredoc 内容里的 :nope 不报
  [RakuPM] ok 10 - ⑩ heredoc 结束后代码恢复正常（遮蔽没一路吞掉后面）
  [RakuPM] ok 11 - ⑪ 跨行签名的形参收全（:alpha/:beta 都认）
  [RakuPM] ok 12 - ⑫ 结束标记不存在时不当作 heredoc（否则会静默吞掉后面整段代码）
  [RakuPM] ok 13 - ⑬ 项目自身 0 嫌疑（工具对自己也要成立）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/named-arg-wiring.t
  [RakuPM] ok 1 - 前提：两个版本都已装
  [RakuPM] 已卸载 Wire 2.0.0
  [RakuPM] 以下 1 个包不再被任何已装包依赖（当初是作为依赖装进来的）：
  [RakuPM]   · Wire 1.1.0
  [RakuPM]   raku-pm autoremove        可以把它们一起清掉
  [RakuPM]   raku-pm autoremove --dry  只看不动
  [RakuPM] ok 2 - 按版本卸载：只清掉 2.0.0，1.1.0 保留（修复前 `:$ver` 被静默丢弃 → 两个版本全被删掉）
  [RakuPM] ok 3 - 账本条目仍在（不是把整包连根拔起）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-lib-scan.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 真实声明（注释前）被识别：zzz-real
  [RakuPM] ok 2 - 真实声明（独立行）被识别：another-real
  [RakuPM] ok 3 - POD 之后的真实声明仍被识别：after-real（状态复位）
  [RakuPM] ok 4 - 注释里的 is native('foo') 样板被忽略
  [RakuPM] ok 5 - 注释里的 is native('duckdb') 样板被忽略
  [RakuPM] ok 6 - 注释里的 is native('...') 样板被忽略
  [RakuPM] ok 7 - 行尾注释里的样板被忽略：commented-out
  [RakuPM] ok 8 - POD =begin 块里的样例被忽略：pod-foo
  [RakuPM] ok 9 - POD =begin 块里的样例被忽略：pod-duckdb
  [RakuPM] ok 10 - POD =for 缩写块里的样例被忽略：pod-bar
  [RakuPM] ok 11 - heredoc 之后（无空行）的真实声明仍被识别：heredoc-real
  [RakuPM] ok 12 - heredoc 正文里的 is native(...) 样板被忽略：heredoc-fake
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-lib.t
  [RakuPM] 1..50
  [RakuPM] ok 1 - 强制 win32
  [RakuPM] ok 2 - 强制 darwin
  [RakuPM] ok 3 - 强制 linux
  [RakuPM] ok 4 - 不指定时自动探测出三者之一
  [RakuPM] ok 5 - os-label：Windows
  [RakuPM] ok 6 - os-label：macOS
  [RakuPM] ok 7 - os-label：Linux/Unix
  [RakuPM] ok 8 - Windows：sqlite3 → sqlite3.dll（无 lib 前缀）
  [RakuPM] ok 9 - macOS：sqlite3 → libsqlite3.dylib
  [RakuPM] ok 10 - Linux：sqlite3 → libsqlite3.so
  [RakuPM] ok 11 - sqlite3 在三套系统上确实是三个不同的文件名
  [RakuPM] ok 12 - 未知库 Windows：优先不带 lib 前缀
  [RakuPM] ok 13 - 未知库 macOS：优先带 lib 前缀
  [RakuPM] ok 14 - 未知库 Linux：优先带 lib 前缀
  [RakuPM] ok 15 - 带 .so.N 的原样返回
  [RakuPM] ok 16 - 带 .dll 的原样返回
  [RakuPM] ok 17 - 空字符串没有候选
  [RakuPM] ok 18 - 纯空白没有候选
  [RakuPM] ok 19 - Ubuntu → debian 族（apt）
  [RakuPM] ok 20 - Fedora → rhel 族（dnf）
  [RakuPM] ok 21 - Arch → arch 族（pacman）
  [RakuPM] ok 22 - Alpine → alpine 族（apk）
  [RakuPM] ok 23 - openSUSE → suse 族（zypper）
  [RakuPM] ok 24 - 认不出的发行版退回泛用 linux
  [RakuPM] ok 25 - Windows 直接按系统给命令，不细分发行版
  [RakuPM] ok 26 - Linux 认不出发行版时列出各家族命令
  [RakuPM] ok 27 - 且不会误给 Windows 的安装命令
  [RakuPM] ok 28 - Windows 提示 vcpkg/choco
  [RakuPM] ok 29 - macOS 提示 brew
  [RakuPM] ok 30 - Ubuntu 提示 apt
  [RakuPM] ok 31 - Fedora 上给的是 dnf 命令而不是 apt
  [RakuPM] ok 32 - 未知库不瞎编安装命令
  [RakuPM] ok 33 - Windows 有搜索路径
  [RakuPM] ok 34 - macOS 有搜索路径
  [RakuPM] ok 35 - Linux 有搜索路径
  [RakuPM] ok 36 - Windows 搜索路径里含盘符或 Windows 系统目录
  [RakuPM] ok 37 - macOS 搜索路径是 Unix 风格绝对路径
  [RakuPM] ok 38 - Linux 搜索路径是 Unix 风格绝对路径
  [RakuPM] ok 39 - Linux 搜索路径含 Debian 系的多架构目录
  [RakuPM] ok 40 - 过滤掉长度不足的无效 PATH 条目
  [RakuPM] ok 41 - 能在搜索路径里找到库（按本系统文件名规则拼出名字）
  [RakuPM] ok 42 - installed 返回 True
  [RakuPM] ok 43 - 找不到的库返回 False
  [RakuPM] ok 44 - find 找不到时返回未定义的 IO::Path
  [RakuPM] ok 45 - check 返回每项一个结果
  [RakuPM] ok 46 - check：存在的库 found=True
  [RakuPM] ok 47 - check：缺失的库 found=False
  [RakuPM] ok 48 - check：缺失的库带安装提示
  [RakuPM] ok 49 - Distribution.native-libs 直接喂给 check
  [RakuPM] ok 50 - Windows 上两条 native 依赖都解析成 .dll 文件名
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-normalize.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - Linux：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 2 - Linux：macOS/Windows 候选被丢弃
  [RakuPM] ok 3 - macOS：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 4 - macOS：Linux/Windows 候选被丢弃
  [RakuPM] ok 5 - Windows：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 6 - Windows：Linux/macOS 候选被丢弃
  [RakuPM] ok 7 - 未知/无扩展名库原样保留，不被误并
  [RakuPM] ok 8 - 单一平台无关库名保持不变
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/native-search-path.t
  [RakuPM] ok 1 - 搜索路径非空
  [RakuPM] ok 2 - 搜索路径没有重复项
  [RakuPM] ok 3 - 搜索路径没有以分隔符结尾的（避免拼出双斜杠）
  [RakuPM] ok 4 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] ok 5 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/p1-readonly-cmds.t
  [RakuPM] ok 1 - outdated 退出码 0
  [RakuPM] ok 2 - outdated 在空前缀下给出明确结论
  [RakuPM] ok 3 - doctor 退出码 0
  [RakuPM] ok 4 - doctor 含小节：〔1/7〕RAKULIB
  [RakuPM] ok 5 - doctor 含小节：〔2/7〕PATH
  [RakuPM] ok 6 - doctor 含小节：〔3/7〕残留暂存
  [RakuPM] ok 7 - doctor 含小节：〔4/7〕账本
  [RakuPM] ok 8 - doctor 含小节：〔5/7〕运行环境
  [RakuPM] ok 9 - doctor 含小节：〔6/7〕锁文件
  [RakuPM] ok 10 - doctor 含小节：〔7/7〕作者侧凭据
  [RakuPM] ok 11 - doctor 含小节：总评
  [RakuPM] ok 12 - completions bash 退出码 0
  [RakuPM] ok 13 - bash 补全含 _raku_pm 函数
  [RakuPM] ok 14 - bash 补全含三个新命令
  [RakuPM] ok 15 - bash 补全含 update（B1：补全脚本与 %CMD_FLAGS 同一来源）
  [RakuPM] ok 16 - completions fish 退出码 0
  [RakuPM] ok 17 - fish 补全含 complete -c raku-pm
  [RakuPM] ok 18 - completions zsh 退出码 0
  [RakuPM] ok 19 - zsh 补全含 bashcompinit 引导
  [RakuPM] ok 20 - completions pwsh 退出码 0
  [RakuPM] ok 21 - pwsh 补全含 Register-ArgumentCompleter
  [RakuPM] ok 22 - completions 不支持的 shell 非 0 退出
  [RakuPM] ok 23 - 报错说明不支持的 shell
  [RakuPM] ok 24 - 别名 e 退出码 0（= env）
  [RakuPM] ok 25 - 别名 e 真的派发到 env（输出环境赋值）
  [RakuPM] ok 26 - 别名 doc 退出码 0（= doctor）
  [RakuPM] ok 27 - 别名 doc 真的派发到 doctor
  [RakuPM] ok 28 - 别名 un 无参数非 0 退出（= uninstall 的用法校验）
  [RakuPM] ok 29 - 别名 un 派发到 uninstall 的报错分支
  [RakuPM] ok 30 - bash 补全含简写别名 i / rm
  [RakuPM] ok 31 - help upgrade 退出码 0
  [RakuPM] ok 32 - help upgrade 段强调可复现提示（A8）
  [RakuPM] ok 33 - help 退出码 0（A7）
  [RakuPM] ok 34 - help 别名表列出 rdeps（= rdepends，A7）
  [RakuPM] ok 35 - help 别名表列出 gens（= generations，A7）
  [RakuPM] 1..35
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/path-safety.t
  [RakuPM] 1..85
  [RakuPM] ok 1 - 合法分量「A::B::C」→「A-B-C」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 2 - 合法分量「0.2」→「0.2」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 3 - 合法分量「RakuPM」→「RakuPM」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 4 - 合法分量「1.0.0+meta」→「1.0.0+meta」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 5 - 合法分量「2026.08」→「2026.08」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 6 - 合法分量「JSON::Fast」→「JSON-Fast」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 7 - 合法分量「File::Temp」→「File-Temp」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 8 - 合法分量「v0.2.0」→「v0.2.0」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 9 - 合法分量「foo-bar」→「foo-bar」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 10 - 单个冒号也归一到 -（避开 Windows ADS）
  [RakuPM] ok 11 - 同上（第二个真实样本）
  [RakuPM] ok 12 - 拒绝「../../evil」（相对穿越（本漏洞的原始载荷））
  [RakuPM] ok 13 -   错误信息点名原因（含「路径分隔符」）：路径分量「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 14 - 拒绝「..」（分量恰为 ..）
  [RakuPM] ok 15 -   错误信息点名原因（含「. 或 ..」）：路径分量「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 16 - 拒绝「.」（分量恰为 .）
  [RakuPM] ok 17 -   错误信息点名原因（含「. 或 ..」）：路径分量「.」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 18 - 拒绝「a/b」（内嵌正斜杠）
  [RakuPM] ok 19 -   错误信息点名原因（含「路径分隔符」）：路径分量「a/b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 20 - 拒绝「a\b」（内嵌反斜杠（Windows 分隔符））
  [RakuPM] ok 21 -   错误信息点名原因（含「路径分隔符」）：路径分量「a\b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 22 - 拒绝「C:/Windows/x」（盘符 + 绝对路径）
  [RakuPM] ok 23 -   错误信息点名原因（含「路径分隔符」）：路径分量「C:/Windows/x」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 24 - 拒绝「../../../../x/y」（多层穿越 + 嵌套）
  [RakuPM] ok 25 -   错误信息点名原因（含「路径分隔符」）：路径分量「../../../../x/y」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 26 - 拒绝「trail.」（结尾点（Windows 会静默剥掉 → 与 trail 撞车））
  [RakuPM] ok 27 -   错误信息点名原因（含「以点结尾」）：路径分量「trail.」以点结尾（Windows 会静默剥掉，与同名前缀目录冲突），拒绝
  [RakuPM] ok 28 - 拒绝「」（空串）
  [RakuPM] ok 29 -   错误信息点名原因（含「为空」）：路径分量 为空，不能作为路径分量
  [RakuPM] ok 30 - 拒绝「   」（纯空白）
  [RakuPM] ok 31 -   错误信息点名原因（含「为空」）：路径分量 为空，不能作为路径分量
  [RakuPM] ok 32 - Windows 保留字符「"」编码成「%22」（不拒绝，理由见上）
  [RakuPM] ok 33 - Windows 保留字符「*」编码成「%2A」（不拒绝，理由见上）
  [RakuPM] ok 34 - Windows 保留字符「%」编码成「%25」（不拒绝，理由见上）
  [RakuPM] ok 35 - Windows 保留字符「|」编码成「%7C」（不拒绝，理由见上）
  [RakuPM] ok 36 - Windows 保留字符「?」编码成「%3F」（不拒绝，理由见上）
  [RakuPM] ok 37 - Windows 保留字符「<」编码成「%3C」（不拒绝，理由见上）
  [RakuPM] ok 38 - Windows 保留字符「>」编码成「%3E」（不拒绝，理由见上）
  [RakuPM] ok 39 - 版本占位符 1.0* → 1.0%2A
  [RakuPM] ok 40 - v<1> → v%3C1%3E
  [RakuPM] ok 41 - 多个保留字符逐个编码
  [RakuPM] ok 42 - 单射性：上述 12 个不同输入没有任何一对撞车（含 `_` 类样本）
  [RakuPM] ok 43 - 输出个数 == 输入个数（编码没有把两个输入合并成一个）
  [RakuPM] ok 44 - 「*」与字面量「%2A」映射到不同结果（这就是 % 必须一起编码的原因）
  [RakuPM] ok 45 - assert-under：子路径在根内 → 通过
  [RakuPM] ok 46 - assert-under：等于根本身 → 通过
  [RakuPM] ok 47 - assert-under：根之外的路径 → die
  [RakuPM] ok 48 - assert-under：同前缀兄弟目录（contain-elsewhere vs contain）→ die（不能只比裸前缀）
  [RakuPM] ok 49 - 正控：合法 name/version（Legit::Mod 1.0.0）安装成功
  [RakuPM] ok 50 - 正控：内容确实落进了 <target>/store/<name>/<version>（证明安装链走到了拼路径那一步）
  [RakuPM] ok 51 - 正控：只有预期的目录，父目录无额外条目
  [RakuPM] ok 52 - 版本号是占位符 `*` 的发行版装得成（修复前在 Windows 上报 Invalid argument）
  [RakuPM] ok 53 - 它落在编码后的目录 store/WinStar/%2A 下，且 store 里没有别的版本目录
  [RakuPM] ok 54 - 发行版内容确实落进了那个编码目录（lib/ + META.json 都在，不是只建了个空壳）
  [RakuPM] ok 55 - 端到端拒绝：name 相对穿越（../../evil / 1.0.0）
  [RakuPM] ok 56 -   拒绝原因可读（不是内部异常）：发行版名「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 57 -   旧实现的逃逸落点不存在：e2e/n-rel/evil（name 相对穿越）
  [RakuPM] ok 58 - 端到端拒绝：name 恰为 ..（.. / 1.0.0）
  [RakuPM] ok 59 -   拒绝原因可读（不是内部异常）：发行版名「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 60 -   旧实现的逃逸落点不存在：e2e/n-dot/tgt/1.0.0（name 恰为 ..）
  [RakuPM] ok 61 - 端到端拒绝：name 内嵌 /（嵌套目录）（a/b / 1.0.0）
  [RakuPM] ok 62 -   拒绝原因可读（不是内部异常）：发行版名「a/b」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 63 -   旧实现的逃逸落点不存在：e2e/n-slash/tgt/store/a（name 内嵌 /（嵌套目录））
  [RakuPM] ok 64 - 端到端拒绝：name 多层穿越（../../../../deep / 1.0.0）
  [RakuPM] ok 65 -   拒绝原因可读（不是内部异常）：发行版名「../../../../deep」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 66 -   旧实现的逃逸落点不存在：deep（name 多层穿越）
  [RakuPM] ok 67 - 端到端拒绝：name 盘符 + 绝对路径（C:/evil / 1.0.0）
  [RakuPM] ok 68 -   拒绝原因可读（不是内部异常）：发行版名「C:/evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 69 -   旧实现的逃逸落点不存在：e2e/n-drv/tgt/store/C-/evil（name 盘符 + 绝对路径）
  [RakuPM] ok 70 - 端到端拒绝：version 相对穿越（Victim / ../../evil）
  [RakuPM] ok 71 -   拒绝原因可读（不是内部异常）：版本号「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 72 -   旧实现的逃逸落点不存在：e2e/v-rel/tgt/evil（version 相对穿越）
  [RakuPM] ok 73 - 端到端拒绝：version 多层穿越（Victim / ../../../../vdeep）
  [RakuPM] ok 74 -   拒绝原因可读（不是内部异常）：版本号「../../../../vdeep」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 75 -   旧实现的逃逸落点不存在：e2e/vdeep（version 多层穿越）
  [RakuPM] ok 76 - 端到端拒绝：version 恰为 ..（Victim / ..）
  [RakuPM] ok 77 -   拒绝原因可读（不是内部异常）：版本号「..」是 . 或 ..，拒绝——疑似路径穿越
  [RakuPM] ok 78 -   旧实现的逃逸落点不存在：e2e/v-dot/tgt/store/META.json（version 恰为 ..）
  [RakuPM] ok 79 - 所有推算出的逃逸落点都不存在（祖先目录未被污染）
  [RakuPM] ok 80 - Store.path-for(name) 净化 → 恶意 name 直接 die
  [RakuPM] ok 81 -   报错点名路径穿越：发行版名「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 82 - Store.path-for(version) 也净化（修复前 version 完全没处理）
  [RakuPM] ok 83 -   报错点名是【版本号】这个分量：版本号「../../evil」含路径分隔符（/ 或 \），拒绝——疑似路径穿越
  [RakuPM] ok 84 - Store.path-for 对合法输入映射不变（历史条目路径不变）
  [RakuPM] ok 85 - lib/ 里没有 `subst('::', '-')` 直接拼路径的旧惯用法（一切路径分量必须走 path-component）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/pin.t
  [RakuPM] ok 1 - 不 pin 时传递依赖 Foo 取最新 2.0
  [RakuPM] ok 2 - pin 让传递依赖 Foo 选到非最新版 1.0
  [RakuPM] ok 3 - 顶层 pin 让 Foo 选到 1.0 而非最新 2.0
  [RakuPM] ok 4 - 依赖方要 2.0 时，pin 1.0 仍然优先（钉版优先级最高）
  [RakuPM] ok 5 - pin 到不存在的版本 → 报错找不到该模块
  [RakuPM] ok 6 - 报错点名模块 Foo
  [RakuPM] ok 7 - 报错带上被钉的版本 9.9
  [RakuPM] ok 8 - A(要3.0) 与 B(要4.0) 不 pin 时冲突
  [RakuPM] ok 9 - pin 统一互斥约束：两条都被覆盖成 =2.0，选到 2.0、不冲突
  [RakuPM] ok 10 - pin 格式错误导致非 0 退出
  [RakuPM] ok 11 - pin 格式错误给出明确报错
  [RakuPM] ok 12 - pin 用在不支持的命令上被拒
  [RakuPM] ok 13 - pin 用在不支持的命令上提示未知选项
  [RakuPM] 1..13
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/platform-centralized.t
  [RakuPM] ok 1 - lib/ 里除 Platform 外没有直接使用 $*DISTRO / $*KERNEL 的地方
  [RakuPM] ok 2 - RakuPM::Platform 存在
  [RakuPM] ok 3 - Platform 自己确实在读 $*DISTRO（否则本检查形同虚设）
  [RakuPM] ok 4 - Platform 也在读 $*KERNEL（by-kernel.name 用）
  [RakuPM] ok 5 - NativeLib 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 6 - Client 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 7 - Distribution 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 8 - Installer 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 9 - Client/Tester 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 10 - Client/Query 通过 use RakuPM::Platform 取平台信息
  [RakuPM] ok 11 - Client/SelfManager 通过 use RakuPM::Platform 取平台信息
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/platform.t
  [RakuPM] ok 1 - 遮蔽 $*DISTRO 生效：name=win32（不生效则本文件全部假绿）
  [RakuPM] ok 2 - os-key() 跟随遮蔽 → win32
  [RakuPM] ok 3 - 遮蔽 $*DISTRO 生效：name=darwin（不生效则本文件全部假绿）
  [RakuPM] ok 4 - os-key() 跟随遮蔽 → darwin
  [RakuPM] ok 5 - 遮蔽 $*DISTRO 生效：name=linux（不生效则本文件全部假绿）
  [RakuPM] ok 6 - os-key() 跟随遮蔽 → linux
  [RakuPM] ok 7 - [win32] os-label()
  [RakuPM] ok 8 - [win32] 环境变量目录分隔符
  [RakuPM] ok 9 - [win32] exec-suffixes 按 PATHEXT 给出多个候选
  [RakuPM] ok 10 - [win32] exec-suffixes 不含无扩展名（cmd 不会执行这种文件）
  [RakuPM] ok 11 - [win32] 通用库文件名规则
  [RakuPM] ok 12 - [win32] is-windows()
  [RakuPM] ok 13 - [win32] is-macos()
  [RakuPM] ok 14 - [win32] is-linux()
  [RakuPM] ok 15 - [win32] which/where
  [RakuPM] ok 16 - [win32] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 17 - [win32] 库搜索路径非空
  [RakuPM] ok 18 - [win32] 搜索路径含 C:/Windows/System32（完全相等）
  [RakuPM] ok 19 - [win32] 搜索路径无垃圾条目
  [RakuPM] ok 20 - [win32] 搜索路径已去重
  [RakuPM] ok 21 - [win32] 搜索路径已去尾部斜杠
  [RakuPM] ok 22 - [win32] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 23 - [win32] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 24 - [win32] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 25 - [win32] NativeLib.search-paths 非空
  [RakuPM] ok 26 - [darwin] os-label()
  [RakuPM] ok 27 - [darwin] 环境变量目录分隔符
  [RakuPM] ok 28 - [darwin] exec-suffixes 只有无扩展名
  [RakuPM] ok 29 - [darwin] 通用库文件名规则
  [RakuPM] ok 30 - [darwin] is-windows()
  [RakuPM] ok 31 - [darwin] is-macos()
  [RakuPM] ok 32 - [darwin] is-linux()
  [RakuPM] ok 33 - [darwin] which/where
  [RakuPM] ok 34 - [darwin] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 35 - [darwin] 库搜索路径非空
  [RakuPM] ok 36 - [darwin] 搜索路径含 /opt/homebrew/lib（完全相等）
  [RakuPM] ok 37 - [darwin] 搜索路径无垃圾条目
  [RakuPM] ok 38 - [darwin] 搜索路径已去重
  [RakuPM] ok 39 - [darwin] 搜索路径已去尾部斜杠
  [RakuPM] ok 40 - [darwin] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 41 - [darwin] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 42 - [darwin] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 43 - [darwin] NativeLib.search-paths 非空
  [RakuPM] ok 44 - [linux] os-label()
  [RakuPM] ok 45 - [linux] 环境变量目录分隔符
  [RakuPM] ok 46 - [linux] exec-suffixes 只有无扩展名
  [RakuPM] ok 47 - [linux] 通用库文件名规则
  [RakuPM] ok 48 - [linux] is-windows()
  [RakuPM] ok 49 - [linux] is-macos()
  [RakuPM] ok 50 - [linux] is-linux()
  [RakuPM] ok 51 - [linux] which/where
  [RakuPM] ok 52 - [linux] native-path()（Windows 转 MSYS，Unix 原样保留）
  [RakuPM] ok 53 - [linux] 库搜索路径非空
  [RakuPM] ok 54 - [linux] 搜索路径含 /usr/lib（完全相等）
  [RakuPM] ok 55 - [linux] 搜索路径无垃圾条目
  [RakuPM] ok 56 - [linux] 搜索路径已去重
  [RakuPM] ok 57 - [linux] 搜索路径已去尾部斜杠
  [RakuPM] ok 58 - [linux] NativeLib.os-key 跟随遮蔽
  [RakuPM] ok 59 - [linux] NativeLib.os-label 跟随遮蔽
  [RakuPM] ok 60 - [linux] NativeLib.candidates 用该平台的命名规则
  [RakuPM] ok 61 - [linux] NativeLib.search-paths 非空
  [RakuPM] ok 62 - 显式 --os=linux 覆盖当前平台
  [RakuPM] ok 63 - --os=linux --distro=ubuntu → debian 族
  [RakuPM] ok 64 - 显式 os 决定分隔符
  [RakuPM] ok 65 - 显式 os=win32 → 分号
  [RakuPM] ok 66 - 误传 Promise（没有 .kill）立刻抛错，不会被静默吞掉
  [RakuPM] ok 67 - Unix 分支调 Proc.kill(9)（SIGKILL）
  [RakuPM] ok 68 - Windows 分支不调 Proc.kill（走 taskkill）
  [RakuPM] ok 69 - 拿到子进程 PID（kill-tree 的 Windows 分支要用）
  [RakuPM] ok 70 - 长睡子进程被杀掉了（20 秒内退出）
  [RakuPM] ok 71 - kill-tree 见效很快（0s，远小于 3600s）
  [RakuPM] ok 72 - Windows → win32
  [RakuPM] ok 73 - macOS → darwin
  [RakuPM] ok 74 - osx → darwin
  [RakuPM] ok 75 - linux → linux
  [RakuPM] ok 76 - auto → 交回自动探测
  [RakuPM] ok 77 - 不认识 → 交回自动探测
  [RakuPM] ok 78 - 不认识的值回落到本机（不静默判错）
  [RakuPM] ok 79 - 全部遮蔽块结束后，os-key() 回到本机真实平台
  [RakuPM] ok 80 - 已知库 sqlite3 有 win32 候选
  [RakuPM] ok 81 - 已知库 sqlite3 有 darwin 候选
  [RakuPM] ok 82 - 已知库 sqlite3 有 linux 候选
  [RakuPM] ok 83 - 已知库 openssl 有 win32 候选
  [RakuPM] ok 84 - 已知库 openssl 有 darwin 候选
  [RakuPM] ok 85 - 已知库 openssl 有 linux 候选
  [RakuPM] ok 86 - 已知库 zlib 有 win32 候选
  [RakuPM] ok 87 - 已知库 zlib 有 darwin 候选
  [RakuPM] ok 88 - 已知库 zlib 有 linux 候选
  [RakuPM] ok 89 - Windows：exec-suffixes 给出多个候选
  [RakuPM] ok 90 - Windows：候选里【不含】无扩展名（cmd 不会执行这种文件）
  [RakuPM] ok 91 - Windows：.exe 优先于 .bat（按 PATHEXT）
  [RakuPM] ok 92 - Unix：只有无扩展名一种候选
  [RakuPM] ok 93 - Windows：三份并存时选 .exe（这解释「升级了却还是旧版」）
  [RakuPM] ok 94 - Unix：选无扩展名那份（bash wrapper）
  [RakuPM] ok 95 - Windows：没有 .exe 时落到 .bat
  [RakuPM] ok 96 - 临时目录已清理
  [RakuPM] 1..96
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prefix-isolation.t
  [RakuPM] 1..20
  [RakuPM] ok 1 - 自定义前缀：promote-bin 自动为假（不会往全局 site/bin 写）
  [RakuPM] ok 2 - 自定义前缀：这个判定真的传到了 Installer（不只是 Client 上的一个字段）
  [RakuPM] ok 3 - 显式 :promote-bin(True) 能覆盖自动判定（否则就没法回到 zef 行为）
  [RakuPM] ok 4 - 默认前缀 + 显式关：同样尊重显式值（--no-promote-bin 那条路）
  [RakuPM] ok 5 - 自定义前缀 + 写命令：正常执行（提示不阻断）
  [RakuPM] ok 6 - 如实告知「前缀非默认」
  [RakuPM] ok 7 - 告知该把哪个 bin 目录放进 PATH（给的是前缀自己的，不是全局 site/bin）
  [RakuPM] ok 8 - 告知想回到 zef 行为该加什么旗标（不让人猜）
  [RakuPM] ok 9 - --no-promote-bin 被接受
  [RakuPM] ok 10 - 用户显式要求关掉时不再重复提示（同一件事说第二遍是噪音）
  [RakuPM] ok 11 - 两个互斥旗标同时给 → 非 0 退出
  [RakuPM] ok 12 - 报错说明「互斥」（而不是静默挑一个）
  [RakuPM] ok 13 - --target 不带值 → 非 0 退出（不静默回落默认前缀）
  [RakuPM] ok 14 - 报错给出正确写法
  [RakuPM] ok 15 - env 带 ~ 前缀正常执行
  [RakuPM] ok 16 - 拿到 RAKULIB 那一行
  [RakuPM] ok 17 - ~ 已展开（没有残留字面 `~`）
  [RakuPM] ok 18 - 展开成了 $HOME 下的路径
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · PromoProbe:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-prefix-iso-643399/src
  [RakuPM] ==> 存入存储：PromoProbe 1.0 (3ea2deaa)
  [RakuPM] ==> 已暂存 PromoProbe 1.0（待整链通过后晋升）
  [RakuPM] ==> bin/rakupm-promo-probe-643399 ← 复制
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-prefix-iso-643399/tgt-real/raku-pm.lock
  [RakuPM] ok 19 - 正控：bin wrapper 确实落进了自己的前缀 <前缀>/bin/
  [RakuPM] ok 20 - 自定义前缀装包后，全局 site/bin（/tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/share/perl6/site/bin）里没有该 wrapper
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prefix.t
  [RakuPM] 1..21
  [RakuPM] ok 1 - 默认前缀 = ~/.raku-pm
  [RakuPM] ok 2 - 默认前缀被判为「默认」（自反）
  [RakuPM] ok 3 - 临时目录不是默认前缀
  [RakuPM] ok 4 - 尾部多一个斜杠仍算默认前缀
  [RakuPM] ok 5 - 分隔符写成正斜杠仍算默认前缀
  [RakuPM] ok 6 - Unix：大小写不同是不同前缀
  [RakuPM] ok 7 - 都不给 → 默认前缀
  [RakuPM] ok 8 - 空串等同没给（不会解析成当前目录）
  [RakuPM] ok 9 - 纯空白同样等同没给
  [RakuPM] ok 10 - 只给 RAKUPM_TARGET → 用它
  [RakuPM] ok 11 - --target 优先于 RAKUPM_TARGET
  [RakuPM] ok 12 - --target=~/x 展开成 $HOME/x（修复前会建一个字面叫 `~` 的目录）
  [RakuPM] ok 13 - 展开结果里不该再残留 `~`
  [RakuPM] ok 14 - 默认前缀 → 装完写全局 site/bin（保持 zef 同款「装完即用」）
  [RakuPM] ok 15 - 自定义前缀 → 不写全局 site/bin（不污染整机环境）
  [RakuPM] ok 16 - canonical 折掉多余与尾部斜杠
  [RakuPM] ok 17 - 根 / 被认出
  [RakuPM] ok 18 - 多个斜杠同样认作根（canonical 折叠后是 /）
  [RakuPM] ok 19 - Windows 盘根 C:\ 被认出
  [RakuPM] ok 20 - 裸盘符 c: 被认出 —— 必须在 normalize 之前判，否则会被绝对化成 <cwd>/c: 而漏掉
  [RakuPM] ok 21 - 正常前缀目录不是根
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/provides-scan.t
  [RakuPM] ok 1 - scan-provides：扫出全部模块（含多级目录与 .pm6 / .pm 老包），顺序稳定
  [RakuPM] ok 2 - scan-provides：.rakudoc 是文档，不算模块
  [RakuPM] ok 3 - scan-provides：跳过 .precomp（Rakudo 加载时生成的派生字节码）
  [RakuPM] ok 4 - scan-provides：跳过以 . 开头的目录段（.hidden）
  [RakuPM] ok 5 - scan-provides：非模块扩展名（README.md）不算
  [RakuPM] ok 6 - provides-with-paths：Foo → lib/Foo.rakumod
  [RakuPM] ok 7 - provides-with-paths：Foo::Bar → lib/Foo/Bar.rakumod
  [RakuPM] ok 8 - provides-with-paths：.pm6 老包也认
  [RakuPM] ok 9 - provides-with-paths：.pm 老包也认（0.87.1 补的第三个扩展名）
  [RakuPM] ok 10 - provides-with-paths：多级目录用正斜杠
  [RakuPM] ok 11 - provides-with-paths：.rakudoc 不进 provides（0.37.3 的 C 修复规则没丢）
  [RakuPM] ok 12 - provides-with-paths：文件不存在的模块直接跳过
  [RakuPM] ok 13 - 往返一致：scan-provides 的每个模块都能在 provides-with-paths 里找到路径
  [RakuPM] ok 14 - scan-provides：lib/ 不存在 → 空列表（不崩）
  [RakuPM] ok 15 - provides-with-paths：lib/ 不存在 → 空 Hash（不崩）
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/prune-other-versions.t
  [RakuPM] ok 1 - prune 前：三个版本都记为已安装
  [RakuPM] ok 2 - prune 前：1.0.0 可加载
  [RakuPM] ok 3 - prune 前：2.0.0 可加载
  [RakuPM] ok 4 - prune 前：3.0.0 可加载
  [RakuPM] ok 5 - prune 后：账本 versions[] 只剩 keep 版本 3.0.0
  [RakuPM] ok 6 - prune 后：激活版本字段同步为 3.0.0
  [RakuPM] ok 7 - store：1.0.0 快照已删除
  [RakuPM] ok 8 - store：2.0.0 快照已删除
  [RakuPM] ok 9 - store：3.0.0 快照保留
  [RakuPM] ok 10 - prune 后：无约束 use 拿到 3.0.0
  [RakuPM] ok 11 - prune 后：use :ver<1.0.0> 失败（已从 CUR 摘掉）
  [RakuPM] ok 12 - prune 后：1.0.0 报「找不到」
  [RakuPM] ok 13 - prune 后：use :ver<2.0.0> 失败（已从 CUR 摘掉）
  [RakuPM] ok 14 - 已无旧版本时再调用 prune 是 no-op 不报错
  [RakuPM] 1..14
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/query-commands.t
  [RakuPM] 1..14
  [RakuPM] Demo-Pkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] +------+-------------------------+
  [RakuPM] | 描述 | 演示包，依赖 JSON::Fast |
  [RakuPM] | 作者 | demo:raku               |
  [RakuPM] +------+-------------------------+
  [RakuPM] 提供模块（1）：
  [RakuPM]   · Demo::Pkg
  [RakuPM] 运行时依赖（1）：
  [RakuPM]   · JSON::Fast
  [RakuPM] （要看源码目录：raku-pm look Demo-Pkg；要开浏览器：raku-pm browse Demo-Pkg）
  [RakuPM] ok 1 - show-info 正常执行、不抛异常
  [RakuPM] ok 2 - info 打印身份
  [RakuPM] ok 3 - info 打印提供的模块
  [RakuPM] ok 4 - info 打印依赖段
  [RakuPM] ok 5 - info 打印具体依赖 JSON::Fast
  [RakuPM] ok 6 - info(MetaPkg) 打印身份
  [RakuPM] ok 7 - info 打印许可证（来自 raw-row）
  [RakuPM] ok 8 - info 打印 source-url（来自 raw-row）
  [RakuPM] ok 9 - info 打印 support.source（来自 raw-row）
  [RakuPM] ok 10 - browse 对缺 source-url 的包明确说明无法打开（不静默、不崩）
  [RakuPM] ok 11 - locate 对不存在的模块明确说明找不到（不崩）
  [RakuPM] ok 12 - smoke 打印汇总行
  [RakuPM] ok 13 - smoke 统计到通过的包
  [RakuPM]   ⊘ 跳过 仓库里根本没有的包::ZZZ（仓库里找不到，无法取源码）
  [RakuPM] ok 14 - smoke 对取不到源码的包跳过并正常汇总（不崩）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/query-installed-store.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.9.2>:auth<demo>   ← 本地目录: /tmp/rakupm-query-645051-1797119351/Dual-0.9.2-src
  [RakuPM] ==> 存入存储：Dual 0.9.2 (f135bec6)
  [RakuPM] ==> 已暂存 Dual 0.9.2（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-645051-1797119351/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.13.0>:auth<demo>   ← 本地目录: /tmp/rakupm-query-645051-1797119351/Dual-0.13.0-src
  [RakuPM] ==> 存入存储：Dual 0.13.0 (148562cd)
  [RakuPM] ==> 已暂存 Dual 0.13.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-645051-1797119351/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Lone:ver<1.2.3>:auth<demo>   ← 本地目录: /tmp/rakupm-query-645051-1797119351/Lone-1.2.3-src
  [RakuPM] ==> 存入存储：Lone 1.2.3 (57126e46)
  [RakuPM] ==> 已暂存 Lone 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-645051-1797119351/t/raku-pm.lock
  [RakuPM] ok 1 - installed 退出码 0
  [RakuPM] ok 2 - installed：列出 Dual 0.13.0
  [RakuPM] ok 3 - installed：列出 Dual 0.9.2（多版本全列）
  [RakuPM] ok 4 - installed：列出 Lone
  [RakuPM] ok 5 - installed <模块> 退出码 0
  [RakuPM] ok 6 - installed <模块>：只查 Dual
  [RakuPM] ok 7 - installed <模块>：激活版本（最高）标 *
  [RakuPM] ok 8 - installed <模块>：两个版本都列出
  [RakuPM] ok 9 - installed <模块>：不列出其它包
  [RakuPM] ok 10 - installed <模块>：显示来源列
  [RakuPM] ok 11 - installed <不存在> 退出码 0
  [RakuPM] ok 12 - installed <不存在>：提示未安装
  [RakuPM] ok 13 - store 退出码 0
  [RakuPM] ok 14 - store：列出 Dual 0.13.0
  [RakuPM] ok 15 - store：列出 Dual 0.9.2
  [RakuPM] ok 16 - store：显示版本目录完整路径（/tmp/rakupm-query-645051-1797119351/t/store/Dual/0.13.0）
  [RakuPM] ok 17 - store <模块> 退出码 0
  [RakuPM] ok 18 - store <模块>：标题带模块名
  [RakuPM] ok 19 - store <模块>：列出低版本
  [RakuPM] ok 20 - store <模块>：激活版本标 *
  [RakuPM] ok 21 - store <模块>：不列出其它包
  [RakuPM] ok 22 - store <模块>：低版本也带完整路径
  [RakuPM] ok 23 - store <不存在> 退出码 0
  [RakuPM] ok 24 - store <不存在>：提示没有
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/rakulib-shadow.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - 1) 链上无 RakuPM：静默
  [RakuPM] ok 2 - 2) 单一版本：静默
  [RakuPM] ok 3 - 3) 同版散落多仓库：静默
  [RakuPM] ok 4 - 4) 跨仓库多版本：打印警告
  [RakuPM] ok 5 - 4) 警告含当前版本号
  [RakuPM] ok 6 - 4) 警告含被遮蔽的旧版本号
  [RakuPM] ok 7 - 5) FileSystem 仓库被排除，不误报
  [RakuPM] ok 8 - 6) 单仓库内多版本：静默（CUR 取最高，无害）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/reinstall.t
  [RakuPM] 1..21
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] ok 1 - install RePkg 成功（不抛）
  [RakuPM] ok 2 - 装完后账本里 RePkg 恰一条
  [RakuPM] ok 3 - 装上的版本是 1.0.0
  [RakuPM] ==> 重装 RePkg:ver<1.0.0>
  [RakuPM] 已卸载 RePkg 1.0.0
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] ✓ 重装完成：RePkg（1 个版本）
  [RakuPM] ok 4 - reinstall 已装包不抛异常
  [RakuPM] ok 5 - reinstall 后账本仍恰一条 RePkg
  [RakuPM] ok 6 - reinstall 后版本仍是 1.0.0（未被解析成升级）
  [RakuPM] ok 7 - reinstall --dry 不抛异常
  [RakuPM] ok 8 - reinstall --dry 打印重装计划（含「重装」字样）
  [RakuPM] ok 9 - reinstall --dry 后仍已装（dry 没真正卸载）
  [RakuPM] ok 10 - FreshPkg 起初未安装
  [RakuPM] FreshPkg 当前未安装 —— 退化为一次全新安装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · FreshPkg:ver<0.5.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：FreshPkg 0.5.0 (fdcd1665)
  [RakuPM]   · 运行测试：FreshPkg 0.5.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 FreshPkg 0.5.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] ok 11 - reinstall 未装包退化为 install 不抛异常
  [RakuPM] ok 12 - 退化 install 后 FreshPkg 落入账本
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 1.0.0 (e77ef466)
  [RakuPM]   · 运行测试：DuoPkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<2.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 2.0.0 (71fe69c9)
  [RakuPM]   · 运行测试：DuoPkg 2.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 2.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] ok 13 - DuoPkg 两个版本都装好
  [RakuPM] ok 14 - reinstall :ver<2.0.0> 重装了 2.0.0
  [RakuPM] ok 15 - B2 修复后：reinstall :ver<2.0.0> 不再重装 1.0.0（之前会全部重装）
  [RakuPM] ok 16 - reinstall 后两个版本仍在（只重装匹配的）
  [RakuPM] ok 17 - FreshPkg2 起初未安装
  [RakuPM] FreshPkg2 当前未安装 —— 退化为一次全新安装
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · FreshPkg2:ver<0.6.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：FreshPkg2 0.6.0 (6df4878b)
  [RakuPM]   · 运行测试：FreshPkg2 0.6.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 FreshPkg2 0.6.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-645883-1797119372/target/raku-pm.lock
  [RakuPM] ok 18 - reinstall 未装包 + :version("")（CLI 修复前的兜底形态）不抛异常
  [RakuPM] ok 19 - 空串 version 走退化 install 后仍落入账本
  [RakuPM] ok 20 - 装的是仓库里那个版本（修复前会因"= "约束而报「找不到模块」）
  [RakuPM] ok 21 - 调 install/reinstall 时 version 的兜底值不是空串（须与 install 一致用未定义 Str）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/repositories-default.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 默认索引为 zef + cpan + rea + 本地
  [RakuPM] ok 2 - zef 是第一个默认索引
  [RakuPM] ok 3 - local 在默认列表末尾
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resolve-provides.t
  [RakuPM] 1..24
  [RakuPM] ok 1 - MemRepo：只挑真正提供该模块的版本（DBIish 0.6.8 被排除）
  [RakuPM] ok 2 - MemRepo：正主发行版胜出
  [RakuPM] ok 3 - MemRepo：无约束时也不会被别家的 0.6.8 骗走
  [RakuPM] ok 4 - MemRepo：正主版本不满足时才退让给其他发行版
  [RakuPM] ok 5 - MemRepo：0.10 > 0.9（不是字符串比较）
  [RakuPM] ok 6 - MemRepo：互相依赖不再被判成环
  [RakuPM] ok 7 - MemRepo：自环不会让包从结果里消失
  [RakuPM] ok 8 - MemRepo：版本冲突仍然报「依赖冲突」
  [RakuPM] ok 9 - MemRepo：发行版名依赖能解析（fez 38+ → fez 43）
  [RakuPM] ok 10 - MemRepo：命中发行版 fez
  [RakuPM] ok 11 - MemRepo：版本满足 38+
  [RakuPM] ok 12 - MemRepo：依赖先于被依赖者（C<A<Root）
  [RakuPM] ok 13 - IndexedRepo：只挑真正提供该模块的版本（DBIish 0.6.8 被排除）
  [RakuPM] ok 14 - IndexedRepo：正主发行版胜出
  [RakuPM] ok 15 - IndexedRepo：无约束时也不会被别家的 0.6.8 骗走
  [RakuPM] ok 16 - IndexedRepo：正主版本不满足时才退让给其他发行版
  [RakuPM] ok 17 - IndexedRepo：0.10 > 0.9（不是字符串比较）
  [RakuPM] ok 18 - IndexedRepo：互相依赖不再被判成环
  [RakuPM] ok 19 - IndexedRepo：自环不会让包从结果里消失
  [RakuPM] ok 20 - IndexedRepo：版本冲突仍然报「依赖冲突」
  [RakuPM] ok 21 - IndexedRepo：发行版名依赖能解析（fez 38+ → fez 43）
  [RakuPM] ok 22 - IndexedRepo：命中发行版 fez
  [RakuPM] ok 23 - IndexedRepo：版本满足 38+
  [RakuPM] ok 24 - IndexedRepo：依赖先于被依赖者（C<A<Root）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resolver-core-modules.t
  [RakuPM] ok 1 - resolve(Test): 核心模块不被物化
  [RakuPM] ok 2 - resolve(Test) 不报错（无仓库也不应 die）
  [RakuPM] ok 3 - test-depends={Test} 解析后无任何待安装项
  [RakuPM] ok 4 - resolve-all( test-depends 含 Test ) 不报错
  [RakuPM] # Subtest: 找不到真实模块仍报错（核心模块跳过是精确作用）
  [RakuPM]     1..2
  [RakuPM]     ok 1 - code dies
  [RakuPM]     ok 2 - right exception type (X::AdHoc)
  [RakuPM] ok 5 - 找不到真实模块仍报错（核心模块跳过是精确作用）
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/resources.t
  [RakuPM] ok 1 - 解析出的资源清单与 META6.json 一致
  [RakuPM] ok 2 - store 复制了 resources/data.txt
  [RakuPM] ok 3 - store 复制了嵌套的 resources/native/libres.bin
  [RakuPM] ok 4 - 复制的资源内容正确
  [RakuPM] ok 5 - 指纹覆盖 resources/ 后校验仍通过
  [RakuPM] ok 6 - store 的 META6.json 声明了 resources
  [RakuPM] ok 7 - 资源路径是正斜杠（反斜杠会让 CUR::Installation 拼错）
  [RakuPM] ok 8 - 安装记录正常
  [RakuPM] ok 9 - 资源内容真实落在 site/resources/ 下（物理文件存在）
  [RakuPM] ok 10 - 装完后 %?RESOURCES 能读到 data.txt 与嵌套的 libres.bin 的内容
  [RakuPM] ok 11 - 卸载后账本为空
  [RakuPM] ok 12 - 卸载后 use ResDemo 失败
  [RakuPM] ok 13 - 索引条目里的 resources 传进了 Distribution（丢了会导致激活阶段 %?RESOURCES 崩）
  [RakuPM] ok 14 - 构造出的 Distribution 上 resources 为空（模拟索引漏字段）
  [RakuPM] ok 15 - Distribution 上 resources 为空时，入库仍从源码 META6.json 补回资源声明
  [RakuPM] 1..15
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/run-suite-docs.t
  [RakuPM] 1..7
  [RakuPM] ok 1 - tools/run-suite.raku 存在（回归门禁脚本不许被删）
  [RakuPM] ok 2 - 发布包内容纪律检查（check-shipped-docs）仍作为独立一行接在 check-docs 上
  [RakuPM] ok 3 - 文档纪律校验通过（退出码 0）
  [RakuPM] ok 4 - 文档纪律校验没有 FAIL 项（版本号三处一致 / provides 与 lib 互为全集）
  [RakuPM] ok 5 - 耗时小结（print-timings）仍作为独立一行被调用
  [RakuPM] ok 6 - --no-timings 既在帮助文本里、也在参数解析里（两处缺一都是坑）
  [RakuPM] ok 7 - 防漏跑检查仍作为独立一行留在调度里（未执行的用例不许变成绿灯）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-ecosystem.t
  [RakuPM] 1..5
  [RakuPM] ==> 拉取生态索引 [cpan1]：https://example.com/cpan1.json
  [RakuPM] ok 1 - search-rows 按发行名找到 Terminal::Spinners（自加载索引）
  [RakuPM] ok 2 - search-rows 大小写不敏感
  [RakuPM] ok 3 - search-rows 按发行名子串命中 JSON::Fast
  [RakuPM] ok 4 - search-rows 不按 description 命中（太广问题已修）
  [RakuPM] ok 5 - find-providers 自加载索引后按发行名反向命中
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-local.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - Local 仓库必须实现 search-rows（否则 Client.search 会静默跳过本地仓库）
  [RakuPM] ok 2 - 按发行版名能搜到本地包
  [RakuPM] ok 3 - 搜到的版本正确
  [RakuPM] ok 4 - 按 provides 的模块名也能搜到（目录名 Web-App / 模块 Web::App）
  [RakuPM] ok 5 - search 不按 description 命中（方法名被误匹配的问题已修）
  [RakuPM] ok 6 - 搜索大小写不敏感
  [RakuPM] ok 7 - 搜不到时返回空列表
  [RakuPM] ok 8 - 返回的记录含 Client.search 需要的全部字段（含相关度 _score）
  [RakuPM] ok 9 - 仓库根上的 META6.json 也被收录（单包布局）
  [RakuPM] ok 10 - 单包布局下 search 能搜到自己
  [RakuPM] ok 11 - 搜到的是根上 META6.json 的版本
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/search-rank.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - foo 命中全部 6 个包（名 3 档 + 模块名 3 档）
  [RakuPM] ok 2 - search 按相关度排序：名精确(0) < 名前缀(1) < 名子串(2) < 模块精确(3) < 模块前缀(4) < 模块子串(5)
  [RakuPM] ok 3 - Foo 名精确 _score=0
  [RakuPM] ok 4 - Foobar 名前缀 _score=1
  [RakuPM] ok 5 - Barfoo 名子串 _score=2
  [RakuPM] ok 6 - Qux 模块名精确 _score=3
  [RakuPM] ok 7 - Quux 模块名前缀 _score=4
  [RakuPM] ok 8 - Corge 模块名子串 _score=5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/shell-env.t
  [RakuPM] ok 1 - bash: 退出码 0
  [RakuPM] ok 2 - bash: 恰好两行赋值（无注释 / 无多余输出）
  [RakuPM] ok 3 - bash: 第 1 行是 export RAKULIB
  [RakuPM] ok 4 - bash: RAKULIB 指向 <target>/site
  [RakuPM] ok 5 - bash: 第 2 行是 export PATH
  [RakuPM] ok 6 - bash: PATH 含 <target>/bin
  [RakuPM] ok 7 - bash: PATH 把原 $PATH 接在后面
  [RakuPM] ok 8 - fish: 退出码 0
  [RakuPM] ok 9 - fish: 恰好两行赋值
  [RakuPM] ok 10 - fish: 第 1 行 set -gx RAKULIB
  [RakuPM] ok 11 - fish: RAKULIB 指向 <target>/site
  [RakuPM] ok 12 - fish: 第 2 行 set -gx PATH
  [RakuPM] ok 13 - fish: PATH 含 <target>/bin
  [RakuPM] ok 14 - pwsh: 退出码 0
  [RakuPM] ok 15 - pwsh: 恰好两行赋值
  [RakuPM] ok 16 - pwsh: 第 1 行 $env:RAKULIB
  [RakuPM] ok 17 - pwsh: RAKULIB 指向 <target>/site
  [RakuPM] ok 18 - pwsh: 第 2 行 $env:PATH
  [RakuPM] ok 19 - pwsh: PATH 含 <target>/bin
  [RakuPM] ok 20 - pwsh: PATH 把原 $env:PATH 接在后面
  [RakuPM] ok 21 - cmd: 退出码 0
  [RakuPM] ok 22 - cmd: 恰好两行赋值
  [RakuPM] ok 23 - cmd: 第 1 行 set RAKULIB
  [RakuPM] ok 24 - cmd: RAKULIB 指向 <target>/site
  [RakuPM] ok 25 - cmd: 第 2 行 set PATH
  [RakuPM] ok 26 - cmd: PATH 含 <target>/bin
  [RakuPM] ok 27 - cmd: PATH 把原 %PATH% 接在后面
  [RakuPM] ok 28 - 默认(自动识别): 退出码 0
  [RakuPM] ok 29 - 默认: 有输出
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/site-install.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · SubPkg:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-site-650251-1797119471/subdir-src
  [RakuPM] ==> 存入存储：SubPkg 1.0 (becf4af1)
  [RakuPM] ==> 已暂存 SubPkg 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-site-650251-1797119471/subdir-target/raku-pm.lock
  [RakuPM] ok 1 - CUR::Installation 认得 SubPkg（provides 路径生效）
  [RakuPM] ok 2 - CUR::Installation 里 SubPkg 的 provides 包含 Sub::Child（嵌套 hash）
  [RakuPM] ok 3 - raku -I <lib-spec> 能 use Sub::Child 并调 ping()
  [RakuPM] ok 4 - 子进程成功退出（不在编译时报"找不到模块"）
  [RakuPM] ok 5 - use 不存在的模块确实会失败（防假阳性）
  [RakuPM] ok 6 - lib/ 下所有 .rakumod 都在 META6 provides 里（缺失: 无）
  [RakuPM] 1..6
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/spec.t
  [RakuPM] ok 1 - parse(Foo::Bar)：module = Foo::Bar（不带版本）
  [RakuPM] ok 2 - parse(Foo::Bar)：ver = ''
  [RakuPM] ok 3 - parse(Foo::Bar)：auth = ''
  [RakuPM] ok 4 - parse(Foo::Bar)：api = ''
  [RakuPM] ok 5 - parse(JSON::Fast:ver<1.2.3>)：module = JSON::Fast（:ver 精确）
  [RakuPM] ok 6 - parse(JSON::Fast:ver<1.2.3>)：ver = '1.2.3'
  [RakuPM] ok 7 - parse(JSON::Fast:ver<1.2.3>)：auth = ''
  [RakuPM] ok 8 - parse(JSON::Fast:ver<1.2.3>)：api = ''
  [RakuPM] ok 9 - parse(JSON::Fast:ver<1.2.3+>)：module = JSON::Fast（:ver at-least（zef 的 +））
  [RakuPM] ok 10 - parse(JSON::Fast:ver<1.2.3+>)：ver = '1.2.3+'
  [RakuPM] ok 11 - parse(JSON::Fast:ver<1.2.3+>)：auth = ''
  [RakuPM] ok 12 - parse(JSON::Fast:ver<1.2.3+>)：api = ''
  [RakuPM] ok 13 - parse(Foo:ver<1.2.3>:auth<zef:x>)：module = Foo（ver + auth）
  [RakuPM] ok 14 - parse(Foo:ver<1.2.3>:auth<zef:x>)：ver = '1.2.3'
  [RakuPM] ok 15 - parse(Foo:ver<1.2.3>:auth<zef:x>)：auth = 'zef:x'
  [RakuPM] ok 16 - parse(Foo:ver<1.2.3>:auth<zef:x>)：api = ''
  [RakuPM] ok 17 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：module = Foo（ver + auth + api）
  [RakuPM] ok 18 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：ver = '1.2.3'
  [RakuPM] ok 19 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：auth = 'zef:x'
  [RakuPM] ok 20 - parse(Foo:ver<1.2.3>:auth<zef:x>:api<1>)：api = '1'
  [RakuPM] ok 21 - parse(Foo@1.2.3)：module = Foo（@ 简写）
  [RakuPM] ok 22 - parse(Foo@1.2.3)：ver = '1.2.3'
  [RakuPM] ok 23 - parse(Foo@1.2.3)：auth = ''
  [RakuPM] ok 24 - parse(Foo@1.2.3)：api = ''
  [RakuPM] ok 25 - parse(Foo::Bar@1.0)：module = Foo::Bar（@ 简写 + 模块名带 ::）
  [RakuPM] ok 26 - parse(Foo::Bar@1.0)：ver = '1.0'
  [RakuPM] ok 27 - parse(Foo::Bar@1.0)：auth = ''
  [RakuPM] ok 28 - parse(Foo::Bar@1.0)：api = ''
  [RakuPM] ok 29 - parse(Foo@1.0+)：module = Foo（@ 简写 + at-least）
  [RakuPM] ok 30 - parse(Foo@1.0+)：ver = '1.0+'
  [RakuPM] ok 31 - parse(Foo@1.0+)：auth = ''
  [RakuPM] ok 32 - parse(Foo@1.0+)：api = ''
  [RakuPM] ok 33 - parse(Foo@1.2.3 \#zef:x)：module = Foo（@ver +  \#auth（Windows cmd 安全写法））
  [RakuPM] ok 34 - parse(Foo@1.2.3 \#zef:x)：ver = '1.2.3'
  [RakuPM] ok 35 - parse(Foo@1.2.3 \#zef:x)：auth = 'zef:x'
  [RakuPM] ok 36 - parse(Foo@1.2.3 \#zef:x)：api = ''
  [RakuPM] ok 37 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：module = Foo::Bar（@ver \#auth + 模块名带 :: + 复合 author）
  [RakuPM] ok 38 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：ver = '1.2.3'
  [RakuPM] ok 39 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：auth = 'cpan:JNTHN'
  [RakuPM] ok 40 - parse(Foo::Bar@1.2.3 \#cpan:JNTHN)：api = ''
  [RakuPM] ok 41 - parse(Foo@1.0+ \#zef:x)：module = Foo（@ver \#auth + at-least 组合）
  [RakuPM] ok 42 - parse(Foo@1.0+ \#zef:x)：ver = '1.0+'
  [RakuPM] ok 43 - parse(Foo@1.0+ \#zef:x)：auth = 'zef:x'
  [RakuPM] ok 44 - parse(Foo@1.0+ \#zef:x)：api = ''
  [RakuPM] ok 45 - parse(Foo:api<2>)：module = Foo（只给 api）
  [RakuPM] ok 46 - parse(Foo:api<2>)：ver = ''
  [RakuPM] ok 47 - parse(Foo:api<2>)：auth = ''
  [RakuPM] ok 48 - parse(Foo:api<2>)：api = '2'
  [RakuPM] ok 49 - parse(Foo:ver<>)：module = Foo（:ver 空值 = 不指定版本）
  [RakuPM] ok 50 - parse(Foo:ver<>)：ver = ''
  [RakuPM] ok 51 - parse(Foo:ver<>)：auth = ''
  [RakuPM] ok 52 - parse(Foo:ver<>)：api = ''
  [RakuPM] ok 53 - parse(Foo:ver<>=1.0>)：module = Foo（:ver >= 运算符不被截断）
  [RakuPM] ok 54 - parse(Foo:ver<>=1.0>)：ver = '>=1.0'
  [RakuPM] ok 55 - parse(Foo:ver<>=1.0>)：auth = ''
  [RakuPM] ok 56 - parse(Foo:ver<>=1.0>)：api = ''
  [RakuPM] ok 57 - parse(Foo:ver<>1.0>)：module = Foo（:ver > 运算符不被截断）
  [RakuPM] ok 58 - parse(Foo:ver<>1.0>)：ver = '>1.0'
  [RakuPM] ok 59 - parse(Foo:ver<>1.0>)：auth = ''
  [RakuPM] ok 60 - parse(Foo:ver<>1.0>)：api = ''
  [RakuPM] ok 61 - parse(Foo:ver<>=1.0, <2.0>)：module = Foo（区间左界用 >= 也正确）
  [RakuPM] ok 62 - parse(Foo:ver<>=1.0, <2.0>)：ver = '>=1.0, <2.0'
  [RakuPM] ok 63 - parse(Foo:ver<>=1.0, <2.0>)：auth = ''
  [RakuPM] ok 64 - parse(Foo:ver<>=1.0, <2.0>)：api = ''
  [RakuPM] ok 65 - parse(  JSON::Fast:ver<1.0+>  )：module = JSON::Fast（首尾空白被 trim）
  [RakuPM] ok 66 - parse(  JSON::Fast:ver<1.0+>  )：ver = '1.0+'
  [RakuPM] ok 67 - parse(  JSON::Fast:ver<1.0+>  )：auth = ''
  [RakuPM] ok 68 - parse(  JSON::Fast:ver<1.0+>  )：api = ''
  [RakuPM] ok 69 - parse：:: 后跟非 alnum 不吃掉模块名
  [RakuPM] ok 70 - parse：未知 phaser 不吞模块名
  [RakuPM] ok 71 - parse：未知 phaser 不进结果
  [RakuPM] ok 72 - parse：未知 phaser 之后的 :ver 照常解析
  [RakuPM] ok 73 - parse：ver<>=0.1.0> 的闭合括号不与 :auth 串味
  [RakuPM] ok 74 - parse：ver 含 > 时后续 phaser 仍照常解析
  [RakuPM] ok 75 - parse：ver 含 > 时模块名仍正确
  [RakuPM] ok 76 - close-bracket-index：缺闭合括号返回未定义
  [RakuPM] ok 77 - close-bracket-index：空值仍定位到正确的 >
  [RakuPM] ok 78 - constraint-valid('1.0')：合法
  [RakuPM] ok 79 - constraint-valid('1.2.3')：合法
  [RakuPM] ok 80 - constraint-valid('0.13.0')：合法
  [RakuPM] ok 81 - constraint-valid('>=1.0')：合法
  [RakuPM] ok 82 - constraint-valid('>1.0')：合法
  [RakuPM] ok 83 - constraint-valid('<=2.0')：合法
  [RakuPM] ok 84 - constraint-valid('<2.0')：合法
  [RakuPM] ok 85 - constraint-valid('>=1.0, <2.0')：合法
  [RakuPM] ok 86 - constraint-valid('1.0+')：合法
  [RakuPM] ok 87 - constraint-valid('v1.2')：合法
  [RakuPM] ok 88 - constraint-valid('= 1.2.3')：合法
  [RakuPM] ok 89 - constraint-valid('*')：合法
  [RakuPM] ok 90 - constraint-valid('')：非法
  [RakuPM] ok 91 - constraint-valid('bar')：非法
  [RakuPM] ok 92 - constraint-valid('1.0.x')：非法
  [RakuPM] ok 93 - constraint-valid('>=abc')：非法
  [RakuPM] ok 94 - constraint-valid('foo bar')：非法
  [RakuPM] ok 95 - constraint-valid('>=')：非法
  [RakuPM] ok 96 - Distribution.parse-spec('Foo::Bar') 与 Spec.parse 委托等价
  [RakuPM] ok 97 - Distribution.parse-spec('JSON::Fast:ver<1.2.3>') 与 Spec.parse 委托等价
  [RakuPM] ok 98 - Distribution.parse-spec('Foo@1.0') 与 Spec.parse 委托等价
  [RakuPM] ok 99 - Distribution.parse-spec('Foo:ver<1.0+>:auth<zef:x>:api<1>') 与 Spec.parse 委托等价
  [RakuPM] 1..99
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-depends-fidelity.t
  [RakuPM] ok 1 - runtime.requires 结构的 depends 原样保留 ver+auth 约束
  [RakuPM] ok 2 - 反向解析 store META6：依赖版本约束正确（不是 *）
  [RakuPM] ok 3 - 数组形式 depends 原样保留完整规格串（含 auth）
  [RakuPM] ok 4 - 数组形式 depends 第二个元素保留 ver 约束
  [RakuPM] ok 5 - depends 不含裸模块名（必须带 ver 约束）
  [RakuPM] ok 6 - build-depends 原样保留完整规格串（含 ver+auth）
  [RakuPM] ok 7 - 反向解析 store META6：build-depends 版本约束正确
  [RakuPM] ok 8 - test-depends 原样保留完整规格串（含 ver+auth）
  [RakuPM] ok 9 - 反向解析 store META6：test-depends 版本约束正确
  [RakuPM] ok 10 - 嵌套 depends.build.requires 原样保留
  [RakuPM] ok 11 - 顶层 build-depends 与嵌套结构并存时各自保真
  [RakuPM] ok 12 - 顶层 test-depends 与嵌套结构并存时各自保真
  [RakuPM] 1..12
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-lock.t
  [RakuPM] 1..16
  [RakuPM] ok 1 - store 多版本共存
  [RakuPM] ok 2 - 未篡改时校验通过
  [RakuPM] ok 3 - 指纹是 32 位十六进制
  [RakuPM] ok 4 - 安装 1.0.0 并激活
  [RakuPM] ok 5 - 切换到 2.0.0
  [RakuPM] ok 6 - 重复安装不产生重复条目（回归 bug）
  [RakuPM] ok 7 - 卸载后无记录
  [RakuPM] ok 8 - 卸载后模块文件被清除
  [RakuPM] ok 9 - 锁文件已生成
  [RakuPM] ok 10 - 锁文件记录精确版本
  [RakuPM] ok 11 - 锁与实际解析不一致时报错
  [RakuPM] ok 12 - 锁里没有的包在 --locked 下也算冲突
  [RakuPM] ok 13 - ensure-entry 补记新条目
  [RakuPM] ok 14 - ensure-entry 不覆盖已有条目
  [RakuPM] ok 15 - E: 锁 1.0.0 与解析 1.0 视为同一版本（不误报冲突）
  [RakuPM] ok 16 - E: 锁 1.0.0 与解析 1.5.0 仍报冲突
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-precomp.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - store 条目里不含 .precomp（否则指纹计算会慢十几倍）
  [RakuPM] ok 3 - 真正的源码文件仍然收进了 store
  [RakuPM] ok 4 - META.json 仍然写进了 store
  [RakuPM] ok 5 - 新条目的指纹与自身内容一致（verify 通过）
  [RakuPM] ok 6 - 源码目录自己的 .precomp 没有被破坏（只影响 store 副本）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-provides-ext.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - .rakumod 模块 Foo::Bar 仍然被识别进 META6 provides
  [RakuPM] ok 3 - .pm6 模块 Qux 仍然被识别进 META6 provides（没把有效扩展名一并误删）
  [RakuPM] ok 4 - .rakudoc 文档 Foo::Baz 不计入 META6 provides（C 修复：文档不是模块）
  [RakuPM] ok 5 - META6.json provides 的值里不含任何 .rakudoc 路径
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/store-verify.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 初次入库后 verify 通过
  [RakuPM] ok 2 - store 里有了 .precomp 后 verify 仍通过（不误报篡改）
  [RakuPM] ok 3 - 篡改源码内容 → verify 判 False
  [RakuPM] ok 4 - 缺少 .digest → verify 判 False
  [RakuPM] ok 5 - 新条目（独立场景）入库后 verify 通过
  [RakuPM] ok 6 - 入库即生成校验清单旁车 .files.json
  [RakuPM] ok 7 - 清单可解析且带格式版本号
  [RakuPM] ok 8 - 清单命中（size+mtime 未变）→ 复用上次 md5、判「完好」——这是换速度的取舍
  [RakuPM] ok 9 - RAKUPM_VERIFY_NOCACHE=1 强制全量哈希 → 同一状态被正确判为「已修改」
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/test-cwd-relative.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 测试文件的调用路径按 zef 语义计算为 t/ 相对形式
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RelProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-relpath-651147-1797119494/relsrc
  [RakuPM] ==> 存入存储：RelProbe 0.1.0 (75aae8cf)
  [RakuPM]   · 运行测试：RelProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-rel.rakutest
  [RakuPM] ==> 已暂存 RelProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-relpath-651147-1797119494/target/raku-pm.lock
  [RakuPM] ok 2 - 夹具测试记录 $?FILE 并断言调用形态 → 安装不炸
  [RakuPM] ok 3 - marker 记录路径以 t/01-rel.rakutest 结尾（zef 语义的相对调用），实际：/tmp/rakupm-relpath-651147-1797119494/relsrc/t/01-rel.rakutest
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/test-depends.t
  [RakuPM] ok 1 - 顶层 test-depends（数组）归一为 {模块 => 约束}
  [RakuPM] ok 2 - 顶层 test-depends（Hash 带约束）归一
  [RakuPM] ok 3 - 顶层 test-depends 为空数组时回退到 depends.test.requires
  [RakuPM] ok 4 - 无 test-depends → 空 Hash
  [RakuPM] ok 5 - from-meta-file 保留 test-depends
  [RakuPM] ok 6 - phase-depends-from(test) 等价于 test-depends-from
  [RakuPM] ok 7 - phase-depends-from(build) 归一顶层 build-depends
  [RakuPM] ok 8 - phase-depends-from(build) 等价于 build-depends-from
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/tester-log.t
  [RakuPM] 1..2
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · LogProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-tlog-651347-1797119500/logsrc
  [RakuPM] ==> 存入存储：LogProbe 0.1.0 (4e765b34)
  [RakuPM]   · 运行测试：LogProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-basic.rakutest
  [RakuPM] ==> 已暂存 LogProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-tlog-651347-1797119500/target/raku-pm.lock
  [RakuPM] ok 1 - 夹具测试通过 → 安装不炸（异步 tester 跑通）
  [RakuPM] ok 2 - 测试完整输出已落日志 <target>/log/<包>/<版本>/<测试>.log
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/ui.t
  [RakuPM] ok 1 - 纯 ASCII：每字符 1 列
  [RakuPM] ok 2 - 中文（East_Asian_Width=W）：每字 2 列
  [RakuPM] ok 3 - 全角标点（F）：2 列
  [RakuPM] ok 4 - 全角括号（F）：2 列
  [RakuPM] ok 5 - 混合：1+2+1
  [RakuPM] ok 6 - 空串 0 列
  [RakuPM] ok 7 - ANSI 转义序列不计入显示宽度
  [RakuPM] ok 8 - 左对齐填充到指定显示宽度
  [RakuPM] ok 9 - 中文按 2 列算 → 补 2 个空格
  [RakuPM] ok 10 - 右对齐填充
  [RakuPM] ok 11 - 已超宽不截断（宁可溢出也不丢内容）
  [RakuPM] ok 12 - 未超上限：原样返回
  [RakuPM] ok 13 - 超上限：从头部省略，以 … 开头
  [RakuPM] ok 14 - 超上限：保留尾部（目录名信息量最大）
  [RakuPM] ok 15 - 省略后不超过上限（按显示宽度）
  [RakuPM] ok 16 - 显式关闭后 ui-rich 返回 False
  [RakuPM] ok 17 - 非富文本：ui-red 不包裹转义码
  [RakuPM] ok 18 - 非富文本：ui-green 同
  [RakuPM] ok 19 - 非富文本：ui-bold 同
  [RakuPM] ok 20 - 非富文本：表格用 ASCII 边框
  [RakuPM] ok 21 - 非富文本：不含 Unicode 制表符
  [RakuPM] ok 22 - 非富文本：不含任何 ANSI 转义
  [RakuPM] ok 23 - 表头行
  [RakuPM] ok 24 - 单行数据不被展平（回归：Raku [..] 构造器坑）
  [RakuPM] ok 25 - 中文表头按显示宽度补齐 → 列对齐
  [RakuPM] ok 26 - 数据行同样按显示宽度补齐
  [RakuPM] ok 27 - 键值表：长键原样占满
  [RakuPM] ok 28 - 键值表：短键右对齐补齐
  [RakuPM] ok 29 - 键值表：不渲染表头
  [RakuPM] ok 30 - 键值表：单行也对（回归）
  [RakuPM] ok 31 - 长描述被折成多行（含续行）
  [RakuPM] ok 32 - 折行后每个数据行（含续行）都首尾带完整边框
  [RakuPM] ok 33 - 续行在标签列留白、对齐值列
  [RakuPM] ok 34 - 折行后内容未丢失
  [RakuPM] ok 35 - ui-wrap 不丢字符（拼接还原原文）
  [RakuPM] ok 36 - ui-wrap 每段不超过目标宽度
  [RakuPM] ok 37 - ui-wrap 优先在标点后断开
  [RakuPM] ok 38 - ui-wrap：URL 折行不丢字符
  [RakuPM] ok 39 - ui-wrap：URL 每段不超过目标宽度
  [RakuPM] ok 40 - ui-wrap：无断点文本整段硬断，而非逐字符竖排（1.0.2 回归）
  [RakuPM] ok 41 - 显式开启后 ui-rich 返回 True
  [RakuPM] ok 42 - 富文本：ui-red 带 ANSI 颜色码
  [RakuPM] ok 43 - 富文本：ui-green 带 ANSI 颜色码
  [RakuPM] ok 44 - 富文本：表格用 Unicode 边框
  [RakuPM] ok 45 - 复位后回到非富文本
  [RakuPM] ok 46 - 非富文本：横幅为空串（不污染管道/测试的纯文本）
  [RakuPM] ok 47 - 富文本：横幅非空
  [RakuPM] ok 48 - 富文本：横幅带青色
  [RakuPM] ok 49 - 富文本：横幅带一行提示
  [RakuPM] ok 50 - 横幅艺术字 6 行
  [RakuPM] ok 51 - 6 行全是艺术字块
  [RakuPM] ok 52 - 横幅艺术字每行显示宽度一致（终端里不会歪）
  [RakuPM] ok 53 - 非富文本：help 高亮原样返回（逐字节不变）
  [RakuPM] ok 54 - 富文本：命令名染成粗体绿
  [RakuPM] ok 55 - 富文本：旗标染黄
  [RakuPM] ok 56 - 富文本：行首旗标也染黄
  [RakuPM] ok 57 - 富文本：占位符染品红
  [RakuPM] ok 58 - 富文本：上色不吞字符（文本都在）
  [RakuPM] ok 59 - 高亮后显示宽度不变（ANSI 不计宽）
  [RakuPM] ok 60 - 非富文本：树连接符 ASCII（非末项）
  [RakuPM] ok 61 - 非富文本：树连接符 ASCII（末项）
  [RakuPM] ok 62 - 非富文本：树子前缀 ASCII
  [RakuPM] ok 63 - 富文本：树连接符 Unicode（非末项）
  [RakuPM] ok 64 - 富文本：树连接符 Unicode（末项）
  [RakuPM] ok 65 - 富文本：树子前缀 Unicode
  [RakuPM] ok 66 - 最后复位，不泄漏给同进程后续断言
  [RakuPM] 1..66
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-missing.t
  [RakuPM] ok 1 - 前提：UnTop 安装成功
  [RakuPM] ok 2 - 前提：UnTop 已装
  [RakuPM] ok 3 - 前提：依赖 UnMid 已装
  [RakuPM] ok 4 - 前提：依赖 UnLeaf 已装
  [RakuPM] ok 5 - ① 卸载没装的包：抛错（CLI 里即 rc=1）
  [RakuPM] ok 6 - ① 错误信息说明「没有安装」，而不是抛内部异常
  [RakuPM] ok 7 - ① 不再谎报「已卸载」（这正是修复前的症状）
  [RakuPM] ok 8 - ② 卸载不存在的版本：抛错
  [RakuPM] ok 9 - ② 错误信息点出用户给的那个版本串（好定位）
  [RakuPM] ok 10 - ② 错误信息同时列出实际已装版本（好对照改正）
  [RakuPM] ok 11 - ② 不再谎报「已卸载」
  [RakuPM] ok 12 - ③ 范围没匹配到任何版本：抛错
  [RakuPM] ok 13 - ③ 错误信息带上用户给的范围串
  [RakuPM] ok 14 - ③ 不再谎报「已卸载」
  [RakuPM] ok 15 - ④ 反向依赖拒绝卸载：抛错（修复前是 msg-warn + return → rc=0）
  [RakuPM] ok 16 - ④ 错误信息说清是「被依赖」而拒绝
  [RakuPM] ok 17 - ④ 给出两条出路（--recursive 一并卸 / --force 强行卸）
  [RakuPM] ok 18 - ④ 不再谎报「已卸载」
  [RakuPM] ok 19 - 四次失败后 UnTop 仍在（失败的卸载无副作用）
  [RakuPM] ok 20 - ……UnMid 仍在
  [RakuPM] ok 21 - ……UnLeaf 仍在
  [RakuPM] ok 22 - 端到端：卸载没装的包 → 退出码 1（修复前 0，脚本会被骗过）
  [RakuPM] ok 23 - 端到端：卸载不存在的版本 → 退出码 1
  [RakuPM] ok 24 - 端到端：被依赖而拒绝卸载 → 退出码 1（修复前打印提示后 rc=0）
  [RakuPM] ok 25 - 端到端正控：正常卸载 → 退出码 0（别把成功路径也一并弄坏）
  [RakuPM] ok 26 - 端到端正控：UnTop 确实被卸掉了（不是只报个 rc）
  [RakuPM] ok 27 - Installer.uninstall：什么都没摘到时返回空列表（Client 据此判失败）
  [RakuPM] ok 28 - Installer.uninstall：真摘掉时返回被摘的版本串
  [RakuPM] ok 29 - ……且 UnLeaf 确实没了
  [RakuPM] 1..29
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-range.t
  [RakuPM] ok 1 - 前提：四版快照都在
  [RakuPM] ok 2 - 前提：账本记下四个版本
  [RakuPM] ok 3 - 范围 <1.0 只卸掉 0.9.0（账本留 1.0.0/1.5.0/2.0.0）
  [RakuPM] ok 4 - 范围 <1.0：0.9.0 的 store 快照被清
  [RakuPM] ok 5 - 范围 <1.0：其余版本 store 快照不受影响
  [RakuPM] ok 6 - 范围 ^1.0 卸掉 1.0.0/1.5.0，留 2.0.0
  [RakuPM] ok 7 - ^1.0：被卸版本的 store 快照清掉
  [RakuPM] ok 8 - ^1.0：2.0.0 store 快照保留
  [RakuPM] ok 9 - 范围 * 卸掉剩余全部版本（整包清空）
  [RakuPM] ok 10 - *：最后版本 store 快照也清掉
  [RakuPM] ok 11 - --keep-store+<1.0：账本只留 1.0.0
  [RakuPM] ok 12 - --keep-store+<1.0：0.9.0 的 store 快照保留（供秒级重装）
  [RakuPM] ok 13 - 前提：~1.2 用例装好四个版本
  [RakuPM] ok 14 - ~1.2 只卸 1.2.x（锁 minor）；上界若算成 <2.0.0 会连 1.3.0/1.9.0 一起卸
  [RakuPM] ok 15 - ~1.2：1.2.0 的 store 快照被清
  [RakuPM] ok 16 - ~1.2：1.2.9 的 store 快照被清
  [RakuPM] ok 17 - ~1.2：1.3.0/1.9.0 快照保留（上界算宽就会把它们一并清掉）
  [RakuPM] 1..17
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/uninstall-store.t
  [RakuPM] ok 1 - 前提：store 里两版快照都在
  [RakuPM] ok 2 - 整包卸载默认清掉 1.0.0 的 store 快照
  [RakuPM] ok 3 - 整包卸载默认清掉 2.0.0 的 store 快照
  [RakuPM] ok 4 - store 目录也一并清掉（不用再 clean）
  [RakuPM] ok 5 - --keep-store 时 store 快照保留
  [RakuPM] ok 6 - store 目录还在
  [RakuPM] ok 7 - 按 --version 卸载只清那一版的 store
  [RakuPM] ok 8 - 另一版 store 快照不受影响（仍留着）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/upgrade-mass-warning.t
  [RakuPM] ok 1 - upgrade 不带名时打印「升级全部」醒目提示（A2）
  [RakuPM] ok 2 - 提示里引导用户显式指定包名（A2）
  [RakuPM] ok 3 - upgrade --dry 不带名时不打印升级全部提示（A2）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/verify-consistency.t
  [RakuPM] ok 1 - 干净安装没有任何不一致
  [RakuPM] ok 2 - CUR 有、账本没记 → 报 missing-in-ledger
  [RakuPM] ok 3 - 这类问题标记为可自动修复
  [RakuPM] ok 4 - --fix 补记了 1 条
  [RakuPM] ok 5 - 补记后账本里有 Plain 1.0
  [RakuPM] ok 6 - 补记后没有不一致了
  [RakuPM] ok 7 - 账本记着 9.9 但 CUR 没有 → 报 missing-in-cur
  [RakuPM] ok 8 - store 里也没有 → 报 missing-in-store
  [RakuPM] ok 9 - 这类不可自动修复（需重装）
  [RakuPM] ok 10 - 资源文件在 → 不报（且能认本平台的库文件形状）
  [RakuPM] ok 11 - 入库时声明过的资源文件后来没了 → 报 missing-resource
  [RakuPM] 1..11
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/version.t
  [RakuPM] ok 1 - major
  [RakuPM] ok 2 - minor
  [RakuPM] ok 3 - patch
  [RakuPM] ok 4 - >= 满足
  [RakuPM] ok 5 - 区间约束
  [RakuPM] ok 6 - 不满足 >=
  [RakuPM] ok 7 - 通配符
  [RakuPM] ok 8 - pick-best 选最高满足版本
  [RakuPM] ok 9 - v 前缀：major
  [RakuPM] ok 10 - v 前缀：minor
  [RakuPM] ok 11 - v 前缀：patch
  [RakuPM] ok 12 - 非数字尾巴退化为该段数字
  [RakuPM] ok 13 - 空串不抛异常
  [RakuPM] ok 14 - v 前缀版本照常参与约束匹配
  [RakuPM] ok 15 - pick-best 返回原始版本串
  [RakuPM] ok 16 - 纯模块名：module 原样
  [RakuPM] ok 17 - 纯模块名：ver 为空
  [RakuPM] ok 18 - :ver<>：模块名不带 phaser
  [RakuPM] ok 19 - :ver<>：版本取到
  [RakuPM] ok 20 - :ver<>：zef 的 + 后缀（至少）保留下来
  [RakuPM] ok 21 - 多个 phaser：ver 对
  [RakuPM] ok 22 - 多个 phaser：auth 对
  [RakuPM] ok 23 - 三个 phaser：auth 对
  [RakuPM] ok 24 - 三个 phaser：api 对
  [RakuPM] ok 25 - @ 简写：模块名对
  [RakuPM] ok 26 - @ 简写：等价于 :ver<1.2.3>
  [RakuPM] ok 27 - @ 简写：+ 后缀保留
  [RakuPM] ok 28 - 只给 auth：模块名对
  [RakuPM] ok 29 - 只给 auth：ver 为空
  [RakuPM] ok 30 - 只给 auth：auth 对
  [RakuPM] ok 31 - 深层模块名 :: 不会被误判成 phaser
  [RakuPM] ok 32 - 深层模块名 + :ver<> 正常
  [RakuPM] ok 33 - sort-versions 按 semver 升序（不是字典序）
  [RakuPM] ok 34 - 取末位得到 semver 最高版本（字典序会错成 0.9.2）
  [RakuPM] ok 35 - sort-versions 去重并去掉空版本串
  [RakuPM] ok 36 - 单元素正常
  [RakuPM] ok 37 - 空输入返回空列表
  [RakuPM] ok 38 - expand-sugar 逐字展开：^1.2.3 → >= 1.2.3, <2.0.0>
  [RakuPM] ok 39 - ^1.2.3 含 1.9.9
  [RakuPM] ok 40 - ^1.2.3 不含 2.0.0（上界开）
  [RakuPM] ok 41 - expand-sugar 逐字展开：^0.2.3 → >= 0.2.3, <0.3.0>
  [RakuPM] ok 42 - ^0.2.3 含 0.2.9
  [RakuPM] ok 43 - ^0.2.3 不含 0.3.0（上界开）
  [RakuPM] ok 44 - expand-sugar 逐字展开：^0.0.3 → >= 0.0.3, <0.0.4>
  [RakuPM] ok 45 - ^0.0.3 含 0.0.3
  [RakuPM] ok 46 - ^0.0.3 不含 0.0.4（上界开）
  [RakuPM] ok 47 - expand-sugar 逐字展开：^1 → >= 1, <2.0.0>
  [RakuPM] ok 48 - ^1 含 1.9.9
  [RakuPM] ok 49 - ^1 不含 2.0.0（上界开）
  [RakuPM] ok 50 - expand-sugar 逐字展开：^0 → >= 0, <1.0.0>
  [RakuPM] ok 51 - ^0 含 0.9.9
  [RakuPM] ok 52 - ^0 不含 1.0.0（上界开）
  [RakuPM] ok 53 - expand-sugar 逐字展开：^0.0 → >= 0.0, <0.1.0>
  [RakuPM] ok 54 - ^0.0 含 0.0.9
  [RakuPM] ok 55 - ^0.0 不含 0.1.0（上界开）
  [RakuPM] ok 56 - expand-sugar 逐字展开：^0.0.0 → >= 0.0.0, <0.0.1>
  [RakuPM] ok 57 - ^0.0.0 含 0.0.0
  [RakuPM] ok 58 - ^0.0.0 不含 0.0.1（上界开）
  [RakuPM] ok 59 - expand-sugar 逐字展开：~1.2.3 → >= 1.2.3, <1.3.0>
  [RakuPM] ok 60 - ~1.2.3 含 1.2.9
  [RakuPM] ok 61 - ~1.2.3 不含 1.3.0（上界开）
  [RakuPM] ok 62 - expand-sugar 逐字展开：~1.2 → >= 1.2, <1.3.0>
  [RakuPM] ok 63 - ~1.2 含 1.2.9
  [RakuPM] ok 64 - ~1.2 不含 1.3.0（上界开）
  [RakuPM] ok 65 - expand-sugar 逐字展开：~1 → >= 1, <2.0.0>
  [RakuPM] ok 66 - ~1 含 1.9.9
  [RakuPM] ok 67 - ~1 不含 2.0.0（上界开）
  [RakuPM] ok 68 - expand-sugar 逐字展开：~0.1 → >= 0.1, <0.2.0>
  [RakuPM] ok 69 - ~0.1 含 0.1.9
  [RakuPM] ok 70 - ~0.1 不含 0.2.0（上界开）
  [RakuPM] ok 71 - expand-sugar 逐字展开：~0.0 → >= 0.0, <0.1.0>
  [RakuPM] ok 72 - ~0.0 含 0.0.9
  [RakuPM] ok 73 - ~0.0 不含 0.1.0（上界开）
  [RakuPM] ok 74 - ^1.0 含下界 1.0.0（下界闭）
  [RakuPM] ok 75 - ^1.0 不含 0.9.0
  [RakuPM] ok 76 - ~1.2.3 含下界（下界闭）
  [RakuPM] ok 77 - <1.0 含 0.9.0
  [RakuPM] ok 78 - <1.0 不含 1.0.0（开区间）
  [RakuPM] ok 79 - 区间 >=1.0,<2.0 含 1.2.0
  [RakuPM] ok 80 - 区间不含上界 2.0.0
  [RakuPM] ok 81 - cmp(1.0.0-alpha, 1.0.0-beta) = Less
  [RakuPM] ok 82 - cmp(1.0.0-beta, 1.0.0-rc1) = Less
  [RakuPM] ok 83 - cmp(1.0.0-rc1, 1.0.0) = Less
  [RakuPM] ok 84 - cmp(1.0.0-rc1, 1.0.0-beta) = More
  [RakuPM] ok 85 - cmp(1.0.0-alpha, 1.0.0-alpha) = Same
  [RakuPM] ok 86 - cmp(1.0.0-1, 1.0.0-alpha) = Less
  [RakuPM] ok 87 - cmp(1.0.0-2, 1.0.0-11) = Less
  [RakuPM] ok 88 - cmp(1.0.0-alpha, 1.0.0-alpha.1) = Less
  [RakuPM] ok 89 - cmp(1.0.0+build, 1.0.0) = Same
  [RakuPM] ok 90 - cmp(1.0.0-alpha+b1, 1.0.0-alpha) = Same
  [RakuPM] ok 91 - semver §11 示例序列严格升序：alpha < alpha.1 < alpha.beta < beta < beta.2 < beta.11 < rc.1 < 正式版
  [RakuPM] ok 92 - pick-best 取最高预发布版且与输入顺序无关（输入：1.0.0-alpha 1.0.0-beta 1.0.0-rc1）
  [RakuPM] ok 93 - pick-best 取最高预发布版且与输入顺序无关（输入：1.0.0-rc1 1.0.0-beta 1.0.0-alpha）
  [RakuPM] ok 94 - pick-best 在正式版与 rc 之间选正式版（semver：正式版 > 预发布）
  [RakuPM] ok 95 - pick-best 在正式版与 rc 之间选正式版（semver：正式版 > 预发布）
  [RakuPM] ok 96 - sort-versions：预发布按 semver 排在正式版之前，彼此也有序
  [RakuPM] ok 97 - 1.0.0-alpha 不满足 >= 1.0.0（semver：它低于 1.0.0）
  [RakuPM] ok 98 - 1.0.0-alpha 满足 >= 1.0.0-alpha（下界闭）
  [RakuPM] ok 99 - 1.0.0 满足 >= 1.0.0-alpha（正式版高于预发布）
  [RakuPM] 1..99
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/which-conflicts.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - 空 per 返回空数组
  [RakuPM] ok 2 - 单仓库只有一个片段
  [RakuPM] ok 3 - 按仓库序号升序（与 Hash 插入顺序无关）
  [RakuPM] ok 4 - 序号按数值排序，[10] 不会排到 [2] 前面
  [RakuPM] ok 5 - raku-pm which 真跑不崩
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/why.t
  [RakuPM] ok 1 - 单模块无约束：解析成功
  [RakuPM] ok 2 - 选中最高版本 0.0.25
  [RakuPM] ok 3 - 选中的来源仓库也带了出来
  [RakuPM] ok 4 - 无约束时有效约束为 *
  [RakuPM] ok 5 - 0.0.25 满足约束
  [RakuPM] ok 6 - 0.0.24 也满足约束（* 是任意）
  [RakuPM] ok 7 - 0.0.25 标注为选中
  [RakuPM] ok 8 - 0.0.24 标注「版本较低」
  [RakuPM] ok 9 - 带约束 0.0.24：解析成功
  [RakuPM] ok 10 - 约束 0.0.24 → 选 0.0.24
  [RakuPM] ok 11 - 有效约束透传为 0.0.24
  [RakuPM] ok 12 - 0.0.25 不满足约束 0.0.24
  [RakuPM] ok 13 - 0.0.25 标注「不满足约束」
  [RakuPM] ok 14 - 0.0.24 满足约束
  [RakuPM] ok 15 - A + B 一起解析：依赖冲突，ok=False
  [RakuPM] ok 16 - 冲突模块是 Foo
  [RakuPM] ok 17 - 冲突里记录了最后选定的版本 0.0.25
  [RakuPM] ok 18 - 冲突链含 A → Foo 0.0.25
  [RakuPM] ok 19 - 冲突链含 B → Foo 0.0.24
  [RakuPM] ok 20 - 冲突模块 Foo 的诊断细节也返回了
  [RakuPM] ok 21 - 冲突场景下 Foo 仍显示已选 0.0.25
  [RakuPM] ok 22 - Foo 的「谁要求了它」含 A、B 两条
  [RakuPM] ok 23 - 顶层给 Foo 两个互斥约束：冲突
  [RakuPM] ok 24 - 顶层请求人显示为 <top-level>
  [RakuPM] ok 25 - 另一条顶层约束也在
  [RakuPM] ok 26 - explain-all 之外，普通 resolve-all 行为不变
  [RakuPM] ok 27 - chosen-detail 给发行版名
  [RakuPM] ok 28 - chosen-detail 给版本
  [RakuPM] ok 29 - chosen-detail 给来源仓库
  [RakuPM] 1..29
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/5248eb8b87d735e963aeb00761996fc0f73a9617.tar.gz t/wrapper-rakulib.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - bash：先把用户已有的 RAKULIB 存起来
  [RakuPM] ok 2 - bash：先设成 raku-pm 的 site（保持优先）
  [RakuPM] ok 3 - bash：原值非空才追加
  [RakuPM] ok 4 - bash：原值被追加在 site 之后
  [RakuPM] ok 5 - bat：先存原值
  [RakuPM] ok 6 - bat：原值非空才追加
  [RakuPM] ok 7 - ps1：先存原值
  [RakuPM] ok 8 - ps1：原值非空才追加
  [RakuPM] ok 9 - bash：显式传前缀（wrapper 属于哪个前缀就动哪个）
  [RakuPM] ok 10 - bat：显式传前缀
  [RakuPM] ok 11 - ps1：显式传前缀
  [RakuPM] ok 12 - bash：拼接顺序 = 「raku-pm 的 site 在前、用户的仓库在后」
  ===> Testing [FAIL]: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  [RakuPM] Failed to get passing tests, but continuing with --force-test
  ===> Installing: RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for RakuPM:ver<1.2.0>:auth<zef:skyter10086>:api<1>

  1 bin/ script [raku-pm.raku] installed to:
  /home/coke/sandbox/blin/installed/RakuPM_zef:skyter10086_1.2.0_1/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 14min 48.156s
               CPU time consumed: 16min 6.645s
                     Memory peak: 1.5G (swap: 580.9M)

  ```
  </details>
* [ ] [App::RakuDocToPDF](https://raku.land/zef:tbrowder/App::RakuDocToPDF) – Fail, Bisected: [0858e24](https://github.com/rakudo/rakudo/commit/0858e24191f29665a2c7baab90003188cef61d66)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p813286-i716458.service; invocation ID: 32e0067bb0e4416ab549bf39c5480e0c
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: App::RakuDocToPDF
  ===> Found: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [App::RakuDocToPDF] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123842.813359.1246.1554143527542/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz https://360.zef.pm/A/PP/APP_RAKUDOCTOPDF/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Fetching [OK]: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123842.813359.1246.1554143527542/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  [App::RakuDocToPDF] Command: tar -t -f ./097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  [App::RakuDocToPDF] Command: tar -xvf ./097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz -C ../097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Extraction [OK]: App::RakuDocToPDF to /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Testing: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0>
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/0-load-test.t
  [App::RakuDocToPDF] 1..5
  [App::RakuDocToPDF] ok 1 - Module 'App::RakuDocToPDF' used okay
  [App::RakuDocToPDF] ok 2 - Module 'App::RakuDocToPDF::DocumentType' used okay
  [App::RakuDocToPDF] ok 3 - Module 'App::RakuDocToPDF::Layout' used okay
  [App::RakuDocToPDF] ok 4 - Module 'App::RakuDocToPDF::Media' used okay
  [App::RakuDocToPDF] ok 5 - Module 'App::RakuDocToPDF::RakuASTReader' used okay
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/1-media.t
  [App::RakuDocToPDF] 1..8
  [App::RakuDocToPDF] ok 1 - Letter media box
  [App::RakuDocToPDF] ok 2 - Letter width
  [App::RakuDocToPDF] ok 3 - Letter height
  [App::RakuDocToPDF] ok 4 - A4 media box
  [App::RakuDocToPDF] ok 5 - A4 width
  [App::RakuDocToPDF] ok 6 - A4 height
  [App::RakuDocToPDF] ok 7 - media name is case insensitive
  [App::RakuDocToPDF] ok 8 - unsupported media dies
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/10-document-type-integration.t
  [App::RakuDocToPDF] ok 1 - module-readme type generates a PDF when valid
  [App::RakuDocToPDF] ok 2 - valid module-readme PDF exists
  [App::RakuDocToPDF] ok 3 - invalid module-readme is rejected
  [App::RakuDocToPDF] ok 4 - unknown document type is rejected
  [App::RakuDocToPDF] 1..4
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/12-rakuast-reader.t
  [App::RakuDocToPDF] 1..4
  [App::RakuDocToPDF] ok 1 - RakuDoc source produces a RakuAST::StatementList
  [App::RakuDocToPDF] ok 2 - RakuAST tree is defined
  [App::RakuDocToPDF] ok 3 - RakuAST tree has a Raku representation
  [App::RakuDocToPDF] --- RakuAST tree ---
  [App::RakuDocToPDF] RakuAST::StatementList.new(
  [App::RakuDocToPDF]   RakuAST::Statement::LanguageVersion.new(v6.d),
  [App::RakuDocToPDF]   RakuAST::Statement::Expression.new(
  [App::RakuDocToPDF]     expression => RakuAST::Module.new(
  [App::RakuDocToPDF]       scope => "unit",
  [App::RakuDocToPDF]       name  => RakuAST::Name.from-identifier("RakuASTTest"),
  [App::RakuDocToPDF]       body  => RakuAST::Block.new(
  [App::RakuDocToPDF]         body => RakuAST::Blockoid.new(
  [App::RakuDocToPDF]           RakuAST::StatementList.new(
  [App::RakuDocToPDF]             RakuAST::Doc::Block.new(
  [App::RakuDocToPDF]               type       => "pod",
  [App::RakuDocToPDF]               paragraphs => (
  [App::RakuDocToPDF]                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF]                   type        => "head",
  [App::RakuDocToPDF]                   level       => 1,
  [App::RakuDocToPDF]                   abbreviated => True,
  [App::RakuDocToPDF]                   paragraphs  => (
  [App::RakuDocToPDF]                     "NAME\n\n",
  [App::RakuDocToPDF]                   )
  [App::RakuDocToPDF]                 ),
  [App::RakuDocToPDF]                 "RakuAST Test\n\n",
  [App::RakuDocToPDF]                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF]                   type        => "head",
  [App::RakuDocToPDF]                   level       => 1,
  [App::RakuDocToPDF]                   abbreviated => True,
  [App::RakuDocToPDF]                   paragraphs  => (
  [App::RakuDocToPDF]                     "DESCRIPTION\n\n",
  [App::RakuDocToPDF]                   )
  [App::RakuDocToPDF]                 ),
  [App::RakuDocToPDF]                 "This is a test paragraph.\n\n",
  [App::RakuDocToPDF]                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF]                   type       => "code",
  [App::RakuDocToPDF]                   paragraphs => (
  [App::RakuDocToPDF]                     "if \$ready \{\n    say \"ready\";\n    if \$more \{\n        say \"more\";\n    }\n}\n",
  [App::RakuDocToPDF]                   )
  [App::RakuDocToPDF]                 ),
  [App::RakuDocToPDF]               )
  [App::RakuDocToPDF]             )
  [App::RakuDocToPDF]           )
  [App::RakuDocToPDF]         )
  [App::RakuDocToPDF]       )
  [App::RakuDocToPDF]     )
  [App::RakuDocToPDF]   )
  [App::RakuDocToPDF] )
  [App::RakuDocToPDF] --- end RakuAST tree ---
  [App::RakuDocToPDF] ok 4 - RakuAST tree contains documentation nodes
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/13-rakuast-linear.t
  [App::RakuDocToPDF] ok 1 - five linear blocks are produced
  [App::RakuDocToPDF] ok 2 - NAME heading is linearized
  [App::RakuDocToPDF] ok 3 - NAME paragraph is linearized
  [App::RakuDocToPDF] ok 4 - DESCRIPTION heading is linearized
  [App::RakuDocToPDF] ok 5 - DESCRIPTION paragraph is linearized
  [App::RakuDocToPDF] ok 6 - code block is linearized with indentation preserved
  [App::RakuDocToPDF] 1..6
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/14-ast-depth.t
  [App::RakuDocToPDF] ok 1 - eight linear blocks are produced
  [App::RakuDocToPDF] ok 2 - head1 has depth zero
  [App::RakuDocToPDF] ok 3 - paragraph under head1 has depth zero
  [App::RakuDocToPDF] ok 4 - head2 has depth one
  [App::RakuDocToPDF] ok 5 - paragraph under head2 has depth one
  [App::RakuDocToPDF] ok 6 - head3 has depth two
  [App::RakuDocToPDF] ok 7 - paragraph under head3 has depth two
  [App::RakuDocToPDF] ok 8 - returning to head2 restores depth one
  [App::RakuDocToPDF] ok 9 - following paragraph uses restored head2 depth
  [App::RakuDocToPDF] 1..9
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/15-rakust-item-inspect.t
  [App::RakuDocToPDF] ok 1 - item test source produces a RakuAST::StatementList
  [App::RakuDocToPDF] ok 2 - RakuAST tree is defined
  [App::RakuDocToPDF] # 
  [App::RakuDocToPDF] # --- item RakuAST tree ---
  [App::RakuDocToPDF] # RakuAST::StatementList.new(
  [App::RakuDocToPDF] #   RakuAST::Statement::LanguageVersion.new(v6.d),
  [App::RakuDocToPDF] #   RakuAST::Statement::Expression.new(
  [App::RakuDocToPDF] #     expression => RakuAST::Module.new(
  [App::RakuDocToPDF] #       scope => "unit",
  [App::RakuDocToPDF] #       name  => RakuAST::Name.from-identifier("RakuASTItemTest"),
  [App::RakuDocToPDF] #       body  => RakuAST::Block.new(
  [App::RakuDocToPDF] #         body => RakuAST::Blockoid.new(
  [App::RakuDocToPDF] #           RakuAST::StatementList.new(
  [App::RakuDocToPDF] #             RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #               type       => "pod",
  [App::RakuDocToPDF] #               paragraphs => (
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "head",
  [App::RakuDocToPDF] #                   level       => 1,
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "ITEMS\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "item",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "First item\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "item",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "Second item\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "head",
  [App::RakuDocToPDF] #                   level       => 2,
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "NESTED\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "item",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "Nested item\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #               )
  [App::RakuDocToPDF] #             )
  [App::RakuDocToPDF] #           )
  [App::RakuDocToPDF] #         )
  [App::RakuDocToPDF] #       )
  [App::RakuDocToPDF] #     )
  [App::RakuDocToPDF] #   )
  [App::RakuDocToPDF] # )
  [App::RakuDocToPDF] # --- end item RakuAST tree ---
  [App::RakuDocToPDF] # 
  [App::RakuDocToPDF] ok 3 - RakuAST tree contains documentation nodes
  [App::RakuDocToPDF] 1..3
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/16-rakuast-item.t
  [App::RakuDocToPDF] ok 1 - five linear blocks are produced
  [App::RakuDocToPDF] ok 2 - head1 is linearized
  [App::RakuDocToPDF] ok 3 - first item under head1 has depth one
  [App::RakuDocToPDF] ok 4 - second item under head1 has depth one
  [App::RakuDocToPDF] ok 5 - head2 has depth one
  [App::RakuDocToPDF] ok 6 - item under head2 has depth two
  [App::RakuDocToPDF] 1..6
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/17-rakuast-special-inspect.t
  [App::RakuDocToPDF] ok 1 - special-directive source produces a RakuAST::StatementList
  [App::RakuDocToPDF] ok 2 - RakuAST tree is defined
  [App::RakuDocToPDF] # 
  [App::RakuDocToPDF] # --- special-directive RakuAST tree ---
  [App::RakuDocToPDF] # RakuAST::StatementList.new(
  [App::RakuDocToPDF] #   RakuAST::Statement::LanguageVersion.new(v6.d),
  [App::RakuDocToPDF] #   RakuAST::Statement::Expression.new(
  [App::RakuDocToPDF] #     expression => RakuAST::Module.new(
  [App::RakuDocToPDF] #       scope => "unit",
  [App::RakuDocToPDF] #       name  => RakuAST::Name.from-identifier("RakuASTSpecialTest"),
  [App::RakuDocToPDF] #       body  => RakuAST::Block.new(
  [App::RakuDocToPDF] #         body => RakuAST::Blockoid.new(
  [App::RakuDocToPDF] #           RakuAST::StatementList.new(
  [App::RakuDocToPDF] #             RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #               type       => "pod",
  [App::RakuDocToPDF] #               paragraphs => (
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "TITLE",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "Example Document\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "SUBTITLE",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "Example Subtitle\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "head",
  [App::RakuDocToPDF] #                   level       => 1,
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "NAME\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 "Example Document\n\n",
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "page-break",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "head",
  [App::RakuDocToPDF] #                   level       => 1,
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "SECOND PAGE\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 "Second page text.\n\n",
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "slide",
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 RakuAST::Doc::Block.new(
  [App::RakuDocToPDF] #                   type        => "head",
  [App::RakuDocToPDF] #                   level       => 1,
  [App::RakuDocToPDF] #                   abbreviated => True,
  [App::RakuDocToPDF] #                   paragraphs  => (
  [App::RakuDocToPDF] #                     "SLIDE TITLE\n\n",
  [App::RakuDocToPDF] #                   )
  [App::RakuDocToPDF] #                 ),
  [App::RakuDocToPDF] #                 "Slide text.\n\n",
  [App::RakuDocToPDF] #               )
  [App::RakuDocToPDF] #             )
  [App::RakuDocToPDF] #           )
  [App::RakuDocToPDF] #         )
  [App::RakuDocToPDF] #       )
  [App::RakuDocToPDF] #     )
  [App::RakuDocToPDF] #   )
  [App::RakuDocToPDF] # )
  [App::RakuDocToPDF] # --- end special-directive RakuAST tree ---
  [App::RakuDocToPDF] # 
  [App::RakuDocToPDF] ok 3 - RakuAST tree contains documentation nodes
  [App::RakuDocToPDF] 1..3
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/18-rakuast-special.t
  [App::RakuDocToPDF] ok 1 - eleven linear blocks are produced
  [App::RakuDocToPDF] ok 2 - TITLE becomes a title block
  [App::RakuDocToPDF] ok 3 - SUBTITLE becomes a subtitle block
  [App::RakuDocToPDF] ok 4 - NAME heading is preserved
  [App::RakuDocToPDF] ok 5 - paragraph before page break is preserved
  [App::RakuDocToPDF] ok 6 - page-break becomes a standalone block
  [App::RakuDocToPDF] ok 7 - heading after page break is preserved
  [App::RakuDocToPDF] ok 8 - paragraph after page break is preserved
  [App::RakuDocToPDF] ok 9 - slide becomes a standalone block
  [App::RakuDocToPDF] ok 10 - slide heading is preserved
  [App::RakuDocToPDF] ok 11 - slide paragraph is preserved
  [App::RakuDocToPDF] 1..11
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/19-rakuast-safety.t
  [App::RakuDocToPDF] ok 1 - sentinel does not exist before RakuAST parsing
  [App::RakuDocToPDF] ok 2 - RakuAST parsing completes
  [App::RakuDocToPDF] ok 3 - RakuAST tree is defined
  [App::RakuDocToPDF] ok 4 - BEGIN block executes while obtaining RakuAST
  [App::RakuDocToPDF] 1..4
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/22-rakuast-embedded-doc.t
  [App::RakuDocToPDF] ok 1 - embedded RakuDoc produces six blocks
  [App::RakuDocToPDF] ok 2 - first block is NAME heading
  [App::RakuDocToPDF] ok 3 - NAME heading text is preserved
  [App::RakuDocToPDF] ok 4 - NAME paragraph is preserved
  [App::RakuDocToPDF] ok 5 - DESCRIPTION is a heading
  [App::RakuDocToPDF] ok 6 - DESCRIPTION heading text is preserved
  [App::RakuDocToPDF] ok 7 - DESCRIPTION paragraph is preserved
  [App::RakuDocToPDF] ok 8 - first paragraph around whitespace-only separator is preserved
  [App::RakuDocToPDF] ok 9 - second paragraph around whitespace-only separator is preserved
  [App::RakuDocToPDF] 1..9
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/23-rakuast-abbreviated.t
  [App::RakuDocToPDF] ok 1 - abbreviated heading produces one block
  [App::RakuDocToPDF] ok 2 - block is a heading
  [App::RakuDocToPDF] ok 3 - heading level is preserved
  [App::RakuDocToPDF] ok 4 - heading depth is level minus one
  [App::RakuDocToPDF] ok 5 - heading text is preserved
  [App::RakuDocToPDF] 1..5
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/24-rakuast-indented-code.t
  [App::RakuDocToPDF] ok 1 - paragraph and indented code produce two blocks
  [App::RakuDocToPDF] ok 2 - first block is a paragraph
  [App::RakuDocToPDF] ok 3 - paragraph text is preserved
  [App::RakuDocToPDF] ok 4 - indented text becomes a code block
  [App::RakuDocToPDF] ok 5 - indented code contents and internal blank line are preserved
  [App::RakuDocToPDF] 1..5
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/25-rakuast-indented-code-multiple.t
  [App::RakuDocToPDF] ok 1 - paragraph and three differently indented code blocks are produced
  [App::RakuDocToPDF] ok 2 - first block is a paragraph
  [App::RakuDocToPDF] ok 3 - paragraph text is preserved
  [App::RakuDocToPDF] ok 4 - first indented block is code
  [App::RakuDocToPDF] ok 5 - first code block text is preserved
  [App::RakuDocToPDF] ok 6 - second indented block is code
  [App::RakuDocToPDF] ok 7 - second code block text is preserved
  [App::RakuDocToPDF] ok 8 - third indented block is code
  [App::RakuDocToPDF] ok 9 - third code block preserves relative indentation
  [App::RakuDocToPDF] 1..9
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/26-rakuast-code-heading-depth.t
  [App::RakuDocToPDF] ok 1 - headings, paragraphs, and code produce eight blocks
  [App::RakuDocToPDF] ok 2 - first block is a heading
  [App::RakuDocToPDF] ok 3 - first heading is level 1
  [App::RakuDocToPDF] ok 4 - first heading depth is zero
  [App::RakuDocToPDF] ok 5 - paragraph follows first heading
  [App::RakuDocToPDF] ok 6 - paragraph inherits first heading depth
  [App::RakuDocToPDF] ok 7 - code follows first paragraph
  [App::RakuDocToPDF] ok 8 - code inherits first heading depth
  [App::RakuDocToPDF] ok 9 - first code text is preserved
  [App::RakuDocToPDF] ok 10 - second heading follows code
  [App::RakuDocToPDF] ok 11 - second heading is level 2
  [App::RakuDocToPDF] ok 12 - second heading depth is one
  [App::RakuDocToPDF] ok 13 - paragraph follows second heading
  [App::RakuDocToPDF] ok 14 - paragraph inherits second heading depth
  [App::RakuDocToPDF] ok 15 - code follows second paragraph
  [App::RakuDocToPDF] ok 16 - code inherits second heading depth
  [App::RakuDocToPDF] ok 17 - second code text is preserved
  [App::RakuDocToPDF] ok 18 - third heading follows second code block
  [App::RakuDocToPDF] ok 19 - third heading returns to level 1
  [App::RakuDocToPDF] ok 20 - third heading resets depth to zero
  [App::RakuDocToPDF] ok 21 - final paragraph follows third heading
  [App::RakuDocToPDF] ok 22 - final paragraph inherits reset heading depth
  [App::RakuDocToPDF] 1..22
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/27-rakuast-items-code-depth.t
  [App::RakuDocToPDF] ok 1 - headings, items, and code produce eight blocks
  [App::RakuDocToPDF] ok 2 - first block is a heading
  [App::RakuDocToPDF] ok 3 - first heading is level 1
  [App::RakuDocToPDF] ok 4 - first heading depth is zero
  [App::RakuDocToPDF] ok 5 - first item follows first heading
  [App::RakuDocToPDF] ok 6 - first item text is preserved
  [App::RakuDocToPDF] ok 7 - item depth is one greater than heading depth
  [App::RakuDocToPDF] ok 8 - code follows first item
  [App::RakuDocToPDF] ok 9 - first code text is preserved
  [App::RakuDocToPDF] ok 10 - code inherits current heading depth
  [App::RakuDocToPDF] ok 11 - second heading follows code
  [App::RakuDocToPDF] ok 12 - second heading is level 2
  [App::RakuDocToPDF] ok 13 - second heading depth is one
  [App::RakuDocToPDF] ok 14 - second item follows second heading
  [App::RakuDocToPDF] ok 15 - second item text is preserved
  [App::RakuDocToPDF] ok 16 - second item depth is one greater than heading depth
  [App::RakuDocToPDF] ok 17 - second code follows second item
  [App::RakuDocToPDF] ok 18 - second code text is preserved
  [App::RakuDocToPDF] ok 19 - second code inherits current heading depth
  [App::RakuDocToPDF] ok 20 - final heading returns to level 1
  [App::RakuDocToPDF] ok 21 - final heading level is one
  [App::RakuDocToPDF] ok 22 - final heading resets depth to zero
  [App::RakuDocToPDF] ok 23 - final item follows final heading
  [App::RakuDocToPDF] ok 24 - final item text is preserved
  [App::RakuDocToPDF] ok 25 - final item depth follows reset heading depth
  [App::RakuDocToPDF] 1..25
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/28-rakuast-code-normalization.t
  [App::RakuDocToPDF] ok 1 - heading plus explicit and implicit code produce three blocks
  [App::RakuDocToPDF] ok 2 - first block is a heading
  [App::RakuDocToPDF] ok 3 - heading text is preserved
  [App::RakuDocToPDF] ok 4 - explicit code is normalized to code
  [App::RakuDocToPDF] ok 5 - implicit code is normalized to code
  [App::RakuDocToPDF] ok 6 - explicit code text is preserved
  [App::RakuDocToPDF] ok 7 - implicit code text is preserved
  [App::RakuDocToPDF] ok 8 - explicit and implicit code normalize to the same text
  [App::RakuDocToPDF] ok 9 - explicit code inherits heading depth
  [App::RakuDocToPDF] ok 10 - implicit code inherits heading depth
  [App::RakuDocToPDF] 1..10
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/29-rakuast-unsupported-blocks.t
  [App::RakuDocToPDF] ok 1 - unsupported block is ignored without disturbing supported content
  [App::RakuDocToPDF] ok 2 - first block is a heading
  [App::RakuDocToPDF] ok 3 - first heading text is preserved
  [App::RakuDocToPDF] ok 4 - paragraph before unsupported block is preserved
  [App::RakuDocToPDF] ok 5 - text before unsupported block is preserved
  [App::RakuDocToPDF] ok 6 - paragraph after unsupported block is preserved
  [App::RakuDocToPDF] ok 7 - text after unsupported block is preserved
  [App::RakuDocToPDF] ok 8 - heading after unsupported block is preserved
  [App::RakuDocToPDF] ok 9 - second heading text is preserved
  [App::RakuDocToPDF] ok 10 - final paragraph is preserved
  [App::RakuDocToPDF] ok 11 - final paragraph text is preserved
  [App::RakuDocToPDF] ok 12 - sequence numbers remain contiguous
  [App::RakuDocToPDF] 1..12
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/3-layout.t
  [App::RakuDocToPDF] 1..6
  [App::RakuDocToPDF] ok 1 - text wraps to multiple lines
  [App::RakuDocToPDF] ok 2 - first wrapped line is nonempty
  [App::RakuDocToPDF] ok 3 - content paginates to more than one page
  [App::RakuDocToPDF] ok 4 - first page contains render lines
  [App::RakuDocToPDF] ok 5 - last page contains render lines
  [App::RakuDocToPDF] ok 6 - first line is inside top margin
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/30-rakuast-realistic-document.t
  [App::RakuDocToPDF] ok 1 - realistic embedded RakuDoc produces seventeen supported blocks
  [App::RakuDocToPDF] ok 2 - supported blocks are produced in document order
  [App::RakuDocToPDF] ok 3 - title text is preserved
  [App::RakuDocToPDF] ok 4 - subtitle text is preserved
  [App::RakuDocToPDF] ok 5 - NAME heading is preserved
  [App::RakuDocToPDF] ok 6 - NAME paragraph is preserved
  [App::RakuDocToPDF] ok 7 - DESCRIPTION heading is preserved
  [App::RakuDocToPDF] ok 8 - description paragraph is preserved
  [App::RakuDocToPDF] ok 9 - item is preserved
  [App::RakuDocToPDF] ok 10 - item text is preserved
  [App::RakuDocToPDF] ok 11 - item depth is one greater than head1 depth
  [App::RakuDocToPDF] ok 12 - explicit code preserves relative indentation
  [App::RakuDocToPDF] ok 13 - DETAILS heading is level 2
  [App::RakuDocToPDF] ok 14 - DETAILS heading depth is one
  [App::RakuDocToPDF] ok 15 - paragraph under DETAILS inherits depth one
  [App::RakuDocToPDF] ok 16 - implicit code is normalized to code
  [App::RakuDocToPDF] ok 17 - implicit code text is preserved
  [App::RakuDocToPDF] ok 18 - implicit code inherits current heading depth
  [App::RakuDocToPDF] ok 19 - page-break directive is preserved
  [App::RakuDocToPDF] ok 20 - heading after page break is preserved
  [App::RakuDocToPDF] ok 21 - head1 after page break resets depth to zero
  [App::RakuDocToPDF] ok 22 - paragraph after page break is preserved
  [App::RakuDocToPDF] ok 23 - slide directive is preserved
  [App::RakuDocToPDF] ok 24 - final heading is preserved
  [App::RakuDocToPDF] ok 25 - final paragraph is preserved
  [App::RakuDocToPDF] ok 26 - final paragraph inherits final head1 depth
  [App::RakuDocToPDF] ok 27 - sequence numbers are contiguous
  [App::RakuDocToPDF] 1..27
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/4-pdf.t
  [App::RakuDocToPDF] 1..5
  [App::RakuDocToPDF] ok 1 - returned requested output path
  [App::RakuDocToPDF] ok 2 - PDF file created
  [App::RakuDocToPDF] ok 3 - PDF file is not empty
  [App::RakuDocToPDF] ok 4 - file has PDF signature
  [App::RakuDocToPDF] ok 5 - generated PDF has content
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/5-reproducible.t
  [App::RakuDocToPDF] 1..5
  [App::RakuDocToPDF] ok 1 - first PDF created
  [App::RakuDocToPDF] ok 2 - second PDF created
  [App::RakuDocToPDF] ok 3 - identical input produces identical PDF bytes
  [App::RakuDocToPDF] ok 4 - changed-input PDF created
  [App::RakuDocToPDF] ok 5 - changed input produces different PDF bytes
  ===> Testing [OK] for App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0>
  ===> Installing: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0>
  ===> Install [OK] for App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0>

  1 bin/ script [rakudoc2pdf] installed to:
  /tmp/lhIpJl67vQ/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 13min 20.744s
               CPU time consumed: 11min 55.767s
                     Memory peak: 2.6G (swap: 868.5M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p807617-i820962.service; invocation ID: d2cd27f5506841ba84f56065d131b1dd
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: App::RakuDocToPDF
  ===> Found: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [App::RakuDocToPDF] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123566.807635.8095.728824627157/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz https://360.zef.pm/A/PP/APP_RAKUDOCTOPDF/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Fetching [OK]: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123566.807635.8095.728824627157/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  [App::RakuDocToPDF] Command: tar -t -f ./097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  [App::RakuDocToPDF] Command: tar -xvf ./097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz -C ../097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Extraction [OK]: App::RakuDocToPDF to /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz
  ===> Testing: App::RakuDocToPDF:ver<0.0.3>:auth<zef:tbrowder>:api<0>
  [App::RakuDocToPDF] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/097096424fe83ca920a33363f3bf0e0c2e5ae558.tar.gz/App-RakuDocToPDF-0.0.3 t/0-load-test.t
  [App::RakuDocToPDF] 1..5
            Finished with result: oom-kill
  Main processes terminated with: code=killed, status=9/KILL
                 Service runtime: 4min 31.276s
               CPU time consumed: 1min 19.017s
                     Memory peak: 1.2G (swap: 198.5M)

  ```
  </details>
* [ ] [PB-Lottery](https://raku.land/zef:tbrowder/PB-Lottery) – Fail, Bisected: [0858e24](https://github.com/rakudo/rakudo/commit/0858e24191f29665a2c7baab90003188cef61d66)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p806392-i828068.service; invocation ID: 5a43ff56ffbd44aa992893c38c2ee848
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PB-Lottery
  ===> Found: PB-Lottery:ver<0.0.1>:auth<zef:tbrowder> [via Zef::Repository::Ecosystems<fez>]
  [PB-Lottery] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123546.806579.8321.105108787919/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz https://360.zef.pm/P/BL/PBLOTTERY/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz
  ===> Fetching [OK]: PB-Lottery:ver<0.0.1>:auth<zef:tbrowder> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123546.806579.8321.105108787919/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz
  [PB-Lottery] Command: tar -t -f ./3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz
  [PB-Lottery] Command: tar -xvf ./3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz -C ../3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz
  ===> Extraction [OK]: PB-Lottery to /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz
  ===> Testing: PB-Lottery:ver<0.0.1>:auth<zef:tbrowder>
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/0-load-test.t
  [PB-Lottery] 1..6
  [PB-Lottery] ok 1 - Module 'PB-Lottery' can be used okay
  [PB-Lottery] ok 2 - Module 'PB-Lottery::Subs' can be used okay
  [PB-Lottery] ok 3 - Module 'PB-Lottery::Draw' can be used okay
  [PB-Lottery] ok 4 - Module 'PB-Lottery::Numbers' can be used okay
  [PB-Lottery] ok 5 - Module 'PB-Lottery::Ticket' can be used okay
  [PB-Lottery] ok 6 - Module 'PB-Lottery::Vars' can be used okay
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/1-pb-test.t
  [PB-Lottery] ok 1 - The object is-a 'PB-Lottery'
  [PB-Lottery] ok 2 - good input: 32 01 64 02 42 01
  [PB-Lottery] ok 3 - 
  [PB-Lottery] ok 4 - good input: 32 01 64 02 42 01 2025-09-06 3x
  [PB-Lottery] ok 5 - 
  [PB-Lottery] ok 6 - good input: 32 01 64 02 42 01 2025-09-06 dp
  [PB-Lottery] ok 7 - 
  [PB-Lottery] ok 8 - bad input: 32 01 64 02 42 27
  [PB-Lottery] ok 9 - 
  [PB-Lottery] ok 10 - bad input: 32 01 70 02 42 01 2025-09-06
  [PB-Lottery] ok 11 - 
  [PB-Lottery] ok 12 - 
  [PB-Lottery] 1..12
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/2-class-tests.t
  [PB-Lottery] ok 1 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 2 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 3 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 4 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 5 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 6 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 7 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 8 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 9 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 10 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 11 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 12 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 13 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 14 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] ok 15 - The object is-a 'PB-Lottery::Numbers'
  [PB-Lottery] 1..15
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/3-check-good-formats.t
  [PB-Lottery] Calculating winnings...
  [PB-Lottery] Reading all draws and and associated valid tickets in directory:
  [PB-Lottery]   't/data/good'
  [PB-Lottery]   Total winnings of $0 for the given lists.
  [PB-Lottery] ok 1 - good read of existing data
  [PB-Lottery] 1..1
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/4-calc-winnings.t
  [PB-Lottery] ok 1 - The object is-a 'PB-Lottery::Draw'
  [PB-Lottery] ok 2 - Date is 2000-01-01 as expected
  [PB-Lottery] ok 3 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] ok 4 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 5 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] ok 6 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 7 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] ok 8 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 9 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] ok 10 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 11 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] ok 12 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 13 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 1
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 1
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 1
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 14 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 15 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 1
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 1
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 1
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 16 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 17 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 1
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 1
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 1
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 18 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 19 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 1
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 1
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 1
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 20 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 21 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 1
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 1
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 1
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 22 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 23 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 2
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 2
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 2
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 24 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 25 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 2
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 2
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 2
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 26 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 27 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 2
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 2
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 2
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 28 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 29 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 2
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 2
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 2
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 30 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 31 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] DEBUG: unknown pb-code: 2
  [PB-Lottery] pb-prize: 0
  [PB-Lottery] DEBUG: unknown pp-code: 2
  [PB-Lottery] pp-prize: 0
  [PB-Lottery] DEBUG: unknown dp-code: 2
  [PB-Lottery] dp-prize: 0
  [PB-Lottery] ok 32 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 0
  [PB-Lottery] ok 33 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 7
  [PB-Lottery] pp-prize: 14
  [PB-Lottery] dp-prize: 20
  [PB-Lottery] ok 34 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 41
  [PB-Lottery] ok 35 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 7
  [PB-Lottery] pp-prize: 14
  [PB-Lottery] dp-prize: 20
  [PB-Lottery] ok 36 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 41
  [PB-Lottery] ok 37 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 7
  [PB-Lottery] pp-prize: 14
  [PB-Lottery] dp-prize: 20
  [PB-Lottery] ok 38 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 41
  [PB-Lottery] ok 39 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 7
  [PB-Lottery] pp-prize: 14
  [PB-Lottery] dp-prize: 20
  [PB-Lottery] ok 40 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 41
  [PB-Lottery] ok 41 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 7
  [PB-Lottery] pp-prize: 14
  [PB-Lottery] dp-prize: 20
  [PB-Lottery] ok 42 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 41
  [PB-Lottery] ok 43 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 44 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 45 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 46 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 47 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 48 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 49 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 50 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 51 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 52 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 53 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 54 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 55 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 56 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 57 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 58 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 59 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 60 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 61 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 100
  [PB-Lottery] pp-prize: 200
  [PB-Lottery] dp-prize: 500
  [PB-Lottery] ok 62 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 800
  [PB-Lottery] ok 63 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 50_000
  [PB-Lottery] pp-prize: 100_000
  [PB-Lottery] dp-prize: 50_000
  [PB-Lottery] ok 64 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 200000
  [PB-Lottery] ok 65 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 50_000
  [PB-Lottery] pp-prize: 100_000
  [PB-Lottery] dp-prize: 50_000
  [PB-Lottery] ok 66 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 200000
  [PB-Lottery] ok 67 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 50_000
  [PB-Lottery] pp-prize: 100_000
  [PB-Lottery] dp-prize: 50_000
  [PB-Lottery] ok 68 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 200000
  [PB-Lottery] ok 69 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 50_000
  [PB-Lottery] pp-prize: 100_000
  [PB-Lottery] dp-prize: 50_000
  [PB-Lottery] ok 70 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 200000
  [PB-Lottery] ok 71 - The object is-a 'PB-Lottery::Ticket'
  [PB-Lottery] pb-prize: 50_000
  [PB-Lottery] pp-prize: 100_000
  [PB-Lottery] dp-prize: 50_000
  [PB-Lottery] ok 72 - The object is-a 'Numeric'
  [PB-Lottery] Total winnings: 200000
  [PB-Lottery] 1..72
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/5-vars-hash.t
  [PB-Lottery] ok 1 - sanity check
  [PB-Lottery] pb string: |5+pb jackpot|
  [PB-Lottery]   its key/value: |5+pb| => |jackpot|
  [PB-Lottery] pb string: |5    1_000_000|
  [PB-Lottery]   its key/value: |5| => |1_000_000|
  [PB-Lottery] pb string: |4+pb 50_000|
  [PB-Lottery]   its key/value: |4+pb| => |50_000|
  [PB-Lottery] pb string: |4    100|
  [PB-Lottery]   its key/value: |4| => |100|
  [PB-Lottery] pb string: |3+pb 100|
  [PB-Lottery]   its key/value: |3+pb| => |100|
  [PB-Lottery] pb string: |3    7|
  [PB-Lottery]   its key/value: |3| => |7|
  [PB-Lottery] pb string: |2+pb 7|
  [PB-Lottery]   its key/value: |2+pb| => |7|
  [PB-Lottery] pb string: |1+pb 4|
  [PB-Lottery]   its key/value: |1+pb| => |4|
  [PB-Lottery] pb string: |pb   4|
  [PB-Lottery]   its key/value: |pb| => |4|
  [PB-Lottery] pp string: |5+pb n/a|
  [PB-Lottery]   its key/value: |5+pb| => |n/a|
  [PB-Lottery] pp string: |5    2_000_000|
  [PB-Lottery]   its key/value: |5| => |2_000_000|
  [PB-Lottery] pp string: |4+pb 100_000|
  [PB-Lottery]   its key/value: |4+pb| => |100_000|
  [PB-Lottery] pp string: |4    200|
  [PB-Lottery]   its key/value: |4| => |200|
  [PB-Lottery] pp string: |3+pb 200|
  [PB-Lottery]   its key/value: |3+pb| => |200|
  [PB-Lottery] pp string: |3    14|
  [PB-Lottery]   its key/value: |3| => |14|
  [PB-Lottery] pp string: |2+pb 14|
  [PB-Lottery]   its key/value: |2+pb| => |14|
  [PB-Lottery] pp string: |1+pb 8|
  [PB-Lottery]   its key/value: |1+pb| => |8|
  [PB-Lottery] pp string: |pb   8|
  [PB-Lottery]   its key/value: |pb| => |8|
  [PB-Lottery] dp string: |5+pb 10_000_000|
  [PB-Lottery]   its key/value: |5+pb| => |10_000_000|
  [PB-Lottery] dp string: |5    500_000|
  [PB-Lottery]   its key/value: |5| => |500_000|
  [PB-Lottery] dp string: |4+pb 50_000|
  [PB-Lottery]   its key/value: |4+pb| => |50_000|
  [PB-Lottery] dp string: |4    500|
  [PB-Lottery]   its key/value: |4| => |500|
  [PB-Lottery] dp string: |3+pb 500|
  [PB-Lottery]   its key/value: |3+pb| => |500|
  [PB-Lottery] dp string: |3    20|
  [PB-Lottery]   its key/value: |3| => |20|
  [PB-Lottery] dp string: |2+pb 20|
  [PB-Lottery]   its key/value: |2+pb| => |20|
  [PB-Lottery] dp string: |1+pb 10|
  [PB-Lottery]   its key/value: |1+pb| => |10|
  [PB-Lottery] dp string: |pb   7|
  [PB-Lottery]   its key/value: |pb| => |7|
  [PB-Lottery] %pb hash:
  [PB-Lottery]   key/value: |5+pb| => |jackpot|
  [PB-Lottery]   key/value: |1+pb| => |4|
  [PB-Lottery]   key/value: |4| => |100|
  [PB-Lottery]   key/value: |3| => |7|
  [PB-Lottery]   key/value: |5| => |1_000_000|
  [PB-Lottery]   key/value: |pb| => |4|
  [PB-Lottery]   key/value: |3+pb| => |100|
  [PB-Lottery]   key/value: |2+pb| => |7|
  [PB-Lottery]   key/value: |4+pb| => |50_000|
  [PB-Lottery] %dp hash:
  [PB-Lottery]   key/value: |4+pb| => |50_000|
  [PB-Lottery]   key/value: |2+pb| => |20|
  [PB-Lottery]   key/value: |4| => |500|
  [PB-Lottery]   key/value: |3+pb| => |500|
  [PB-Lottery]   key/value: |1+pb| => |10|
  [PB-Lottery]   key/value: |5+pb| => |10_000_000|
  [PB-Lottery]   key/value: |3| => |20|
  [PB-Lottery]   key/value: |5| => |500_000|
  [PB-Lottery]   key/value: |pb| => |7|
  [PB-Lottery] %pp hash:
  [PB-Lottery]   key/value: |4| => |200|
  [PB-Lottery]   key/value: |pb| => |8|
  [PB-Lottery]   key/value: |5| => |2_000_000|
  [PB-Lottery]   key/value: |3+pb| => |200|
  [PB-Lottery]   key/value: |4+pb| => |100_000|
  [PB-Lottery]   key/value: |5+pb| => |n/a|
  [PB-Lottery]   key/value: |3| => |14|
  [PB-Lottery]   key/value: |1+pb| => |8|
  [PB-Lottery]   key/value: |2+pb| => |14|
  [PB-Lottery] 1..1
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/8-hash-tests.t
  [PB-Lottery] ok 1 - The object is-a 'PB-Lottery'
  [PB-Lottery] ok 2 - good input: 32 01 64 02 42 01
  [PB-Lottery] ok 3 - 
  [PB-Lottery] ok 4 - good input: 32 01 64 02 42 01 2025-09-06
  [PB-Lottery] ok 5 - 
  [PB-Lottery] ok 6 - good input: 32 01 64 02 42 01 2025-09-06 dp
  [PB-Lottery] ok 7 - 
  [PB-Lottery] ok 8 - good input: 32 01 64 02 42 01 2025-09-06 2x
  [PB-Lottery] ok 9 - 
  [PB-Lottery] ok 10 - good input: 32 01 64 02 42 01 2025-09-06 pp
  [PB-Lottery] ok 11 - 
  [PB-Lottery] ok 12 - good input: 32 01 64 02 42 01 2025-09-06 qp
  [PB-Lottery] ok 13 - 
  [PB-Lottery] ok 14 - good input: 32 01 64 02 42 01 2025-09-06 pp dp qp
  [PB-Lottery] ok 15 - 
  [PB-Lottery] ok 16 - bad input: 32 01 64 02 42 27
  [PB-Lottery] ok 17 - 
  [PB-Lottery] ok 18 - bad input: 32 01 70 02 42 01 2025-09-06
  [PB-Lottery] ok 19 - 
  [PB-Lottery] 1..19
  [PB-Lottery] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3931b79a64ca9a4ba72b2234eff51e1b0b0a9f3a.tar.gz/PB-Lottery-0.0.1 t/9-set-tests.t
  [PB-Lottery] ok 1 - isa-ok Set
  [PB-Lottery] ok 2 - isa-ok Set
  [PB-Lottery] ok 3 - isa-ok Set
  [PB-Lottery] ok 4 - isa-ok Set
  [PB-Lottery] ok 5 - isa-ok Set
  [PB-Lottery] 1..5
  ===> Testing [OK] for PB-Lottery:ver<0.0.1>:auth<zef:tbrowder>
  ===> Installing: PB-Lottery:ver<0.0.1>:auth<zef:tbrowder>
  ===> Install [OK] for PB-Lottery:ver<0.0.1>:auth<zef:tbrowder>

  1 bin/ script [pb-lottery] installed to:
  /tmp/DUJoTR3RvC/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 5min 24.860s
               CPU time consumed: 1min 45.123s
                     Memory peak: 1.5G (swap: 283.9M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p799191-i824344.service; invocation ID: 125eae223f4043579f3179b13dd3d86b
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PB-Lottery
            Finished with result: oom-kill
  Main processes terminated with: code=killed, status=9/KILL
                 Service runtime: 2min 21.977s
               CPU time consumed: 1min 8.181s
                     Memory peak: 872.7M (swap: 25.3M)

  ```
  </details>
* [ ] [PDF::Document](https://raku.land/zef:tbrowder/PDF::Document) – Fail, Bisected: [0858e24](https://github.com/rakudo/rakudo/commit/0858e24191f29665a2c7baab90003188cef61d66)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p816674-i793609.service; invocation ID: 93739b3801ac4d898b0df37e17b6e665
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PDF::Document
  ===> Found: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [PDF::Document] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797124034.816675.257.7934113701874/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz https://360.zef.pm/P/DF/PDF_DOCUMENT/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Fetching [OK]: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797124034.816675.257.7934113701874/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  [PDF::Document] Command: tar -t -f ./d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  [PDF::Document] Command: tar -xvf ./d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz -C ../d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Extraction [OK]: PDF::Document to /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Testing: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1>
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/0-load.t
  [PDF::Document] Potential difficulties:
  [PDF::Document]     Useless use of $val in sink context
  [PDF::Document]     at /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10/lib/PDF/Document.rakumod (PDF::Document):779
  [PDF::Document]     ------>                 when /r|rad/   { <HERE>$val }
  [PDF::Document] ok 1 - PDF::Document module can be use-d ok
  [PDF::Document] ok 2 - PDF::Document::Role module can be use-d ok
  [PDF::Document] 1..2
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/1-constants.t
  [PDF::Document] ok 1 - testing deg2rad
  [PDF::Document] ok 2 - testing deg2rad
  [PDF::Document] ok 3 - testing deg2rad
  [PDF::Document] ok 4 - testing deg2rad
  [PDF::Document] ok 5 - testing deg2rad
  [PDF::Document] ok 6 - testing deg2rad
  [PDF::Document] ok 7 - testing deg2rad
  [PDF::Document] ok 8 - testing deg2rad
  [PDF::Document] ok 9 - testing rad2deg
  [PDF::Document] ok 10 - testing deg2rad
  [PDF::Document] ok 11 - testing deg2rad
  [PDF::Document] ok 12 - testing deg2rad
  [PDF::Document] ok 13 - testing deg2rad
  [PDF::Document] ok 14 - testing deg2rad
  [PDF::Document] ok 15 - testing deg2rad
  [PDF::Document] ok 16 - testing deg2rad
  [PDF::Document] ok 17 - testing i2p
  [PDF::Document] ok 18 - testing f2p
  [PDF::Document] ok 19 - testing f2p
  [PDF::Document] ok 20 - testing c2p
  [PDF::Document] ok 21 - testing d2p
  [PDF::Document] ok 22 - testing m2p
  [PDF::Document] ok 23 - testing mm2p
  [PDF::Document] 1..23
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/2-fonts.t
  [PDF::Document] ok 1 - checking pdf instantiation
  [PDF::Document] ok 2 - checking find-font, name: Times-Bold
  [PDF::Document] ok 3 - checking select-docfont, name: Times-Bold, size: 10
  [PDF::Document] ok 4 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 5 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 6 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 7 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 8 - checking find-font, name: Courier-BoldOblique
  [PDF::Document] ok 9 - checking select-docfont, name: Courier-BoldOblique, size: 10
  [PDF::Document] ok 10 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 11 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 12 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 13 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 14 - checking find-font, name: Times-Italic
  [PDF::Document] ok 15 - checking select-docfont, name: Times-Italic, size: 10
  [PDF::Document] ok 16 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 17 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 18 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 19 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 20 - checking find-font, name: Courier
  [PDF::Document] ok 21 - checking select-docfont, name: Courier, size: 10
  [PDF::Document] ok 22 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 23 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 24 - checking raw font access, name: Courier
  [PDF::Document] ok 25 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 26 - checking find-font, name: Courier-Bold
  [PDF::Document] ok 27 - checking select-docfont, name: Courier-Bold, size: 10
  [PDF::Document] ok 28 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 29 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 30 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 31 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 32 - checking find-font, name: Symbol
  [PDF::Document] ok 33 - checking select-docfont, name: Symbol, size: 10
  [PDF::Document] ok 34 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 35 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 36 - checking raw font access, name: Symbol
  [PDF::Document] ok 37 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 38 - checking find-font, name: Times-Roman
  [PDF::Document] ok 39 - checking select-docfont, name: Times-Roman, size: 10
  [PDF::Document] ok 40 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 41 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 42 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 43 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 44 - checking find-font, name: Courier-Oblique
  [PDF::Document] ok 45 - checking select-docfont, name: Courier-Oblique, size: 10
  [PDF::Document] ok 46 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 47 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 48 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 49 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 50 - checking find-font, name: Helvetica-BoldOblique
  [PDF::Document] ok 51 - checking select-docfont, name: Helvetica-BoldOblique, size: 10
  [PDF::Document] ok 52 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 53 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 54 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 55 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 56 - checking find-font, name: Helvetica-Oblique
  [PDF::Document] ok 57 - checking select-docfont, name: Helvetica-Oblique, size: 10
  [PDF::Document] ok 58 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 59 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 60 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 61 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 62 - checking find-font, name: Helvetica-Bold
  [PDF::Document] ok 63 - checking select-docfont, name: Helvetica-Bold, size: 10
  [PDF::Document] ok 64 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 65 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 66 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 67 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 68 - checking find-font, name: Times-BoldItalic
  [PDF::Document] ok 69 - checking select-docfont, name: Times-BoldItalic, size: 10
  [PDF::Document] ok 70 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 71 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 72 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 73 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 74 - checking find-font, name: Helvetica
  [PDF::Document] ok 75 - checking select-docfont, name: Helvetica, size: 10
  [PDF::Document] ok 76 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 77 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 78 - checking raw font access, name: Helvetica
  [PDF::Document] ok 79 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 80 - checking find-font, name: Zapfdingbats
  [PDF::Document] ok 81 - checking select-docfont, name: Zapfdingbats, size: 10
  [PDF::Document] ok 82 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 83 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 84 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 85 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 86 - checking find-font by alias, alias: CB
  [PDF::Document] ok 87 - checking select-font by alias, : CB, size: 10
  [PDF::Document] ok 88 - checking find-font by alias, alias: HIB
  [PDF::Document] ok 89 - checking select-font by alias, : HIB, size: 10
  [PDF::Document] ok 90 - checking find-font by alias, alias: T
  [PDF::Document] ok 91 - checking select-font by alias, : T, size: 10
  [PDF::Document] ok 92 - checking find-font by alias, alias: HBO
  [PDF::Document] ok 93 - checking select-font by alias, : HBO, size: 10
  [PDF::Document] ok 94 - checking find-font by alias, alias: Z
  [PDF::Document] ok 95 - checking select-font by alias, : Z, size: 10
  [PDF::Document] ok 96 - checking find-font by alias, alias: HO
  [PDF::Document] ok 97 - checking select-font by alias, : HO, size: 10
  [PDF::Document] ok 98 - checking find-font by alias, alias: COB
  [PDF::Document] ok 99 - checking select-font by alias, : COB, size: 10
  [PDF::Document] ok 100 - checking find-font by alias, alias: CO
  [PDF::Document] ok 101 - checking select-font by alias, : CO, size: 10
  [PDF::Document] ok 102 - checking find-font by alias, alias: CI
  [PDF::Document] ok 103 - checking select-font by alias, : CI, size: 10
  [PDF::Document] ok 104 - checking find-font by alias, alias: HOB
  [PDF::Document] ok 105 - checking select-font by alias, : HOB, size: 10
  [PDF::Document] ok 106 - checking find-font by alias, alias: TIB
  [PDF::Document] ok 107 - checking select-font by alias, : TIB, size: 10
  [PDF::Document] ok 108 - checking find-font by alias, alias: HI
  [PDF::Document] ok 109 - checking select-font by alias, : HI, size: 10
  [PDF::Document] ok 110 - checking find-font by alias, alias: TO
  [PDF::Document] ok 111 - checking select-font by alias, : TO, size: 10
  [PDF::Document] ok 112 - checking find-font by alias, alias: TI
  [PDF::Document] ok 113 - checking select-font by alias, : TI, size: 10
  [PDF::Document] ok 114 - checking find-font by alias, alias: C
  [PDF::Document] ok 115 - checking select-font by alias, : C, size: 10
  [PDF::Document] ok 116 - checking find-font by alias, alias: CBI
  [PDF::Document] ok 117 - checking select-font by alias, : CBI, size: 10
  [PDF::Document] ok 118 - checking find-font by alias, alias: TBO
  [PDF::Document] ok 119 - checking select-font by alias, : TBO, size: 10
  [PDF::Document] ok 120 - checking find-font by alias, alias: HB
  [PDF::Document] ok 121 - checking select-font by alias, : HB, size: 10
  [PDF::Document] ok 122 - checking find-font by alias, alias: TBI
  [PDF::Document] ok 123 - checking select-font by alias, : TBI, size: 10
  [PDF::Document] ok 124 - checking find-font by alias, alias: TB
  [PDF::Document] ok 125 - checking select-font by alias, : TB, size: 10
  [PDF::Document] ok 126 - checking find-font by alias, alias: CBO
  [PDF::Document] ok 127 - checking select-font by alias, : CBO, size: 10
  [PDF::Document] ok 128 - checking find-font by alias, alias: S
  [PDF::Document] ok 129 - checking select-font by alias, : S, size: 10
  [PDF::Document] ok 130 - checking find-font by alias, alias: H
  [PDF::Document] ok 131 - checking select-font by alias, : H, size: 10
  [PDF::Document] ok 132 - checking find-font by alias, alias: CIB
  [PDF::Document] ok 133 - checking select-font by alias, : CIB, size: 10
  [PDF::Document] ok 134 - checking find-font by alias, alias: TOB
  [PDF::Document] ok 135 - checking select-font by alias, : TOB, size: 10
  [PDF::Document] ok 136 - checking find-font by alias, alias: HBI
  [PDF::Document] ok 137 - checking select-font by alias, : HBI, size: 10
  [PDF::Document] 1..137
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/3-text.t
  [PDF::Document] ok 1 - checking pdf instantiation
  [PDF::Document] ok 2 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 3 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 4 - checking find-docfont , name: Helvetica-Bold
  [PDF::Document] ok 5 - checking select-docfont, name: Helvetica-Bold, size: 10
  [PDF::Document] ok 6 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 7 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 8 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 9 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 10 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 11 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 12 - checking find-docfont , name: Times-BoldItalic
  [PDF::Document] ok 13 - checking select-docfont, name: Times-BoldItalic, size: 10
  [PDF::Document] ok 14 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 15 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 16 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 17 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 18 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 19 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 20 - checking find-docfont , name: Helvetica-BoldOblique
  [PDF::Document] ok 21 - checking select-docfont, name: Helvetica-BoldOblique, size: 10
  [PDF::Document] ok 22 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 23 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 24 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 25 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 26 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 27 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 28 - checking find-docfont , name: Courier-BoldOblique
  [PDF::Document] ok 29 - checking select-docfont, name: Courier-BoldOblique, size: 10
  [PDF::Document] ok 30 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 31 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 32 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 33 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 34 - checking raw font access, name: Courier
  [PDF::Document] ok 35 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 36 - checking find-docfont , name: Courier
  [PDF::Document] ok 37 - checking select-docfont, name: Courier, size: 10
  [PDF::Document] ok 38 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 39 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 40 - checking raw font access, name: Courier
  [PDF::Document] ok 41 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 42 - checking raw font access, name: Symbol
  [PDF::Document] ok 43 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 44 - checking find-docfont , name: Symbol
  [PDF::Document] ok 45 - checking select-docfont, name: Symbol, size: 10
  [PDF::Document] ok 46 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 47 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 48 - checking raw font access, name: Symbol
  [PDF::Document] ok 49 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 50 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 51 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 52 - checking find-docfont , name: Helvetica-Oblique
  [PDF::Document] ok 53 - checking select-docfont, name: Helvetica-Oblique, size: 10
  [PDF::Document] ok 54 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 55 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 56 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 57 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 58 - checking raw font access, name: Helvetica
  [PDF::Document] ok 59 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 60 - checking find-docfont , name: Helvetica
  [PDF::Document] ok 61 - checking select-docfont, name: Helvetica, size: 10
  [PDF::Document] ok 62 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 63 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 64 - checking raw font access, name: Helvetica
  [PDF::Document] ok 65 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 66 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 67 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 68 - checking find-docfont , name: Courier-Oblique
  [PDF::Document] ok 69 - checking select-docfont, name: Courier-Oblique, size: 10
  [PDF::Document] ok 70 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 71 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 72 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 73 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 74 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 75 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 76 - checking find-docfont , name: Times-Italic
  [PDF::Document] ok 77 - checking select-docfont, name: Times-Italic, size: 10
  [PDF::Document] ok 78 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 79 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 80 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 81 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 82 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 83 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 84 - checking find-docfont , name: Courier-Bold
  [PDF::Document] ok 85 - checking select-docfont, name: Courier-Bold, size: 10
  [PDF::Document] ok 86 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 87 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 88 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 89 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 90 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 91 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 92 - checking find-docfont , name: Times-Bold
  [PDF::Document] ok 93 - checking select-docfont, name: Times-Bold, size: 10
  [PDF::Document] ok 94 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 95 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 96 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 97 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 98 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 99 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 100 - checking find-docfont , name: Times-Roman
  [PDF::Document] ok 101 - checking select-docfont, name: Times-Roman, size: 10
  [PDF::Document] ok 102 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 103 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 104 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 105 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 106 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 107 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 108 - checking find-docfont , name: Zapfdingbats
  [PDF::Document] ok 109 - checking select-docfont, name: Zapfdingbats, size: 10
  [PDF::Document] ok 110 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 111 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 112 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 113 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 114 - checking pdf page generation
  [PDF::Document] ok 115 - checking text write with selected raw font
  [PDF::Document] ok 116 - checking text write with selected composite font: Zapfdingbats
  [PDF::Document] ok 117 - saving pdf doc 'text.pdf'
  [PDF::Document] ok 118 - getting a font factory
  [PDF::Document] ok 119 - getting a font from the -font factory
  [PDF::Document] ok 120 - getting a font from the -font factory
  [PDF::Document] ok 121 - getting a font from the -font factory
  [PDF::Document] 1..121
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/4-point-docbox.t
  [PDF::Document] ok 1 - checking instantiation
  [PDF::Document] ok 2 - 
  [PDF::Document] ok 3 - 
  [PDF::Document] ok 4 - 
  [PDF::Document] ok 5 - 
  [PDF::Document] ok 6 - 
  [PDF::Document] ok 7 - 
  [PDF::Document] ok 8 - checking instantiation
  [PDF::Document] ok 9 - 
  [PDF::Document] ok 10 - checking instantiation
  [PDF::Document] ok 11 - checking instantiation
  [PDF::Document] ok 12 - 
  [PDF::Document] ok 13 - 
  [PDF::Document] ok 14 - 
  [PDF::Document] ok 15 - 
  [PDF::Document] ok 16 - checking instantiation
  [PDF::Document] ok 17 - checking fracx out of bounds
  [PDF::Document] ok 18 - checking fracx out of bounds
  [PDF::Document] ok 19 - checking fracy out of bounds
  [PDF::Document] ok 20 - checking fracy out of bounds
  [PDF::Document] ok 21 - checking instantiation
  [PDF::Document] ok 22 - checking failed instantiation
  [PDF::Document] ok 23 - checking failed instantiation
  [PDF::Document] ok 24 - checking failed instantiation
  [PDF::Document] ok 25 - checking failed instantiation
  [PDF::Document] ok 26 - checking failed instantiation
  [PDF::Document] ok 27 - checking failed instantiation
  [PDF::Document] ok 28 - 
  [PDF::Document] ok 29 - 
  [PDF::Document] ok 30 - 
  [PDF::Document] ok 31 - 
  [PDF::Document] ok 32 - 
  [PDF::Document] ok 33 - 
  [PDF::Document] ok 34 - 
  [PDF::Document] ok 35 - 
  [PDF::Document] ok 36 - 
  [PDF::Document] ok 37 - 
  [PDF::Document] ok 38 - 
  [PDF::Document] ok 39 - 
  [PDF::Document] ok 40 - 
  [PDF::Document] ok 41 - 
  [PDF::Document] ok 42 - 
  [PDF::Document] ok 43 - 
  [PDF::Document] ok 44 - 
  [PDF::Document] ok 45 - 
  [PDF::Document] ok 46 - 
  [PDF::Document] ok 47 - 
  [PDF::Document] 1..47
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/88-pdf-methods.t
  [PDF::Document] ok 1 - testing method 'TextLeading'
  [PDF::Document] ok 2 - testing method 'TextLeading', alias 'Tl'
  [PDF::Document] ok 3 - testing method 'SetStrokeGray'
  [PDF::Document] ok 4 - testing method 'SetStrokeGray', alias 'G'
  [PDF::Document] ok 5 - testing method 'SetFillGray'
  [PDF::Document] ok 6 - testing method 'SetFillGray', alias 'g'
  [PDF::Document] ok 7 - testing method 'SetStrokeRGB'
  [PDF::Document] ok 8 - testing method 'SetStrokeRGB', alias 'RG'
  [PDF::Document] ok 9 - testing method 'SetFillRGB'
  [PDF::Document] ok 10 - testing method 'SetFillRGB', alias 'rg'
  [PDF::Document] ok 11 - testing method 'SetLineWidth'
  [PDF::Document] ok 12 - testing method 'SetLineWidth', alias 'w'
  [PDF::Document] ok 13 - testing method 'SetLineCap'
  [PDF::Document] ok 14 - testing method 'SetLineCap', alias 'J'
  [PDF::Document] ok 15 - testing method 'SetLineJoin'
  [PDF::Document] ok 16 - testing method 'SetLineJoin', alias 'j'
  [PDF::Document] ok 17 - testing method 'SetMiterLimit'
  [PDF::Document] ok 18 - testing method 'SetMiterLimit', alias 'M'
  [PDF::Document] ok 19 - testing method 'SetDashPattern'
  [PDF::Document] ok 20 - testing method 'SetDashPattern', alias 'd'
  [PDF::Document] ok 21 - testing method 'TextMove'
  [PDF::Document] ok 22 - testing method 'TextMove', alias 'Td'
  [PDF::Document] ok 23 - testing method 'TextMoveSet'
  [PDF::Document] ok 24 - testing method 'TextMoveSet', alias 'TD'
  [PDF::Document] ok 25 - testing method 'TextNextLine'
  [PDF::Document] ok 26 - testing method 'ShowText'
  [PDF::Document] ok 27 - testing method 'ShowText', alias 'Tj'
  [PDF::Document] ok 28 - testing method 'MoveShowText'
  [PDF::Document] ok 29 - testing method 'MoveSetShowText'
  [PDF::Document] ok 30 - testing method 'MoveTo'
  [PDF::Document] ok 31 - testing method 'MoveTo', alias 'm'
  [PDF::Document] ok 32 - testing method 'LineTo'
  [PDF::Document] ok 33 - testing method 'LineTo', alias 'l'
  [PDF::Document] ok 34 - testing method 'CurveTo'
  [PDF::Document] ok 35 - testing method 'CurveTo', alias 'c'
  [PDF::Document] ok 36 - testing method 'ClosePath'
  [PDF::Document] ok 37 - testing method 'ClosePath', alias 'h'
  [PDF::Document] ok 38 - testing method 'Rectangle'
  [PDF::Document] ok 39 - testing method 'Rectangle', alias 're'
  [PDF::Document] 1..39
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/99-check-example-progs.t
  [PDF::Document] ok 1 - testing example doc 'PDF-6-Lite-ups-2-modes.raku' with no args
  [PDF::Document] ok 2 - testing example doc 'PDF-9-Lite-more-mixed-media.raku' with no args
  [PDF::Document] ok 3 - testing example doc 'PDF-8-Lite-mixed-media-ttf-fonts.raku' with no args
  [PDF::Document] ok 4 - testing example doc 'PDF-4-Lite-picture-import.raku' with no args
  [PDF::Document] ok 5 - testing example doc 'PDF-3-Lite-http-link.raku' with no args
  [PDF::Document] ok 6 - testing example doc 'PDF-7-Lite-ups-docs.raku' with no args
  [PDF::Document] ok 7 - testing example doc 'pdf-doc-demo-paper.raku' with no args
  [PDF::Document] ok 8 - testing example doc 'PDF-2-Lite-media-scale-up-simple.raku' with no args
  [PDF::Document] ok 9 - testing example doc 'PDF-5-Lite-media-mixed.raku' with no args
  [PDF::Document] ok 10 - testing example doc 'make-check.raku' with no args
  [PDF::Document] ok 11 - testing example doc 'PDF-5-Lite-media-simple.raku' with no args
  [PDF::Document] ok 12 - testing example doc 'PDF-1-Lite-calendar-mode-ups.raku' with no args
  [PDF::Document] ok 13 - testing example doc 'check-fonts.raku' with no args
  [PDF::Document] ok 14 - testing example doc 'simple.raku' with no args
  [PDF::Document] ok 15 - testing example doc 'seq.raku' with no args
  [PDF::Document] ok 16 - testing example doc 'rotate-for-landscape.raku' with no args
  [PDF::Document] ok 17 - testing example doc 'doc-media.raku' with no args
  [PDF::Document] ok 18 - testing example doc 'reflect.raku' with no args
  [PDF::Document] ok 19 - testing example doc 'example2.raku' with no args
  [PDF::Document] ok 20 - testing example doc 'capture.raku' with no args
  [PDF::Document] ok 21 - testing example doc 'show-fonts.raku' with no args
  [PDF::Document] ok 22 - testing example doc 'no-rotate.raku' with no args
  [PDF::Document] ok 23 - testing example doc 'simple-2-page.raku' with no args
  [PDF::Document] ok 24 - testing example doc 'check-refl-rot.raku' with no args
  [PDF::Document] ok 25 - testing example doc 'make-grid.raku' with no args
  [PDF::Document] ok 26 - testing example doc 'make-example-moon-phases.raku' with no args
  [PDF::Document] ok 27 - testing example doc 'make-single-moon.raku' with no args
  [PDF::Document] ok 28 - testing example doc 'make-example-rooms.raku' with no args
  [PDF::Document] ok 29 - testing example doc 'check-afm.raku' with no args
  [PDF::Document] ok 30 - testing example doc 'example-doc.raku' with no args
  [PDF::Document] ok 31 - testing example doc 'sample-text-pdf-lite.raku' with no args
  [PDF::Document] ok 32 - testing example doc 'make-example-doc.raku' with no args
  [PDF::Document] ok 33 - testing example doc 'media-box-tests.raku' with no args
  [PDF::Document] ok 34 - testing example doc 'check-moon-phase-frac.raku' with no args
  [PDF::Document] ok 35 - testing example doc 'make-ps-ruler.raku' with no args
  [PDF::Document] ok 36 - testing example doc 'check-factory.raku' with no args
  [PDF::Document] ok 37 - testing example doc 'gen-code.raku' with no args
  [PDF::Document] ok 38 - testing the example doc with no args
  [PDF::Document] ok 39 - testing the example doc with args
  [PDF::Document] ok 40 - testing the example doc with args
  [PDF::Document] 1..40
  ===> Testing [OK] for PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1>
  ===> Installing: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1>
  Potential difficulties:
      Useless use of $val in sink context
      at /tmp/VRtCVsKOZa/sources/65720A2E7106D280D288E1027BA944361558D6D2 (PDF::Document):779
      ------>                 when /r|rad/   { <HERE>$val }
  ===> Install [OK] for PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 11min 46.301s
               CPU time consumed: 12min 59.923s
                     Memory peak: 2.8G (swap: 732.8M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p808065-i820969.service; invocation ID: 2a9ae309eb1e45399d33861dff9f54db
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PDF::Document
  ===> Found: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [PDF::Document] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123605.808066.6747.671204837154/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz https://360.zef.pm/P/DF/PDF_DOCUMENT/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Fetching [OK]: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123605.808066.6747.671204837154/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  [PDF::Document] Command: tar -t -f ./d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  [PDF::Document] Command: tar -xvf ./d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz -C ../d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Extraction [OK]: PDF::Document to /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz
  ===> Testing: PDF::Document:ver<0.0.10>:auth<zef:tbrowder>:api<1>
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/0-load.t
  [PDF::Document] Potential difficulties:
  [PDF::Document]     Useless use of $val in sink context
  [PDF::Document]     at /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10/lib/PDF/Document.rakumod (PDF::Document):779
  [PDF::Document]     ------>                 when /r|rad/   { <HERE>$val }
  [PDF::Document] ok 1 - PDF::Document module can be use-d ok
  [PDF::Document] ok 2 - PDF::Document::Role module can be use-d ok
  [PDF::Document] 1..2
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/1-constants.t
  [PDF::Document] ok 1 - testing deg2rad
  [PDF::Document] ok 2 - testing deg2rad
  [PDF::Document] ok 3 - testing deg2rad
  [PDF::Document] ok 4 - testing deg2rad
  [PDF::Document] ok 5 - testing deg2rad
  [PDF::Document] ok 6 - testing deg2rad
  [PDF::Document] ok 7 - testing deg2rad
  [PDF::Document] ok 8 - testing deg2rad
  [PDF::Document] ok 9 - testing rad2deg
  [PDF::Document] ok 10 - testing deg2rad
  [PDF::Document] ok 11 - testing deg2rad
  [PDF::Document] ok 12 - testing deg2rad
  [PDF::Document] ok 13 - testing deg2rad
  [PDF::Document] ok 14 - testing deg2rad
  [PDF::Document] ok 15 - testing deg2rad
  [PDF::Document] ok 16 - testing deg2rad
  [PDF::Document] ok 17 - testing i2p
  [PDF::Document] ok 18 - testing f2p
  [PDF::Document] ok 19 - testing f2p
  [PDF::Document] ok 20 - testing c2p
  [PDF::Document] ok 21 - testing d2p
  [PDF::Document] ok 22 - testing m2p
  [PDF::Document] ok 23 - testing mm2p
  [PDF::Document] 1..23
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/2-fonts.t
  [PDF::Document] ok 1 - checking pdf instantiation
  [PDF::Document] ok 2 - checking find-font, name: Helvetica-Oblique
  [PDF::Document] ok 3 - checking select-docfont, name: Helvetica-Oblique, size: 10
  [PDF::Document] ok 4 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 5 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 6 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 7 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 8 - checking find-font, name: Times-BoldItalic
  [PDF::Document] ok 9 - checking select-docfont, name: Times-BoldItalic, size: 10
  [PDF::Document] ok 10 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 11 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 12 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 13 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 14 - checking find-font, name: Courier-BoldOblique
  [PDF::Document] ok 15 - checking select-docfont, name: Courier-BoldOblique, size: 10
  [PDF::Document] ok 16 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 17 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 18 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 19 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 20 - checking find-font, name: Helvetica-BoldOblique
  [PDF::Document] ok 21 - checking select-docfont, name: Helvetica-BoldOblique, size: 10
  [PDF::Document] ok 22 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 23 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 24 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 25 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 26 - checking find-font, name: Symbol
  [PDF::Document] ok 27 - checking select-docfont, name: Symbol, size: 10
  [PDF::Document] ok 28 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 29 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 30 - checking raw font access, name: Symbol
  [PDF::Document] ok 31 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 32 - checking find-font, name: Zapfdingbats
  [PDF::Document] ok 33 - checking select-docfont, name: Zapfdingbats, size: 10
  [PDF::Document] ok 34 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 35 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 36 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 37 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 38 - checking find-font, name: Courier-Oblique
  [PDF::Document] ok 39 - checking select-docfont, name: Courier-Oblique, size: 10
  [PDF::Document] ok 40 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 41 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 42 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 43 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 44 - checking find-font, name: Helvetica
  [PDF::Document] ok 45 - checking select-docfont, name: Helvetica, size: 10
  [PDF::Document] ok 46 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 47 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 48 - checking raw font access, name: Helvetica
  [PDF::Document] ok 49 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 50 - checking find-font, name: Times-Roman
  [PDF::Document] ok 51 - checking select-docfont, name: Times-Roman, size: 10
  [PDF::Document] ok 52 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 53 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 54 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 55 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 56 - checking find-font, name: Courier-Bold
  [PDF::Document] ok 57 - checking select-docfont, name: Courier-Bold, size: 10
  [PDF::Document] ok 58 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 59 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 60 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 61 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 62 - checking find-font, name: Courier
  [PDF::Document] ok 63 - checking select-docfont, name: Courier, size: 10
  [PDF::Document] ok 64 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 65 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 66 - checking raw font access, name: Courier
  [PDF::Document] ok 67 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 68 - checking find-font, name: Helvetica-Bold
  [PDF::Document] ok 69 - checking select-docfont, name: Helvetica-Bold, size: 10
  [PDF::Document] ok 70 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 71 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 72 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 73 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 74 - checking find-font, name: Times-Bold
  [PDF::Document] ok 75 - checking select-docfont, name: Times-Bold, size: 10
  [PDF::Document] ok 76 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 77 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 78 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 79 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 80 - checking find-font, name: Times-Italic
  [PDF::Document] ok 81 - checking select-docfont, name: Times-Italic, size: 10
  [PDF::Document] ok 82 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 83 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 84 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 85 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 86 - checking find-font by alias, alias: Z
  [PDF::Document] ok 87 - checking select-font by alias, : Z, size: 10
  [PDF::Document] ok 88 - checking find-font by alias, alias: COB
  [PDF::Document] ok 89 - checking select-font by alias, : COB, size: 10
  [PDF::Document] ok 90 - checking find-font by alias, alias: TBI
  [PDF::Document] ok 91 - checking select-font by alias, : TBI, size: 10
  [PDF::Document] ok 92 - checking find-font by alias, alias: TBO
  [PDF::Document] ok 93 - checking select-font by alias, : TBO, size: 10
  [PDF::Document] ok 94 - checking find-font by alias, alias: HBI
  [PDF::Document] ok 95 - checking select-font by alias, : HBI, size: 10
  [PDF::Document] ok 96 - checking find-font by alias, alias: S
  [PDF::Document] ok 97 - checking select-font by alias, : S, size: 10
  [PDF::Document] ok 98 - checking find-font by alias, alias: HOB
  [PDF::Document] ok 99 - checking select-font by alias, : HOB, size: 10
  [PDF::Document] ok 100 - checking find-font by alias, alias: CIB
  [PDF::Document] ok 101 - checking select-font by alias, : CIB, size: 10
  [PDF::Document] ok 102 - checking find-font by alias, alias: HIB
  [PDF::Document] ok 103 - checking select-font by alias, : HIB, size: 10
  [PDF::Document] ok 104 - checking find-font by alias, alias: HI
  [PDF::Document] ok 105 - checking select-font by alias, : HI, size: 10
  [PDF::Document] ok 106 - checking find-font by alias, alias: TI
  [PDF::Document] ok 107 - checking select-font by alias, : TI, size: 10
  [PDF::Document] ok 108 - checking find-font by alias, alias: T
  [PDF::Document] ok 109 - checking select-font by alias, : T, size: 10
  [PDF::Document] ok 110 - checking find-font by alias, alias: HO
  [PDF::Document] ok 111 - checking select-font by alias, : HO, size: 10
  [PDF::Document] ok 112 - checking find-font by alias, alias: CBI
  [PDF::Document] ok 113 - checking select-font by alias, : CBI, size: 10
  [PDF::Document] ok 114 - checking find-font by alias, alias: CB
  [PDF::Document] ok 115 - checking select-font by alias, : CB, size: 10
  [PDF::Document] ok 116 - checking find-font by alias, alias: HBO
  [PDF::Document] ok 117 - checking select-font by alias, : HBO, size: 10
  [PDF::Document] ok 118 - checking find-font by alias, alias: TIB
  [PDF::Document] ok 119 - checking select-font by alias, : TIB, size: 10
  [PDF::Document] ok 120 - checking find-font by alias, alias: TB
  [PDF::Document] ok 121 - checking select-font by alias, : TB, size: 10
  [PDF::Document] ok 122 - checking find-font by alias, alias: CBO
  [PDF::Document] ok 123 - checking select-font by alias, : CBO, size: 10
  [PDF::Document] ok 124 - checking find-font by alias, alias: TOB
  [PDF::Document] ok 125 - checking select-font by alias, : TOB, size: 10
  [PDF::Document] ok 126 - checking find-font by alias, alias: TO
  [PDF::Document] ok 127 - checking select-font by alias, : TO, size: 10
  [PDF::Document] ok 128 - checking find-font by alias, alias: H
  [PDF::Document] ok 129 - checking select-font by alias, : H, size: 10
  [PDF::Document] ok 130 - checking find-font by alias, alias: CO
  [PDF::Document] ok 131 - checking select-font by alias, : CO, size: 10
  [PDF::Document] ok 132 - checking find-font by alias, alias: C
  [PDF::Document] ok 133 - checking select-font by alias, : C, size: 10
  [PDF::Document] ok 134 - checking find-font by alias, alias: HB
  [PDF::Document] ok 135 - checking select-font by alias, : HB, size: 10
  [PDF::Document] ok 136 - checking find-font by alias, alias: CI
  [PDF::Document] ok 137 - checking select-font by alias, : CI, size: 10
  [PDF::Document] 1..137
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/3-text.t
  [PDF::Document] ok 1 - checking pdf instantiation
  [PDF::Document] ok 2 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 3 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 4 - checking find-docfont , name: Times-Roman
  [PDF::Document] ok 5 - checking select-docfont, name: Times-Roman, size: 10
  [PDF::Document] ok 6 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 7 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 8 - checking raw font access, name: Times-Roman
  [PDF::Document] ok 9 - checking raw Font afm access, name: Times-Roman
  [PDF::Document] ok 10 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 11 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 12 - checking find-docfont , name: Times-BoldItalic
  [PDF::Document] ok 13 - checking select-docfont, name: Times-BoldItalic, size: 10
  [PDF::Document] ok 14 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 15 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 16 - checking raw font access, name: Times-BoldItalic
  [PDF::Document] ok 17 - checking raw Font afm access, name: Times-BoldItalic
  [PDF::Document] ok 18 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 19 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 20 - checking find-docfont , name: Times-Bold
  [PDF::Document] ok 21 - checking select-docfont, name: Times-Bold, size: 10
  [PDF::Document] ok 22 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 23 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 24 - checking raw font access, name: Times-Bold
  [PDF::Document] ok 25 - checking raw Font afm access, name: Times-Bold
  [PDF::Document] ok 26 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 27 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 28 - checking find-docfont , name: Courier-BoldOblique
  [PDF::Document] ok 29 - checking select-docfont, name: Courier-BoldOblique, size: 10
  [PDF::Document] ok 30 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 31 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 32 - checking raw font access, name: Courier-BoldOblique
  [PDF::Document] ok 33 - checking raw Font afm access, name: Courier-BoldOblique
  [PDF::Document] ok 34 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 35 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 36 - checking find-docfont , name: Zapfdingbats
  [PDF::Document] ok 37 - checking select-docfont, name: Zapfdingbats, size: 10
  [PDF::Document] ok 38 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 39 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 40 - checking raw font access, name: Zapfdingbats
  [PDF::Document] ok 41 - checking raw Font afm access, name: Zapfdingbats
  [PDF::Document] ok 42 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 43 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 44 - checking find-docfont , name: Courier-Oblique
  [PDF::Document] ok 45 - checking select-docfont, name: Courier-Oblique, size: 10
  [PDF::Document] ok 46 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 47 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 48 - checking raw font access, name: Courier-Oblique
  [PDF::Document] ok 49 - checking raw Font afm access, name: Courier-Oblique
  [PDF::Document] ok 50 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 51 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 52 - checking find-docfont , name: Helvetica-Oblique
  [PDF::Document] ok 53 - checking select-docfont, name: Helvetica-Oblique, size: 10
  [PDF::Document] ok 54 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 55 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 56 - checking raw font access, name: Helvetica-Oblique
  [PDF::Document] ok 57 - checking raw Font afm access, name: Helvetica-Oblique
  [PDF::Document] ok 58 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 59 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 60 - checking find-docfont , name: Times-Italic
  [PDF::Document] ok 61 - checking select-docfont, name: Times-Italic, size: 10
  [PDF::Document] ok 62 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 63 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 64 - checking raw font access, name: Times-Italic
  [PDF::Document] ok 65 - checking raw Font afm access, name: Times-Italic
  [PDF::Document] ok 66 - checking raw font access, name: Courier
  [PDF::Document] ok 67 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 68 - checking find-docfont , name: Courier
  [PDF::Document] ok 69 - checking select-docfont, name: Courier, size: 10
  [PDF::Document] ok 70 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 71 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 72 - checking raw font access, name: Courier
  [PDF::Document] ok 73 - checking raw Font afm access, name: Courier
  [PDF::Document] ok 74 - checking raw font access, name: Symbol
  [PDF::Document] ok 75 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 76 - checking find-docfont , name: Symbol
  [PDF::Document] ok 77 - checking select-docfont, name: Symbol, size: 10
  [PDF::Document] ok 78 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 79 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 80 - checking raw font access, name: Symbol
  [PDF::Document] ok 81 - checking raw Font afm access, name: Symbol
  [PDF::Document] ok 82 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 83 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 84 - checking find-docfont , name: Helvetica-Bold
  [PDF::Document] ok 85 - checking select-docfont, name: Helvetica-Bold, size: 10
  [PDF::Document] ok 86 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 87 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 88 - checking raw font access, name: Helvetica-Bold
  [PDF::Document] ok 89 - checking raw Font afm access, name: Helvetica-Bold
  [PDF::Document] ok 90 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 91 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 92 - checking find-docfont , name: Helvetica-BoldOblique
  [PDF::Document] ok 93 - checking select-docfont, name: Helvetica-BoldOblique, size: 10
  [PDF::Document] ok 94 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 95 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 96 - checking raw font access, name: Helvetica-BoldOblique
  [PDF::Document] ok 97 - checking raw Font afm access, name: Helvetica-BoldOblique
  [PDF::Document] ok 98 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 99 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 100 - checking find-docfont , name: Courier-Bold
  [PDF::Document] ok 101 - checking select-docfont, name: Courier-Bold, size: 10
  [PDF::Document] ok 102 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 103 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 104 - checking raw font access, name: Courier-Bold
  [PDF::Document] ok 105 - checking raw Font afm access, name: Courier-Bold
  [PDF::Document] ok 106 - checking raw font access, name: Helvetica
  [PDF::Document] ok 107 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 108 - checking find-docfont , name: Helvetica
  [PDF::Document] ok 109 - checking select-docfont, name: Helvetica, size: 10
  [PDF::Document] ok 110 - checking font afm use for UnderlinePosition
  [PDF::Document] ok 111 - checking font afm use for UnderlineThickness
  [PDF::Document] ok 112 - checking raw font access, name: Helvetica
  [PDF::Document] ok 113 - checking raw Font afm access, name: Helvetica
  [PDF::Document] ok 114 - checking pdf page generation
  [PDF::Document] ok 115 - checking text write with selected raw font
  [PDF::Document] ok 116 - checking text write with selected composite font: Helvetica
  [PDF::Document] ok 117 - saving pdf doc 'text.pdf'
  [PDF::Document] ok 118 - getting a font factory
  [PDF::Document] ok 119 - getting a font from the -font factory
  [PDF::Document] ok 120 - getting a font from the -font factory
  [PDF::Document] ok 121 - getting a font from the -font factory
  [PDF::Document] 1..121
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/4-point-docbox.t
  [PDF::Document] ok 1 - checking instantiation
  [PDF::Document] ok 2 - 
  [PDF::Document] ok 3 - 
  [PDF::Document] ok 4 - 
  [PDF::Document] ok 5 - 
  [PDF::Document] ok 6 - 
  [PDF::Document] ok 7 - 
  [PDF::Document] ok 8 - checking instantiation
  [PDF::Document] ok 9 - 
  [PDF::Document] ok 10 - checking instantiation
  [PDF::Document] ok 11 - checking instantiation
  [PDF::Document] ok 12 - 
  [PDF::Document] ok 13 - 
  [PDF::Document] ok 14 - 
  [PDF::Document] ok 15 - 
  [PDF::Document] ok 16 - checking instantiation
  [PDF::Document] ok 17 - checking fracx out of bounds
  [PDF::Document] ok 18 - checking fracx out of bounds
  [PDF::Document] ok 19 - checking fracy out of bounds
  [PDF::Document] ok 20 - checking fracy out of bounds
  [PDF::Document] ok 21 - checking instantiation
  [PDF::Document] ok 22 - checking failed instantiation
  [PDF::Document] ok 23 - checking failed instantiation
  [PDF::Document] ok 24 - checking failed instantiation
  [PDF::Document] ok 25 - checking failed instantiation
  [PDF::Document] ok 26 - checking failed instantiation
  [PDF::Document] ok 27 - checking failed instantiation
  [PDF::Document] ok 28 - 
  [PDF::Document] ok 29 - 
  [PDF::Document] ok 30 - 
  [PDF::Document] ok 31 - 
  [PDF::Document] ok 32 - 
  [PDF::Document] ok 33 - 
  [PDF::Document] ok 34 - 
  [PDF::Document] ok 35 - 
  [PDF::Document] ok 36 - 
  [PDF::Document] ok 37 - 
  [PDF::Document] ok 38 - 
  [PDF::Document] ok 39 - 
  [PDF::Document] ok 40 - 
  [PDF::Document] ok 41 - 
  [PDF::Document] ok 42 - 
  [PDF::Document] ok 43 - 
  [PDF::Document] ok 44 - 
  [PDF::Document] ok 45 - 
  [PDF::Document] ok 46 - 
  [PDF::Document] ok 47 - 
  [PDF::Document] 1..47
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/88-pdf-methods.t
  [PDF::Document] ok 1 - testing method 'TextLeading'
  [PDF::Document] ok 2 - testing method 'TextLeading', alias 'Tl'
  [PDF::Document] ok 3 - testing method 'SetStrokeGray'
  [PDF::Document] ok 4 - testing method 'SetStrokeGray', alias 'G'
  [PDF::Document] ok 5 - testing method 'SetFillGray'
  [PDF::Document] ok 6 - testing method 'SetFillGray', alias 'g'
  [PDF::Document] ok 7 - testing method 'SetStrokeRGB'
  [PDF::Document] ok 8 - testing method 'SetStrokeRGB', alias 'RG'
  [PDF::Document] ok 9 - testing method 'SetFillRGB'
  [PDF::Document] ok 10 - testing method 'SetFillRGB', alias 'rg'
  [PDF::Document] ok 11 - testing method 'SetLineWidth'
  [PDF::Document] ok 12 - testing method 'SetLineWidth', alias 'w'
  [PDF::Document] ok 13 - testing method 'SetLineCap'
  [PDF::Document] ok 14 - testing method 'SetLineCap', alias 'J'
  [PDF::Document] ok 15 - testing method 'SetLineJoin'
  [PDF::Document] ok 16 - testing method 'SetLineJoin', alias 'j'
  [PDF::Document] ok 17 - testing method 'SetMiterLimit'
  [PDF::Document] ok 18 - testing method 'SetMiterLimit', alias 'M'
  [PDF::Document] ok 19 - testing method 'SetDashPattern'
  [PDF::Document] ok 20 - testing method 'SetDashPattern', alias 'd'
  [PDF::Document] ok 21 - testing method 'TextMove'
  [PDF::Document] ok 22 - testing method 'TextMove', alias 'Td'
  [PDF::Document] ok 23 - testing method 'TextMoveSet'
  [PDF::Document] ok 24 - testing method 'TextMoveSet', alias 'TD'
  [PDF::Document] ok 25 - testing method 'TextNextLine'
  [PDF::Document] ok 26 - testing method 'ShowText'
  [PDF::Document] ok 27 - testing method 'ShowText', alias 'Tj'
  [PDF::Document] ok 28 - testing method 'MoveShowText'
  [PDF::Document] ok 29 - testing method 'MoveSetShowText'
  [PDF::Document] ok 30 - testing method 'MoveTo'
  [PDF::Document] ok 31 - testing method 'MoveTo', alias 'm'
  [PDF::Document] ok 32 - testing method 'LineTo'
  [PDF::Document] ok 33 - testing method 'LineTo', alias 'l'
  [PDF::Document] ok 34 - testing method 'CurveTo'
  [PDF::Document] ok 35 - testing method 'CurveTo', alias 'c'
  [PDF::Document] ok 36 - testing method 'ClosePath'
  [PDF::Document] ok 37 - testing method 'ClosePath', alias 'h'
  [PDF::Document] ok 38 - testing method 'Rectangle'
  [PDF::Document] ok 39 - testing method 'Rectangle', alias 're'
  [PDF::Document] 1..39
  [PDF::Document] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d9eca68dbabd8ac57322014609d6cad855086d41.tar.gz/PDF-Document-0.0.10 t/99-check-example-progs.t
  [PDF::Document] ok 1 - testing example doc 'PDF-6-Lite-ups-2-modes.raku' with no args
  [PDF::Document] ok 2 - testing example doc 'PDF-9-Lite-more-mixed-media.raku' with no args
  [PDF::Document] ok 3 - testing example doc 'PDF-8-Lite-mixed-media-ttf-fonts.raku' with no args
  [PDF::Document] ok 4 - testing example doc 'PDF-4-Lite-picture-import.raku' with no args
  [PDF::Document] ok 5 - testing example doc 'PDF-3-Lite-http-link.raku' with no args
  [PDF::Document] ok 6 - testing example doc 'PDF-7-Lite-ups-docs.raku' with no args
  [PDF::Document] ok 7 - testing example doc 'pdf-doc-demo-paper.raku' with no args
  [PDF::Document] ok 8 - testing example doc 'PDF-2-Lite-media-scale-up-simple.raku' with no args
  [PDF::Document] ok 9 - testing example doc 'PDF-5-Lite-media-mixed.raku' with no args
            Finished with result: oom-kill
  Main processes terminated with: code=killed, status=9/KILL
                 Service runtime: 8min 1.935s
               CPU time consumed: 2min 38.844s
                     Memory peak: 1.6G (swap: 720.6M)

  ```
  </details>
* [ ] [Sparky](https://raku.land/zef:sp1983/Sparky) – Fail, Bisected: [0858e24](https://github.com/rakudo/rakudo/commit/0858e24191f29665a2c7baab90003188cef61d66)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p812284-i793411.service; invocation ID: a255ad90949342faa395e4a140169f5b
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Sparky
  ===> Found: Sparky:ver<0.2.32>:auth<zef:sp1983> [via Zef::Repository::Ecosystems<fez>]
  [Sparky] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123750.812285.4391.904875289338/68a5850081aff595f30101df58d797cdad8155c4.tar.gz https://360.zef.pm/S/PA/SPARKY/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Fetching [OK]: Sparky:ver<0.2.32>:auth<zef:sp1983> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123750.812285.4391.904875289338/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  [Sparky] Command: tar -t -f ./68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  [Sparky] Command: tar -xvf ./68a5850081aff595f30101df58d797cdad8155c4.tar.gz -C ../68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Extraction [OK]: Sparky to /home/coke/sandbox/blin/data/zef-data/tmp/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Testing: Sparky:ver<0.2.32>:auth<zef:sp1983>
  [Sparky] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/68a5850081aff595f30101df58d797cdad8155c4.tar.gz/dist t/00-run.t
  [Sparky] 1..1
  [Sparky] ok 1 - it's ok so far
  ===> Testing [OK] for Sparky:ver<0.2.32>:auth<zef:sp1983>
  ===> Installing: Sparky:ver<0.2.32>:auth<zef:sp1983>
  ===> Install [OK] for Sparky:ver<0.2.32>:auth<zef:sp1983>

  4 bin/ scripts [sparky-web.raku sparman sparky-runner sparkyd] installed to:
  /tmp/IWtlXbL0YE/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 3min 529ms
               CPU time consumed: 1min 22.043s
                     Memory peak: 1.6G (swap: 227M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p806991-i800937.service; invocation ID: 767376fa950949f8a610d1a03df410b6
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Sparky
  ===> Found: Sparky:ver<0.2.32>:auth<zef:sp1983> [via Zef::Repository::Ecosystems<fez>]
  [Sparky] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797123564.807179.1458.3775153631207/68a5850081aff595f30101df58d797cdad8155c4.tar.gz https://360.zef.pm/S/PA/SPARKY/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Fetching [OK]: Sparky:ver<0.2.32>:auth<zef:sp1983> to /home/coke/sandbox/blin/data/zef-data/tmp/1797123564.807179.1458.3775153631207/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  [Sparky] Command: tar -t -f ./68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  [Sparky] Command: tar -xvf ./68a5850081aff595f30101df58d797cdad8155c4.tar.gz -C ../68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Extraction [OK]: Sparky to /home/coke/sandbox/blin/data/zef-data/tmp/68a5850081aff595f30101df58d797cdad8155c4.tar.gz
  ===> Testing: Sparky:ver<0.2.32>:auth<zef:sp1983>
  [Sparky] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/68a5850081aff595f30101df58d797cdad8155c4.tar.gz/dist t/00-run.t
  [Sparky] 1..1
  [Sparky] ok 1 - it's ok so far
  ===> Testing [OK] for Sparky:ver<0.2.32>:auth<zef:sp1983>
  ===> Installing: Sparky:ver<0.2.32>:auth<zef:sp1983>
            Finished with result: oom-kill
  Main processes terminated with: code=killed, status=9/KILL
                 Service runtime: 3min 33.861s
               CPU time consumed: 1min 15.736s
                     Memory peak: 1G (swap: 62.3M)

  ```
  </details>
* [ ] [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p605322-i581384.service; invocation ID: 18f65016569e4babb369ecbc0ef4a29d
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797118573.605327.5320.3065753063565/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797118573.605327.5320.3065753063565/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Parsing to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master t/basic.t
  [Rakudo::Perl6::Parsing] ok 1 - contructor
  [Rakudo::Perl6::Parsing] ok 2 - walktree method
  [Rakudo::Perl6::Parsing] ok 3 - dumptokens basic test
  [Rakudo::Perl6::Parsing] ok 4 - dumpranges basic test
  [Rakudo::Perl6::Parsing] 1..4
  [Rakudo::Perl6::Parsing] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Parsing] ================================================================================
  [Rakudo::Perl6::Parsing] Method perl (from Mu) seen at:
  [Rakudo::Perl6::Parsing]   /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master/lib/Rakudo/Perl6/Parsing.rakumod (Rakudo::Perl6::Parsing), line 156
  [Rakudo::Perl6::Parsing] Please use raku instead.
  [Rakudo::Perl6::Parsing] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Parsing] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Parsing] adapted, so that this message will disappear!
  ===> Testing [OK] for Rakudo::Perl6::Parsing:ver<1.0.1>
  ===> Installing: Rakudo::Perl6::Parsing:ver<1.0.1>
  ===> Install [OK] for Rakudo::Perl6::Parsing:ver<1.0.1>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 2min 6.940s
               CPU time consumed: 2min 11.219s
                     Memory peak: 1.4G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p604231-i515263.service; invocation ID: 5548ab2d0254495d851098a709b255a2
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797118451.604232.8394.611422922871/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797118451.604232.8394.611422922871/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Parsing to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master t/basic.t
  [Rakudo::Perl6::Parsing] ===SORRY!=== Error while compiling t/basic.t
  [Rakudo::Perl6::Parsing] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master/lib/Rakudo/Perl6/Parsing.rakumod (Rakudo::Perl6::Parsing)
  [Rakudo::Perl6::Parsing] While looking for 'Perl6/Grammar.moarvm': no such file or directory
  [Rakudo::Perl6::Parsing] at /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master/lib/Rakudo/Perl6/Parsing.rakumod (Rakudo::Perl6::Parsing):1
  [Rakudo::Perl6::Parsing] ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 
  [Rakudo::Perl6::Parsing] at t/basic.t:3
  [Rakudo::Perl6::Parsing] ------> <BOL><HERE>use Rakudo::Perl6::Parsing;
  ===> Testing [FAIL]: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Rakudo::Perl6::Parsing:ver<1.0.1>
  ===> Install [FAIL] for Rakudo::Perl6::Parsing:ver<1.0.1>: ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  While looking for 'Perl6/Grammar.moarvm': no such file or directory
  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 

  ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  While looking for 'Perl6/Grammar.moarvm': no such file or directory
  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 

            Finished with result: exit-code
  Main processes terminated with: code=exited, status=1/FAILURE
                 Service runtime: 34.549s
               CPU time consumed: 32.288s
                     Memory peak: 1.1G (swap: 0B)

  ```
  </details>
* [ ] [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p714802-i751080.service; invocation ID: 5ea155a0279d467d97b4839857245d3a
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797120769.714805.6312.542298667435/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797120769.714805.6312.542298667435/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Tracer to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/00-use-module.t
  [Rakudo::Perl6::Tracer] 1..2
  [Rakudo::Perl6::Tracer] ok 1 - Rakudo::Perl6::Tracer module can be use-d ok
  [Rakudo::Perl6::Tracer] ok 2 - got an obj
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/01-shebang.t
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  [Rakudo::Perl6::Tracer] 1..1
  [Rakudo::Perl6::Tracer] ok 1 - Did not note shebang
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/02-routines.t
  [Rakudo::Perl6::Tracer] 1..3
  [Rakudo::Perl6::Tracer] ok 1 - Did not note proto declaration
  [Rakudo::Perl6::Tracer] ok 2 - Did not note multi sub declaration
  [Rakudo::Perl6::Tracer] ok 3 - Noted call
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  ===> Testing [OK] for Rakudo::Perl6::Tracer:ver<0.1.1>
  ===> Installing: Rakudo::Perl6::Tracer:ver<0.1.1>
  ===> Install [OK] for Rakudo::Perl6::Tracer:ver<0.1.1>

  1 bin/ script [trace.p6] installed to:
  /tmp/8mVCXPsa4b/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 2min 23.064s
               CPU time consumed: 2min 22.711s
                     Memory peak: 1.5G (swap: 15M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p712712-i638014.service; invocation ID: babdc70211a747aca9cf84ed7b639f0f
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797120636.712721.1565.172786833996/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797120636.712721.1565.172786833996/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Tracer to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/00-use-module.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling t/00-use-module.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer)
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  [Rakudo::Perl6::Tracer] While looking for 'Perl6/Grammar.moarvm': no such file or directory
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Parsing;
  [Rakudo::Perl6::Tracer] at t/00-use-module.t:9
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Tracer;
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/01-shebang.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling t/01-shebang.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer)
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  [Rakudo::Perl6::Tracer] While looking for 'Perl6/Grammar.moarvm': no such file or directory
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Parsing;
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  [Rakudo::Perl6::Tracer] at t/01-shebang.t:5
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Tracer;
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/02-routines.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling t/02-routines.t
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer)
  [Rakudo::Perl6::Tracer] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  [Rakudo::Perl6::Tracer] While looking for 'Perl6/Grammar.moarvm': no such file or directory
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 
  [Rakudo::Perl6::Tracer] at /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib/Rakudo/Perl6/Tracer.pm (Rakudo::Perl6::Tracer):1
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Parsing;
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  [Rakudo::Perl6::Tracer] at t/02-routines.t:5
  [Rakudo::Perl6::Tracer] ------> <BOL><HERE>use Rakudo::Perl6::Tracer;
  [Rakudo::Perl6::Tracer] Saw 1 occurrence of deprecated code.
  [Rakudo::Perl6::Tracer] ================================================================================
  [Rakudo::Perl6::Tracer] .pm file extension in raku library path seen at:
  [Rakudo::Perl6::Tracer]   file#/home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master/lib, line 0
  [Rakudo::Perl6::Tracer] Please use the .rakumod extension for raku modules, or include a META6.json file that explicitly declares each raku module file instead.
  [Rakudo::Perl6::Tracer] --------------------------------------------------------------------------------
  [Rakudo::Perl6::Tracer] Please contact the author to have these occurrences of deprecated code
  [Rakudo::Perl6::Tracer] adapted, so that this message will disappear!
  ===> Testing [FAIL]: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Rakudo::Perl6::Tracer:ver<0.1.1>
  ===> Install [FAIL] for Rakudo::Perl6::Tracer:ver<0.1.1>: ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Tracer__0.1.1_0/sources/EB48CDC165BBC3D8D619678D28A70573475E9781 (Rakudo::Perl6::Tracer)
  ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  While looking for 'Perl6/Grammar.moarvm': no such file or directory
  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 

  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Tracer__0.1.1_0/sources/EB48CDC165BBC3D8D619678D28A70573475E9781 (Rakudo::Perl6::Tracer):1
  ------> <BOL><HERE>use Rakudo::Perl6::Parsing;

  ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Tracer__0.1.1_0/sources/EB48CDC165BBC3D8D619678D28A70573475E9781 (Rakudo::Perl6::Tracer)
  ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing)
  While looking for 'Perl6/Grammar.moarvm': no such file or directory
  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Parsing__1.0.1_0/sources/856B87352B83CD217DCF74EF618631BC732DB716 (Rakudo::Perl6::Parsing):1
  ------> <BOL><HERE>use Perl6::Grammar:from<NQP>; 

  at /home/coke/sandbox/blin/installed/Rakudo::Perl6::Tracer__0.1.1_0/sources/EB48CDC165BBC3D8D619678D28A70573475E9781 (Rakudo::Perl6::Tracer):1
  ------> <BOL><HERE>use Rakudo::Perl6::Parsing;

            Finished with result: exit-code
  Main processes terminated with: code=exited, status=1/FAILURE
                 Service runtime: 49.474s
               CPU time consumed: 42.280s
                     Memory peak: 1.3G (swap: 72M)

  ```
  </details>
* [ ] [Rakuest](https://raku.land/zef:skyter10086/Rakuest) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p685619-i626405.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakuest
  ===> Found: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Rakuest] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797120213.685620.81.19771077004012/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz https://360.zef.pm/R/AK/RAKUEST/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Fetching [OK]: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797120213.685620.81.19771077004012/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  [Rakuest] Command: tar -t -f ./7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  [Rakuest] Command: tar -xvf ./7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz -C ../7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Extraction [OK]: Rakuest to /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Testing: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/01-uri.rakutest
  [Rakuest] ok 1 - host
  [Rakuest] ok 2 - query
  [Rakuest] ok 3 - 显式端口
  [Rakuest] ok 4 - 默认 path
  [Rakuest] ok 5 - 默认端口省略
  [Rakuest] ok 6 - IPv6 host
  [Rakuest] ok 7 - 绝对路径
  [Rakuest] ok 8 - 相对路径
  [Rakuest] ok 9 - 上跳一级
  [Rakuest] ok 10 - 协议相对
  [Rakuest] ok 11 - 完整 URL
  [Rakuest] ok 12 - 仅查询串
  [Rakuest] ok 13 - 百分号编码
  [Rakuest] ok 14 - 单参数查询串
  [Rakuest] ok 15 - 多参数
  [Rakuest] 1..15
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/02-request.rakutest
  [Rakuest] ok 1 - 303 → GET
  [Rakuest] ok 2 - 303 丢 body
  [Rakuest] ok 3 - 303 丢 content-type
  [Rakuest] ok 4 - 303 丢 content-type 头
  [Rakuest] ok 5 - 303 新 URL
  [Rakuest] ok 6 - 同域保留 Authorization
  [Rakuest] ok 7 - 307 保持方法
  [Rakuest] ok 8 - 307 保持 body
  [Rakuest] ok 9 - 307 保持 content-type
  [Rakuest] ok 10 - 302 + POST → GET
  [Rakuest] ok 11 - 302 + GET 保持 GET
  [Rakuest] ok 12 - 跨 origin 剥 Authorization
  [Rakuest] ok 13 - 相对 Location 解析
  [Rakuest] 1..13
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/03-response.rakutest
  [Rakuest] ok 1 - text 解码
  [Rakuest] ok 2 - json 解析
  [Rakuest] ok 3 - is-success
  [Rakuest] ok 4 - header 大小写不敏感
  [Rakuest] ok 5 - content 字节数
  [Rakuest] ok 6 - body 与 blob 同一份字节
  [Rakuest] ok 7 - body 字节数
  [Rakuest] ok 8 - 404 不是成功
  [Rakuest] ok 9 - 404 不是重定向
  [Rakuest] ok 10 - 没有正文时 body 是空 Blob 而不是 Any
  [Rakuest] ok 11 - raise-for-status 抛异常
  [Rakuest] ok 12 - 状态保留
  [Rakuest] ok 13 - 成功时返回自身
  [Rakuest] ok 14 - 同名多值保留
  [Rakuest] ok 15 - 多值顺序
  [Rakuest] ok 16 - 303 是重定向
  [Rakuest] ok 17 - 不是 JSON 时 .json 抛异常
  [Rakuest] ok 18 - 抛的是 Rakuest 异常族
  [Rakuest] ok 19 - 消息里带状态码
  [Rakuest] ok 20 - 消息里带 content-type
  [Rakuest] ok 21 - 消息里带响应正文开头（够判断是什么错误页）
  [Rakuest] 1..21
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/04-jar.rakutest
  [Rakuest] ok 1 - IMF-fixdate（RFC 1123）
  [Rakuest] ok 2 - RFC 850（两位年份展开成 19xx）
  [Rakuest] ok 3 - asctime 格式
  [Rakuest] ok 4 - 省略星期
  [Rakuest] ok 5 - 时区偏移被忽略（按 UTC）
  [Rakuest] ok 6 - 不存在的日期判失败
  [Rakuest] ok 7 - 乱七八糟的串判失败
  [Rakuest] ok 8 - 空串判失败
  [Rakuest] ok 9 - 日超出范围判失败
  [Rakuest] ok 10 - 小时超出范围判失败
  [Rakuest] ok 11 - Path=/ 匹配所有路径
  [Rakuest] ok 12 - 根路径也匹配
  [Rakuest] ok 13 - 域名不匹配不发送
  [Rakuest] ok 14 - Path 前缀匹配
  [Rakuest] ok 15 - Path 不匹配不发送
  [Rakuest] ok 16 - Secure 不发给 http
  [Rakuest] ok 17 - Secure 发给 https
  [Rakuest] ok 18 - Domain 后缀匹配
  [Rakuest] ok 19 - Domain 不匹配
  [Rakuest] ok 20 - 多个 cookie
  [Rakuest] ok 21 - Max-Age=0 立即过期
  [Rakuest] ok 22 - 未来的 Expires 保留
  [Rakuest] ok 23 - 过去的 Expires 立即失效
  [Rakuest] ok 24 - 登出前有 cookie
  [Rakuest] ok 25 - Expires 删除 cookie
  [Rakuest] ok 26 - Max-Age 压过 Expires
  [Rakuest] ok 27 - 非法 Max-Age 被忽略，回落 Expires
  [Rakuest] ok 28 - 无法解析的 Expires 当会话 cookie
  [Rakuest] ok 29 - Domain=com 不会被发到别的站点
  [Rakuest] ok 30 - 被拒绝的 Domain 回落成 host-only
  [Rakuest] ok 31 - Domain 前导点被剥掉
  [Rakuest] ok 32 - IP 地址拒绝后缀匹配，回落 host-only
  [Rakuest] ok 33 - IP 后缀不匹配
  [Rakuest] ok 34 - 非法 Path 回落默认路径
  [Rakuest] ok 35 - 默认路径不覆盖别处
  [Rakuest] ok 36 - 没有等号的 Set-Cookie 被丢弃
  [Rakuest] ok 37 - 路径长的先发
  [Rakuest] 1..37
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/05-client.rakutest
  [Rakuest] ok 1 - GET 成功
  [Rakuest] ok 2 - base-url 拼接
  [Rakuest] ok 3 - 跟随 302
  [Rakuest] ok 4 - 两跳
  [Rakuest] ok 5 - 第二跳 URL
  [Rakuest] ok 6 - 303 → GET
  [Rakuest] ok 7 - 303 丢 body
  [Rakuest] ok 8 - follow=False 返回 302
  [Rakuest] ok 9 - 只发一跳
  [Rakuest] ok 10 - 单次 follow=False 返回 302
  [Rakuest] ok 11 - 单次 follow=False 只发一跳
  [Rakuest] ok 12 - 下一次请求恢复默认跟随
  [Rakuest] ok 13 - 恢复后走两跳
  [Rakuest] # Subtest: 单次 max-redirects 生效
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TooManyRedirects)
  [Rakuest] ok 14 - 单次 max-redirects 生效
  [Rakuest] ok 15 - max-redirects=0 等价于不跟随
  [Rakuest] ok 16 - max-redirects=0 只发一跳
  [Rakuest] # Subtest: 超过上限抛错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TooManyRedirects)
  [Rakuest] ok 17 - 超过上限抛错
  [Rakuest] ok 18 - 重试后成功
  [Rakuest] ok 19 - 重试两次
  [Rakuest] # Subtest: 不重试直接抛
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TransportError)
  [Rakuest] ok 20 - 不重试直接抛
  [Rakuest] ok 21 - 自动发送 cookie
  [Rakuest] ok 22 - bearer 认证
  [Rakuest] ok 23 - basic 认证
  [Rakuest] # Subtest: h3 被拒绝
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedCapability)
  [Rakuest] ok 24 - h3 被拒绝
  [Rakuest] ok 25 - 被拒绝时不发请求
  [Rakuest] # Subtest: ftp 无后端
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedScheme)
  [Rakuest] ok 26 - ftp 无后端
  [Rakuest] ok 27 - json 序列化
  [Rakuest] ok 28 - json content-type
  [Rakuest] ok 29 - form 编码
  [Rakuest] ok 30 - form content-type
  [Rakuest] ok 31 - 查询基础 URL
  [Rakuest] ok 32 - 查询参数合并
  [Rakuest] ok 33 - 头合并
  [Rakuest] ok 34 - 默认 UA
  [Rakuest] ok 35 - 4xx 是普通响应
  [Rakuest] # Subtest: 缺 base-url 抛错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest] ok 36 - 缺 base-url 抛错
  [Rakuest] 1..36
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/06-cro-transport.rakutest
  [Rakuest] ok 1 - 能力集
  [Rakuest] ok 2 - 支持 http2
  [Rakuest] ok 3 - 不支持 http3
  [Rakuest] 1..3
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/07-tls.rakutest
  [Rakuest] # Subtest: insecure 优先于一切
  [Rakuest]     1..2
  [Rakuest]     ok 1 - insecure 为真
  [Rakuest]     ok 2 - insecure 时不再传 ca-file
  [Rakuest] ok 1 - insecure 优先于一切
  [Rakuest] # Subtest: 显式 ca-file
  [Rakuest]     1..2
  [Rakuest]     ok 1 - ca-file 原样透传
  [Rakuest]     ok 2 - 没有开 insecure
  [Rakuest] ok 2 - 显式 ca-file
  [Rakuest] # Subtest: 显式 ca-path
  [Rakuest]     1..1
  [Rakuest]     ok 1 - ca-path 原样透传
  [Rakuest] ok 3 - 显式 ca-path
  [Rakuest] # Subtest: auto-ca 关闭且无显式配置时什么都不指定
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 空 Hash = 让 OpenSSL 用默认行为
  [Rakuest] ok 4 - auto-ca 关闭且无显式配置时什么都不指定
  [Rakuest] # Subtest: auto-ca 能探测到 bundle（有就校验，没有就跳过）
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 探测到的 bundle 被采纳
  [Rakuest] ok 5 - auto-ca 能探测到 bundle（有就校验，没有就跳过）
  [Rakuest] # Subtest: RAKUEST_CA_FILE 环境变量优先
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 环境变量指向的文件被采用
  [Rakuest] ok 6 - RAKUEST_CA_FILE 环境变量优先
  [Rakuest] # Subtest: Transport::Cro 收下 ca 并不丢字段
  [Rakuest]     1..2
  [Rakuest]     ok 1 - ca 保存在后端
  [Rakuest]     ok 2 - 能力集合不受影响
  [Rakuest] ok 7 - Transport::Cro 收下 ca 并不丢字段
  [Rakuest] # Subtest: HTTPS + 代理：拒绝而不是明文外发
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 没有拿到响应
  [Rakuest]     ok 2 - 抛 ProxyUnsupported
  [Rakuest]     ok 3 - 消息里说明了原因
  [Rakuest]     ok 4 - NO_PROXY 生效后不再以代理为由拒绝
  [Rakuest] ok 8 - HTTPS + 代理：拒绝而不是明文外发
  [Rakuest] # Subtest: 证书校验失败时给出可操作提示
  [Rakuest]     1..10
  [Rakuest]     ok 1 - 没有 bundle 时点名这一点
  [Rakuest]     ok 2 - 给出 Windows 上具体该指哪个文件
  [Rakuest]     ok 3 - 给出临时绕过办法
  [Rakuest]     ok 4 - 有 bundle 还失败时怀疑证书链
  [Rakuest]     ok 5 - 自签名单独说明（不是「缺中间证书」）
  [Rakuest]     ok 6 - 过期单独提示对时
  [Rakuest]     ok 7 - 普通错误不挂提示
  [Rakuest]     ok 8 - 本地化的错误文字也能给出提示（按错误码判定）
  [Rakuest]     ok 9 - 提示内容是可操作的那种
  [Rakuest]     ok 10 - 中文「已过期」按文字识别
  [Rakuest] ok 9 - 证书校验失败时给出可操作提示
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/08-encoding.rakutest
  [Rakuest] # Subtest: encoding 归一化
  [Rakuest]     1..6
  [Rakuest]     ok 1 - 大小写
  [Rakuest]     ok 2 - x-gzip 别名
  [Rakuest]     ok 3 - identity 视为未编码
  [Rakuest]     ok 4 - 空
  [Rakuest]     ok 5 - deflate 支持
  [Rakuest]     ok 6 - br 不支持（诚实报告）
  [Rakuest] ok 1 - encoding 归一化
  [Rakuest] # Subtest: gzip 往返
  [Rakuest]     1..3
  [Rakuest]     ok 1 - gzip magic 正确
  [Rakuest]     ok 2 - 解压系统生成的基准字节
  [Rakuest]     ok 3 - 自己压的也能解
  [Rakuest] ok 2 - gzip 往返
  [Rakuest] # Subtest: deflate 两种解释都认
  [Rakuest]     1..3
  [Rakuest]     ok 1 - zlib 容器（基准字节）
  [Rakuest]     ok 2 - 裸 deflate（基准字节）
  [Rakuest]     ok 3 - 自己压的 zlib 容器
  [Rakuest] ok 3 - deflate 两种解释都认
  [Rakuest] # Subtest: 不认识的编码要报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有返回值
  [Rakuest]     ok 2 - 抛 ContentEncoding
  [Rakuest] ok 4 - 不认识的编码要报错
  [Rakuest] # Subtest: 门面自动解压并清理头
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 正文已解压
  [Rakuest]     ok 2 - content-encoding 已移除
  [Rakuest]     ok 3 - content-length 已移除（旧值不再成立）
  [Rakuest]     ok 4 - content-type 保留
  [Rakuest]     ok 5 - 自动发 Accept-Encoding
  [Rakuest] ok 5 - 门面自动解压并清理头
  [Rakuest] # Subtest: compress => False 时不协商也不解压
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 不发 Accept-Encoding
  [Rakuest]     ok 2 - 原样保留头
  [Rakuest]     ok 3 - 正文是原始 gzip 字节
  [Rakuest] ok 6 - compress => False 时不协商也不解压
  [Rakuest] # Subtest: 调用方自己指定 Accept-Encoding 时不覆盖
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 保留调用方的值
  [Rakuest]     ok 2 - 其它默认头照常
  [Rakuest] ok 7 - 调用方自己指定 Accept-Encoding 时不覆盖
  [Rakuest] # Subtest: 流式请求不协商编码
  [Rakuest]     1..1
  [Rakuest]     ok 1 - download 不要求压缩
  [Rakuest] ok 8 - 流式请求不协商编码
  [Rakuest] # Subtest: 单次 compress => False 覆盖客户端设置
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 这次不发 Accept-Encoding
  [Rakuest]     ok 2 - 也不解压
  [Rakuest] ok 9 - 单次 compress => False 覆盖客户端设置
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/09-curl.rakutest
  [Rakuest] 1..7
  [Rakuest] # Subtest: 原生库探测
  [Rakuest]     1..3
  [Rakuest]     ok 1 - libcurl 可用
  [Rakuest]     ok 2 - 可用时没有失败原因
  [Rakuest]     ok 3 - 版本串形如 libcurl/8.21.0
  [Rakuest] ok 1 - 原生库探测
  [Rakuest] # Subtest: 能力集合
  [Rakuest]     1..4
  [Rakuest]     ok 1 - capabilities 返回 Set
  [Rakuest]     ok 2 - 能力名全是字符串
  [Rakuest]     ok 3 - 至少支持 HTTP/1.1
  [Rakuest]     ok 4 - 协议族里有 http
  [Rakuest] ok 2 - 能力集合
  [Rakuest] # Subtest: 请求头链表：字段顺序与结尾
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 三个节点
  [Rakuest]     ok 2 - head 有地址
  [Rakuest]     ok 3 - 第 0 行内容正确
  [Rakuest]     ok 4 - 最后一行内容正确
  [Rakuest]     ok 5 - 末节点 next 为 NULL
  [Rakuest] ok 3 - 请求头链表：字段顺序与结尾
  [Rakuest] # Subtest: 请求头链表：UTF-8 头值不被截断
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 按 UTF-8 编码写入并原样读回
  [Rakuest]     ok 2 - 空链表 head 未定义（不设 HTTPHEADER）
  [Rakuest] ok 4 - 请求头链表：UTF-8 头值不被截断
  [Rakuest] # Subtest: 不支持的 HTTP 版本在门面就被挡下
  [Rakuest]     ok 1 - # SKIP 当前 libcurl 带 HTTP/2，构造不出该场景
  [Rakuest]     1..1
  [Rakuest] ok 5 - 不支持的 HTTP 版本在门面就被挡下
  [Rakuest] # Subtest: 传输失败翻译成 Rakuest 异常
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出了异常
  [Rakuest]     ok 2 - 类型是 TransportError（超时是其子类）
  [Rakuest] ok 6 - 传输失败翻译成 Rakuest 异常
  [Rakuest] # Subtest: GBK 响应头不让请求失败
  [Rakuest]     1..4
  [Rakuest]     ok 1 - GBK 头不影响响应解析
  [Rakuest]     ok 2 - 正文照常拿到
  [Rakuest]     ok 3 - 头没被丢掉
  [Rakuest]     ok 4 - 头值没被截断
  [Rakuest] ok 7 - GBK 响应头不让请求失败
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/10-stream.rakutest
  [Rakuest] ok 1 - 流式响应状态正常
  [Rakuest] ok 2 - Response 带 Supply 而不是整块 Blob
  [Rakuest] ok 3 - 流式响应不在内存里攒正文
  [Rakuest] ok 4 - 流式收到完整正文
  [Rakuest] ok 5 - 分多块到达（不是一次性兜底）
  [Rakuest] ok 6 - download 状态正常
  [Rakuest] ok 7 - download 落盘大小正确
  [Rakuest] ok 8 - download 内容正确
  [Rakuest] ok 9 - 非流式响应没有 Supply
  [Rakuest] ok 10 - 非流式响应正文照常可读
  [Rakuest] ok 11 - 非流式保留 content-length
  [Rakuest] ok 12 - 流式响应就绪
  [Rakuest] ok 13 - 流式不协商 Content-Encoding
  [Rakuest] ok 14 - 断流时消费方拿到异常
  [Rakuest] ok 15 - 异常仍是 TransportError（没被 react 吞成 AdHoc）
  [Rakuest] ok 16 - 204 也是正常 Response
  [Rakuest] ok 17 - 204 的流是空的
  [Rakuest] 1..17
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/11-body-stream.rakutest
  [Rakuest] # Subtest: Stream 拉取语义
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 字节串长度已知
  [Rakuest]     ok 2 - read(4) 给出前 4 个字节
  [Rakuest]     ok 3 - 下一次接着往下给
  [Rakuest]     ok 4 - 要的多于剩余时只给剩下的
  [Rakuest]     ok 5 - 读完之后返回「空」（类型对象）而不是空 Blob
  [Rakuest]     ok 6 - 每次 read 不超过要求的字节数
  [Rakuest]     ok 7 - 可重放：replay 出来的是新的一份
  [Rakuest] ok 1 - Stream 拉取语义
  [Rakuest] # Subtest: 重放与不可重放
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 字节串可重放
  [Rakuest]     # Subtest: Supply 不能重放（只能发一次）
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest::BodyReplay)
  [Rakuest]     ok 2 - Supply 不能重放（只能发一次）
  [Rakuest] ok 2 - 重放与不可重放
  [Rakuest] # Subtest: to-body-stream 收编各种来源
  [Rakuest]     1..5
  [Rakuest]     ok 1 - Blob → Stream
  [Rakuest]     ok 2 - Supply → Stream
  [Rakuest]     ok 3 - 路径 → Stream，长度取自文件大小
  [Rakuest]     ok 4 - 路径 → Stream，能读出内容
  [Rakuest]     # Subtest: 不认识的类型给出明确报错
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest]     ok 5 - 不认识的类型给出明确报错
  [Rakuest] ok 3 - to-body-stream 收编各种来源
  [Rakuest] # Subtest: 请求体种类互斥
  [Rakuest]     1..1
  [Rakuest]     # Subtest: json 与 body-stream 不能同时给
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest]     ok 1 - json 与 body-stream 不能同时给
  [Rakuest] ok 4 - 请求体种类互斥
  [Rakuest] ok 5 - 路径上传成功
  [Rakuest] ok 6 - 方法是 POST
  [Rakuest] ok 7 - 长度已知时不走 chunked
  [Rakuest] ok 8 - 按文件大小发 Content-Length
  [Rakuest] ok 9 - 服务端收到的字节数一致
  [Rakuest] ok 10 - 服务端收到的内容逐字节一致（300KB）
  [Rakuest] ok 11 - 默认 content-type
  [Rakuest] ok 12 - 抑制了 Expect: 100-continue（省一个 RTT）
  [Rakuest] ok 13 - Supply 上传成功
  [Rakuest] ok 14 - 长度未知时走 chunked
  [Rakuest] ok 15 - 不发 Content-Length
  [Rakuest] ok 16 - Transfer-Encoding 正确
  [Rakuest] ok 17 - 真的分了多块（不是一块兜底）
  [Rakuest] ok 18 - 正文逐字节一致
  [Rakuest] ok 19 - 方法照传
  [Rakuest] ok 20 - content-type 可覆盖
  [Rakuest] ok 21 - IO::Handle 也能当请求体
  [Rakuest] ok 22 - 调用方给进来的句柄没被我们关掉（还能读到末尾）
  [Rakuest] ok 23 - 307 之后拿到最终响应
  [Rakuest] ok 24 - 两跳都到了
  [Rakuest] ok 25 - 第二跳重发了完整请求体（路径可重开）
  [Rakuest] ok 26 - 第二跳内容和第一跳一致
  [Rakuest] # Subtest: Supply 请求体无法重发时给出明确错误（而不是悄悄发空体）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::BodyReplay)
  [Rakuest] ok 27 - Supply 请求体无法重发时给出明确错误（而不是悄悄发空体）
  [Rakuest] 1..27
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/12-pool.rakutest
  [Rakuest] # Subtest: 默认复用连接
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 第 3 个请求成功
  [Rakuest]     ok 4 - 3 个请求只建了 1 条连接
  [Rakuest]     ok 5 - 服务器收到 3 个请求
  [Rakuest]     ok 6 - 空闲句柄回到池里
  [Rakuest]     ok 7 - 关闭客户端后池子清空
  [Rakuest] ok 1 - 默认复用连接
  [Rakuest] # Subtest: 串行请求之间不抖动
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 前两个请求共用一条连接
  [Rakuest]     ok 4 - 第 1 个请求成功
  [Rakuest]     ok 5 - 第 2 个请求成功
  [Rakuest]     ok 6 - 再来两个请求还是一条连接
  [Rakuest]     ok 7 - 总共 4 个请求
  [Rakuest] ok 2 - 串行请求之间不抖动
  [Rakuest] # Subtest: 关掉复用就是每个请求一条连接
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 第 3 个请求成功
  [Rakuest]     ok 4 - 3 个请求 3 条连接
  [Rakuest]     ok 5 - 不复用时池子永远是空的
  [Rakuest] ok 3 - 关掉复用就是每个请求一条连接
  [Rakuest] # Subtest: max-idle-connections => 0 等价于不复用
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 每个请求各建一条连接
  [Rakuest]     ok 4 - 池子是空的
  [Rakuest] ok 4 - max-idle-connections => 0 等价于不复用
  [Rakuest] # Subtest: 池子上限：空闲句柄不会无限堆积
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 池子不超过上限
  [Rakuest]     ok 2 - 数量合理
  [Rakuest] ok 5 - 池子上限：空闲句柄不会无限堆积
  [Rakuest] # Subtest: 桶的 key：scheme://host:port
  [Rakuest]     1..4
  [Rakuest]     ok 1 - scheme / host 小写化，显式端口照抄
  [Rakuest]     ok 2 - https 补默认端口 443，和显式 :443 落同一个桶
  [Rakuest]     ok 3 - 显式 :443 与省略等价
  [Rakuest]     ok 4 - 解析不了的走兜底桶
  [Rakuest] ok 6 - 桶的 key：scheme://host:port
  [Rakuest] # Subtest: 不同 host 各自成桶，互不挤占
  [Rakuest]     1..10
  [Rakuest]     ok 1 - 访问 A 成功
  [Rakuest]     ok 2 - 访问 B 成功
  [Rakuest]     ok 3 - 两个 host 各留一个句柄
  [Rakuest]     ok 4 - 池里正好是 A、B 两个桶
  [Rakuest]     ok 5 - A 桶里有 1 个
  [Rakuest]     ok 6 - B 桶里有 1 个
  [Rakuest]     ok 7 - 再访问 A 还是 1 条连接
  [Rakuest]     ok 8 - 再访问 B 也还是 1 条连接
  [Rakuest]     ok 9 - A 服务器收到 2 个请求
  [Rakuest]     ok 10 - B 服务器收到 2 个请求
  [Rakuest] ok 7 - 不同 host 各自成桶，互不挤占
  [Rakuest] # Subtest: max-idle-connections 是 per-host 额度
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 4 个并发请求都成功
  [Rakuest]     ok 2 - A 桶 1 个（自己的一份）
  [Rakuest]     ok 3 - B 桶 1 个（没被 A 挤掉）
  [Rakuest]     ok 4 - 总量 = 两个桶之和
  [Rakuest]     ok 5 - 两个桶都在
  [Rakuest] ok 8 - max-idle-connections 是 per-host 额度
  [Rakuest] # Subtest: max-host-pools 按 LRU 整桶回收
  [Rakuest]     1..6
  [Rakuest]     ok 1 - A 成功
  [Rakuest]     ok 2 - 只有 A 一个桶
  [Rakuest]     ok 3 - B 成功
  [Rakuest]     ok 4 - 超过桶上限，A 的整桶被回收
  [Rakuest]     ok 5 - 留下的是最近用过的 B
  [Rakuest]     ok 6 - A 还能用（重新建连）
  [Rakuest] ok 9 - max-host-pools 按 LRU 整桶回收
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/13-protocols.rakutest
  [Rakuest] # Subtest: 能力集合里有非 HTTP 协议
  [Rakuest]     1..3
  [Rakuest]     ok 1 - http
  [Rakuest]     ok 2 - file（本地文件）
  [Rakuest]     ok 3 - ftp
  [Rakuest] ok 1 - 能力集合里有非 HTTP 协议
  [Rakuest] # Subtest: file:// 读本地文件
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 非 HTTP 协议成功时统一报 200
  [Rakuest]     ok 2 - is-success 因此有意义（0 会让它永远是假）
  [Rakuest]     ok 3 - 内容正确
  [Rakuest]     ok 4 - 拿到字节
  [Rakuest] ok 2 - file:// 读本地文件
  [Rakuest] # Subtest: file:// 读不存在的文件
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出异常
  [Rakuest]     ok 2 - 是 TransportError（不是进程崩溃 / 空响应）
  [Rakuest] ok 3 - file:// 读不存在的文件
  [Rakuest] # Subtest: ftp:// 下载
  [Rakuest]     1..4
  [Rakuest]     ok 1 - FTP 传输成功统一报 200
  [Rakuest]     ok 2 - 正文逐字节一致
  [Rakuest]     ok 3 - 两行都拿到了
  [Rakuest]     ok 4 - is-success 成立
  [Rakuest] ok 4 - ftp:// 下载
  [Rakuest] # Subtest: ftp:// 文件不存在
  [Rakuest]     1..1
  [Rakuest]     ok 1 - FTP 550 变成 TransportError
  [Rakuest] ok 5 - ftp:// 文件不存在
  [Rakuest] # Subtest: scheme 没有映射后端时给出明确错误
  [Rakuest]     1..1
  [Rakuest]     # Subtest: 默认只认 http/https，其它 scheme 要显式映射
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedScheme)
  [Rakuest]     ok 1 - 默认只认 http/https，其它 scheme 要显式映射
  [Rakuest] ok 6 - scheme 没有映射后端时给出明确错误
  [Rakuest] 1..6
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/14-loading.rakutest
  [Rakuest] ok 1 - 能同时加载：use Rakuest; use Rakuest::Error; say q[ok]
  [Rakuest] ok 2 - 输出正常：use Rakuest; use Rakuest::Error; say q[ok]
  [Rakuest] ok 3 - 能同时加载：use Rakuest; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 4 - 输出正常：use Rakuest; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 5 - 能同时加载：use Rakuest; use Rakuest::Transport::Cro; say q[ok]
  [Rakuest] ok 6 - 输出正常：use Rakuest; use Rakuest::Transport::Cro; say q[ok]
  [Rakuest] ok 7 - 能同时加载：use Rakuest; use Rakuest::Transport::Curl; use Rakuest::Error; say q[ok]
  [Rakuest] ok 8 - 输出正常：use Rakuest; use Rakuest::Transport::Curl; use Rakuest::Error; say q[ok]
  [Rakuest] ok 9 - 能同时加载：use Rakuest; use Rakuest::Body; use Rakuest::Error; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 10 - 输出正常：use Rakuest; use Rakuest::Body; use Rakuest::Error; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 11 - `use Rakuest` 直接带来 X::Rakuest
  [Rakuest] ok 12 - 子类顺着基类的 stash 解析得到
  [Rakuest] ok 13 - when X::Rakuest 能接住子类
  [Rakuest] ok 14 - `use Rakuest::Error` 不遮蔽 Rakuest 包
  [Rakuest] ok 15 - `Rakuest` 仍是个包，没被异常类顶掉
  [Rakuest] 1..15
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/15-concurrency.rakutest
  [Rakuest] # Subtest: 并发请求共享一个 Client / 一个 cookie 罐
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - N 个响应都回来了
  [Rakuest]     ok 3 - 全部 200
  [Rakuest]     ok 4 - cookie 一个都没丢（罐子的读改写是原子的）
  [Rakuest]     ok 5 - 回发时 N 个 cookie 都在
  [Rakuest] ok 1 - 并发请求共享一个 Client / 一个 cookie 罐
  [Rakuest] # Subtest: CookieJar 直接被多线程读写
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 640 条写入一条不少
  [Rakuest]     ok 2 - 读出来也一条不少
  [Rakuest] ok 2 - CookieJar 直接被多线程读写
  [Rakuest] 1..2
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/16-history.rakutest
  [Rakuest] # Subtest: 跟随重定向时 history 记下每一跳
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - 最终是 200
  [Rakuest]     ok 3 - 拿到最后一跳的正文
  [Rakuest]     ok 4 - history 有 2 条
  [Rakuest]     ok 5 - 按发生顺序记（老的在前）
  [Rakuest]     ok 6 - 第一跳的 url 是 /a
  [Rakuest]     ok 7 - 第二跳的 url 是 /b
  [Rakuest]     ok 8 - self 的 url 是最后一跳 /c
  [Rakuest]     ok 9 - history 里的条目自己也是普通 Response
  [Rakuest] ok 1 - 跟随重定向时 history 记下每一跳
  [Rakuest] # Subtest: 不跟随：history 为空，但响应就是那一跳
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - 没跟，直接拿到 302
  [Rakuest]     ok 3 - 没跟过任何一跳，history 是空的
  [Rakuest]     ok 4 - Location 还在，调用方自己决定去哪
  [Rakuest] ok 2 - 不跟随：history 为空，但响应就是那一跳
  [Rakuest] # Subtest: 单跳链：history 是空表（不是 Nil）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有重定向就没有 history
  [Rakuest]     ok 2 - history 永远是列表，`»` 和 `.elems` 都能直接用
  [Rakuest] ok 3 - 单跳链：history 是空表（不是 Nil）
  [Rakuest] 1..3
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/17-retry.rakutest
  [Rakuest] # Subtest: 429 + Retry-After: 0 —— 立刻重发
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 重试后拿到 200
  [Rakuest]     ok 2 - 正文是第二次的
  [Rakuest]     ok 3 - 重试不算重定向，history 还是空的
  [Rakuest] ok 1 - 429 + Retry-After: 0 —— 立刻重发
  [Rakuest] # Subtest: 503 没有 Retry-After —— 按自己的退避重试
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 503 也在默认的 retry-status 里，重试成功
  [Rakuest]     ok 2 - 不含重定向记录
  [Rakuest] ok 2 - 503 没有 Retry-After —— 按自己的退避重试
  [Rakuest] # Subtest: 404 不重试（别把流量放大）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 404 原样交回
  [Rakuest]     ok 2 - 只发了一次（重试只给 429/503）
  [Rakuest] ok 3 - 404 不重试（别把流量放大）
  [Rakuest] # Subtest: retry-status => set() 关掉状态码重试
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 关掉之后 429 就是最终结果
  [Rakuest]     ok 2 - 只发了一次
  [Rakuest] ok 4 - retry-status => set() 关掉状态码重试
  [Rakuest] # Subtest: Retry-After 被 max-retry-delay 截断
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 仍然重试成功
  [Rakuest]     ok 2 - 没有真的干等 30 秒（实际 0.3s）
  [Rakuest] ok 5 - Retry-After 被 max-retry-delay 截断
  [Rakuest] # Subtest: Retry-After 用 HTTP-date 写（过去的时刻）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - HTTP-date 形式的 Retry-After 也能解析
  [Rakuest]     ok 2 - 按负数处理、没真等到那个时刻（实际 0.1s）
  [Rakuest] ok 6 - Retry-After 用 HTTP-date 写（过去的时刻）
  [Rakuest] # Subtest: 读空闲超时：服务端接了连接不发数据
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出 Timeout（不是傻等）
  [Rakuest]     ok 2 - 在 1s 就断了（服务端要装死 3s）
  [Rakuest] ok 7 - 读空闲超时：服务端接了连接不发数据
  [Rakuest] # Subtest: read-timeout 不能误伤正常请求
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 正常请求照样成功
  [Rakuest]     ok 2 - 正文完整
  [Rakuest] ok 8 - read-timeout 不能误伤正常请求
  [Rakuest] 1..8
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/18-multipart.rakutest
  [Rakuest] # Subtest: 组装出的字节与 RFC 格式逐字节相符
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 两个部件
  [Rakuest]     ok 2 - content-type 带边界
  [Rakuest]     ok 3 - 长度已知（能发 Content-Length）
  [Rakuest]     ok 4 - 由路径与字符串组成 → 可重放
  [Rakuest]     ok 5 - 整条流与手写格式完全一致
  [Rakuest]     ok 6 - 按 7 字节批量读，拼起来一样
  [Rakuest]     ok 7 - 重放后内容完整
  [Rakuest]     ok 8 - 有未知长度的部件 → 整体长度未知
  [Rakuest]     ok 9 - 整体也不可重放
  [Rakuest] ok 1 - 组装出的字节与 RFC 格式逐字节相符
  [Rakuest] # Subtest: cro 后端：files + data（README 那种写法）
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - content-type 是 multipart 且带边界
  [Rakuest]     ok 3 - 两个文本字段 + 一个文件，共 3 个部件
  [Rakuest]     ok 4 - 文本字段 note
  [Rakuest]     ok 5 - 文本字段 tag
  [Rakuest]     ok 6 - 文件部件的 disposition
  [Rakuest]     ok 7 - 文件部件带 content-type
  [Rakuest]     ok 8 - 文件字节数一个不差（300KB）
  [Rakuest]     ok 9 - 文件内容逐字节一致
  [Rakuest] ok 2 - cro 后端：files + data（README 那种写法）
  [Rakuest] # Subtest: curl 后端：同一份表单，结果与 cro 一致
  [Rakuest]     1..6
  [Rakuest]     ok 1 - curl 后端也能上传
  [Rakuest]     ok 2 - 两个部件
  [Rakuest]     ok 3 - 文本字段
  [Rakuest]     ok 4 - 文件部件
  [Rakuest]     ok 5 - 字节数一致
  [Rakuest]     ok 6 - 内容逐字节一致
  [Rakuest] ok 3 - curl 后端：同一份表单，结果与 cro 一致
  [Rakuest] # Subtest: files 的值可以是句柄 / Blob / 流
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 三种来源一起传
  [Rakuest]     ok 2 - 三个部件
  [Rakuest]     ok 3 - IO::Handle 的内容
  [Rakuest]     ok 4 - Blob 的内容
  [Rakuest]     ok 5 - Supply 的内容
  [Rakuest] ok 4 - files 的值可以是句柄 / Blob / 流
  [Rakuest] # Subtest: 长度未知的部件走 chunked
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 长度未知 → Transfer-Encoding: chunked
  [Rakuest]     ok 3 - 内容仍然完整
  [Rakuest] ok 5 - 长度未知的部件走 chunked
  [Rakuest] # Subtest: 307 重放：两跳都收到完整正文
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 跟完 307 拿到 200
  [Rakuest]     ok 2 - history 里有第一跳
  [Rakuest]     ok 3 - 服务端收到两次请求
  [Rakuest]     ok 4 - 两跳正文长度一致（重放没丢字节）
  [Rakuest]     ok 5 - 两跳正文逐字节一致
  [Rakuest] ok 6 - 307 重放：两跳都收到完整正文
  [Rakuest] # Subtest: 明显的误用要有明确报错
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 文件不存在 → X::Rakuest
  [Rakuest]     ok 2 - 报错里带路径
  [Rakuest]     ok 3 - data 单独用却给 Hash → 报错
  [Rakuest]     ok 4 - json + data 仍然互斥
  [Rakuest] ok 7 - 明显的误用要有明确报错
  [Rakuest] 1..7
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/19-progress.rakutest
  [Rakuest] # Subtest: Curl：上传进度按块上报，终点正好是总长
  [Rakuest]     1..6
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 服务端收到的字节数一致
  [Rakuest]     ok 3 - 有 5 个上传进度事件
  [Rakuest]     ok 4 - done 单调不减（不会倒退）
  [Rakuest]     ok 5 - 最后一个事件 done = 总字节
  [Rakuest]     ok 6 - total 也等于总字节，complete 为真
  [Rakuest] ok 1 - Curl：上传进度按块上报，终点正好是总长
  [Rakuest] # Subtest: Curl：整块响应也有下载进度
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 正文完整
  [Rakuest]     ok 2 - 有 2 个下载事件
  [Rakuest]     ok 3 - total 来自 Content-Length
  [Rakuest]     ok 4 - 最后一个事件到终点
  [Rakuest] ok 2 - Curl：整块响应也有下载进度
  [Rakuest] # Subtest: Cro：download() 的流式进度
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 落盘字节数一致
  [Rakuest]     ok 2 - 有 3 个下载事件
  [Rakuest]     ok 3 - 最后一个事件 done = 总字节
  [Rakuest]     ok 4 - complete 为真
  [Rakuest] ok 3 - Cro：download() 的流式进度
  [Rakuest] # Subtest: Cro：非流式下载也报进度（不是最后跳一下）
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 正文完整
  [Rakuest]     ok 2 - 有 2 个下载事件
  [Rakuest]     ok 3 - 累计到总字节
  [Rakuest] ok 4 - Cro：非流式下载也报进度（不是最后跳一下）
  [Rakuest] # Subtest: progress => False 关掉单次进度
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 请求照常成功
  [Rakuest]     ok 2 - 一个进度事件都没有
  [Rakuest] ok 5 - progress => False 关掉单次进度
  [Rakuest] # Subtest: Curl：长度未知（chunked）时 total 是 Nil，不编数字
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 内容完整（流式拼起来）
  [Rakuest]     ok 2 - 有 1 个下载事件
  [Rakuest]     ok 3 - 所有事件的 total 都是 Nil
  [Rakuest]     ok 4 - fraction 也是 Nil —— 不编一个假比例出来
  [Rakuest] ok 6 - Curl：长度未知（chunked）时 total 是 Nil，不编数字
  [Rakuest] # Subtest: 进度回调抛异常：请求失败，原异常回到调用点
  [Rakuest]     1..2
  [Rakuest]     ok 1 - curl 中止传输，用户看到的是自己的异常
  [Rakuest]     ok 2 - Cro 也把原异常交回来（没被包成 TransportError）
  [Rakuest] ok 7 - 进度回调抛异常：请求失败，原异常回到调用点
  [Rakuest] # Subtest: hooks：request / response / redirect
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 跟完重定向拿到 200
  [Rakuest]     ok 2 - history 有一跳
  [Rakuest]     ok 3 - 两跳各一个 request 事件
  [Rakuest]     ok 4 - 两跳各一个 response 事件
  [Rakuest]     ok 5 - 一个 redirect 事件
  [Rakuest]     ok 6 - 带状态码
  [Rakuest]     ok 7 - from / to 是相邻两跳
  [Rakuest] ok 8 - hooks：request / response / redirect
  [Rakuest] # Subtest: hooks：retry 事件带 status 与 delay
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 重试之后成功
  [Rakuest]     ok 2 - 正好一个 retry 事件
  [Rakuest]     ok 3 - 带触发重试的状态码
  [Rakuest]     ok 4 - attempt / delay 都在里面（Retry-After: 0 落到 0.01s 的退避基数）
  [Rakuest] ok 9 - hooks：retry 事件带 status 与 delay
  [Rakuest] # Subtest: progress-interval 限流：别淹没回调
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 2 个上传事件（首帧 + 末帧，中间被限流）
  [Rakuest] ok 10 - progress-interval 限流：别淹没回调
  [Rakuest] # Subtest: 未知的 hook 名在构造期就报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 拼错的事件名不会被静默忽略
  [Rakuest]     ok 2 - 错误信息里点名了那个拼错的键
  [Rakuest] ok 11 - 未知的 hook 名在构造期就报错
  [Rakuest] # Subtest: Rakuest::Progress 的算术
  [Rakuest]     1..6
  [Rakuest]     ok 1 - fraction
  [Rakuest]     ok 2 - percent
  [Rakuest]     ok 3 - rate = done / elapsed
  [Rakuest]     ok 4 - eta = 剩余 / 速度
  [Rakuest]     ok 5 - 没到终点
  [Rakuest]     ok 6 - total 未知时 fraction 是 Nil（不编一个 0）
  [Rakuest] ok 12 - Rakuest::Progress 的算术
  [Rakuest] 1..12
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/20-zlib.rakutest
  [Rakuest] # Subtest: 库可用
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 本机能加载 zlib
  [Rakuest]     ok 2 - 版本串非空（1.3.1）
  [Rakuest] ok 1 - 库可用
  [Rakuest] # Subtest: 解系统生成的真字节
  [Rakuest]     1..4
  [Rakuest]     ok 1 - gzip
  [Rakuest]     ok 2 - gzip（UTF-8）
  [Rakuest]     ok 3 - zlib 容器
  [Rakuest]     ok 4 - 裸 deflate
  [Rakuest] ok 2 - 解系统生成的真字节
  [Rakuest] # Subtest: 自压自解：三种容器 × 边界长度
  [Rakuest]     1..5
  [Rakuest]     ok 1 - gzip 往返
  [Rakuest]     ok 2 - zlib 往返
  [Rakuest]     ok 3 - raw 往返
  [Rakuest]     ok 4 - 空输入 → 空输出
  [Rakuest]     ok 5 - 300KB 逐字节一致
  [Rakuest] ok 3 - 自压自解：三种容器 × 边界长度
  [Rakuest] # Subtest: gzip 魔数与压缩率
  [Rakuest]     1..2
  [Rakuest]     ok 1 - gzip magic
  [Rakuest]     ok 2 - 确实压小了（{ $gz.elems } < { $TEXT.encode.elems }）
  [Rakuest] ok 4 - gzip 魔数与压缩率
  [Rakuest] # Subtest: 坏数据与截断数据要报错
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 垃圾字节没有返回值
  [Rakuest]     ok 2 - 抛 ContentEncoding
  [Rakuest]     ok 3 - 截断的 gzip 也要失败（不交半截正文）
  [Rakuest] ok 5 - 坏数据与截断数据要报错
  [Rakuest] # Subtest: 不认识的格式要报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有返回值
  [Rakuest]     ok 2 - 抛 Rakuest 异常
  [Rakuest] ok 6 - 不认识的格式要报错
  [Rakuest] # Subtest: 反复调用不崩（GC 压力）
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 40 轮压缩/解压 + 分配抖动，结果全部正确
  [Rakuest] ok 7 - 反复调用不崩（GC 压力）
  [Rakuest] 1..7
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/21-util.rakutest
  [Rakuest] # Subtest: decode-lenient：UTF-8 原样通过
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 中文 UTF-8
  [Rakuest]     ok 2 - ASCII
  [Rakuest]     ok 3 - 空字节 → 空串
  [Rakuest] ok 1 - decode-lenient：UTF-8 原样通过
  [Rakuest] # Subtest: decode-lenient：不是 UTF-8 也不抛
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 非 Windows 退回 latin-1
  [Rakuest]     ok 2 - 不带 :native 时不猜 ANSI
  [Rakuest]     ok 3 - 非法字节不抛
  [Rakuest]     ok 4 - 坏字节也有内容可看
  [Rakuest] ok 2 - decode-lenient：不是 UTF-8 也不抛
  [Rakuest] # Subtest: decode-lenient：响应头里的非 ASCII 文件名
  [Rakuest]     1..2
  [Rakuest]     ok 1 - UTF-8 头原样保留
  [Rakuest]     ok 2 - GBK 头不抛，还能看出是什么头
  [Rakuest] ok 3 - decode-lenient：响应头里的非 ASCII 文件名
  [Rakuest] # Subtest: locate-native-lib：找得到就用真名，找不到退回兜底
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 全都不存在时退回兜底名
  [Rakuest]     ok 2 - 存在的完整路径原样返回
  [Rakuest]     ok 3 - libc.so.6 被标准库目录命中
  [Rakuest] ok 4 - locate-native-lib：找得到就用真名，找不到退回兜底
  [Rakuest] 1..4
  ===> Testing [OK] for Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  ===> Installing: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  ===> Install [OK] for Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 15min 39.556s
               CPU time consumed: 14min 22.713s
                     Memory peak: 2.4G (swap: 968.4M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p667443-i698753.service; invocation ID: c3f4824232e640c194c964d518c50be6
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakuest
  ===> Found: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Rakuest] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797119753.667444.2441.2346998298217/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz https://360.zef.pm/R/AK/RAKUEST/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Fetching [OK]: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797119753.667444.2441.2346998298217/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  [Rakuest] Command: tar -t -f ./7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  [Rakuest] Command: tar -xvf ./7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz -C ../7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Extraction [OK]: Rakuest to /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz
  ===> Testing: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/01-uri.rakutest
  [Rakuest] ok 1 - host
  [Rakuest] ok 2 - query
  [Rakuest] ok 3 - 显式端口
  [Rakuest] ok 4 - 默认 path
  [Rakuest] ok 5 - 默认端口省略
  [Rakuest] ok 6 - IPv6 host
  [Rakuest] ok 7 - 绝对路径
  [Rakuest] ok 8 - 相对路径
  [Rakuest] ok 9 - 上跳一级
  [Rakuest] ok 10 - 协议相对
  [Rakuest] ok 11 - 完整 URL
  [Rakuest] ok 12 - 仅查询串
  [Rakuest] ok 13 - 百分号编码
  [Rakuest] ok 14 - 单参数查询串
  [Rakuest] ok 15 - 多参数
  [Rakuest] 1..15
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/02-request.rakutest
  [Rakuest] ok 1 - 303 → GET
  [Rakuest] ok 2 - 303 丢 body
  [Rakuest] ok 3 - 303 丢 content-type
  [Rakuest] ok 4 - 303 丢 content-type 头
  [Rakuest] ok 5 - 303 新 URL
  [Rakuest] ok 6 - 同域保留 Authorization
  [Rakuest] ok 7 - 307 保持方法
  [Rakuest] ok 8 - 307 保持 body
  [Rakuest] ok 9 - 307 保持 content-type
  [Rakuest] ok 10 - 302 + POST → GET
  [Rakuest] ok 11 - 302 + GET 保持 GET
  [Rakuest] ok 12 - 跨 origin 剥 Authorization
  [Rakuest] ok 13 - 相对 Location 解析
  [Rakuest] 1..13
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/03-response.rakutest
  [Rakuest] ok 1 - text 解码
  [Rakuest] ok 2 - json 解析
  [Rakuest] ok 3 - is-success
  [Rakuest] ok 4 - header 大小写不敏感
  [Rakuest] ok 5 - content 字节数
  [Rakuest] ok 6 - body 与 blob 同一份字节
  [Rakuest] ok 7 - body 字节数
  [Rakuest] ok 8 - 404 不是成功
  [Rakuest] ok 9 - 404 不是重定向
  [Rakuest] ok 10 - 没有正文时 body 是空 Blob 而不是 Any
  [Rakuest] ok 11 - raise-for-status 抛异常
  [Rakuest] ok 12 - 状态保留
  [Rakuest] ok 13 - 成功时返回自身
  [Rakuest] ok 14 - 同名多值保留
  [Rakuest] ok 15 - 多值顺序
  [Rakuest] ok 16 - 303 是重定向
  [Rakuest] ok 17 - 不是 JSON 时 .json 抛异常
  [Rakuest] ok 18 - 抛的是 Rakuest 异常族
  [Rakuest] ok 19 - 消息里带状态码
  [Rakuest] ok 20 - 消息里带 content-type
  [Rakuest] ok 21 - 消息里带响应正文开头（够判断是什么错误页）
  [Rakuest] 1..21
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/04-jar.rakutest
  [Rakuest] ok 1 - IMF-fixdate（RFC 1123）
  [Rakuest] ok 2 - RFC 850（两位年份展开成 19xx）
  [Rakuest] ok 3 - asctime 格式
  [Rakuest] ok 4 - 省略星期
  [Rakuest] ok 5 - 时区偏移被忽略（按 UTC）
  [Rakuest] ok 6 - 不存在的日期判失败
  [Rakuest] ok 7 - 乱七八糟的串判失败
  [Rakuest] ok 8 - 空串判失败
  [Rakuest] ok 9 - 日超出范围判失败
  [Rakuest] ok 10 - 小时超出范围判失败
  [Rakuest] ok 11 - Path=/ 匹配所有路径
  [Rakuest] ok 12 - 根路径也匹配
  [Rakuest] ok 13 - 域名不匹配不发送
  [Rakuest] ok 14 - Path 前缀匹配
  [Rakuest] ok 15 - Path 不匹配不发送
  [Rakuest] ok 16 - Secure 不发给 http
  [Rakuest] ok 17 - Secure 发给 https
  [Rakuest] ok 18 - Domain 后缀匹配
  [Rakuest] ok 19 - Domain 不匹配
  [Rakuest] ok 20 - 多个 cookie
  [Rakuest] ok 21 - Max-Age=0 立即过期
  [Rakuest] ok 22 - 未来的 Expires 保留
  [Rakuest] ok 23 - 过去的 Expires 立即失效
  [Rakuest] ok 24 - 登出前有 cookie
  [Rakuest] ok 25 - Expires 删除 cookie
  [Rakuest] ok 26 - Max-Age 压过 Expires
  [Rakuest] ok 27 - 非法 Max-Age 被忽略，回落 Expires
  [Rakuest] ok 28 - 无法解析的 Expires 当会话 cookie
  [Rakuest] ok 29 - Domain=com 不会被发到别的站点
  [Rakuest] ok 30 - 被拒绝的 Domain 回落成 host-only
  [Rakuest] ok 31 - Domain 前导点被剥掉
  [Rakuest] ok 32 - IP 地址拒绝后缀匹配，回落 host-only
  [Rakuest] ok 33 - IP 后缀不匹配
  [Rakuest] ok 34 - 非法 Path 回落默认路径
  [Rakuest] ok 35 - 默认路径不覆盖别处
  [Rakuest] ok 36 - 没有等号的 Set-Cookie 被丢弃
  [Rakuest] ok 37 - 路径长的先发
  [Rakuest] 1..37
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/05-client.rakutest
  [Rakuest] ok 1 - GET 成功
  [Rakuest] ok 2 - base-url 拼接
  [Rakuest] ok 3 - 跟随 302
  [Rakuest] ok 4 - 两跳
  [Rakuest] ok 5 - 第二跳 URL
  [Rakuest] ok 6 - 303 → GET
  [Rakuest] ok 7 - 303 丢 body
  [Rakuest] ok 8 - follow=False 返回 302
  [Rakuest] ok 9 - 只发一跳
  [Rakuest] ok 10 - 单次 follow=False 返回 302
  [Rakuest] ok 11 - 单次 follow=False 只发一跳
  [Rakuest] ok 12 - 下一次请求恢复默认跟随
  [Rakuest] ok 13 - 恢复后走两跳
  [Rakuest] # Subtest: 单次 max-redirects 生效
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TooManyRedirects)
  [Rakuest] ok 14 - 单次 max-redirects 生效
  [Rakuest] ok 15 - max-redirects=0 等价于不跟随
  [Rakuest] ok 16 - max-redirects=0 只发一跳
  [Rakuest] # Subtest: 超过上限抛错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TooManyRedirects)
  [Rakuest] ok 17 - 超过上限抛错
  [Rakuest] ok 18 - 重试后成功
  [Rakuest] ok 19 - 重试两次
  [Rakuest] # Subtest: 不重试直接抛
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::TransportError)
  [Rakuest] ok 20 - 不重试直接抛
  [Rakuest] ok 21 - 自动发送 cookie
  [Rakuest] ok 22 - bearer 认证
  [Rakuest] ok 23 - basic 认证
  [Rakuest] # Subtest: h3 被拒绝
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedCapability)
  [Rakuest] ok 24 - h3 被拒绝
  [Rakuest] ok 25 - 被拒绝时不发请求
  [Rakuest] # Subtest: ftp 无后端
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedScheme)
  [Rakuest] ok 26 - ftp 无后端
  [Rakuest] ok 27 - json 序列化
  [Rakuest] ok 28 - json content-type
  [Rakuest] ok 29 - form 编码
  [Rakuest] ok 30 - form content-type
  [Rakuest] ok 31 - 查询基础 URL
  [Rakuest] ok 32 - 查询参数合并
  [Rakuest] ok 33 - 头合并
  [Rakuest] ok 34 - 默认 UA
  [Rakuest] ok 35 - 4xx 是普通响应
  [Rakuest] # Subtest: 缺 base-url 抛错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest] ok 36 - 缺 base-url 抛错
  [Rakuest] 1..36
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/06-cro-transport.rakutest
  [Rakuest] ok 1 - 能力集
  [Rakuest] ok 2 - 支持 http2
  [Rakuest] ok 3 - 不支持 http3
  [Rakuest] 1..3
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/07-tls.rakutest
  [Rakuest] # Subtest: insecure 优先于一切
  [Rakuest]     1..2
  [Rakuest]     ok 1 - insecure 为真
  [Rakuest]     ok 2 - insecure 时不再传 ca-file
  [Rakuest] ok 1 - insecure 优先于一切
  [Rakuest] # Subtest: 显式 ca-file
  [Rakuest]     1..2
  [Rakuest]     ok 1 - ca-file 原样透传
  [Rakuest]     ok 2 - 没有开 insecure
  [Rakuest] ok 2 - 显式 ca-file
  [Rakuest] # Subtest: 显式 ca-path
  [Rakuest]     1..1
  [Rakuest]     ok 1 - ca-path 原样透传
  [Rakuest] ok 3 - 显式 ca-path
  [Rakuest] # Subtest: auto-ca 关闭且无显式配置时什么都不指定
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 空 Hash = 让 OpenSSL 用默认行为
  [Rakuest] ok 4 - auto-ca 关闭且无显式配置时什么都不指定
  [Rakuest] # Subtest: auto-ca 能探测到 bundle（有就校验，没有就跳过）
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 探测到的 bundle 被采纳
  [Rakuest] ok 5 - auto-ca 能探测到 bundle（有就校验，没有就跳过）
  [Rakuest] # Subtest: RAKUEST_CA_FILE 环境变量优先
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 环境变量指向的文件被采用
  [Rakuest] ok 6 - RAKUEST_CA_FILE 环境变量优先
  [Rakuest] # Subtest: Transport::Cro 收下 ca 并不丢字段
  [Rakuest]     1..2
  [Rakuest]     ok 1 - ca 保存在后端
  [Rakuest]     ok 2 - 能力集合不受影响
  [Rakuest] ok 7 - Transport::Cro 收下 ca 并不丢字段
  [Rakuest] # Subtest: HTTPS + 代理：拒绝而不是明文外发
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 没有拿到响应
  [Rakuest]     ok 2 - 抛 ProxyUnsupported
  [Rakuest]     ok 3 - 消息里说明了原因
  [Rakuest]     ok 4 - NO_PROXY 生效后不再以代理为由拒绝
  [Rakuest] ok 8 - HTTPS + 代理：拒绝而不是明文外发
  [Rakuest] # Subtest: 证书校验失败时给出可操作提示
  [Rakuest]     1..10
  [Rakuest]     ok 1 - 没有 bundle 时点名这一点
  [Rakuest]     ok 2 - 给出 Windows 上具体该指哪个文件
  [Rakuest]     ok 3 - 给出临时绕过办法
  [Rakuest]     ok 4 - 有 bundle 还失败时怀疑证书链
  [Rakuest]     ok 5 - 自签名单独说明（不是「缺中间证书」）
  [Rakuest]     ok 6 - 过期单独提示对时
  [Rakuest]     ok 7 - 普通错误不挂提示
  [Rakuest]     ok 8 - 本地化的错误文字也能给出提示（按错误码判定）
  [Rakuest]     ok 9 - 提示内容是可操作的那种
  [Rakuest]     ok 10 - 中文「已过期」按文字识别
  [Rakuest] ok 9 - 证书校验失败时给出可操作提示
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/08-encoding.rakutest
  [Rakuest] # Subtest: encoding 归一化
  [Rakuest]     1..6
  [Rakuest]     ok 1 - 大小写
  [Rakuest]     ok 2 - x-gzip 别名
  [Rakuest]     ok 3 - identity 视为未编码
  [Rakuest]     ok 4 - 空
  [Rakuest]     ok 5 - deflate 支持
  [Rakuest]     ok 6 - br 不支持（诚实报告）
  [Rakuest] ok 1 - encoding 归一化
  [Rakuest] # Subtest: gzip 往返
  [Rakuest]     1..3
  [Rakuest]     ok 1 - gzip magic 正确
  [Rakuest]     ok 2 - 解压系统生成的基准字节
  [Rakuest]     ok 3 - 自己压的也能解
  [Rakuest] ok 2 - gzip 往返
  [Rakuest] # Subtest: deflate 两种解释都认
  [Rakuest]     1..3
  [Rakuest]     ok 1 - zlib 容器（基准字节）
  [Rakuest]     ok 2 - 裸 deflate（基准字节）
  [Rakuest]     ok 3 - 自己压的 zlib 容器
  [Rakuest] ok 3 - deflate 两种解释都认
  [Rakuest] # Subtest: 不认识的编码要报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有返回值
  [Rakuest]     ok 2 - 抛 ContentEncoding
  [Rakuest] ok 4 - 不认识的编码要报错
  [Rakuest] # Subtest: 门面自动解压并清理头
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 正文已解压
  [Rakuest]     ok 2 - content-encoding 已移除
  [Rakuest]     ok 3 - content-length 已移除（旧值不再成立）
  [Rakuest]     ok 4 - content-type 保留
  [Rakuest]     ok 5 - 自动发 Accept-Encoding
  [Rakuest] ok 5 - 门面自动解压并清理头
  [Rakuest] # Subtest: compress => False 时不协商也不解压
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 不发 Accept-Encoding
  [Rakuest]     ok 2 - 原样保留头
  [Rakuest]     ok 3 - 正文是原始 gzip 字节
  [Rakuest] ok 6 - compress => False 时不协商也不解压
  [Rakuest] # Subtest: 调用方自己指定 Accept-Encoding 时不覆盖
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 保留调用方的值
  [Rakuest]     ok 2 - 其它默认头照常
  [Rakuest] ok 7 - 调用方自己指定 Accept-Encoding 时不覆盖
  [Rakuest] # Subtest: 流式请求不协商编码
  [Rakuest]     1..1
  [Rakuest]     ok 1 - download 不要求压缩
  [Rakuest] ok 8 - 流式请求不协商编码
  [Rakuest] # Subtest: 单次 compress => False 覆盖客户端设置
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 这次不发 Accept-Encoding
  [Rakuest]     ok 2 - 也不解压
  [Rakuest] ok 9 - 单次 compress => False 覆盖客户端设置
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/09-curl.rakutest
  [Rakuest] 1..7
  [Rakuest] # Subtest: 原生库探测
  [Rakuest]     1..3
  [Rakuest]     ok 1 - libcurl 可用
  [Rakuest]     ok 2 - 可用时没有失败原因
  [Rakuest]     ok 3 - 版本串形如 libcurl/8.21.0
  [Rakuest] ok 1 - 原生库探测
  [Rakuest] # Subtest: 能力集合
  [Rakuest]     1..4
  [Rakuest]     ok 1 - capabilities 返回 Set
  [Rakuest]     ok 2 - 能力名全是字符串
  [Rakuest]     ok 3 - 至少支持 HTTP/1.1
  [Rakuest]     ok 4 - 协议族里有 http
  [Rakuest] ok 2 - 能力集合
  [Rakuest] # Subtest: 请求头链表：字段顺序与结尾
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 三个节点
  [Rakuest]     ok 2 - head 有地址
  [Rakuest]     ok 3 - 第 0 行内容正确
  [Rakuest]     ok 4 - 最后一行内容正确
  [Rakuest]     ok 5 - 末节点 next 为 NULL
  [Rakuest] ok 3 - 请求头链表：字段顺序与结尾
  [Rakuest] # Subtest: 请求头链表：UTF-8 头值不被截断
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 按 UTF-8 编码写入并原样读回
  [Rakuest]     ok 2 - 空链表 head 未定义（不设 HTTPHEADER）
  [Rakuest] ok 4 - 请求头链表：UTF-8 头值不被截断
  [Rakuest] # Subtest: 不支持的 HTTP 版本在门面就被挡下
  [Rakuest]     ok 1 - # SKIP 当前 libcurl 带 HTTP/2，构造不出该场景
  [Rakuest]     1..1
  [Rakuest] ok 5 - 不支持的 HTTP 版本在门面就被挡下
  [Rakuest] # Subtest: 传输失败翻译成 Rakuest 异常
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出了异常
  [Rakuest]     ok 2 - 类型是 TransportError（超时是其子类）
  [Rakuest] ok 6 - 传输失败翻译成 Rakuest 异常
  [Rakuest] # Subtest: GBK 响应头不让请求失败
  [Rakuest]     1..4
  [Rakuest]     ok 1 - GBK 头不影响响应解析
  [Rakuest]     ok 2 - 正文照常拿到
  [Rakuest]     ok 3 - 头没被丢掉
  [Rakuest]     ok 4 - 头值没被截断
  [Rakuest] ok 7 - GBK 响应头不让请求失败
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/10-stream.rakutest
  [Rakuest] ok 1 - 流式响应状态正常
  [Rakuest] ok 2 - Response 带 Supply 而不是整块 Blob
  [Rakuest] ok 3 - 流式响应不在内存里攒正文
  [Rakuest] ok 4 - 流式收到完整正文
  [Rakuest] ok 5 - 分多块到达（不是一次性兜底）
  [Rakuest] ok 6 - download 状态正常
  [Rakuest] ok 7 - download 落盘大小正确
  [Rakuest] ok 8 - download 内容正确
  [Rakuest] ok 9 - 非流式响应没有 Supply
  [Rakuest] ok 10 - 非流式响应正文照常可读
  [Rakuest] ok 11 - 非流式保留 content-length
  [Rakuest] ok 12 - 流式响应就绪
  [Rakuest] ok 13 - 流式不协商 Content-Encoding
  [Rakuest] ok 14 - 断流时消费方拿到异常
  [Rakuest] ok 15 - 异常仍是 TransportError（没被 react 吞成 AdHoc）
  [Rakuest] ok 16 - 204 也是正常 Response
  [Rakuest] ok 17 - 204 的流是空的
  [Rakuest] 1..17
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/11-body-stream.rakutest
  [Rakuest] # Subtest: Stream 拉取语义
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 字节串长度已知
  [Rakuest]     ok 2 - read(4) 给出前 4 个字节
  [Rakuest]     ok 3 - 下一次接着往下给
  [Rakuest]     ok 4 - 要的多于剩余时只给剩下的
  [Rakuest]     ok 5 - 读完之后返回「空」（类型对象）而不是空 Blob
  [Rakuest]     ok 6 - 每次 read 不超过要求的字节数
  [Rakuest]     ok 7 - 可重放：replay 出来的是新的一份
  [Rakuest] ok 1 - Stream 拉取语义
  [Rakuest] # Subtest: 重放与不可重放
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 字节串可重放
  [Rakuest]     # Subtest: Supply 不能重放（只能发一次）
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest::BodyReplay)
  [Rakuest]     ok 2 - Supply 不能重放（只能发一次）
  [Rakuest] ok 2 - 重放与不可重放
  [Rakuest] # Subtest: to-body-stream 收编各种来源
  [Rakuest]     1..5
  [Rakuest]     ok 1 - Blob → Stream
  [Rakuest]     ok 2 - Supply → Stream
  [Rakuest]     ok 3 - 路径 → Stream，长度取自文件大小
  [Rakuest]     ok 4 - 路径 → Stream，能读出内容
  [Rakuest]     # Subtest: 不认识的类型给出明确报错
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest]     ok 5 - 不认识的类型给出明确报错
  [Rakuest] ok 3 - to-body-stream 收编各种来源
  [Rakuest] # Subtest: 请求体种类互斥
  [Rakuest]     1..1
  [Rakuest]     # Subtest: json 与 body-stream 不能同时给
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest)
  [Rakuest]     ok 1 - json 与 body-stream 不能同时给
  [Rakuest] ok 4 - 请求体种类互斥
  [Rakuest] ok 5 - 路径上传成功
  [Rakuest] ok 6 - 方法是 POST
  [Rakuest] ok 7 - 长度已知时不走 chunked
  [Rakuest] ok 8 - 按文件大小发 Content-Length
  [Rakuest] ok 9 - 服务端收到的字节数一致
  [Rakuest] ok 10 - 服务端收到的内容逐字节一致（300KB）
  [Rakuest] ok 11 - 默认 content-type
  [Rakuest] ok 12 - 抑制了 Expect: 100-continue（省一个 RTT）
  [Rakuest] ok 13 - Supply 上传成功
  [Rakuest] ok 14 - 长度未知时走 chunked
  [Rakuest] ok 15 - 不发 Content-Length
  [Rakuest] ok 16 - Transfer-Encoding 正确
  [Rakuest] ok 17 - 真的分了多块（不是一块兜底）
  [Rakuest] ok 18 - 正文逐字节一致
  [Rakuest] ok 19 - 方法照传
  [Rakuest] ok 20 - content-type 可覆盖
  [Rakuest] ok 21 - IO::Handle 也能当请求体
  [Rakuest] ok 22 - 调用方给进来的句柄没被我们关掉（还能读到末尾）
  [Rakuest] ok 23 - 307 之后拿到最终响应
  [Rakuest] ok 24 - 两跳都到了
  [Rakuest] ok 25 - 第二跳重发了完整请求体（路径可重开）
  [Rakuest] ok 26 - 第二跳内容和第一跳一致
  [Rakuest] # Subtest: Supply 请求体无法重发时给出明确错误（而不是悄悄发空体）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - code dies
  [Rakuest]     ok 2 - right exception type (Rakuest::Error::X::Rakuest::BodyReplay)
  [Rakuest] ok 27 - Supply 请求体无法重发时给出明确错误（而不是悄悄发空体）
  [Rakuest] 1..27
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/12-pool.rakutest
  [Rakuest] # Subtest: 默认复用连接
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 第 3 个请求成功
  [Rakuest]     ok 4 - 3 个请求只建了 1 条连接
  [Rakuest]     ok 5 - 服务器收到 3 个请求
  [Rakuest]     ok 6 - 空闲句柄回到池里
  [Rakuest]     ok 7 - 关闭客户端后池子清空
  [Rakuest] ok 1 - 默认复用连接
  [Rakuest] # Subtest: 串行请求之间不抖动
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 前两个请求共用一条连接
  [Rakuest]     ok 4 - 第 1 个请求成功
  [Rakuest]     ok 5 - 第 2 个请求成功
  [Rakuest]     ok 6 - 再来两个请求还是一条连接
  [Rakuest]     ok 7 - 总共 4 个请求
  [Rakuest] ok 2 - 串行请求之间不抖动
  [Rakuest] # Subtest: 关掉复用就是每个请求一条连接
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 第 3 个请求成功
  [Rakuest]     ok 4 - 3 个请求 3 条连接
  [Rakuest]     ok 5 - 不复用时池子永远是空的
  [Rakuest] ok 3 - 关掉复用就是每个请求一条连接
  [Rakuest] # Subtest: max-idle-connections => 0 等价于不复用
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 第 1 个请求成功
  [Rakuest]     ok 2 - 第 2 个请求成功
  [Rakuest]     ok 3 - 每个请求各建一条连接
  [Rakuest]     ok 4 - 池子是空的
  [Rakuest] ok 4 - max-idle-connections => 0 等价于不复用
  [Rakuest] # Subtest: 池子上限：空闲句柄不会无限堆积
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 池子不超过上限
  [Rakuest]     ok 2 - 数量合理
  [Rakuest] ok 5 - 池子上限：空闲句柄不会无限堆积
  [Rakuest] # Subtest: 桶的 key：scheme://host:port
  [Rakuest]     1..4
  [Rakuest]     ok 1 - scheme / host 小写化，显式端口照抄
  [Rakuest]     ok 2 - https 补默认端口 443，和显式 :443 落同一个桶
  [Rakuest]     ok 3 - 显式 :443 与省略等价
  [Rakuest]     ok 4 - 解析不了的走兜底桶
  [Rakuest] ok 6 - 桶的 key：scheme://host:port
  [Rakuest] # Subtest: 不同 host 各自成桶，互不挤占
  [Rakuest]     1..10
  [Rakuest]     ok 1 - 访问 A 成功
  [Rakuest]     ok 2 - 访问 B 成功
  [Rakuest]     ok 3 - 两个 host 各留一个句柄
  [Rakuest]     ok 4 - 池里正好是 A、B 两个桶
  [Rakuest]     ok 5 - A 桶里有 1 个
  [Rakuest]     ok 6 - B 桶里有 1 个
  [Rakuest]     ok 7 - 再访问 A 还是 1 条连接
  [Rakuest]     ok 8 - 再访问 B 也还是 1 条连接
  [Rakuest]     ok 9 - A 服务器收到 2 个请求
  [Rakuest]     ok 10 - B 服务器收到 2 个请求
  [Rakuest] ok 7 - 不同 host 各自成桶，互不挤占
  [Rakuest] # Subtest: max-idle-connections 是 per-host 额度
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 4 个并发请求都成功
  [Rakuest]     ok 2 - A 桶 1 个（自己的一份）
  [Rakuest]     ok 3 - B 桶 1 个（没被 A 挤掉）
  [Rakuest]     ok 4 - 总量 = 两个桶之和
  [Rakuest]     ok 5 - 两个桶都在
  [Rakuest] ok 8 - max-idle-connections 是 per-host 额度
  [Rakuest] # Subtest: max-host-pools 按 LRU 整桶回收
  [Rakuest]     1..6
  [Rakuest]     ok 1 - A 成功
  [Rakuest]     ok 2 - 只有 A 一个桶
  [Rakuest]     ok 3 - B 成功
  [Rakuest]     ok 4 - 超过桶上限，A 的整桶被回收
  [Rakuest]     ok 5 - 留下的是最近用过的 B
  [Rakuest]     ok 6 - A 还能用（重新建连）
  [Rakuest] ok 9 - max-host-pools 按 LRU 整桶回收
  [Rakuest] 1..9
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/13-protocols.rakutest
  [Rakuest] # Subtest: 能力集合里有非 HTTP 协议
  [Rakuest]     1..3
  [Rakuest]     ok 1 - http
  [Rakuest]     ok 2 - file（本地文件）
  [Rakuest]     ok 3 - ftp
  [Rakuest] ok 1 - 能力集合里有非 HTTP 协议
  [Rakuest] # Subtest: file:// 读本地文件
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 非 HTTP 协议成功时统一报 200
  [Rakuest]     ok 2 - is-success 因此有意义（0 会让它永远是假）
  [Rakuest]     ok 3 - 内容正确
  [Rakuest]     ok 4 - 拿到字节
  [Rakuest] ok 2 - file:// 读本地文件
  [Rakuest] # Subtest: file:// 读不存在的文件
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出异常
  [Rakuest]     ok 2 - 是 TransportError（不是进程崩溃 / 空响应）
  [Rakuest] ok 3 - file:// 读不存在的文件
  [Rakuest] # Subtest: ftp:// 下载
  [Rakuest]     1..4
  [Rakuest]     ok 1 - FTP 传输成功统一报 200
  [Rakuest]     ok 2 - 正文逐字节一致
  [Rakuest]     ok 3 - 两行都拿到了
  [Rakuest]     ok 4 - is-success 成立
  [Rakuest] ok 4 - ftp:// 下载
  [Rakuest] # Subtest: ftp:// 文件不存在
  [Rakuest]     1..1
  [Rakuest]     ok 1 - FTP 550 变成 TransportError
  [Rakuest] ok 5 - ftp:// 文件不存在
  [Rakuest] # Subtest: scheme 没有映射后端时给出明确错误
  [Rakuest]     1..1
  [Rakuest]     # Subtest: 默认只认 http/https，其它 scheme 要显式映射
  [Rakuest]         1..2
  [Rakuest]         ok 1 - code dies
  [Rakuest]         ok 2 - right exception type (Rakuest::Error::X::Rakuest::UnsupportedScheme)
  [Rakuest]     ok 1 - 默认只认 http/https，其它 scheme 要显式映射
  [Rakuest] ok 6 - scheme 没有映射后端时给出明确错误
  [Rakuest] 1..6
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/14-loading.rakutest
  [Rakuest] ok 1 - 能同时加载：use Rakuest; use Rakuest::Error; say q[ok]
  [Rakuest] ok 2 - 输出正常：use Rakuest; use Rakuest::Error; say q[ok]
  [Rakuest] ok 3 - 能同时加载：use Rakuest; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 4 - 输出正常：use Rakuest; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 5 - 能同时加载：use Rakuest; use Rakuest::Transport::Cro; say q[ok]
  [Rakuest] ok 6 - 输出正常：use Rakuest; use Rakuest::Transport::Cro; say q[ok]
  [Rakuest] ok 7 - 能同时加载：use Rakuest; use Rakuest::Transport::Curl; use Rakuest::Error; say q[ok]
  [Rakuest] ok 8 - 输出正常：use Rakuest; use Rakuest::Transport::Curl; use Rakuest::Error; say q[ok]
  [Rakuest] ok 9 - 能同时加载：use Rakuest; use Rakuest::Body; use Rakuest::Error; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 10 - 输出正常：use Rakuest; use Rakuest::Body; use Rakuest::Error; use Rakuest::Transport::Curl; say q[ok]
  [Rakuest] ok 11 - `use Rakuest` 直接带来 X::Rakuest
  [Rakuest] ok 12 - 子类顺着基类的 stash 解析得到
  [Rakuest] ok 13 - when X::Rakuest 能接住子类
  [Rakuest] ok 14 - `use Rakuest::Error` 不遮蔽 Rakuest 包
  [Rakuest] not ok 15 - `Rakuest` 仍是个包，没被异常类顶掉
  [Rakuest] # Failed test '`Rakuest` 仍是个包，没被异常类顶掉'
  [Rakuest] # at t/14-loading.rakutest line 66
  [Rakuest] # expected: 'Perl6::Metamodel::PackageHOW'
  [Rakuest] #      got: 'Metamodel::PackageHOW'
  [Rakuest] 1..15
  [Rakuest] # You failed 1 test of 15
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/15-concurrency.rakutest
  [Rakuest] # Subtest: 并发请求共享一个 Client / 一个 cookie 罐
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - N 个响应都回来了
  [Rakuest]     ok 3 - 全部 200
  [Rakuest]     ok 4 - cookie 一个都没丢（罐子的读改写是原子的）
  [Rakuest]     ok 5 - 回发时 N 个 cookie 都在
  [Rakuest] ok 1 - 并发请求共享一个 Client / 一个 cookie 罐
  [Rakuest] # Subtest: CookieJar 直接被多线程读写
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 640 条写入一条不少
  [Rakuest]     ok 2 - 读出来也一条不少
  [Rakuest] ok 2 - CookieJar 直接被多线程读写
  [Rakuest] 1..2
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/16-history.rakutest
  [Rakuest] # Subtest: 跟随重定向时 history 记下每一跳
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - 最终是 200
  [Rakuest]     ok 3 - 拿到最后一跳的正文
  [Rakuest]     ok 4 - history 有 2 条
  [Rakuest]     ok 5 - 按发生顺序记（老的在前）
  [Rakuest]     ok 6 - 第一跳的 url 是 /a
  [Rakuest]     ok 7 - 第二跳的 url 是 /b
  [Rakuest]     ok 8 - self 的 url 是最后一跳 /c
  [Rakuest]     ok 9 - history 里的条目自己也是普通 Response
  [Rakuest] ok 1 - 跟随重定向时 history 记下每一跳
  [Rakuest] # Subtest: 不跟随：history 为空，但响应就是那一跳
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 测试服务器起来了
  [Rakuest]     ok 2 - 没跟，直接拿到 302
  [Rakuest]     ok 3 - 没跟过任何一跳，history 是空的
  [Rakuest]     ok 4 - Location 还在，调用方自己决定去哪
  [Rakuest] ok 2 - 不跟随：history 为空，但响应就是那一跳
  [Rakuest] # Subtest: 单跳链：history 是空表（不是 Nil）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有重定向就没有 history
  [Rakuest]     ok 2 - history 永远是列表，`»` 和 `.elems` 都能直接用
  [Rakuest] ok 3 - 单跳链：history 是空表（不是 Nil）
  [Rakuest] 1..3
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/17-retry.rakutest
  [Rakuest] # Subtest: 429 + Retry-After: 0 —— 立刻重发
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 重试后拿到 200
  [Rakuest]     ok 2 - 正文是第二次的
  [Rakuest]     ok 3 - 重试不算重定向，history 还是空的
  [Rakuest] ok 1 - 429 + Retry-After: 0 —— 立刻重发
  [Rakuest] # Subtest: 503 没有 Retry-After —— 按自己的退避重试
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 503 也在默认的 retry-status 里，重试成功
  [Rakuest]     ok 2 - 不含重定向记录
  [Rakuest] ok 2 - 503 没有 Retry-After —— 按自己的退避重试
  [Rakuest] # Subtest: 404 不重试（别把流量放大）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 404 原样交回
  [Rakuest]     ok 2 - 只发了一次（重试只给 429/503）
  [Rakuest] ok 3 - 404 不重试（别把流量放大）
  [Rakuest] # Subtest: retry-status => set() 关掉状态码重试
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 关掉之后 429 就是最终结果
  [Rakuest]     ok 2 - 只发了一次
  [Rakuest] ok 4 - retry-status => set() 关掉状态码重试
  [Rakuest] # Subtest: Retry-After 被 max-retry-delay 截断
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 仍然重试成功
  [Rakuest]     ok 2 - 没有真的干等 30 秒（实际 0.2s）
  [Rakuest] ok 5 - Retry-After 被 max-retry-delay 截断
  [Rakuest] # Subtest: Retry-After 用 HTTP-date 写（过去的时刻）
  [Rakuest]     1..2
  [Rakuest]     ok 1 - HTTP-date 形式的 Retry-After 也能解析
  [Rakuest]     ok 2 - 按负数处理、没真等到那个时刻（实际 0.1s）
  [Rakuest] ok 6 - Retry-After 用 HTTP-date 写（过去的时刻）
  [Rakuest] # Subtest: 读空闲超时：服务端接了连接不发数据
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 抛出 Timeout（不是傻等）
  [Rakuest]     ok 2 - 在 1s 就断了（服务端要装死 3s）
  [Rakuest] ok 7 - 读空闲超时：服务端接了连接不发数据
  [Rakuest] # Subtest: read-timeout 不能误伤正常请求
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 正常请求照样成功
  [Rakuest]     ok 2 - 正文完整
  [Rakuest] ok 8 - read-timeout 不能误伤正常请求
  [Rakuest] 1..8
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/18-multipart.rakutest
  [Rakuest] # Subtest: 组装出的字节与 RFC 格式逐字节相符
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 两个部件
  [Rakuest]     ok 2 - content-type 带边界
  [Rakuest]     ok 3 - 长度已知（能发 Content-Length）
  [Rakuest]     ok 4 - 由路径与字符串组成 → 可重放
  [Rakuest]     ok 5 - 整条流与手写格式完全一致
  [Rakuest]     ok 6 - 按 7 字节批量读，拼起来一样
  [Rakuest]     ok 7 - 重放后内容完整
  [Rakuest]     ok 8 - 有未知长度的部件 → 整体长度未知
  [Rakuest]     ok 9 - 整体也不可重放
  [Rakuest] ok 1 - 组装出的字节与 RFC 格式逐字节相符
  [Rakuest] # Subtest: cro 后端：files + data（README 那种写法）
  [Rakuest]     1..9
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - content-type 是 multipart 且带边界
  [Rakuest]     ok 3 - 两个文本字段 + 一个文件，共 3 个部件
  [Rakuest]     ok 4 - 文本字段 note
  [Rakuest]     ok 5 - 文本字段 tag
  [Rakuest]     ok 6 - 文件部件的 disposition
  [Rakuest]     ok 7 - 文件部件带 content-type
  [Rakuest]     ok 8 - 文件字节数一个不差（300KB）
  [Rakuest]     ok 9 - 文件内容逐字节一致
  [Rakuest] ok 2 - cro 后端：files + data（README 那种写法）
  [Rakuest] # Subtest: curl 后端：同一份表单，结果与 cro 一致
  [Rakuest]     1..6
  [Rakuest]     ok 1 - curl 后端也能上传
  [Rakuest]     ok 2 - 两个部件
  [Rakuest]     ok 3 - 文本字段
  [Rakuest]     ok 4 - 文件部件
  [Rakuest]     ok 5 - 字节数一致
  [Rakuest]     ok 6 - 内容逐字节一致
  [Rakuest] ok 3 - curl 后端：同一份表单，结果与 cro 一致
  [Rakuest] # Subtest: files 的值可以是句柄 / Blob / 流
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 三种来源一起传
  [Rakuest]     ok 2 - 三个部件
  [Rakuest]     ok 3 - IO::Handle 的内容
  [Rakuest]     ok 4 - Blob 的内容
  [Rakuest]     ok 5 - Supply 的内容
  [Rakuest] ok 4 - files 的值可以是句柄 / Blob / 流
  [Rakuest] # Subtest: 长度未知的部件走 chunked
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 长度未知 → Transfer-Encoding: chunked
  [Rakuest]     ok 3 - 内容仍然完整
  [Rakuest] ok 5 - 长度未知的部件走 chunked
  [Rakuest] # Subtest: 307 重放：两跳都收到完整正文
  [Rakuest]     1..5
  [Rakuest]     ok 1 - 跟完 307 拿到 200
  [Rakuest]     ok 2 - history 里有第一跳
  [Rakuest]     ok 3 - 服务端收到两次请求
  [Rakuest]     ok 4 - 两跳正文长度一致（重放没丢字节）
  [Rakuest]     ok 5 - 两跳正文逐字节一致
  [Rakuest] ok 6 - 307 重放：两跳都收到完整正文
  [Rakuest] # Subtest: 明显的误用要有明确报错
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 文件不存在 → X::Rakuest
  [Rakuest]     ok 2 - 报错里带路径
  [Rakuest]     ok 3 - data 单独用却给 Hash → 报错
  [Rakuest]     ok 4 - json + data 仍然互斥
  [Rakuest] ok 7 - 明显的误用要有明确报错
  [Rakuest] 1..7
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/19-progress.rakutest
  [Rakuest] # Subtest: Curl：上传进度按块上报，终点正好是总长
  [Rakuest]     1..6
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 服务端收到的字节数一致
  [Rakuest]     ok 3 - 有 5 个上传进度事件
  [Rakuest]     ok 4 - done 单调不减（不会倒退）
  [Rakuest]     ok 5 - 最后一个事件 done = 总字节
  [Rakuest]     ok 6 - total 也等于总字节，complete 为真
  [Rakuest] ok 1 - Curl：上传进度按块上报，终点正好是总长
  [Rakuest] # Subtest: Curl：整块响应也有下载进度
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 正文完整
  [Rakuest]     ok 2 - 有 2 个下载事件
  [Rakuest]     ok 3 - total 来自 Content-Length
  [Rakuest]     ok 4 - 最后一个事件到终点
  [Rakuest] ok 2 - Curl：整块响应也有下载进度
  [Rakuest] # Subtest: Cro：download() 的流式进度
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 落盘字节数一致
  [Rakuest]     ok 2 - 有 3 个下载事件
  [Rakuest]     ok 3 - 最后一个事件 done = 总字节
  [Rakuest]     ok 4 - complete 为真
  [Rakuest] ok 3 - Cro：download() 的流式进度
  [Rakuest] # Subtest: Cro：非流式下载也报进度（不是最后跳一下）
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 正文完整
  [Rakuest]     ok 2 - 有 2 个下载事件
  [Rakuest]     ok 3 - 累计到总字节
  [Rakuest] ok 4 - Cro：非流式下载也报进度（不是最后跳一下）
  [Rakuest] # Subtest: progress => False 关掉单次进度
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 请求照常成功
  [Rakuest]     ok 2 - 一个进度事件都没有
  [Rakuest] ok 5 - progress => False 关掉单次进度
  [Rakuest] # Subtest: Curl：长度未知（chunked）时 total 是 Nil，不编数字
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 内容完整（流式拼起来）
  [Rakuest]     ok 2 - 有 1 个下载事件
  [Rakuest]     ok 3 - 所有事件的 total 都是 Nil
  [Rakuest]     ok 4 - fraction 也是 Nil —— 不编一个假比例出来
  [Rakuest] ok 6 - Curl：长度未知（chunked）时 total 是 Nil，不编数字
  [Rakuest] # Subtest: 进度回调抛异常：请求失败，原异常回到调用点
  [Rakuest]     1..2
  [Rakuest]     ok 1 - curl 中止传输，用户看到的是自己的异常
  [Rakuest]     ok 2 - Cro 也把原异常交回来（没被包成 TransportError）
  [Rakuest] ok 7 - 进度回调抛异常：请求失败，原异常回到调用点
  [Rakuest] # Subtest: hooks：request / response / redirect
  [Rakuest]     1..7
  [Rakuest]     ok 1 - 跟完重定向拿到 200
  [Rakuest]     ok 2 - history 有一跳
  [Rakuest]     ok 3 - 两跳各一个 request 事件
  [Rakuest]     ok 4 - 两跳各一个 response 事件
  [Rakuest]     ok 5 - 一个 redirect 事件
  [Rakuest]     ok 6 - 带状态码
  [Rakuest]     ok 7 - from / to 是相邻两跳
  [Rakuest] ok 8 - hooks：request / response / redirect
  [Rakuest] # Subtest: hooks：retry 事件带 status 与 delay
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 重试之后成功
  [Rakuest]     ok 2 - 正好一个 retry 事件
  [Rakuest]     ok 3 - 带触发重试的状态码
  [Rakuest]     ok 4 - attempt / delay 都在里面（Retry-After: 0 落到 0.01s 的退避基数）
  [Rakuest] ok 9 - hooks：retry 事件带 status 与 delay
  [Rakuest] # Subtest: progress-interval 限流：别淹没回调
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 上传成功
  [Rakuest]     ok 2 - 2 个上传事件（首帧 + 末帧，中间被限流）
  [Rakuest] ok 10 - progress-interval 限流：别淹没回调
  [Rakuest] # Subtest: 未知的 hook 名在构造期就报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 拼错的事件名不会被静默忽略
  [Rakuest]     ok 2 - 错误信息里点名了那个拼错的键
  [Rakuest] ok 11 - 未知的 hook 名在构造期就报错
  [Rakuest] # Subtest: Rakuest::Progress 的算术
  [Rakuest]     1..6
  [Rakuest]     ok 1 - fraction
  [Rakuest]     ok 2 - percent
  [Rakuest]     ok 3 - rate = done / elapsed
  [Rakuest]     ok 4 - eta = 剩余 / 速度
  [Rakuest]     ok 5 - 没到终点
  [Rakuest]     ok 6 - total 未知时 fraction 是 Nil（不编一个 0）
  [Rakuest] ok 12 - Rakuest::Progress 的算术
  [Rakuest] 1..12
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/20-zlib.rakutest
  [Rakuest] # Subtest: 库可用
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 本机能加载 zlib
  [Rakuest]     ok 2 - 版本串非空（1.3.1）
  [Rakuest] ok 1 - 库可用
  [Rakuest] # Subtest: 解系统生成的真字节
  [Rakuest]     1..4
  [Rakuest]     ok 1 - gzip
  [Rakuest]     ok 2 - gzip（UTF-8）
  [Rakuest]     ok 3 - zlib 容器
  [Rakuest]     ok 4 - 裸 deflate
  [Rakuest] ok 2 - 解系统生成的真字节
  [Rakuest] # Subtest: 自压自解：三种容器 × 边界长度
  [Rakuest]     1..5
  [Rakuest]     ok 1 - gzip 往返
  [Rakuest]     ok 2 - zlib 往返
  [Rakuest]     ok 3 - raw 往返
  [Rakuest]     ok 4 - 空输入 → 空输出
  [Rakuest]     ok 5 - 300KB 逐字节一致
  [Rakuest] ok 3 - 自压自解：三种容器 × 边界长度
  [Rakuest] # Subtest: gzip 魔数与压缩率
  [Rakuest]     1..2
  [Rakuest]     ok 1 - gzip magic
  [Rakuest]     ok 2 - 确实压小了（{ $gz.elems } < { $TEXT.encode.elems }）
  [Rakuest] ok 4 - gzip 魔数与压缩率
  [Rakuest] # Subtest: 坏数据与截断数据要报错
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 垃圾字节没有返回值
  [Rakuest]     ok 2 - 抛 ContentEncoding
  [Rakuest]     ok 3 - 截断的 gzip 也要失败（不交半截正文）
  [Rakuest] ok 5 - 坏数据与截断数据要报错
  [Rakuest] # Subtest: 不认识的格式要报错
  [Rakuest]     1..2
  [Rakuest]     ok 1 - 没有返回值
  [Rakuest]     ok 2 - 抛 Rakuest 异常
  [Rakuest] ok 6 - 不认识的格式要报错
  [Rakuest] # Subtest: 反复调用不崩（GC 压力）
  [Rakuest]     1..1
  [Rakuest]     ok 1 - 40 轮压缩/解压 + 分配抖动，结果全部正确
  [Rakuest] ok 7 - 反复调用不崩（GC 压力）
  [Rakuest] 1..7
  [Rakuest] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/7eba331a9c11b447fb2b63cb3b5baae26cf27004.tar.gz t/21-util.rakutest
  [Rakuest] # Subtest: decode-lenient：UTF-8 原样通过
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 中文 UTF-8
  [Rakuest]     ok 2 - ASCII
  [Rakuest]     ok 3 - 空字节 → 空串
  [Rakuest] ok 1 - decode-lenient：UTF-8 原样通过
  [Rakuest] # Subtest: decode-lenient：不是 UTF-8 也不抛
  [Rakuest]     1..4
  [Rakuest]     ok 1 - 非 Windows 退回 latin-1
  [Rakuest]     ok 2 - 不带 :native 时不猜 ANSI
  [Rakuest]     ok 3 - 非法字节不抛
  [Rakuest]     ok 4 - 坏字节也有内容可看
  [Rakuest] ok 2 - decode-lenient：不是 UTF-8 也不抛
  [Rakuest] # Subtest: decode-lenient：响应头里的非 ASCII 文件名
  [Rakuest]     1..2
  [Rakuest]     ok 1 - UTF-8 头原样保留
  [Rakuest]     ok 2 - GBK 头不抛，还能看出是什么头
  [Rakuest] ok 3 - decode-lenient：响应头里的非 ASCII 文件名
  [Rakuest] # Subtest: locate-native-lib：找得到就用真名，找不到退回兜底
  [Rakuest]     1..3
  [Rakuest]     ok 1 - 全都不存在时退回兜底名
  [Rakuest]     ok 2 - 存在的完整路径原样返回
  [Rakuest]     ok 3 - libc.so.6 被标准库目录命中
  [Rakuest] ok 4 - locate-native-lib：找得到就用真名，找不到退回兜底
  [Rakuest] 1..4
  ===> Testing [FAIL]: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  [Rakuest] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
  ===> Install [OK] for Rakuest:ver<0.8.2>:auth<zef:skyter10086>:api<0>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 6min 14.728s
               CPU time consumed: 5min 49.227s
                     Memory peak: 1.3G (swap: 368.1M)

  ```
  </details>
* [ ] [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p607977-i627921.service; invocation ID: 6b7a9812b6c749ccb0f82d1ee80d650a
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797118619.607978.3146.421916193172/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797118619.607978.3146.421916193172/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -t -f ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -xvf ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz -C ../2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Extraction [OK]: UML::Translators to /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Testing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/01-over-classes.rakutest
  [UML::Translators] 1..7
  [UML::Translators] ok 1 - to-plant-uml-spec call
  [UML::Translators] ok 2 - to-wl-uml-spec call
  [UML::Translators] ok 3 - to-uml-spec call
  [UML::Translators] ok 4 - Expected relationships
  [UML::Translators] ok 5 - to-uml-spec call with :remove-unlinked
  [UML::Translators] ok 6 - to-uml-spec call with remove=><D>
  [UML::Translators] ok 7 - to-uml-spec call with remove=><D> has "remove D"
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/02-over-grammars.rakutest
  [UML::Translators] 1..5
  [UML::Translators] ok 1 - to-plant-uml-spec call
  [UML::Translators] ok 2 - to-wl-uml-spec call
  [UML::Translators] ok 3 - to-uml-spec call
  [UML::Translators] ok 4 - Expected role relationships
  [UML::Translators] ok 5 - Expected methods
  ===> Testing [OK] for UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  ===> Installing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  ===> Install [OK] for UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>

  1 bin/ script [to-uml-spec] installed to:
  /tmp/biYFjZmrpp/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 56.473s
               CPU time consumed: 1min 59.762s
                     Memory peak: 1G (swap: 5.5M)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p606649-i659854.service; invocation ID: 3e43b474578f4f7192c8d02277f78870
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797118503.606654.8744.414616551718/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797118503.606654.8744.414616551718/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -t -f ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -xvf ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz -C ../2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Extraction [OK]: UML::Translators to /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Testing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/01-over-classes.rakutest
  [UML::Translators] 1..7
  [UML::Translators] ok 1 - to-plant-uml-spec call
  [UML::Translators] ok 2 - to-wl-uml-spec call
  [UML::Translators] ok 3 - to-uml-spec call
  [UML::Translators] not ok 4 - Expected relationships
  [UML::Translators] # Failed test 'Expected relationships'
  [UML::Translators] # at t/01-over-classes.rakutest line 36
  [UML::Translators] # expected: 'True'
  [UML::Translators] #      got: 'False'
  [UML::Translators] ok 5 - to-uml-spec call with :remove-unlinked
  [UML::Translators] ok 6 - to-uml-spec call with remove=><D>
  [UML::Translators] ok 7 - to-uml-spec call with remove=><D> has "remove D"
  [UML::Translators] # You failed 1 test of 7
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/0858e24191f29665a2c7baab90003188cef61d66/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/02-over-grammars.rakutest
  [UML::Translators] 1..5
  [UML::Translators] ok 1 - to-plant-uml-spec call
  [UML::Translators] ok 2 - to-wl-uml-spec call
  [UML::Translators] ok 3 - to-uml-spec call
  [UML::Translators] not ok 4 - Expected role relationships
  [UML::Translators] # Failed test 'Expected role relationships'
  [UML::Translators] # at t/02-over-grammars.rakutest line 36
  [UML::Translators] # expected: 'True'
  [UML::Translators] #      got: 'False'
  [UML::Translators] not ok 5 - Expected methods
  [UML::Translators] # Failed test 'Expected methods'
  [UML::Translators] # at t/02-over-grammars.rakutest line 47
  [UML::Translators] # expected: 'True'
  [UML::Translators] #      got: 'False'
  [UML::Translators] # You failed 2 tests of 5
  ===> Testing [FAIL]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Failed to get passing tests, but continuing with --force-test
  ===> Installing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  ===> Install [OK] for UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>

  1 bin/ script [to-uml-spec] installed to:
  /home/coke/sandbox/blin/installed/UML::Translators_zef:antononcube_0.1.8_1/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 26.698s
               CPU time consumed: 25.767s
                     Memory peak: 860.8M (swap: 0B)

  ```
  </details>



| Status                    | Count |          Modules          |
| :------------------------ | :---: | :------------------------ |
| MissingDependency         |     2 | [DBIx::NamedQueries](https://raku.land/cpan:MZIESCHA/DBIx::NamedQueries) [Pakku](https://raku.land/zef:hythm/Pakku) |
| UnhandledException        |     2 | [Date::Christian::Advent](https://raku.land/zef:tbrowder/Date::Christian::Advent) [Pakku::Spec](https://raku.land/github:hythm7/Pakku::Spec) |
| InstallableButUntested    |     4 | [HTTP::Server::Async](https://raku.land/zef:raku-community-modules/HTTP::Server::Async) [IO::Socket::Async::SSL](https://raku.land/zef:raku-community-modules/IO::Socket::Async::SSL) [IRC::Client](https://raku.land/zef:lizmat/IRC::Client) [Toaster](https://raku.land//Toaster) |
| ZefFailure                |     5 | [BDD::Behave](https://raku.land/zef:gdonald/BDD::Behave) [Cro::RPC::JSON](https://raku.land/zef:vrurg/Cro::RPC::JSON) [Net::BGP](https://raku.land/zef:jmaslak/Net::BGP) [Red](https://raku.land/zef:FCO/Red) [cro](https://raku.land/zef:cro/cro) |
| Fail                      |    10 | [App::RakuDocToPDF](https://raku.land/zef:tbrowder/App::RakuDocToPDF) [PB-Lottery](https://raku.land/zef:tbrowder/PB-Lottery) [PDF::Document](https://raku.land/zef:tbrowder/PDF::Document) [Pakku::Meta](https://raku.land/github:hythm7/Pakku::Meta) [RakuPM](https://raku.land/zef:skyter10086/RakuPM) [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) [Rakuest](https://raku.land/zef:skyter10086/Rakuest) [Sparky](https://raku.land/zef:sp1983/Sparky) [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) |
| AlwaysFail                |   258 | ⋯                         |
| OK                        |   453 | ⋯                         |



This run started on 2026-12-13T01:55:49Z and finished in ≈2 hours.

<!--
Graph of bisected modules and their dependencies:

⚠ Drag'n'drop the generated output/overview.png file here! ⚠
-->
