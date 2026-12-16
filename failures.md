[Blin](https://github.com/Raku/Blin) results between 2026.11 ([cf80636](https://github.com/rakudo/rakudo/commit/cf806368ad0bc63ea56f8c44e90c5112c9b3c794)) and a4f00dea7e ([a4f00de](https://github.com/rakudo/rakudo/commit/a4f00dea7edb14d925325a9add11e9fcb1fb420c)):

* [ ] [Pakku::Meta](https://raku.land/github:hythm7/Pakku::Meta) – Fail, Bisected: [0e26b76](https://github.com/rakudo/rakudo/commit/0e26b76929e1888e0b035fb149aa4a170b2d2cf6)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1773449-i1699390.service; invocation ID: 3e8d3fd262884e7b9b0d59f4bea92406
  Press ^] three times within 1s to disconnect TTY.
  The following candidates are already installed: Pakku::Meta
  ===> Searching for: Pakku::Meta
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797463408.1773451.4837.066764965205/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797463408.1773451.4837.066764965205/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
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
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1773676/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1773676/custom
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
  /tmp/irLhAg8deq/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 57.614s
               CPU time consumed: 1min 24.903s
                     Memory peak: 1.7G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1772696-i1716066.service; invocation ID: 6d3cf47d18bb4db1b444eb02f56012ca
  Press ^] three times within 1s to disconnect TTY.
  The following candidates are already installed: Pakku::Meta
  ===> Searching for: Pakku::Meta
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797463351.1772697.6396.73516110322/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797463351.1772697.6396.73516110322/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Meta to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Testing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-ecosystem.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-precomp.rakutest
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1772846/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1772846/custom
  [Pakku] # Subtest: add to home
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - the stage moved in, not installed and precompiled again
  [Pakku]     not ok 3 - every unit was precompiled
  [Pakku]     # Failed test 'every unit was precompiled'
  [Pakku]     # at t/add-precomp.rakutest line 61
  [Pakku]     # precomp: 
  [Pakku] Failed to get the directory contents of '/tmp/pakku-add-precomp-test-1772846/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub load at t/add-precomp.rakutest line 41
  [Pakku]   in block  at t/add-precomp.rakutest line 63
  [Pakku]   in block <unit> at t/add-precomp.rakutest line 49
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-serial.rakutest
  [Pakku] ok 1 - serial add of Fixture::Bar into a custom repo
  [Pakku] ok 2 - Fixture::Bar is installed
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - bin wrapper for bar was deployed
  [Pakku] 1..4
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/archive.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cache.rakutest
  [Pakku] ok 1 - Create Pakku::Cache
  [Pakku] ok 2 - Pakku::Cache type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cmd.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/config.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/core.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/fetch.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/log.rakutest
  [Pakku] ok 1 - Create Pakku::Log
  [Pakku] ok 2 - Pakku::Log type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/meta.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/network.rakutest
  [Pakku] 1..0 # Skipped: set PAKKU_TEST_NETWORK=1 to talk to fez and REA
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/recman.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/spec.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/update.rakutest
  [Pakku] ok 1 - Fixture::Foo 0.1 and Fixture::Qux, which needs a Fixture::Foo
  [Pakku] ok 2 - update Fixture::Foo
  [Pakku] ok 3 - only Fixture::Foo was looked up, not Fixture::Qux
  [Pakku] Failed to get the directory contents of '/tmp/pakku-update-test-1773297/.raku/dist': Failed to open dir: no such file or directory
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
                 Service runtime: 45.068s
               CPU time consumed: 1min 5.086s
                     Memory peak: 1.2G (swap: 0B)

  ```
  </details>
* [ ] [Pakku::Spec](https://raku.land/github:hythm7/Pakku::Spec) – Fail, Bisected: [0e26b76](https://github.com/rakudo/rakudo/commit/0e26b76929e1888e0b035fb149aa4a170b2d2cf6)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1750902-i1779403.service; invocation ID: 455e96bf233241308055d0ac91ec3904
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Pakku::Spec
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462381.1750903.3599.4468686497494/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462381.1750903.3599.4468686497494/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Spec to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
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
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1752349/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1752349/custom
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
  /tmp/Dw31LQidV1/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 54.935s
               CPU time consumed: 2min 53.977s
                     Memory peak: 1.9G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1744026-i1798444.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Pakku::Spec
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462242.1744034.6090.29119799546/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462242.1744034.6090.29119799546/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Spec to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Testing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-ecosystem.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-precomp.rakutest
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1748718/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1748718/custom
  [Pakku] # Subtest: add to home
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - the stage moved in, not installed and precompiled again
  [Pakku]     not ok 3 - every unit was precompiled
  [Pakku]     # Failed test 'every unit was precompiled'
  [Pakku]     # at t/add-precomp.rakutest line 61
  [Pakku]     # precomp: 
  [Pakku] Failed to get the directory contents of '/tmp/pakku-add-precomp-test-1748718/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub load at t/add-precomp.rakutest line 41
  [Pakku]   in block  at t/add-precomp.rakutest line 63
  [Pakku]   in block <unit> at t/add-precomp.rakutest line 49
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-serial.rakutest
  [Pakku] ok 1 - serial add of Fixture::Bar into a custom repo
  [Pakku] ok 2 - Fixture::Bar is installed
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - bin wrapper for bar was deployed
  [Pakku] 1..4
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/archive.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cache.rakutest
  [Pakku] ok 1 - Create Pakku::Cache
  [Pakku] ok 2 - Pakku::Cache type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cmd.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/config.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/core.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/fetch.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/log.rakutest
  [Pakku] ok 1 - Create Pakku::Log
  [Pakku] ok 2 - Pakku::Log type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/meta.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/network.rakutest
  [Pakku] 1..0 # Skipped: set PAKKU_TEST_NETWORK=1 to talk to fez and REA
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/recman.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/spec.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/update.rakutest
  [Pakku] ok 1 - Fixture::Foo 0.1 and Fixture::Qux, which needs a Fixture::Foo
  [Pakku] ok 2 - update Fixture::Foo
  [Pakku] ok 3 - only Fixture::Foo was looked up, not Fixture::Qux
  [Pakku] Failed to get the directory contents of '/tmp/pakku-update-test-1750164/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub installed at t/update.rakutest line 37
  [Pakku]   in block <unit> at t/update.rakutest line 46
  ===> Testing [FAIL]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  ===> Install [OK] for Pakku:ver<chou.5>:auth<zef:hythm>:api<0>

  1 bin/ script [pakku] installed to:
  /home/coke/sandbox/blin/installed/Pakku::Spec_github:hythm7_0.0.6_0/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 2min 12.897s
               CPU time consumed: 2min 58.162s
                     Memory peak: 1.6G (swap: 0B)

  ```
  </details>
* [ ] [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1747503-i1731145.service; invocation ID: 110e111c6864448ab7509e04535cf639
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462311.1747504.2553.990362085159/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462311.1747504.2553.990362085159/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
                 Service runtime: 44.786s
               CPU time consumed: 1min 1.658s
                     Memory peak: 1.4G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1744032-i1798446.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462267.1744050.8486.77099927629/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462267.1744050.8486.77099927629/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Parsing to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master t/basic.t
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
                 Service runtime: 43.452s
               CPU time consumed: 27.088s
                     Memory peak: 1.2G (swap: 0B)

  ```
  </details>
* [ ] [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1758957-i1810438.service; invocation ID: f2de2bf85fcb4939bbf76beeee1ba85f
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462661.1758958.5199.333464906327/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462661.1758958.5199.333464906327/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
  /tmp/ZX5p5ZrNe6/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 23.151s
               CPU time consumed: 31.734s
                     Memory peak: 1.6G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1758850-i1803032.service; invocation ID: d9ecb1a52a1a4c08b73b61005847aea3
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462639.1758851.1314.0309855273435/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462639.1758851.1314.0309855273435/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Tracer to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/00-use-module.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/01-shebang.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/02-routines.t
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
                 Service runtime: 8.777s
               CPU time consumed: 9.385s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
* [ ] [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1746970-i1626097.service; invocation ID: 209153031bcb466d86efdb746dc6db10
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462291.1746971.1448.108747058392/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462291.1746971.1448.108747058392/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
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
  /tmp/MavXv6LmLb/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 41.802s
               CPU time consumed: 1min 305ms
                     Memory peak: 1G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1744041-i1733980.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1797462248.1744052.7833.004333618627/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1797462248.1744052.7833.004333618627/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -t -f ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -xvf ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz -C ../2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Extraction [OK]: UML::Translators to /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Testing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/01-over-classes.rakutest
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
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/a4f00dea7edb14d925325a9add11e9fcb1fb420c/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/02-over-grammars.rakutest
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
                 Service runtime: 29.093s
               CPU time consumed: 19.467s
                     Memory peak: 854.1M (swap: 0B)

  ```
  </details>



| Status                    | Count |          Modules          |
| :------------------------ | :---: | :------------------------ |
| InstallableButUntested    |     1 | [IO::Socket::Async::SSL](https://raku.land/zef:raku-community-modules/IO::Socket::Async::SSL) |
| Fail                      |     5 | [Pakku::Meta](https://raku.land/github:hythm7/Pakku::Meta) [Pakku::Spec](https://raku.land/github:hythm7/Pakku::Spec) [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) |
| OK                        |    43 | ⋯                         |



This run started on 2026-12-16T23:35:54Z and finished in 33 minutes.

<!--
Graph of bisected modules and their dependencies:

⚠ Drag'n'drop the generated output/overview.png file here! ⚠
-->
