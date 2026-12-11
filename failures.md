[Blin](https://github.com/Raku/Blin) results between 2026.11 ([cf80636](https://github.com/rakudo/rakudo/commit/cf806368ad0bc63ea56f8c44e90c5112c9b3c794)) and 0ee01e326d5dc3000c6767da604e64b7445671cf ([0ee01e3](https://github.com/rakudo/rakudo/commit/0ee01e326d5dc3000c6767da604e64b7445671cf)):

* [ ] [Pakku::Spec](https://raku.land/github:hythm7/Pakku::Spec) – Fail, Bisected: [0e26b76](https://github.com/rakudo/rakudo/commit/0e26b76929e1888e0b035fb149aa4a170b2d2cf6)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1181726-i1109222.service; invocation ID: e6f32bc6127c4cfab559ad6434f43221
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Pakku::Spec
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956193.1181727.7495.224611626977/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956193.1181727.7495.224611626977/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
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
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1184627/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1184627/custom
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
  /tmp/I2GxbqTTaV/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 2min 53.877s
               CPU time consumed: 4min 18.327s
                     Memory peak: 1.8G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1173981-i1194867.service; invocation ID: 6c8d0228db584daca971804747351738
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Pakku::Spec
  ===> Found: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> [via Zef::Repository::Ecosystems<fez>]
  [Pakku] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796955976.1173982.8949.760616766496/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz https://360.zef.pm/P/AK/PAKKU/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Fetching [OK]: Pakku:ver<chou.5>:auth<zef:hythm>:api<0> to /home/coke/sandbox/blin/data/zef-data/tmp/1796955976.1173982.8949.760616766496/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -t -f ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  [Pakku] Command: tar -xvf ./2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz -C ../2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Extraction [OK]: Pakku::Spec to /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz
  ===> Testing: Pakku:ver<chou.5>:auth<zef:hythm>:api<0>
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-ecosystem.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-precomp.rakutest
  [Pakku] # Subtest: add to /tmp/pakku-add-precomp-test-1178381/custom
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
  [Pakku] ok 1 - add to /tmp/pakku-add-precomp-test-1178381/custom
  [Pakku] # Subtest: add to home
  [Pakku]     ok 1 - add Fixture::Bar, with Fixture::Foo and Fixture::Qux beside each other
  [Pakku]     ok 2 - the stage moved in, not installed and precompiled again
  [Pakku]     not ok 3 - every unit was precompiled
  [Pakku]     # Failed test 'every unit was precompiled'
  [Pakku]     # at t/add-precomp.rakutest line 61
  [Pakku]     # precomp: 
  [Pakku] Failed to get the directory contents of '/tmp/pakku-add-precomp-test-1178381/.raku/dist': Failed to open dir: no such file or directory
  [Pakku]   in sub load at t/add-precomp.rakutest line 41
  [Pakku]   in block  at t/add-precomp.rakutest line 63
  [Pakku]   in block <unit> at t/add-precomp.rakutest line 49
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add-serial.rakutest
  [Pakku] ok 1 - serial add of Fixture::Bar into a custom repo
  [Pakku] ok 2 - Fixture::Bar is installed
  [Pakku] ok 3 - its dependency too
  [Pakku] ok 4 - bin wrapper for bar was deployed
  [Pakku] 1..4
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/add.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/archive.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cache.rakutest
  [Pakku] ok 1 - Create Pakku::Cache
  [Pakku] ok 2 - Pakku::Cache type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/cmd.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/config.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/core.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/fetch.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/log.rakutest
  [Pakku] ok 1 - Create Pakku::Log
  [Pakku] ok 2 - Pakku::Log type
  [Pakku] 1..2
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/meta.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/network.rakutest
  [Pakku] 1..0 # Skipped: set PAKKU_TEST_NETWORK=1 to talk to fez and REA
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/recman.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/spec.rakutest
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
  [Pakku] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2d2f60313bda02445d1d1d3e5911ac5a0c01dcda.tar.gz/dist t/update.rakutest
  [Pakku] ok 1 - Fixture::Foo 0.1 and Fixture::Qux, which needs a Fixture::Foo
  [Pakku] ok 2 - update Fixture::Foo
  [Pakku] ok 3 - only Fixture::Foo was looked up, not Fixture::Qux
  [Pakku] Failed to get the directory contents of '/tmp/pakku-update-test-1180411/.raku/dist': Failed to open dir: no such file or directory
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
                 Service runtime: 3min 16.178s
               CPU time consumed: 4min 21.320s
                     Memory peak: 1.5G (swap: 0B)

  ```
  </details>
* [ ] [OpenAPI::Schema::Validate](https://raku.land/cpan:JNTHN/OpenAPI::Schema::Validate) – Fail, Bisected: [694f7c7](https://github.com/rakudo/rakudo/commit/694f7c766b64275b51ee9a4c389173f65a969e6b)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1179767-i1185144.service; invocation ID: 574be035c300464a94c28c8aabd12566
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: OpenAPI::Schema::Validate
  ===> Found: OpenAPI::Schema::Validate:ver<1.0.7>:auth<cpan:JNTHN> [via Zef::Repository::Ecosystems<rea>]
  [OpenAPI::Schema::Validate] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956151.1179769.4363.691669381648/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/O/OpenAPI%3A%3ASchema%3A%3AValidate/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Fetching [OK]: OpenAPI::Schema::Validate:ver<1.0.7>:auth<cpan:JNTHN> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956151.1179769.4363.691669381648/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  [OpenAPI::Schema::Validate] Command: tar -t -f ./OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  [OpenAPI::Schema::Validate] Command: tar -xvf ./OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz -C ../OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Extraction [OK]: OpenAPI::Schema::Validate to /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Testing: OpenAPI::Schema::Validate:ver<1.0.7>
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/array.t
  [OpenAPI::Schema::Validate] # Subtest: Having minItems property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minItems property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxItems property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having maxItems property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having uniqueItems property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having uniqueItems property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate] ok 4 - Array below minimum length rejected
  [OpenAPI::Schema::Validate] ok 5 - Array of minimum length rejected
  [OpenAPI::Schema::Validate] ok 6 - Array of maximum length accepted
  [OpenAPI::Schema::Validate] ok 7 - Array over maximum length rejected
  [OpenAPI::Schema::Validate] ok 8 - String instead of array rejected
  [OpenAPI::Schema::Validate] ok 9 - Array with duplicates accepted
  [OpenAPI::Schema::Validate] ok 10 - Array of objects without duplicates accepted
  [OpenAPI::Schema::Validate] ok 11 - Array of objects with duplicates rejected
  [OpenAPI::Schema::Validate] ok 12 - Schema with simple type passes
  [OpenAPI::Schema::Validate] # Subtest: Incorrect array values rejected
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate] ok 13 - Incorrect array values rejected
  [OpenAPI::Schema::Validate] # Subtest: items check goes after other array checks
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'less'/
  [OpenAPI::Schema::Validate] ok 14 - items check goes after other array checks
  [OpenAPI::Schema::Validate] ok 15 - Nested array accepted
  [OpenAPI::Schema::Validate] ok 16 - Incorrect inner array rejected
  [OpenAPI::Schema::Validate] ok 17 - Incorrect outer array rejected
  [OpenAPI::Schema::Validate] # Subtest: Path is correct
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'root/items'/
  [OpenAPI::Schema::Validate] ok 18 - Path is correct
  [OpenAPI::Schema::Validate] 1..18
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/format.t
  [OpenAPI::Schema::Validate] ok 1 - Integer within range of format accepted
  [OpenAPI::Schema::Validate] ok 2 - Integer below lower bound of range rejected
  [OpenAPI::Schema::Validate] ok 3 - Integer exceeding upper bound of range rejected
  [OpenAPI::Schema::Validate] ok 4 - Valid IPv4 accepted
  [OpenAPI::Schema::Validate] ok 5 - Partial IPv4 rejected
  [OpenAPI::Schema::Validate] ok 6 - Invalid IPv4 rejected
  [OpenAPI::Schema::Validate] ok 7 - Valid IPv6 accepted
  [OpenAPI::Schema::Validate] ok 8 - Invalid IPv6 rejected
  [OpenAPI::Schema::Validate] ok 9 - Valid URI accepted
  [OpenAPI::Schema::Validate] ok 10 - Invalid URI rejected
  [OpenAPI::Schema::Validate] ok 11 - Valid JSON Pointer accepted
  [OpenAPI::Schema::Validate] ok 12 - Invalid JSON Pointer rejected
  [OpenAPI::Schema::Validate] ok 13 - Valid relative JSON Pointer accepted
  [OpenAPI::Schema::Validate] ok 14 - Invalid relative JSON Pointer rejected
  [OpenAPI::Schema::Validate] ok 15 - Valid datetime is accepted
  [OpenAPI::Schema::Validate] ok 16 - Invalid datetime rejected
  [OpenAPI::Schema::Validate] ok 17 - Valid relative time accepted
  [OpenAPI::Schema::Validate] ok 18 - Invalid relative time rejected
  [OpenAPI::Schema::Validate] ok 19 - Invalid date-time by second
  [OpenAPI::Schema::Validate] ok 20 - Invalid date-time by minute
  [OpenAPI::Schema::Validate] ok 21 - Invalid date-time by hour
  [OpenAPI::Schema::Validate] ok 22 - Invalid date-time by day
  [OpenAPI::Schema::Validate] ok 23 - Invalid date-time by February month, 1
  [OpenAPI::Schema::Validate] ok 24 - Invalid date-time by February month, 2
  [OpenAPI::Schema::Validate] ok 25 - Invalid date-time by month
  [OpenAPI::Schema::Validate] ok 26 - Invalid date-time with day 0
  [OpenAPI::Schema::Validate] ok 27 - Invalid date-time by month 0
  [OpenAPI::Schema::Validate] ok 28 - Invalid date-time with tab instead of space
  [OpenAPI::Schema::Validate] ok 29 - Valid URI Reference accepted
  [OpenAPI::Schema::Validate] ok 30 - 
  [OpenAPI::Schema::Validate] ok 31 - Valid URI Template accepted
  [OpenAPI::Schema::Validate] ok 32 - 
  [OpenAPI::Schema::Validate] ok 33 - Valid regex accepted 1
  [OpenAPI::Schema::Validate] ok 34 - Valid regex accepted 2
  [OpenAPI::Schema::Validate] ok 35 - Invalid regex rejected
  [OpenAPI::Schema::Validate] ok 36 - add-formats format accepted valid input
  [OpenAPI::Schema::Validate] ok 37 - add-formats format rejected invalid input
  [OpenAPI::Schema::Validate] ok 38 - Default int64 check is overloaded
  [OpenAPI::Schema::Validate] ok 39 - add-formats format used instead of default one
  [OpenAPI::Schema::Validate] 1..39
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/min-max-length.t
  [OpenAPI::Schema::Validate] # Subtest: Having minLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having minLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having minLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having maxLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having maxLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 4 - Having maxLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] ok 5 - String of minimum length is ok
  [OpenAPI::Schema::Validate] ok 6 - String below minimum length rejected
  [OpenAPI::Schema::Validate] ok 7 - String of maximum length is ok
  [OpenAPI::Schema::Validate] ok 8 - String over maximum length rejected
  [OpenAPI::Schema::Validate] ok 9 - String between minimum and maximum ok
  [OpenAPI::Schema::Validate] 1..9
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/modifiers.t
  [OpenAPI::Schema::Validate] ok 1 - Object that satisfies all checks accepted
  [OpenAPI::Schema::Validate] # Subtest: Throws when one of checks is failed in allOf
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'allOf/2'/
  [OpenAPI::Schema::Validate] ok 2 - Throws when one of checks is failed in allOf
  [OpenAPI::Schema::Validate] ok 3 - anyOf of object and string accepted object
  [OpenAPI::Schema::Validate] ok 4 - anyOf of object and string accepted string
  [OpenAPI::Schema::Validate] ok 5 - anyOf of object and string rejected integer
  [OpenAPI::Schema::Validate] ok 6 - oneOf accepted single-matched integer
  [OpenAPI::Schema::Validate] ok 7 - oneOf rejected string matched twice
  [OpenAPI::Schema::Validate] ok 8 - oneOf rejected object
  [OpenAPI::Schema::Validate] ok 9 - not string rejected string
  [OpenAPI::Schema::Validate] ok 10 - not string accepted integer
  [OpenAPI::Schema::Validate] ok 11 - not string accepted object
  [OpenAPI::Schema::Validate] # Subtest: Having nullable property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 12 - Having nullable property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate] ok 13 - Type object accepted when nullable is True
  [OpenAPI::Schema::Validate] ok 14 - String accepted when nullable is True
  [OpenAPI::Schema::Validate] ok 15 - String accepted when nullable is False
  [OpenAPI::Schema::Validate] ok 16 - Type object rejected when nullable is False
  [OpenAPI::Schema::Validate] ok 17 - String accepted when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 18 - Type object accepted when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 19 - Missing property rejected when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 20 - Property with readOnly accepted when :read
  [OpenAPI::Schema::Validate] ok 21 - readOnly property rejected when :write
  [OpenAPI::Schema::Validate] 1..21
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/number-range.t
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having multipleOf property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be 0 is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having multipleOf property be 0 is refused
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be negative is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having multipleOf property be negative is refused
  [OpenAPI::Schema::Validate] # Subtest: Having minimum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 4 - Having minimum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having exclusiveMinimum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 5 - Having exclusiveMinimum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having maximum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 6 - Having maximum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having exclusiveMaximum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 7 - Having exclusiveMaximum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate] ok 8 - 25 is a multiple of 5
  [OpenAPI::Schema::Validate] ok 9 - 6 is not a multiple of 5
  [OpenAPI::Schema::Validate] ok 10 - 10 is more than 5
  [OpenAPI::Schema::Validate] ok 11 - 5 is accepted as exclusive is set to False by default
  [OpenAPI::Schema::Validate] ok 12 - 5 is rejected as exclusiveMaximum is set
  [OpenAPI::Schema::Validate] ok 13 - string is rejected
  [OpenAPI::Schema::Validate] ok 14 - 1 is less than 5
  [OpenAPI::Schema::Validate] ok 15 - 5 is accepted as exclusive is set to False by default
  [OpenAPI::Schema::Validate] ok 16 - 5 is rejected as exclusiveMinimum is set
  [OpenAPI::Schema::Validate] ok 17 - string is rejected
  [OpenAPI::Schema::Validate] 1..17
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/object.t
  [OpenAPI::Schema::Validate] # Subtest: Having minProperties property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minProperties property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxProperties property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having maxProperties property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having required property be an non-unique list is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having required property be an non-unique list is refused
  [OpenAPI::Schema::Validate] ok 4 - Object below minimum properties number rejected
  [OpenAPI::Schema::Validate] ok 5 - Object of minimum properties number rejected
  [OpenAPI::Schema::Validate] ok 6 - Object of maximum properties number accepted
  [OpenAPI::Schema::Validate] ok 7 - Object over maximum properties number rejected
  [OpenAPI::Schema::Validate] ok 8 - String instead of array rejected
  [OpenAPI::Schema::Validate] ok 9 - Object without required attribute rejected
  [OpenAPI::Schema::Validate] ok 10 - Object with all required attributes accepted
  [OpenAPI::Schema::Validate] ok 11 - Object that has additional attributes besides required accepted
  [OpenAPI::Schema::Validate] ok 12 - Correct object accepted
  [OpenAPI::Schema::Validate] ok 13 - Correct object with values not in properties accepted
  [OpenAPI::Schema::Validate] ok 14 - Object with incorrect schema rejected
  [OpenAPI::Schema::Validate] ok 15 - Object with incorrect schema rejected
  [OpenAPI::Schema::Validate] # Subtest: properties check goes after other object checks
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'more'/
  [OpenAPI::Schema::Validate] ok 16 - properties check goes after other object checks
  [OpenAPI::Schema::Validate] ok 17 - Correct object with additionalProperties accepted
  [OpenAPI::Schema::Validate] ok 18 - Incorrect object with additionalProperties rejected
  [OpenAPI::Schema::Validate] ok 19 - additionalProperties set to True allows other properties, 1
  [OpenAPI::Schema::Validate] ok 20 - additionalProperties set to True allows other properties, 2
  [OpenAPI::Schema::Validate] ok 21 - additionalProperties set to False accepts correct object
  [OpenAPI::Schema::Validate] # Subtest: additionalProperties set to False rejects other attributes
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - 
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'text'/
  [OpenAPI::Schema::Validate] ok 22 - additionalProperties set to False rejects other attributes
  [OpenAPI::Schema::Validate] ok 23 - additionalProperties checks a subset, not equality
  [OpenAPI::Schema::Validate] ok 24 - Object with property value from enum accepted
  [OpenAPI::Schema::Validate] ok 25 - Object with custom property value rejected
  [OpenAPI::Schema::Validate] 1..25
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/primitive-types.t
  [OpenAPI::Schema::Validate] # Subtest: Having type property be an integer is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having type property be an integer is refused
  [OpenAPI::Schema::Validate] # Subtest: Having type property be an invalid type is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having type property be an invalid type is refused
  [OpenAPI::Schema::Validate] # Subtest: Having type property be null is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having type property be null is refused
  [OpenAPI::Schema::Validate] ok 4 - Simple string validation accepts a string
  [OpenAPI::Schema::Validate] ok 5 - Simple string validation rejects an integer
  [OpenAPI::Schema::Validate] ok 6 - Simple string validation rejects a type object
  [OpenAPI::Schema::Validate] ok 7 - Simple number validation accepts a Rat
  [OpenAPI::Schema::Validate] ok 8 - Simple number validation accepts an Int
  [OpenAPI::Schema::Validate] ok 9 - Simple number validation accepts a Num
  [OpenAPI::Schema::Validate] ok 10 - Simple number validation rejects a string
  [OpenAPI::Schema::Validate] ok 11 - Simple number validation rejects a type object
  [OpenAPI::Schema::Validate] ok 12 - Simple integer validation accepts an integer
  [OpenAPI::Schema::Validate] ok 13 - Simple integer validation rejects a Rat
  [OpenAPI::Schema::Validate] ok 14 - Simple integer validation rejects a string
  [OpenAPI::Schema::Validate] ok 15 - Simple integer validation rejects a type object
  [OpenAPI::Schema::Validate] ok 16 - Simple boolean validation accepts an boolean
  [OpenAPI::Schema::Validate] ok 17 - Simple boolean validation rejects a string
  [OpenAPI::Schema::Validate] ok 18 - Simple boolean validation rejects a type object
  [OpenAPI::Schema::Validate] ok 19 - Simple array validation accepts a Positional
  [OpenAPI::Schema::Validate] ok 20 - Simple array validation accepts an empty list
  [OpenAPI::Schema::Validate] ok 21 - Simple array validation rejects a string
  [OpenAPI::Schema::Validate] ok 22 - Simple array validation rejects a type object
  [OpenAPI::Schema::Validate] ok 23 - Simple object validation accepts a Hash
  [OpenAPI::Schema::Validate] ok 24 - Simple object validation rejects a string
  [OpenAPI::Schema::Validate] ok 25 - Simple object validation rejects a type object
  [OpenAPI::Schema::Validate] # Subtest: Having enum property be an integer is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 26 - Having enum property be an integer is refused
  [OpenAPI::Schema::Validate] ok 27 - Correct integer is accepted
  [OpenAPI::Schema::Validate] ok 28 - Incorrect integer is rejected
  [OpenAPI::Schema::Validate] ok 29 - Correct string is accepted
  [OpenAPI::Schema::Validate] ok 30 - Incorrect string is rejected
  [OpenAPI::Schema::Validate] ok 31 - Equal enum is rejected
  [OpenAPI::Schema::Validate] ok 32 - Correct array is accepted
  [OpenAPI::Schema::Validate] ok 33 - Correct object is accepted
  [OpenAPI::Schema::Validate] 1..33
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/regex.t
  [OpenAPI::Schema::Validate] # Subtest: Having pattern property be an non-string is refused (Int)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having pattern property be an non-string is refused (Int)
  [OpenAPI::Schema::Validate] # Subtest: Having pattern property be an non-string is refused (Hash)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having pattern property be an non-string is refused (Hash)
  [OpenAPI::Schema::Validate] ok 3 - String matching ^\d+$ validates (1)
  [OpenAPI::Schema::Validate] ok 4 - String matching ^\d+$ validates (2)
  [OpenAPI::Schema::Validate] ok 5 - String not matching ^\d+$ is invalid
  [OpenAPI::Schema::Validate] ok 6 - String matching a|b validates (1)
  [OpenAPI::Schema::Validate] ok 7 - String matching a|b validates (2)
  [OpenAPI::Schema::Validate] ok 8 - String not matching a|b is invalid
  [OpenAPI::Schema::Validate] ok 9 - String matching \bass\b validates
  [OpenAPI::Schema::Validate] ok 10 - String not matching \bass\b is invalid
  [OpenAPI::Schema::Validate] ok 11 - String matching ^(?=a|b)\w+$ validates (1)
  [OpenAPI::Schema::Validate] ok 12 - String matching ^(?=a|b)\w+$ validates (2)
  [OpenAPI::Schema::Validate] ok 13 - String not matching ^(?=a|b)\w+$ is invalid
  [OpenAPI::Schema::Validate] ok 14 - String matching ^(?!0)\d+$ validates
  [OpenAPI::Schema::Validate] ok 15 - String not matching ^(?!0)\d+$ is invalid
  [OpenAPI::Schema::Validate] ok 16 - String matching ^\d*?9$ validates (1)
  [OpenAPI::Schema::Validate] ok 17 - String matching ^\d*?9$ validates (2)
  [OpenAPI::Schema::Validate] ok 18 - String not matching ^\d*?9$ is invalid
  [OpenAPI::Schema::Validate] ok 19 - String matching ^a{2}b{3,}c{1,4}$ validates (1)
  [OpenAPI::Schema::Validate] ok 20 - String matching ^a{2}b{3,}c{1,4}$ validates (2)
  [OpenAPI::Schema::Validate] ok 21 - String not matching ^a{2}b{3,}c{1,4}$ is invalid
  [OpenAPI::Schema::Validate] ok 22 - String matching ^.(\w)(?:\d+)$ validates
  [OpenAPI::Schema::Validate] ok 23 - String not matching ^.(\w)(?:\d+)$ is invalid
  [OpenAPI::Schema::Validate] ok 24 - String matching (\w)\1 validates
  [OpenAPI::Schema::Validate] ok 25 - String not matching (\w)\1 is invalid
  [OpenAPI::Schema::Validate] ok 26 - String matching \t\n validates
  [OpenAPI::Schema::Validate] ok 27 - String not matching \t\n is invalid
  [OpenAPI::Schema::Validate] ok 28 - String matching \\ validates
  [OpenAPI::Schema::Validate] ok 29 - String not matching \\ is invalid
  [OpenAPI::Schema::Validate] ok 30 - String matching \x61 validates
  [OpenAPI::Schema::Validate] ok 31 - String not matching \x61 is invalid
  [OpenAPI::Schema::Validate] ok 32 - String matching [abc]+ validates
  [OpenAPI::Schema::Validate] ok 33 - String not matching [abc]+ is invalid
  [OpenAPI::Schema::Validate] ok 34 - String matching [^open]+ validates
  [OpenAPI::Schema::Validate] ok 35 - String not matching [^open]+ is invalid
  [OpenAPI::Schema::Validate] ok 36 - String matching [A-Fa-f]+ validates
  [OpenAPI::Schema::Validate] ok 37 - String not matching [A-fa-f]+ is invalid
  [OpenAPI::Schema::Validate] ok 38 - String matching [-]{2} validates
  [OpenAPI::Schema::Validate] ok 39 - String not matching [-]{2} is invalid
  [OpenAPI::Schema::Validate] ok 40 - String matching ^[\d.]+$ validates
  [OpenAPI::Schema::Validate] ok 41 - String not matching ^[\d.]+$ is invalid
  [OpenAPI::Schema::Validate] 1..41
  ===> Testing [OK] for OpenAPI::Schema::Validate:ver<1.0.7>
  ===> Installing: OpenAPI::Schema::Validate:ver<1.0.7>
  ===> Install [OK] for OpenAPI::Schema::Validate:ver<1.0.7>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 8.233s
               CPU time consumed: 1min 35.561s
                     Memory peak: 1.7G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1178484-i1133182.service; invocation ID: c16f70c250724e509431e53a103e6cff
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: OpenAPI::Schema::Validate
  ===> Found: OpenAPI::Schema::Validate:ver<1.0.7>:auth<cpan:JNTHN> [via Zef::Repository::Ecosystems<rea>]
  [OpenAPI::Schema::Validate] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956094.1178489.8671.275157394519/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/O/OpenAPI%3A%3ASchema%3A%3AValidate/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Fetching [OK]: OpenAPI::Schema::Validate:ver<1.0.7>:auth<cpan:JNTHN> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956094.1178489.8671.275157394519/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  [OpenAPI::Schema::Validate] Command: tar -t -f ./OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  [OpenAPI::Schema::Validate] Command: tar -xvf ./OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz -C ../OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Extraction [OK]: OpenAPI::Schema::Validate to /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz
  ===> Testing: OpenAPI::Schema::Validate:ver<1.0.7>
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/array.t
  [OpenAPI::Schema::Validate] # Subtest: Having minItems property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minItems property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxItems property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having maxItems property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having uniqueItems property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having uniqueItems property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate] ok 4 - Array below minimum length rejected
  [OpenAPI::Schema::Validate] ok 5 - Array of minimum length rejected
  [OpenAPI::Schema::Validate] ok 6 - Array of maximum length accepted
  [OpenAPI::Schema::Validate] ok 7 - Array over maximum length rejected
  [OpenAPI::Schema::Validate] ok 8 - String instead of array rejected
  [OpenAPI::Schema::Validate] ok 9 - Array with duplicates accepted
  [OpenAPI::Schema::Validate] ok 10 - Array of objects without duplicates accepted
  [OpenAPI::Schema::Validate] ok 11 - Array of objects with duplicates rejected
  [OpenAPI::Schema::Validate] ok 12 - Schema with simple type passes
  [OpenAPI::Schema::Validate] # Subtest: Incorrect array values rejected
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     not ok 1 - code dies
  [OpenAPI::Schema::Validate]     # Failed test 'code dies'
  [OpenAPI::Schema::Validate]     # at t/array.t line 54
  [OpenAPI::Schema::Validate]     ok 2 - # SKIP Code did not die, can not check exception
  [OpenAPI::Schema::Validate]     # You failed 1 test of 2
  [OpenAPI::Schema::Validate] not ok 13 - Incorrect array values rejected
  [OpenAPI::Schema::Validate] # Failed test 'Incorrect array values rejected'
  [OpenAPI::Schema::Validate] # at t/array.t line 54
  [OpenAPI::Schema::Validate] # Subtest: items check goes after other array checks
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'less'/
  [OpenAPI::Schema::Validate] ok 14 - items check goes after other array checks
  [OpenAPI::Schema::Validate] ok 15 - Nested array accepted
  [OpenAPI::Schema::Validate] not ok 16 - Incorrect inner array rejected
  [OpenAPI::Schema::Validate] not ok 17 - Incorrect outer array rejected
  [OpenAPI::Schema::Validate] # Subtest: Path is correct
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     not ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - # SKIP Code did not die, can not check exception
  [OpenAPI::Schema::Validate]     ok 3 - # SKIP Code did not die, can not check exception
  [OpenAPI::Schema::Validate] not ok 18 - Path is correct
  [OpenAPI::Schema::Validate] 1..18
  [OpenAPI::Schema::Validate] # Failed test 'Incorrect inner array rejected'
  [OpenAPI::Schema::Validate] # at t/array.t line 69
  [OpenAPI::Schema::Validate] # Failed test 'Incorrect outer array rejected'
  [OpenAPI::Schema::Validate] # at t/array.t line 70
  [OpenAPI::Schema::Validate]     # Failed test 'code dies'
  [OpenAPI::Schema::Validate]     # at t/array.t line 71
  [OpenAPI::Schema::Validate]     # You failed 1 test of 3
  [OpenAPI::Schema::Validate] # Failed test 'Path is correct'
  [OpenAPI::Schema::Validate] # at t/array.t line 71
  [OpenAPI::Schema::Validate] # You failed 4 tests of 18
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/format.t
  [OpenAPI::Schema::Validate] ok 1 - Integer within range of format accepted
  [OpenAPI::Schema::Validate] ok 2 - Integer below lower bound of range rejected
  [OpenAPI::Schema::Validate] ok 3 - Integer exceeding upper bound of range rejected
  [OpenAPI::Schema::Validate] ok 4 - Valid IPv4 accepted
  [OpenAPI::Schema::Validate] ok 5 - Partial IPv4 rejected
  [OpenAPI::Schema::Validate] ok 6 - Invalid IPv4 rejected
  [OpenAPI::Schema::Validate] ok 7 - Valid IPv6 accepted
  [OpenAPI::Schema::Validate] ok 8 - Invalid IPv6 rejected
  [OpenAPI::Schema::Validate] ok 9 - Valid URI accepted
  [OpenAPI::Schema::Validate] ok 10 - Invalid URI rejected
  [OpenAPI::Schema::Validate] ok 11 - Valid JSON Pointer accepted
  [OpenAPI::Schema::Validate] ok 12 - Invalid JSON Pointer rejected
  [OpenAPI::Schema::Validate] ok 13 - Valid relative JSON Pointer accepted
  [OpenAPI::Schema::Validate] ok 14 - Invalid relative JSON Pointer rejected
  [OpenAPI::Schema::Validate] ok 15 - Valid datetime is accepted
  [OpenAPI::Schema::Validate] ok 16 - Invalid datetime rejected
  [OpenAPI::Schema::Validate] ok 17 - Valid relative time accepted
  [OpenAPI::Schema::Validate] ok 18 - Invalid relative time rejected
  [OpenAPI::Schema::Validate] ok 19 - Invalid date-time by second
  [OpenAPI::Schema::Validate] ok 20 - Invalid date-time by minute
  [OpenAPI::Schema::Validate] ok 21 - Invalid date-time by hour
  [OpenAPI::Schema::Validate] ok 22 - Invalid date-time by day
  [OpenAPI::Schema::Validate] ok 23 - Invalid date-time by February month, 1
  [OpenAPI::Schema::Validate] ok 24 - Invalid date-time by February month, 2
  [OpenAPI::Schema::Validate] ok 25 - Invalid date-time by month
  [OpenAPI::Schema::Validate] ok 26 - Invalid date-time with day 0
  [OpenAPI::Schema::Validate] ok 27 - Invalid date-time by month 0
  [OpenAPI::Schema::Validate] ok 28 - Invalid date-time with tab instead of space
  [OpenAPI::Schema::Validate] ok 29 - Valid URI Reference accepted
  [OpenAPI::Schema::Validate] ok 30 - 
  [OpenAPI::Schema::Validate] ok 31 - Valid URI Template accepted
  [OpenAPI::Schema::Validate] ok 32 - 
  [OpenAPI::Schema::Validate] ok 33 - Valid regex accepted 1
  [OpenAPI::Schema::Validate] ok 34 - Valid regex accepted 2
  [OpenAPI::Schema::Validate] ok 35 - Invalid regex rejected
  [OpenAPI::Schema::Validate] ok 36 - add-formats format accepted valid input
  [OpenAPI::Schema::Validate] ok 37 - add-formats format rejected invalid input
  [OpenAPI::Schema::Validate] ok 38 - Default int64 check is overloaded
  [OpenAPI::Schema::Validate] ok 39 - add-formats format used instead of default one
  [OpenAPI::Schema::Validate] 1..39
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/min-max-length.t
  [OpenAPI::Schema::Validate] # Subtest: Having minLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having minLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having minLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having maxLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having maxLength property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 4 - Having maxLength property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] ok 5 - String of minimum length is ok
  [OpenAPI::Schema::Validate] ok 6 - String below minimum length rejected
  [OpenAPI::Schema::Validate] ok 7 - String of maximum length is ok
  [OpenAPI::Schema::Validate] ok 8 - String over maximum length rejected
  [OpenAPI::Schema::Validate] ok 9 - String between minimum and maximum ok
  [OpenAPI::Schema::Validate] 1..9
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/modifiers.t
  [OpenAPI::Schema::Validate] ok 1 - Object that satisfies all checks accepted
  [OpenAPI::Schema::Validate] # Subtest: Throws when one of checks is failed in allOf
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'allOf/2'/
  [OpenAPI::Schema::Validate] ok 2 - Throws when one of checks is failed in allOf
  [OpenAPI::Schema::Validate] ok 3 - anyOf of object and string accepted object
  [OpenAPI::Schema::Validate] ok 4 - anyOf of object and string accepted string
  [OpenAPI::Schema::Validate] ok 5 - anyOf of object and string rejected integer
  [OpenAPI::Schema::Validate] ok 6 - oneOf accepted single-matched integer
  [OpenAPI::Schema::Validate] ok 7 - oneOf rejected string matched twice
  [OpenAPI::Schema::Validate] ok 8 - oneOf rejected object
  [OpenAPI::Schema::Validate] ok 9 - not string rejected string
  [OpenAPI::Schema::Validate] ok 10 - not string accepted integer
  [OpenAPI::Schema::Validate] ok 11 - not string accepted object
  [OpenAPI::Schema::Validate] # Subtest: Having nullable property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 12 - Having nullable property be an non-boolean is refused (Str)
  [OpenAPI::Schema::Validate] ok 13 - Type object accepted when nullable is True
  [OpenAPI::Schema::Validate] ok 14 - String accepted when nullable is True
  [OpenAPI::Schema::Validate] ok 15 - String accepted when nullable is False
  [OpenAPI::Schema::Validate] ok 16 - Type object rejected when nullable is False
  [OpenAPI::Schema::Validate] ok 17 - String accepted when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 18 - Type object accepted when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 19 - Missing property rejected when nullable is True and property is required
  [OpenAPI::Schema::Validate] ok 20 - Property with readOnly accepted when :read
  [OpenAPI::Schema::Validate] ok 21 - readOnly property rejected when :write
  [OpenAPI::Schema::Validate] 1..21
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/number-range.t
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having multipleOf property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be 0 is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having multipleOf property be 0 is refused
  [OpenAPI::Schema::Validate] # Subtest: Having multipleOf property be negative is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having multipleOf property be negative is refused
  [OpenAPI::Schema::Validate] # Subtest: Having minimum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 4 - Having minimum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having exclusiveMinimum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 5 - Having exclusiveMinimum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having maximum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 6 - Having maximum property be a non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having exclusiveMaximum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 7 - Having exclusiveMaximum property be an non-Bool is refused (Str)
  [OpenAPI::Schema::Validate] ok 8 - 25 is a multiple of 5
  [OpenAPI::Schema::Validate] ok 9 - 6 is not a multiple of 5
  [OpenAPI::Schema::Validate] ok 10 - 10 is more than 5
  [OpenAPI::Schema::Validate] ok 11 - 5 is accepted as exclusive is set to False by default
  [OpenAPI::Schema::Validate] ok 12 - 5 is rejected as exclusiveMaximum is set
  [OpenAPI::Schema::Validate] ok 13 - string is rejected
  [OpenAPI::Schema::Validate] ok 14 - 1 is less than 5
  [OpenAPI::Schema::Validate] ok 15 - 5 is accepted as exclusive is set to False by default
  [OpenAPI::Schema::Validate] ok 16 - 5 is rejected as exclusiveMinimum is set
  [OpenAPI::Schema::Validate] ok 17 - string is rejected
  [OpenAPI::Schema::Validate] 1..17
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/object.t
  [OpenAPI::Schema::Validate] # Subtest: Having minProperties property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having minProperties property be an non-integer is refused (Rat)
  [OpenAPI::Schema::Validate] # Subtest: Having maxProperties property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having maxProperties property be an non-integer is refused (Str)
  [OpenAPI::Schema::Validate] # Subtest: Having required property be an non-unique list is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having required property be an non-unique list is refused
  [OpenAPI::Schema::Validate] ok 4 - Object below minimum properties number rejected
  [OpenAPI::Schema::Validate] ok 5 - Object of minimum properties number rejected
  [OpenAPI::Schema::Validate] ok 6 - Object of maximum properties number accepted
  [OpenAPI::Schema::Validate] ok 7 - Object over maximum properties number rejected
  [OpenAPI::Schema::Validate] ok 8 - String instead of array rejected
  [OpenAPI::Schema::Validate] ok 9 - Object without required attribute rejected
  [OpenAPI::Schema::Validate] ok 10 - Object with all required attributes accepted
  [OpenAPI::Schema::Validate] ok 11 - Object that has additional attributes besides required accepted
  [OpenAPI::Schema::Validate] ok 12 - Correct object accepted
  [OpenAPI::Schema::Validate] ok 13 - Correct object with values not in properties accepted
  [OpenAPI::Schema::Validate] ok 14 - Object with incorrect schema rejected
  [OpenAPI::Schema::Validate] ok 15 - Object with incorrect schema rejected
  [OpenAPI::Schema::Validate] # Subtest: properties check goes after other object checks
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'more'/
  [OpenAPI::Schema::Validate] ok 16 - properties check goes after other object checks
  [OpenAPI::Schema::Validate] ok 17 - Correct object with additionalProperties accepted
  [OpenAPI::Schema::Validate] ok 18 - Incorrect object with additionalProperties rejected
  [OpenAPI::Schema::Validate] ok 19 - additionalProperties set to True allows other properties, 1
  [OpenAPI::Schema::Validate] ok 20 - additionalProperties set to True allows other properties, 2
  [OpenAPI::Schema::Validate] ok 21 - additionalProperties set to False accepts correct object
  [OpenAPI::Schema::Validate] # Subtest: additionalProperties set to False rejects other attributes
  [OpenAPI::Schema::Validate]     1..3
  [OpenAPI::Schema::Validate]     ok 1 - 
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::Failed)
  [OpenAPI::Schema::Validate]     ok 3 - .message matches /'text'/
  [OpenAPI::Schema::Validate] ok 22 - additionalProperties set to False rejects other attributes
  [OpenAPI::Schema::Validate] ok 23 - additionalProperties checks a subset, not equality
  [OpenAPI::Schema::Validate] ok 24 - Object with property value from enum accepted
  [OpenAPI::Schema::Validate] ok 25 - Object with custom property value rejected
  [OpenAPI::Schema::Validate] 1..25
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/primitive-types.t
  [OpenAPI::Schema::Validate] # Subtest: Having type property be an integer is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having type property be an integer is refused
  [OpenAPI::Schema::Validate] # Subtest: Having type property be an invalid type is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having type property be an invalid type is refused
  [OpenAPI::Schema::Validate] # Subtest: Having type property be null is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 3 - Having type property be null is refused
  [OpenAPI::Schema::Validate] ok 4 - Simple string validation accepts a string
  [OpenAPI::Schema::Validate] ok 5 - Simple string validation rejects an integer
  [OpenAPI::Schema::Validate] ok 6 - Simple string validation rejects a type object
  [OpenAPI::Schema::Validate] ok 7 - Simple number validation accepts a Rat
  [OpenAPI::Schema::Validate] ok 8 - Simple number validation accepts an Int
  [OpenAPI::Schema::Validate] ok 9 - Simple number validation accepts a Num
  [OpenAPI::Schema::Validate] ok 10 - Simple number validation rejects a string
  [OpenAPI::Schema::Validate] ok 11 - Simple number validation rejects a type object
  [OpenAPI::Schema::Validate] ok 12 - Simple integer validation accepts an integer
  [OpenAPI::Schema::Validate] ok 13 - Simple integer validation rejects a Rat
  [OpenAPI::Schema::Validate] ok 14 - Simple integer validation rejects a string
  [OpenAPI::Schema::Validate] ok 15 - Simple integer validation rejects a type object
  [OpenAPI::Schema::Validate] ok 16 - Simple boolean validation accepts an boolean
  [OpenAPI::Schema::Validate] ok 17 - Simple boolean validation rejects a string
  [OpenAPI::Schema::Validate] ok 18 - Simple boolean validation rejects a type object
  [OpenAPI::Schema::Validate] ok 19 - Simple array validation accepts a Positional
  [OpenAPI::Schema::Validate] ok 20 - Simple array validation accepts an empty list
  [OpenAPI::Schema::Validate] ok 21 - Simple array validation rejects a string
  [OpenAPI::Schema::Validate] ok 22 - Simple array validation rejects a type object
  [OpenAPI::Schema::Validate] ok 23 - Simple object validation accepts a Hash
  [OpenAPI::Schema::Validate] ok 24 - Simple object validation rejects a string
  [OpenAPI::Schema::Validate] ok 25 - Simple object validation rejects a type object
  [OpenAPI::Schema::Validate] # Subtest: Having enum property be an integer is refused
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 26 - Having enum property be an integer is refused
  [OpenAPI::Schema::Validate] ok 27 - Correct integer is accepted
  [OpenAPI::Schema::Validate] ok 28 - Incorrect integer is rejected
  [OpenAPI::Schema::Validate] ok 29 - Correct string is accepted
  [OpenAPI::Schema::Validate] ok 30 - Incorrect string is rejected
  [OpenAPI::Schema::Validate] ok 31 - Equal enum is rejected
  [OpenAPI::Schema::Validate] ok 32 - Correct array is accepted
  [OpenAPI::Schema::Validate] ok 33 - Correct object is accepted
  [OpenAPI::Schema::Validate] 1..33
  [OpenAPI::Schema::Validate] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/OpenAPI%3A%3ASchema%3A%3AValidate%3Aver%3C1.0.7%3E%3Aauth%3Ccpan%3AJNTHN%3E.tar.gz/OpenAPI-Schema-Validate t/regex.t
  [OpenAPI::Schema::Validate] # Subtest: Having pattern property be an non-string is refused (Int)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 1 - Having pattern property be an non-string is refused (Int)
  [OpenAPI::Schema::Validate] # Subtest: Having pattern property be an non-string is refused (Hash)
  [OpenAPI::Schema::Validate]     1..2
  [OpenAPI::Schema::Validate]     ok 1 - code dies
  [OpenAPI::Schema::Validate]     ok 2 - right exception type (X::OpenAPI::Schema::Validate::BadSchema)
  [OpenAPI::Schema::Validate] ok 2 - Having pattern property be an non-string is refused (Hash)
  [OpenAPI::Schema::Validate] ok 3 - String matching ^\d+$ validates (1)
  [OpenAPI::Schema::Validate] ok 4 - String matching ^\d+$ validates (2)
  [OpenAPI::Schema::Validate] ok 5 - String not matching ^\d+$ is invalid
  [OpenAPI::Schema::Validate] ok 6 - String matching a|b validates (1)
  [OpenAPI::Schema::Validate] ok 7 - String matching a|b validates (2)
  [OpenAPI::Schema::Validate] ok 8 - String not matching a|b is invalid
  [OpenAPI::Schema::Validate] ok 9 - String matching \bass\b validates
  [OpenAPI::Schema::Validate] ok 10 - String not matching \bass\b is invalid
  [OpenAPI::Schema::Validate] ok 11 - String matching ^(?=a|b)\w+$ validates (1)
  [OpenAPI::Schema::Validate] ok 12 - String matching ^(?=a|b)\w+$ validates (2)
  [OpenAPI::Schema::Validate] ok 13 - String not matching ^(?=a|b)\w+$ is invalid
  [OpenAPI::Schema::Validate] ok 14 - String matching ^(?!0)\d+$ validates
  [OpenAPI::Schema::Validate] ok 15 - String not matching ^(?!0)\d+$ is invalid
  [OpenAPI::Schema::Validate] ok 16 - String matching ^\d*?9$ validates (1)
  [OpenAPI::Schema::Validate] ok 17 - String matching ^\d*?9$ validates (2)
  [OpenAPI::Schema::Validate] ok 18 - String not matching ^\d*?9$ is invalid
  [OpenAPI::Schema::Validate] ok 19 - String matching ^a{2}b{3,}c{1,4}$ validates (1)
  [OpenAPI::Schema::Validate] ok 20 - String matching ^a{2}b{3,}c{1,4}$ validates (2)
  [OpenAPI::Schema::Validate] ok 21 - String not matching ^a{2}b{3,}c{1,4}$ is invalid
  [OpenAPI::Schema::Validate] ok 22 - String matching ^.(\w)(?:\d+)$ validates
  [OpenAPI::Schema::Validate] ok 23 - String not matching ^.(\w)(?:\d+)$ is invalid
  [OpenAPI::Schema::Validate] ok 24 - String matching (\w)\1 validates
  [OpenAPI::Schema::Validate] ok 25 - String not matching (\w)\1 is invalid
  [OpenAPI::Schema::Validate] ok 26 - String matching \t\n validates
  [OpenAPI::Schema::Validate] ok 27 - String not matching \t\n is invalid
  [OpenAPI::Schema::Validate] ok 28 - String matching \\ validates
  [OpenAPI::Schema::Validate] ok 29 - String not matching \\ is invalid
  [OpenAPI::Schema::Validate] ok 30 - String matching \x61 validates
  [OpenAPI::Schema::Validate] ok 31 - String not matching \x61 is invalid
  [OpenAPI::Schema::Validate] ok 32 - String matching [abc]+ validates
  [OpenAPI::Schema::Validate] ok 33 - String not matching [abc]+ is invalid
  [OpenAPI::Schema::Validate] ok 34 - String matching [^open]+ validates
  [OpenAPI::Schema::Validate] ok 35 - String not matching [^open]+ is invalid
  [OpenAPI::Schema::Validate] ok 36 - String matching [A-Fa-f]+ validates
  [OpenAPI::Schema::Validate] ok 37 - String not matching [A-fa-f]+ is invalid
  [OpenAPI::Schema::Validate] ok 38 - String matching [-]{2} validates
  [OpenAPI::Schema::Validate] ok 39 - String not matching [-]{2} is invalid
  [OpenAPI::Schema::Validate] ok 40 - String matching ^[\d.]+$ validates
  [OpenAPI::Schema::Validate] ok 41 - String not matching ^[\d.]+$ is invalid
  [OpenAPI::Schema::Validate] 1..41
  ===> Testing [FAIL]: OpenAPI::Schema::Validate:ver<1.0.7>
  [OpenAPI::Schema::Validate] Failed to get passing tests, but continuing with --force-test
  ===> Installing: OpenAPI::Schema::Validate:ver<1.0.7>
  ===> Install [OK] for OpenAPI::Schema::Validate:ver<1.0.7>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 30.223s
               CPU time consumed: 35.613s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
* [ ] [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1175645-i1121514.service; invocation ID: 647da27c27c84e82b48ee5a46da3e0aa
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956086.1175646.7073.452526009326/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956086.1175646.7073.452526009326/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
                 Service runtime: 1min 22.595s
               CPU time consumed: 1min 41.756s
                     Memory peak: 1.4G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1174171-i1215240.service; invocation ID: 8b676a7e8f804dfeabdba6748869bd8e
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956003.1174176.598.2854055171915/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956003.1174176.598.2854055171915/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Parsing to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master t/basic.t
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
                 Service runtime: 36.447s
               CPU time consumed: 34.276s
                     Memory peak: 1.2G (swap: 408K)

  ```
  </details>
* [ ] [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1202160-i1216467.service; invocation ID: 6c8fb8aab7894f478771b16b79c0c5a0
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956580.1202161.5785.620268970482/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956580.1202161.5785.620268970482/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
  /tmp/M1CdU2Pvgl/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 33.782s
               CPU time consumed: 46.892s
                     Memory peak: 1.5G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1201864-i1125349.service; invocation ID: 4da69fc7d9c44ebe887e6be2b5bf38fb
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956548.1201865.3134.774493644833/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956548.1201865.3134.774493644833/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Tracer to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/00-use-module.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/01-shebang.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/02-routines.t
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
                 Service runtime: 13.105s
               CPU time consumed: 13.972s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
* [ ] [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1175628-i1140391.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956072.1175630.5616.6457583384445/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956072.1175630.5616.6457583384445/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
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
  /tmp/0xnFkL8XEk/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 12.076s
               CPU time consumed: 1min 32.727s
                     Memory peak: 1G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1174666-i1172161.service; invocation ID: 88c5b822584341629e6b4819af9d1f24
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796955994.1174667.21.375963034692134/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796955994.1174667.21.375963034692134/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -t -f ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -xvf ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz -C ../2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Extraction [OK]: UML::Translators to /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Testing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/01-over-classes.rakutest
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
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/02-over-grammars.rakutest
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
                 Service runtime: 25.047s
               CPU time consumed: 24.905s
                     Memory peak: 829.3M (swap: 0B)

  ```
  </details>
* [ ] [Arrow::IPC](https://raku.land/zef:skyter10086/Arrow::IPC) – Fail, Bisected: [b45b757](https://github.com/rakudo/rakudo/commit/b45b75773f7e4959c666111455a2c926f7bdef96)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1200942-i1222453.service; invocation ID: 9af3cf6ebb194012b330c4ad9d54ca6e
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Arrow::IPC
  ===> Found: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [Arrow::IPC] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956531.1200943.3558.326107840414/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz https://360.zef.pm/A/RR/ARROW_IPC/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Fetching [OK]: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956531.1200943.3558.326107840414/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  [Arrow::IPC] Command: tar -t -f ./3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  [Arrow::IPC] Command: tar -xvf ./3ff4590a26626a4246d7406e088880c089a32c95.tar.gz -C ../3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Extraction [OK]: Arrow::IPC to /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Testing: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/01-ipc.rakutest
  [Arrow::IPC] 1..29
  [Arrow::IPC] ok 1 - file-format fixture exists
  [Arrow::IPC] ok 2 - stream-format fixture exists
  [Arrow::IPC] ok 3 - parse-format: bigint
  [Arrow::IPC] ok 4 - parse-format: Int tag
  [Arrow::IPC] ok 5 - parse-format: utf8
  [Arrow::IPC] ok 6 - parse-format: list
  [Arrow::IPC] ok 7 - parse-format: map
  [Arrow::IPC] ok 8 - parse-format rejects unknown format
  [Arrow::IPC] ok 9 - describe-ipc: file format
  [Arrow::IPC] ok 10 - describe-ipc: one batch
  [Arrow::IPC] ok 11 - describe-ipc: three rows
  [Arrow::IPC] ok 12 - describe-ipc: four fields
  [Arrow::IPC] ok 13 - describe-ipc: field names
  [Arrow::IPC] ok 14 - describe-ipc: arrow formats
  [Arrow::IPC] ok 15 - describe-ipc: stream format
  [Arrow::IPC] ok 16 - describe-ipc: stream row count
  [Arrow::IPC] ok 17 - decode-ipc: names
  [Arrow::IPC] ok 18 - decode-ipc: formats
  [Arrow::IPC] ok 19 - decode-ipc: four columns
  [Arrow::IPC] ok 20 - decode-ipc: integer values
  [Arrow::IPC] ok 21 - decode-ipc: string values with NULL
  [Arrow::IPC] ok 22 - decode-ipc: double value
  [Arrow::IPC] ok 23 - decode-ipc: double NULL
  [Arrow::IPC] ok 24 - decode-ipc: bool values
  [Arrow::IPC] ok 25 - decode-ipc: stream reads same values
  [Arrow::IPC] ok 26 - decode-ipc: missing file dies
  [Arrow::IPC] ok 27 - describe-ipc: missing file dies
  [Arrow::IPC] ok 28 - decode-ipc: no such file
  [Arrow::IPC] ok 29 - describe-ipc: no such file
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/02-write.rakutest
  [Arrow::IPC] 1..13
  [Arrow::IPC] ok 1 - write-ipc with a real C-data view
  [Arrow::IPC] ok 2 - file is non-empty
  [Arrow::IPC] ok 3 - file magic
  [Arrow::IPC] ok 4 - written file is file format
  [Arrow::IPC] ok 5 - written file has two rows
  [Arrow::IPC] ok 6 - written field names
  [Arrow::IPC] ok 7 - round-trip integer values
  [Arrow::IPC] ok 8 - round-trip string values
  [Arrow::IPC] ok 9 - ipc-buf returns Buf
  [Arrow::IPC] ok 10 - ipc-buf non-empty
  [Arrow::IPC] ok 11 - ipc-buf produces stream format
  [Arrow::IPC] ok 12 - stream round-trip
  [Arrow::IPC] ok 13 - nullable bool round-trip keeps true/false
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/03-timestamp-tz.rakutest
  [Arrow::IPC] 1..9
  [Arrow::IPC] ok 1 - driver exposes timestamptz format with timezone
  [Arrow::IPC] ok 2 - ipc-buf returns Buf for timestamptz
  [Arrow::IPC] ok 3 - ipc-buf non-empty
  [Arrow::IPC] ok 4 - ipc-buf uses stream format (continuation marker)
  [Arrow::IPC] ok 5 - decode-ipc does not crash on timestamptz
  [Arrow::IPC] ok 6 - two columns decoded
  [Arrow::IPC] ok 7 - plain string column intact
  [Arrow::IPC] ok 8 - timezone survives the round-trip in the schema
  [Arrow::IPC] ok 9 - timestamptz values round-trip (UTC-normalised by reader)
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/04-bounds.rakutest
  [Arrow::IPC] 1..12
  [Arrow::IPC] ok 1 - issue fixture is the 320-byte stream from the report
  [Arrow::IPC] ok 2 - decode-ipc raises on the malformed stream (no segfault)
  [Arrow::IPC] ok 3 - error explains the overrun in words
  [Arrow::IPC] ok 4 - describe-ipc is hardened too
  [Arrow::IPC] ok 5 - empty file raises
  [Arrow::IPC] ok 6 - truncated file raises instead of reading past the end
  [Arrow::IPC] ok 7 - broken trailing magic is reported
  [Arrow::IPC] ok 8 - absurd footer length is rejected
  [Arrow::IPC] ok 9 - root offset pointing outside the buffer is rejected
  [Arrow::IPC] ok 10 - truncated stream raises
  [Arrow::IPC] ok 11 - valid file still decodes after hardening
  [Arrow::IPC] ok 12 - META6.json version matches $Arrow::IPC::VERSION
  ===> Testing [OK] for Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  ===> Installing: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 58.116s
               CPU time consumed: 1min 27.710s
                     Memory peak: 1.9G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1200298-i1157153.service; invocation ID: c8e08eea050d458186f3e4cb709e047c
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Arrow::IPC
  ===> Found: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [Arrow::IPC] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956491.1200299.1262.7362571455958/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz https://360.zef.pm/A/RR/ARROW_IPC/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Fetching [OK]: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956491.1200299.1262.7362571455958/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  [Arrow::IPC] Command: tar -t -f ./3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  [Arrow::IPC] Command: tar -xvf ./3ff4590a26626a4246d7406e088880c089a32c95.tar.gz -C ../3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Extraction [OK]: Arrow::IPC to /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz
  ===> Testing: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/01-ipc.rakutest
  [Arrow::IPC] 1..29
  [Arrow::IPC] ok 1 - file-format fixture exists
  [Arrow::IPC] ok 2 - stream-format fixture exists
  [Arrow::IPC] ok 3 - parse-format: bigint
  [Arrow::IPC] ok 4 - parse-format: Int tag
  [Arrow::IPC] ok 5 - parse-format: utf8
  [Arrow::IPC] ok 6 - parse-format: list
  [Arrow::IPC] ok 7 - parse-format: map
  [Arrow::IPC] ok 8 - parse-format rejects unknown format
  [Arrow::IPC] ok 9 - describe-ipc: file format
  [Arrow::IPC] ok 10 - describe-ipc: one batch
  [Arrow::IPC] ok 11 - describe-ipc: three rows
  [Arrow::IPC] ok 12 - describe-ipc: four fields
  [Arrow::IPC] ok 13 - describe-ipc: field names
  [Arrow::IPC] ok 14 - describe-ipc: arrow formats
  [Arrow::IPC] ok 15 - describe-ipc: stream format
  [Arrow::IPC] ok 16 - describe-ipc: stream row count
  [Arrow::IPC] ok 17 - decode-ipc: names
  [Arrow::IPC] ok 18 - decode-ipc: formats
  [Arrow::IPC] ok 19 - decode-ipc: four columns
  [Arrow::IPC] ok 20 - decode-ipc: integer values
  [Arrow::IPC] ok 21 - decode-ipc: string values with NULL
  [Arrow::IPC] ok 22 - decode-ipc: double value
  [Arrow::IPC] ok 23 - decode-ipc: double NULL
  [Arrow::IPC] ok 24 - decode-ipc: bool values
  [Arrow::IPC] ok 25 - decode-ipc: stream reads same values
  [Arrow::IPC] ok 26 - decode-ipc: missing file dies
  [Arrow::IPC] ok 27 - describe-ipc: missing file dies
  [Arrow::IPC] ok 28 - decode-ipc: no such file
  [Arrow::IPC] ok 29 - describe-ipc: no such file
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/02-write.rakutest
  [Arrow::IPC] ===SORRY!=== Error while compiling t/02-write.rakutest
  [Arrow::IPC] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/4FCE2F35B0B43A2FE1CD6E0580B9A2CB2A3C7373 (DB::DuckDB)
  [Arrow::IPC] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/2368C510CBB002E40248451E61F092D5D089495D (DB::DuckDB::Native)
  [Arrow::IPC] Cannot unbox negative bigint into native unsigned integer
  [Arrow::IPC] at /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/2368C510CBB002E40248451E61F092D5D089495D (DB::DuckDB::Native):377
  [Arrow::IPC] ------> sub <HERE>duckdb-result-chunk-count(DuckDB-Raw-Res
  [Arrow::IPC] at /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/4FCE2F35B0B43A2FE1CD6E0580B9A2CB2A3C7373 (DB::DuckDB):2
  [Arrow::IPC] ------> <BOL><HERE>use DB::DuckDB::Native;
  [Arrow::IPC] at t/02-write.rakutest:3
  [Arrow::IPC] ------> <BOL><HERE>use DB::DuckDB;
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/03-timestamp-tz.rakutest
  [Arrow::IPC] ===SORRY!=== Error while compiling t/03-timestamp-tz.rakutest
  [Arrow::IPC] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/4FCE2F35B0B43A2FE1CD6E0580B9A2CB2A3C7373 (DB::DuckDB)
  [Arrow::IPC] ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/2368C510CBB002E40248451E61F092D5D089495D (DB::DuckDB::Native)
  [Arrow::IPC] Cannot unbox negative bigint into native unsigned integer
  [Arrow::IPC] at /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/2368C510CBB002E40248451E61F092D5D089495D (DB::DuckDB::Native):377
  [Arrow::IPC] ------> sub <HERE>duckdb-result-chunk-count(DuckDB-Raw-Res
  [Arrow::IPC] at /home/coke/sandbox/blin/installed/DB::DuckDB_zef:skyter10086_1.5.0_1/sources/4FCE2F35B0B43A2FE1CD6E0580B9A2CB2A3C7373 (DB::DuckDB):2
  [Arrow::IPC] ------> <BOL><HERE>use DB::DuckDB::Native;
  [Arrow::IPC] at t/03-timestamp-tz.rakutest:3
  [Arrow::IPC] ------> <BOL><HERE>use DB::DuckDB;
  [Arrow::IPC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3ff4590a26626a4246d7406e088880c089a32c95.tar.gz t/04-bounds.rakutest
  [Arrow::IPC] 1..12
  [Arrow::IPC] ok 1 - issue fixture is the 320-byte stream from the report
  [Arrow::IPC] ok 2 - decode-ipc raises on the malformed stream (no segfault)
  [Arrow::IPC] ok 3 - error explains the overrun in words
  [Arrow::IPC] ok 4 - describe-ipc is hardened too
  [Arrow::IPC] ok 5 - empty file raises
  [Arrow::IPC] ok 6 - truncated file raises instead of reading past the end
  [Arrow::IPC] ok 7 - broken trailing magic is reported
  [Arrow::IPC] ok 8 - absurd footer length is rejected
  [Arrow::IPC] ok 9 - root offset pointing outside the buffer is rejected
  [Arrow::IPC] ok 10 - truncated stream raises
  [Arrow::IPC] ok 11 - valid file still decodes after hardening
  [Arrow::IPC] ok 12 - META6.json version matches $Arrow::IPC::VERSION
  ===> Testing [FAIL]: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  [Arrow::IPC] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for Arrow::IPC:ver<0.1.4>:auth<zef:skyter10086>:api<1>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 20.176s
               CPU time consumed: 28.366s
                     Memory peak: 1.1G (swap: 0B)

  ```
  </details>
* [ ] [Digest](https://raku.land/zef:grondilu/Digest) – Fail, Bisected: [b45b757](https://github.com/rakudo/rakudo/commit/b45b75773f7e4959c666111455a2c926f7bdef96)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1179363-i1195111.service; invocation ID: 51fe16003ceb483c86e46e9e2a974c3e
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Digest
  ===> Found: Digest:ver<1.1.0>:auth<zef:grondilu> [via Zef::Repository::Ecosystems<fez>]
  [Digest] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956128.1179364.644.453408441179/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz https://360.zef.pm/D/IG/DIGEST/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Fetching [OK]: Digest:ver<1.1.0>:auth<zef:grondilu> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956128.1179364.644.453408441179/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  [Digest] Command: tar -t -f ./8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  [Digest] Command: tar -xvf ./8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz -C ../8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Extraction [OK]: Digest to /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Testing: Digest:ver<1.1.0>:auth<zef:grondilu>
  [Digest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/md5.t
  [Digest] # Subtest: rfc1321
  [Digest]     ok 1 - md5('') is 'd41d8cd98f00b204e9800998ecf8427e'
  [Digest]     ok 2 - md5('a') is '0cc175b9c0f1b6a831c399e269772661'
  [Digest]     ok 3 - md5('abc') is '900150983cd24fb0d6963f7d28e17f72'
  [Digest]     ok 4 - md5('message digest') is 'f96b697d7cb7938d525a2f31aaf161d0'
  [Digest]     ok 5 - md5('abcdefghijklmnopqrstuvwxyz') is 'c3fcd3d76192e4007dfb496cca67e13b'
  [Digest]     ok 6 - md5('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789') is 'd174ab98d277d9f5a5611c2c9f419d9f'
  [Digest]     ok 7 - md5('12345678901234567890123456789012345678901234567890123456789012345678901234567890') is '57edf4a22be3c955ac49da2e2107b67a'
  [Digest]     1..7
  [Digest] ok 1 - rfc1321
  [Digest] # Subtest: hash 100 random strings
  [Digest]     ok 1 - nptgflku
  [Digest]     ok 2 - bcsvaqzt
  [Digest]     ok 3 - edwbqsuh
  [Digest]     ok 4 - mvmaymgt
  [Digest]     ok 5 - qluolvfs
  [Digest]     ok 6 - rezklkxb
  [Digest]     ok 7 - cvcvznnu
  [Digest]     ok 8 - rqgnomeu
  [Digest]     ok 9 - sfbbcqwp
  [Digest]     ok 10 - ihgxqfaj
  [Digest]     ok 11 - vwkzokai
  [Digest]     ok 12 - oytvptse
  [Digest]     ok 13 - foclexla
  [Digest]     ok 14 - lkcotxcy
  [Digest]     ok 15 - gxxrgdpu
  [Digest]     ok 16 - bqbrebvo
  [Digest]     ok 17 - xkhenofo
  [Digest]     ok 18 - maabkuqf
  [Digest]     ok 19 - pxayphsi
  [Digest]     ok 20 - fsmzfibr
  [Digest]     ok 21 - mptfzhpu
  [Digest]     ok 22 - wkukarpn
  [Digest]     ok 23 - ujyfvsew
  [Digest]     ok 24 - gmufwffk
  [Digest]     ok 25 - mayvckbq
  [Digest]     ok 26 - jmkjrwcy
  [Digest]     ok 27 - wogkjpmy
  [Digest]     ok 28 - coxjxpsd
  [Digest]     ok 29 - zkeuldgc
  [Digest]     ok 30 - aduhwyyf
  [Digest]     ok 31 - tgdduees
  [Digest]     ok 32 - wurbzjak
  [Digest]     ok 33 - jicjdnzj
  [Digest]     ok 34 - muwdmaql
  [Digest]     ok 35 - egzlgbar
  [Digest]     ok 36 - stmjwzny
  [Digest]     ok 37 - squrokrq
  [Digest]     ok 38 - iftopcde
  [Digest]     ok 39 - pvjuhvmt
  [Digest]     ok 40 - numoumqj
  [Digest]     ok 41 - gewvurrz
  [Digest]     ok 42 - fahzmumn
  [Digest]     ok 43 - nuqckjyf
  [Digest]     ok 44 - dnkmofwh
  [Digest]     ok 45 - wslraboc
  [Digest]     ok 46 - iiurcrzo
  [Digest]     ok 47 - cdncqhbx
  [Digest]     ok 48 - klyygjeb
  [Digest]     ok 49 - pzlvezvy
  [Digest]     ok 50 - umwockpm
  [Digest]     ok 51 - agreomre
  [Digest]     ok 52 - rleqhqhf
  [Digest]     ok 53 - defllufy
  [Digest]     ok 54 - oyagdsgb
  [Digest]     ok 55 - jimivcmj
  [Digest]     ok 56 - znsgjnco
  [Digest]     ok 57 - vvhfjttg
  [Digest]     ok 58 - ergumlnf
  [Digest]     ok 59 - ocekmrav
  [Digest]     ok 60 - tifufwfy
  [Digest]     ok 61 - dpsmcseb
  [Digest]     ok 62 - zeqvdoxi
  [Digest]     ok 63 - tkimxsnm
  [Digest]     ok 64 - awhmemot
  [Digest]     ok 65 - oshfdhtb
  [Digest]     ok 66 - mcmzwgxw
  [Digest]     ok 67 - tansvpyc
  [Digest]     ok 68 - syggiurp
  [Digest]     ok 69 - mrcbfimr
  [Digest]     ok 70 - ydrggeej
  [Digest]     ok 71 - xxxtqkzh
  [Digest]     ok 72 - hbxtufbu
  [Digest]     ok 73 - qffrbuuq
  [Digest]     ok 74 - flbcwqtx
  [Digest]     ok 75 - nszqpmwk
  [Digest]     ok 76 - ljnwuzsu
  [Digest]     ok 77 - bddjqzcz
  [Digest]     ok 78 - vivexvku
  [Digest]     ok 79 - ogmzidec
  [Digest]     ok 80 - woyssjhj
  [Digest]     ok 81 - ynxvmtpp
  [Digest]     ok 82 - ixbqwfcw
  [Digest]     ok 83 - tugpuqoh
  [Digest]     ok 84 - jsvexmee
  [Digest]     ok 85 - nfgolakp
  [Digest]     ok 86 - gjeiyoxe
  [Digest]     ok 87 - skijsqlv
  [Digest]     ok 88 - odnpuhjz
  [Digest]     ok 89 - tpyhhmzz
  [Digest]     ok 90 - cqrqnzlp
  [Digest]     ok 91 - eyhgtcdt
  [Digest]     ok 92 - rgcyuxts
  [Digest]     ok 93 - zwcedwnq
  [Digest]     ok 94 - ctwcqhxt
  [Digest]     ok 95 - fcynvxjp
  [Digest]     ok 96 - xlcdmjqf
  [Digest]     ok 97 - junjyeth
  [Digest]     ok 98 - sfrxfopt
  [Digest]     ok 99 - mjtewrba
  [Digest]     ok 100 - whhcbdjo
  [Digest]     1..100
  [Digest] ok 2 - hash 100 random strings
  [Digest] 1..2
  [Digest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/rfc4231.t
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 1 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 2 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 3 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 4 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 5 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 6 - 
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest]     ok 3 - 
  [Digest]     ok 4 - 
  [Digest]     1..4
  [Digest] ok 7 - 
  [Digest] 1..7
  [Digest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/ripemd.t
  [Digest] ok 1 - RIPEMD('')
  [Digest] ok 2 - RIPEMD('a')
  [Digest] ok 3 - RIPEMD('abc')
  [Digest] ok 4 - RIPEMD('message digest')
  [Digest] ok 5 - RIPEMD('abcdefghijklmnopqrstuvwxyz')
  [Digest] ok 6 - RIPEMD('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomn...')
  [Digest] ok 7 - RIPEMD('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwx...')
  [Digest] ok 8 - RIPEMD('12345678901234567890123456789012345678901234567890...')
  [Digest] ok 9 - RIPEMD('aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...')
  [Digest] 1..9
  [Digest] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/sha.t
  [Digest] # Subtest: SHA-1
  [Digest]     ok 1 - SHA-1('abc')
  [Digest]     ok 2 - SHA-1('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest]     1..2
  [Digest] ok 1 - SHA-1
  [Digest] # Subtest: SHA-2
  [Digest]     ok 1 - SHA-2-224('')
  [Digest]     ok 2 - SHA-2-224('abc')
  [Digest]     ok 3 - SHA-2-224('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest]     ok 4 - SHA-2-256('abc')
  [Digest]     ok 5 - SHA-2-256('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest]     ok 6 - SHA-2-384('abc')
  [Digest]     ok 7 - SHA-2-384('abcdefghbcdefghicdefghijdefghijkefghijklfghijklmghijklmnhijklmnoijklmnopjklmnopqklmnopqrlmnopqrsmnopqrstnopqrstu')
  [Digest]     ok 8 - SHA-2-512('abc')
  [Digest]     ok 9 - SHA-2-512('abcdefghbcdefghicdefghijdefghijkefghijklfghijklmghijklmnhijklmnoijklmnopjklmnopqklmnopqrlmnopqrsmnopqrstnopqrstu')
  [Digest]     1..9
  [Digest] ok 2 - SHA-2
  [Digest] # Subtest: SHA-3
  [Digest]     ok 1 - SHA-3-224('abc')
  [Digest]     ok 2 - SHA-3-224('')
  [Digest]     ok 3 - SHA-3-256('abc')
  [Digest]     ok 4 - SHA-3-256('')
  [Digest]     ok 5 - SHA-3-384('abc')
  [Digest]     ok 6 - SHA-3-384('')
  [Digest]     ok 7 - SHA-3-512('abc')
  [Digest]     ok 8 - SHA-3-512('')
  [Digest]     1..8
  [Digest] ok 3 - SHA-3
  [Digest] 1..3
  ===> Testing [OK] for Digest:ver<1.1.0>:auth<zef:grondilu>
  ===> Installing: Digest:ver<1.1.0>:auth<zef:grondilu>
  ===> Install [OK] for Digest:ver<1.1.0>:auth<zef:grondilu>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 52.054s
               CPU time consumed: 2min 55.263s
                     Memory peak: 1.1G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1173318-i1109050.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Digest
  ===> Found: Digest:ver<1.1.0>:auth<zef:grondilu> [via Zef::Repository::Ecosystems<fez>]
  [Digest] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796955976.1173325.4147.471694817951/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz https://360.zef.pm/D/IG/DIGEST/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Fetching [OK]: Digest:ver<1.1.0>:auth<zef:grondilu> to /home/coke/sandbox/blin/data/zef-data/tmp/1796955976.1173325.4147.471694817951/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  [Digest] Command: tar -t -f ./8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  [Digest] Command: tar -xvf ./8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz -C ../8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Extraction [OK]: Digest to /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz
  ===> Testing: Digest:ver<1.1.0>:auth<zef:grondilu>
  [Digest] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/md5.t
  [Digest] # Subtest: rfc1321
  [Digest]     ok 1 - md5('') is 'd41d8cd98f00b204e9800998ecf8427e'
  [Digest]     ok 2 - md5('a') is '0cc175b9c0f1b6a831c399e269772661'
  [Digest]     ok 3 - md5('abc') is '900150983cd24fb0d6963f7d28e17f72'
  [Digest]     ok 4 - md5('message digest') is 'f96b697d7cb7938d525a2f31aaf161d0'
  [Digest]     ok 5 - md5('abcdefghijklmnopqrstuvwxyz') is 'c3fcd3d76192e4007dfb496cca67e13b'
  [Digest]     ok 6 - md5('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789') is 'd174ab98d277d9f5a5611c2c9f419d9f'
  [Digest]     ok 7 - md5('12345678901234567890123456789012345678901234567890123456789012345678901234567890') is '57edf4a22be3c955ac49da2e2107b67a'
  [Digest]     1..7
  [Digest] ok 1 - rfc1321
  [Digest] # Subtest: hash 100 random strings
  [Digest]     ok 1 - gnvxaxtr
  [Digest]     ok 2 - cygwfzuo
  [Digest]     ok 3 - pyuddakp
  [Digest]     ok 4 - xopjvmva
  [Digest]     ok 5 - xbwurwkx
  [Digest]     ok 6 - hwjiixyo
  [Digest]     ok 7 - njfzlxka
  [Digest]     ok 8 - ebwmatqn
  [Digest]     ok 9 - keppiuki
  [Digest]     ok 10 - hwwrjxhb
  [Digest]     ok 11 - ilgihpzo
  [Digest]     ok 12 - cwiyipqa
  [Digest]     ok 13 - lqqvnmbj
  [Digest]     ok 14 - gcnhnflb
  [Digest]     ok 15 - eokebgrk
  [Digest]     ok 16 - ylcdncxx
  [Digest]     ok 17 - rduprzkp
  [Digest]     ok 18 - flqqkiaj
  [Digest]     ok 19 - tdnwxibl
  [Digest]     ok 20 - bvatlghy
  [Digest]     ok 21 - cdxutlig
  [Digest]     ok 22 - nzqjifvr
  [Digest]     ok 23 - wevwbgli
  [Digest]     ok 24 - vhpyxvxw
  [Digest]     ok 25 - mifvxkel
  [Digest]     ok 26 - xygcggml
  [Digest]     ok 27 - mcjvcqba
  [Digest]     ok 28 - nixhmkyy
  [Digest]     ok 29 - grvfmyjh
  [Digest]     ok 30 - xwhqxmhq
  [Digest]     ok 31 - avbharhv
  [Digest]     ok 32 - dxecqjlp
  [Digest]     ok 33 - hzfwyufq
  [Digest]     ok 34 - rzovsuoo
  [Digest]     ok 35 - otzrxzpu
  [Digest]     ok 36 - kpcwsokg
  [Digest]     ok 37 - itrptrtg
  [Digest]     ok 38 - yeuyetlq
  [Digest]     ok 39 - niyjpwcd
  [Digest]     ok 40 - sflhlxcj
  [Digest]     ok 41 - gocqobbo
  [Digest]     ok 42 - jwfssizb
  [Digest]     ok 43 - ohlvinzg
  [Digest]     ok 44 - wqyjszbh
  [Digest]     ok 45 - skuosfgj
  [Digest]     ok 46 - ohqadzmw
  [Digest]     ok 47 - yfvgkkyj
  [Digest]     ok 48 - bsxgqyes
  [Digest]     ok 49 - lgpllkmt
  [Digest]     ok 50 - ktwfujzd
  [Digest]     ok 51 - jlibgpdn
  [Digest]     ok 52 - snvamvnh
  [Digest]     ok 53 - maqroajm
  [Digest]     ok 54 - upvxnodo
  [Digest]     ok 55 - fvjxsxfk
  [Digest]     ok 56 - zbmskihf
  [Digest]     ok 57 - znpjsgku
  [Digest]     ok 58 - vbtzialg
  [Digest]     ok 59 - unzkyhip
  [Digest]     ok 60 - eeakysvh
  [Digest]     ok 61 - nnpmgrvg
  [Digest]     ok 62 - blfbtfou
  [Digest]     ok 63 - wkfwgasc
  [Digest]     ok 64 - nhoogozy
  [Digest]     ok 65 - lcexrler
  [Digest]     ok 66 - ghpvxuqv
  [Digest]     ok 67 - yunnidjz
  [Digest]     ok 68 - mjrcfkow
  [Digest]     ok 69 - xcqswswn
  [Digest]     ok 70 - sewecylp
  [Digest]     ok 71 - qhipbzqp
  [Digest]     ok 72 - yhfweclc
  [Digest]     ok 73 - uitghdiw
  [Digest]     ok 74 - bfulyiae
  [Digest]     ok 75 - jygrruzh
  [Digest]     ok 76 - fhzxtrvz
  [Digest]     ok 77 - qrntmmll
  [Digest]     ok 78 - vrzwbktq
  [Digest]     ok 79 - tfamzjrx
  [Digest]     ok 80 - cfoyyfyg
  [Digest]     ok 81 - gcooxgzk
  [Digest]     ok 82 - sazxfuwb
  [Digest]     ok 83 - kwmhqdsc
  [Digest]     ok 84 - kedyprsu
  [Digest]     ok 85 - yduybfoh
  [Digest]     ok 86 - ewyuesyg
  [Digest]     ok 87 - twzehxzs
  [Digest]     ok 88 - bixlzzxg
  [Digest]     ok 89 - tyughigx
  [Digest]     ok 90 - nnzkmaau
  [Digest]     ok 91 - mtykqpvt
  [Digest]     ok 92 - psmzkyyr
  [Digest]     ok 93 - pplocpgb
  [Digest]     ok 94 - puueyiqa
  [Digest]     ok 95 - vjnlruva
  [Digest]     ok 96 - dcohrmix
  [Digest]     ok 97 - samhngqc
  [Digest]     ok 98 - sidyixxc
  [Digest]     ok 99 - rwfawuul
  [Digest]     ok 100 - csaclgbv
  [Digest]     1..100
  [Digest] ok 2 - hash 100 random strings
  [Digest] 1..2
  [Digest] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/rfc4231.t
  [Digest] # Subtest
  [Digest]     ok 1 - 
  [Digest]     ok 2 - 
  [Digest] Cannot unbox negative bigint into native unsigned integer
  [Digest]   in block  at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 117
  [Digest]   in sub sha512 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 101
  [Digest]   in sub sha512 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 7
  [Digest]   in sub sha384 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 82
  [Digest]   in sub hmac at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/HMAC.rakumod (HMAC) line 17
  [Digest]   in sub hmac at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/HMAC.rakumod (HMAC) line 3
  [Digest]   in sub hmac at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/HMAC.rakumod (HMAC) line 12
  [Digest]   in sub hmac at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/HMAC.rakumod (HMAC) line 3
  [Digest]   in block <unit> at t/rfc4231.t line 33
  [Digest] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/ripemd.t
  [Digest] ok 1 - RIPEMD('')
  [Digest] ok 2 - RIPEMD('a')
  [Digest] ok 3 - RIPEMD('abc')
  [Digest] ok 4 - RIPEMD('message digest')
  [Digest] ok 5 - RIPEMD('abcdefghijklmnopqrstuvwxyz')
  [Digest] ok 6 - RIPEMD('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomn...')
  [Digest] ok 7 - RIPEMD('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwx...')
  [Digest] ok 8 - RIPEMD('12345678901234567890123456789012345678901234567890...')
  [Digest] ok 9 - RIPEMD('aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...')
  [Digest] 1..9
  [Digest] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku t/sha.t
  [Digest] # Subtest: SHA-1
  [Digest]     ok 1 - SHA-1('abc')
  [Digest]     ok 2 - SHA-1('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest]     1..2
  [Digest] ok 1 - SHA-1
  [Digest] # Subtest: SHA-2
  [Digest]     ok 1 - SHA-2-224('')
  [Digest]     ok 2 - SHA-2-224('abc')
  [Digest]     ok 3 - SHA-2-224('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest]     ok 4 - SHA-2-256('abc')
  [Digest]     ok 5 - SHA-2-256('abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq')
  [Digest] Cannot unbox negative bigint into native unsigned integer
  [Digest]   in block  at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 117
  [Digest]   in sub sha512 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 101
  [Digest]   in sub sha512 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 7
  [Digest]   in sub sha384 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 82
  [Digest]   in sub sha384 at /home/coke/sandbox/blin/data/zef-data/tmp/8f2092538c1c35ea49c3e9d613a82fe2a3ba4708.tar.gz/libdigest-raku/lib/Digest/SHA2.rakumod (Digest::SHA2) line 11
  [Digest]   in block <unit> at t/sha.t line 34
  ===> Testing [FAIL]: Digest:ver<1.1.0>:auth<zef:grondilu>
  [Digest] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Digest:ver<1.1.0>:auth<zef:grondilu>
  ===> Install [OK] for Digest:ver<1.1.0>:auth<zef:grondilu>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 2min 23.947s
               CPU time consumed: 2min 39.797s
                     Memory peak: 1G (swap: 180K)

  ```
  </details>
* [ ] [EC](https://raku.land/github:grondilu/EC) – Fail, Bisected: [b45b757](https://github.com/rakudo/rakudo/commit/b45b75773f7e4959c666111455a2c926f7bdef96)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p1215149-i1134037.service; invocation ID: 29c0f52bd43448a4b8b667d6abb2f4d2
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: EC
  ===> Found: EC:ver<0.6.3>:auth<zef:grondilu> [via Zef::Repository::Ecosystems<fez>]
  [EC] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956977.1215150.5459.1768607677195/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz https://360.zef.pm/E/EC/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Fetching [OK]: EC:ver<0.6.3>:auth<zef:grondilu> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956977.1215150.5459.1768607677195/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  [EC] Command: tar -t -f ./35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  [EC] Command: tar -xvf ./35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz -C ../35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Extraction [OK]: EC to /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Testing: EC:ver<0.6.3>:auth<zef:grondilu>
  [EC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/basic.t
  [EC] ok 1 - basic construction
  [EC] ok 2 - idempotence
  [EC] ok 3 - public and private keys match
  [EC] ok 4 - signature could be reproduced
  [EC] ok 5 - good signature
  [EC] ok 6 - public and private keys match
  [EC] ok 7 - signature could be reproduced
  [EC] ok 8 - good signature
  [EC] ok 9 - public and private keys match
  [EC] ok 10 - signature could be reproduced
  [EC] ok 11 - good signature
  [EC] ok 12 - public and private keys match
  [EC] ok 13 - signature could be reproduced
  [EC] ok 14 - good signature
  [EC] 1..14
  [EC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/secp256k1.t
  [EC] ok 1 - 
  [EC] ok 2 - 
  [EC] ok 3 - 
  [EC] ok 4 - 
  [EC] ok 5 - 
  [EC] ok 6 - 
  [EC] ok 7 - 
  [EC] ok 8 - 
  [EC] ok 9 - 
  [EC] ok 10 - 
  [EC] ok 11 - 
  [EC] ok 12 - 
  [EC] ok 13 - 
  [EC] ok 14 - 
  [EC] ok 15 - 
  [EC] ok 16 - 
  [EC] ok 17 - 
  [EC] ok 18 - 
  [EC] ok 19 - 
  [EC] ok 20 - 
  [EC] ok 21 - 
  [EC] ok 22 - 
  [EC] ok 23 - 
  [EC] ok 24 - 
  [EC] ok 25 - 
  [EC] ok 26 - 
  [EC] ok 27 - 
  [EC] ok 28 - 
  [EC] ok 29 - 
  [EC] ok 30 - 
  [EC] ok 31 - 
  [EC] ok 32 - 
  [EC] ok 33 - 
  [EC] ok 34 - 
  [EC] ok 35 - 
  [EC] ok 36 - 
  [EC] ok 37 - 
  [EC] ok 38 - 
  [EC] ok 39 - 
  [EC] ok 40 - 
  [EC] ok 41 - 
  [EC] ok 42 - 
  [EC] ok 43 - 
  [EC] ok 44 - 
  [EC] ok 45 - 
  [EC] 1..45
  [EC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/speccheck.t
  [EC] 1..12
  [EC] ok 1 - ...22b6
  [EC] ok 2 - ...2e79
  [EC] ok 3 - ...b9ab
  [EC] ok 4 - ...2e79
  [EC] ok 5 - ...f56c
  [EC] ok 6 - ...f56c
  [EC] ok 7 - # SKIP problematic case
  [EC] ok 8 - # SKIP problematic case
  [EC] ok 9 - ...8b41
  [EC] ok 10 - # SKIP problematic case
  [EC] ok 11 - ...155b
  [EC] ok 12 - ...c06f
  [EC] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/synopsis.t
  [EC] 1..4
  [EC] ok 1 - key creation
  [EC] ok 2 - signing
  [EC] ok 3 - signature verification, true match
  [EC] ok 4 - signature verification, true mismatch
  ===> Testing [OK] for EC:ver<0.6.3>:auth<zef:grondilu>
  ===> Installing: EC:ver<0.6.3>:auth<zef:grondilu>
  ===> Install [OK] for EC:ver<0.6.3>:auth<zef:grondilu>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 47.018s
               CPU time consumed: 1min 2.593s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p1214608-i1266751.service; invocation ID: b414fa8cf52b4609801768db83afaf32
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: EC
  ===> Found: EC:ver<0.6.3>:auth<zef:grondilu> [via Zef::Repository::Ecosystems<fez>]
  [EC] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796956937.1214610.9474.196097821381/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz https://360.zef.pm/E/EC/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Fetching [OK]: EC:ver<0.6.3>:auth<zef:grondilu> to /home/coke/sandbox/blin/data/zef-data/tmp/1796956937.1214610.9474.196097821381/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  [EC] Command: tar -t -f ./35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  [EC] Command: tar -xvf ./35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz -C ../35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Extraction [OK]: EC to /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz
  ===> Testing: EC:ver<0.6.3>:auth<zef:grondilu>
  [EC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/basic.t
  [EC] ok 1 - basic construction
  [EC] Cannot unbox negative bigint into native unsigned integer
  [EC]   in block  at /home/coke/sandbox/blin/installed/Digest_zef:grondilu_1.1.0_0/sources/5F37C24C738F8DFA48410BD59A2D800F13A431F6 (Digest::SHA2) line 117
  [EC]   in sub sha512 at /home/coke/sandbox/blin/installed/Digest_zef:grondilu_1.1.0_0/sources/5F37C24C738F8DFA48410BD59A2D800F13A431F6 (Digest::SHA2) line 101
  [EC]   in sub sha512 at /home/coke/sandbox/blin/installed/Digest_zef:grondilu_1.1.0_0/sources/5F37C24C738F8DFA48410BD59A2D800F13A431F6 (Digest::SHA2) line 7
  [EC]   in method seed-hash at /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku/lib/ed25519.rakumod (ed25519) line 109
  [EC]   in method Int at /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku/lib/ed25519.rakumod (ed25519) line 111
  [EC]   in method point at /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku/lib/ed25519.rakumod (ed25519) line 117
  [EC]   in method ACCEPTS at /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku/lib/ed25519.rakumod (ed25519) line 118
  [EC]   in block <unit> at t/basic.t line 12
  [EC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/secp256k1.t
  [EC] ok 1 - 
  [EC] ok 2 - 
  [EC] ok 3 - 
  [EC] ok 4 - 
  [EC] ok 5 - 
  [EC] ok 6 - 
  [EC] ok 7 - 
  [EC] ok 8 - 
  [EC] ok 9 - 
  [EC] ok 10 - 
  [EC] ok 11 - 
  [EC] ok 12 - 
  [EC] ok 13 - 
  [EC] ok 14 - 
  [EC] ok 15 - 
  [EC] ok 16 - 
  [EC] ok 17 - 
  [EC] ok 18 - 
  [EC] ok 19 - 
  [EC] ok 20 - 
  [EC] ok 21 - 
  [EC] ok 22 - 
  [EC] ok 23 - 
  [EC] ok 24 - 
  [EC] ok 25 - 
  [EC] ok 26 - 
  [EC] ok 27 - 
  [EC] ok 28 - 
  [EC] ok 29 - 
  [EC] ok 30 - 
  [EC] ok 31 - 
  [EC] ok 32 - 
  [EC] ok 33 - 
  [EC] ok 34 - 
  [EC] ok 35 - 
  [EC] ok 36 - 
  [EC] ok 37 - 
  [EC] ok 38 - 
  [EC] ok 39 - 
  [EC] ok 40 - 
  [EC] ok 41 - 
  [EC] ok 42 - 
  [EC] ok 43 - 
  [EC] ok 44 - 
  [EC] ok 45 - 
  [EC] 1..45
  [EC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/speccheck.t
  [EC] 1..12
  [EC] not ok 1 - ...22b6
  [EC] # Failed test '...22b6'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 2 - ...2e79
  [EC] # Failed test '...2e79'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 3 - ...b9ab
  [EC] # Failed test '...b9ab'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 4 - ...2e79
  [EC] # Failed test '...2e79'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 5 - ...f56c
  [EC] # Failed test '...f56c'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 6 - ...f56c
  [EC] # Failed test '...f56c'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] ok 7 - # SKIP problematic case
  [EC] ok 8 - # SKIP problematic case
  [EC] not ok 9 - ...8b41
  [EC] # Failed test '...8b41'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] ok 10 - # SKIP problematic case
  [EC] not ok 11 - ...155b
  [EC] # Failed test '...155b'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 12 - ...c06f
  [EC] # Failed test '...c06f'
  [EC] # at t/speccheck.t line 15
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] # You failed 9 tests of 12
  [EC] Command: /tmp/whateverable/rakudo-moar/0ee01e326d5dc3000c6767da604e64b7445671cf/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/35fa40e336caa2a4cadc7eeea7caa6f394eeca7f.tar.gz/elliptic-curves-raku t/synopsis.t
  [EC] 1..4
  [EC] ok 1 - key creation
  [EC] not ok 2 - signing
  [EC] # Failed test 'signing'
  [EC] # at t/synopsis.t line 14
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] not ok 3 - signature verification, true match
  [EC] # Failed test 'signature verification, true match'
  [EC] # at t/synopsis.t line 16
  [EC] # Cannot unbox negative bigint into native unsigned integer
  [EC] ok 4 - signature verification, true mismatch
  [EC] # You failed 2 tests of 4
  ===> Testing [FAIL]: EC:ver<0.6.3>:auth<zef:grondilu>
  [EC] Failed to get passing tests, but continuing with --force-test
  ===> Installing: EC:ver<0.6.3>:auth<zef:grondilu>
  ===> Install [OK] for EC:ver<0.6.3>:auth<zef:grondilu>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 20.992s
               CPU time consumed: 24.152s
                     Memory peak: 1.2G (swap: 0B)

  ```
  </details>



| Status                    | Count |          Modules          |
| :------------------------ | :---: | :------------------------ |
| InstallableButUntested    |     1 | [IO::Socket::Async::SSL](https://raku.land/zef:raku-community-modules/IO::Socket::Async::SSL) |
| Fail                      |     8 | [Arrow::IPC](https://raku.land/zef:skyter10086/Arrow::IPC) [Digest](https://raku.land/zef:grondilu/Digest) [EC](https://raku.land/github:grondilu/EC) [OpenAPI::Schema::Validate](https://raku.land/cpan:JNTHN/OpenAPI::Schema::Validate) [Pakku::Spec](https://raku.land/github:hythm7/Pakku::Spec) [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) |
| AlwaysFail                |    15 | [BitEnum](https://raku.land/cpan:CTILMES/BitEnum) [Cro::HTTP::RouterUtils](https://raku.land/zef:FCO/Cro::HTTP::RouterUtils) [DB::DuckDB](https://raku.land/zef:skyter10086/DB::DuckDB) [DBIish](https://raku.land/github:raku-community-modules/DBIish) [JSON::Class](https://raku.land/zef:jonathanstowe/JSON::Class) [LibCurl](https://raku.land/github:CurtTilmes/LibCurl) [Libarchive](https://raku.land/cpan:CTILMES/Libarchive) [License::SPDX](https://raku.land/zef:jonathanstowe/License::SPDX) [META6](https://raku.land/zef:jonathanstowe/META6) [NativeHelpers::Callback](https://raku.land/cpan:CTILMES/NativeHelpers::Callback) [Pod::Load](https://raku.land/zef:jjmerelo/Pod::Load) [Pod::To::Markdown](https://raku.land/zef:raku-community-modules/Pod::To::Markdown) [Raku::Pod::Render](https://raku.land/github:finanalyst/Raku::Pod::Render) [Test::Deeply::Relaxed](https://raku.land/github:ppentchev/Test::Deeply::Relaxed) [Test::META](https://raku.land/zef:jonathanstowe/Test::META) |
| OK                        |    93 | ⋯                         |



This run started on 2026-12-11T02:49:05Z and finished in 24 minutes.

<!--
Graph of bisected modules and their dependencies:

⚠ Drag'n'drop the generated output/overview.png file here! ⚠
-->
