[Blin](https://github.com/Raku/Blin) results between 2026.11 ([cf80636](https://github.com/rakudo/rakudo/commit/cf806368ad0bc63ea56f8c44e90c5112c9b3c794)) and 40301a952358352a8addcd60a553224f907abc1f ([40301a9](https://github.com/rakudo/rakudo/commit/40301a952358352a8addcd60a553224f907abc1f)):

* [ ] [PDF::Content](https://raku.land/zef:dwarring/PDF::Content) – Fail, Bisected: [40301a9](https://github.com/rakudo/rakudo/commit/40301a952358352a8addcd60a553224f907abc1f)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p791680-i826571.service; invocation ID: 1675e2afa6944960885e64e0027243bf
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PDF::Content
  ===> Found: PDF::Content:ver<0.9.11>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [PDF::Content] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267068.791681.4622.028172106991/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz https://360.zef.pm/P/DF/PDF_CONTENT/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Fetching [OK]: PDF::Content:ver<0.9.11>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267068.791681.4622.028172106991/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  [PDF::Content] Command: tar -t -f ./d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  [PDF::Content] Command: tar -xvf ./d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz -C ../d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Extraction [OK]: PDF::Content to /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Testing: PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/basic.t
  [PDF::Content] 1..6
  [PDF::Content] ok 1 - basic op
  [PDF::Content] ok 2 - push raw content
  [PDF::Content] ok 3 - push raw content
  [PDF::Content] ok 4 - can't push bad raw content
  [PDF::Content] ok 5 - content ops
  [PDF::Content] ok 6 - rendered content
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/canvas.t
  [PDF::Content] 1..4
  [PDF::Content] ok 1 - unsafe content has been wrapped
  [PDF::Content] ok 2 - .has-pre-gfx()
  [PDF::Content] ok 3 - :!tidy disables wrapping
  [PDF::Content] ok 4 - safe content detected
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/colors.t
  [PDF::Content] 1..11
  [PDF::Content] ok 1 - rgb export
  [PDF::Content] ok 2 - color enum
  [PDF::Content] ok 3 - cmyk color list
  [PDF::Content] ok 4 - cmyk color list
  [PDF::Content] ok 5 - rgb color list
  [PDF::Content] ok 6 - rgb 3 hex digits
  [PDF::Content] ok 7 - rgb 6 hex digits
  [PDF::Content] ok 8 - cmyk 3 hex digits
  [PDF::Content] ok 9 - cmyk 6 hex digits
  [PDF::Content] ok 10 - color object
  [PDF::Content] ok 11 - unknown color name
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/content-blocks.t
  [PDF::Content] 1..12
  [PDF::Content] ok 1 - .graphics block
  [PDF::Content] ok 2 - .text block
  [PDF::Content] ok 3 - .tag content block
  [PDF::Content] ok 4 - .tag content block with dict
  [PDF::Content] ok 5 - top level tags
  [PDF::Content] ok 6 - @tags[0]
  [PDF::Content] ok 7 - @tags[1]
  [PDF::Content] ok 8 - @tags[2]
  [PDF::Content] ok 9 - marked content id
  [PDF::Content] ok 10 - marked content name
  [PDF::Content] ok 11 - marked content op
  [PDF::Content] ok 12 - marked content id[1]
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/core-font.t
  [PDF::Content] 1..67
  [PDF::Content] ok 1 - core-font-name
  [PDF::Content] ok 2 - core-font-name
  [PDF::Content] ok 3 - core-font-name
  [PDF::Content] ok 4 - core-font-name
  [PDF::Content] ok 5 - font-name
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - is-embedded
  [PDF::Content] ok 8 - is-subset
  [PDF::Content] ok 9 - is-core-font
  [PDF::Content] ok 10 - font-name
  [PDF::Content] ok 11 - enc
  [PDF::Content] ok 12 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 13 - .encode(...) sanity
  [PDF::Content] ok 14 - .decode(...) sanity
  [PDF::Content] ok 15 - charset
  [PDF::Content] ok 16 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 17 - font-name
  [PDF::Content] ok 18 - .enc
  [PDF::Content] ok 19 - font height
  [PDF::Content] ok 20 - 
  [PDF::Content] ok 21 - font height hanging
  [PDF::Content] ok 22 - font height @ 12pt
  [PDF::Content] ok 23 - font base-height @ 12pt
  [PDF::Content] ok 24 - font hanging height @ 12pt
  [PDF::Content] ok 25 - .encode(...) sanity
  [PDF::Content] ok 26 - charset
  [PDF::Content] ok 27 - differences
  [PDF::Content] ok 28 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 29 - font-name
  [PDF::Content] ok 30 - .encode(...) sanity
  [PDF::Content] ok 31 - :font-family => font-name
  [PDF::Content] ok 32 - font caching
  [PDF::Content] ok 33 - extended chars encoding
  [PDF::Content] ok 34 - extended chars decoding
  [PDF::Content] ok 35 - to-dict (extended chars)
  [PDF::Content] ok 36 - stringwidth :!kern
  [PDF::Content] ok 37 - stringwidth :kern
  [PDF::Content] ok 38 - .kern(...)
  [PDF::Content] ok 39 - .shape(...) kerning
  [PDF::Content] ok 40 - .shape(...) !kerning
  [PDF::Content] ok 41 - .shape(...) ligatures
  [PDF::Content] ok 42 - win encoding
  [PDF::Content] ok 43 - win decoding
  [PDF::Content] ok 44 - win raw decoding
  [PDF::Content] ok 45 - mac encoding
  [PDF::Content] ok 46 - mac decoding
  [PDF::Content] ok 47 - mac raw decoding
  [PDF::Content] ok 48 - The object is-a '"Font::Metrics::zapfdingbats"'
  [PDF::Content] ok 49 - .enc
  [PDF::Content] ok 50 - .encode(...)
  [PDF::Content] ok 51 - .decode(...)
  [PDF::Content] ok 52 - .decode(...)
  [PDF::Content] ok 53 - The object is-a '"Font::Metrics::courier-bold"'
  [PDF::Content] ok 54 - The object is-a '"Font::Metrics::symbol"'
  [PDF::Content] ok 55 - .enc
  [PDF::Content] ok 56 - .encode(...)
  [PDF::Content] ok 57 - .decode(...)
  [PDF::Content] ok 58 - win differences encoding
  [PDF::Content] ok 59 - dfferences to-dict
  [PDF::Content] ok 60 - mac-extra differences encoding
  [PDF::Content] ok 61 - mac-extra differences decoding
  [PDF::Content] ok 62 - dfferences to-dict
  [PDF::Content] ok 63 - 
  [PDF::Content] ok 64 - 
  [PDF::Content] ok 65 - PDF font caching
  [PDF::Content] ok 66 - font uniqueness 1
  [PDF::Content] ok 67 - font uniqueness 2
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/current-point.t
  [PDF::Content] 1..10
  [PDF::Content] ok 1 - 
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/do.t
  [PDF::Content] 1..5
  [PDF::Content] ok 1 - form position
  [PDF::Content] ok 2 - image position
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/extended-ops.t
  [PDF::Content] 1..7
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::Unknown?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::Unknown)
  [PDF::Content]     ok 3 - .message matches Unknown content operator: 'BAZINGA'
  [PDF::Content] ok 1 - did we throws-like X::PDF::Content::OP::Unknown?
  [PDF::Content] ok 2 - regular op, extensions enabled
  [PDF::Content] ok 3 - extended sequence lives
  [PDF::Content] ok 4 - unknown single op
  [PDF::Content] ok 5 - extended single op
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'EX' (EndExtended) operator not matched by preceeding 'BX' (BeginExtended)
  [PDF::Content] ok 6 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 7 - rendered content
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/forms.t
  [PDF::Content] 1..2
  [PDF::Content] ok 1 - 
  [PDF::Content] ok 2 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/image-exceptions.t
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Image::UnknownType?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::UnknownType)
  [PDF::Content]     ok 3 - .message matches Unable to open as an image: t/images.t
  [PDF::Content] ok 1 - did we throws-like X::PDF::Content::Image::UnknownType?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Image::UnknownMimeType?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::UnknownMimeType)
  [PDF::Content]     ok 3 - .message matches Expected mime-type 'image/*' or 'application/pdf', got 'text': data:text/plain;base64,
  [PDF::Content] ok 2 - did we throws-like X::PDF::Content::Image::UnknownMimeType?
  [PDF::Content] # Subtest: PNG header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/lightbulb.gif image doesn't have a PNG header: "GIF89a\x[13]\0"
  [PDF::Content] ok 3 - PNG header-check
  [PDF::Content] # Subtest: JPEG header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/lightbulb.gif image doesn't have a JPEG header: "GI"
  [PDF::Content] ok 4 - JPEG header-check
  [PDF::Content] # Subtest: GIF header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/basn0g01.png image doesn't have a GIF header: "\x[89]PNG\r\n"
  [PDF::Content] ok 5 - GIF header-check
  [PDF::Content] 1..5
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/images.t
  [PDF::Content] 1..196
  [PDF::Content] ok 1 - open jpeg - lives
  [PDF::Content] ok 2 - jpeg object
  [PDF::Content] ok 3 - jpeg type
  [PDF::Content] ok 4 - jpeg subtype
  [PDF::Content] ok 5 - jpeg width
  [PDF::Content] ok 6 - jpeg height
  [PDF::Content] ok 7 - jpeg bpc
  [PDF::Content] ok 8 - jpeg cs
  [PDF::Content] ok 9 - jpeg dict length
  [PDF::Content] ok 10 - jpeg encoded length
  [PDF::Content] ok 11 - jpeg width
  [PDF::Content] ok 12 - jpeg height
  [PDF::Content] ok 13 - 
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - open gif - lives
  [PDF::Content] ok 16 - gif object
  [PDF::Content] ok 17 - gif type
  [PDF::Content] ok 18 - gif subtype
  [PDF::Content] ok 19 - gif width
  [PDF::Content] ok 20 - gif height
  [PDF::Content] ok 21 - gif bpc
  [PDF::Content] ok 22 - gif cs
  [PDF::Content] ok 23 - gif dict length
  [PDF::Content] ok 24 - gif encoded length
  [PDF::Content] ok 25 - data-uri from file
  [PDF::Content] ok 26 - open PDF as image - lives
  [PDF::Content] ok 27 - PDF image width
  [PDF::Content] ok 28 - PDF image height
  [PDF::Content] ok 29 - open GIF data url - lives
  [PDF::Content] ok 30 - data-uri from source string
  [PDF::Content] ok 31 - open PNG data url - lives
  [PDF::Content] ok 32 - data-uri from source string
  [PDF::Content] ok 33 - round-trip open of PNG uri
  [PDF::Content] ok 34 - open png-1bit-gray - lives
  [PDF::Content] ok 35 - png-1bit-gray object
  [PDF::Content] ok 36 - png-1bit-gray type
  [PDF::Content] ok 37 - png-1bit-gray subtype
  [PDF::Content] ok 38 - png-1bit-gray width
  [PDF::Content] ok 39 - png-1bit-gray height
  [PDF::Content] ok 40 - png-1bit-gray filter
  [PDF::Content] ok 41 - png-1bit-gray color-space
  [PDF::Content] ok 42 - 
  [PDF::Content] ok 43 - png-1bit-gray decode bpc
  [PDF::Content] ok 44 - png-1bit-gray decode colors
  [PDF::Content] ok 45 - png-1bit-gray decode columns
  [PDF::Content] ok 46 - png-1bit-gray decode predictor
  [PDF::Content] ok 47 - open png-4bit-gray - lives
  [PDF::Content] ok 48 - png-4bit-gray object
  [PDF::Content] ok 49 - png-4bit-gray type
  [PDF::Content] ok 50 - png-4bit-gray subtype
  [PDF::Content] ok 51 - png-4bit-gray width
  [PDF::Content] ok 52 - png-4bit-gray height
  [PDF::Content] ok 53 - png-4bit-gray filter
  [PDF::Content] ok 54 - png-4bit-gray color-space
  [PDF::Content] ok 55 - 
  [PDF::Content] ok 56 - png-4bit-gray decode bpc
  [PDF::Content] ok 57 - png-4bit-gray decode colors
  [PDF::Content] ok 58 - png-4bit-gray decode columns
  [PDF::Content] ok 59 - png-4bit-gray decode predictor
  [PDF::Content] ok 60 - open png-8bit-gray - lives
  [PDF::Content] ok 61 - png-8bit-gray object
  [PDF::Content] ok 62 - png-8bit-gray type
  [PDF::Content] ok 63 - png-8bit-gray subtype
  [PDF::Content] ok 64 - png-8bit-gray width
  [PDF::Content] ok 65 - png-8bit-gray height
  [PDF::Content] ok 66 - png-8bit-gray filter
  [PDF::Content] ok 67 - png-8bit-gray color-space
  [PDF::Content] ok 68 - 
  [PDF::Content] ok 69 - png-8bit-gray decode bpc
  [PDF::Content] ok 70 - png-8bit-gray decode colors
  [PDF::Content] ok 71 - png-8bit-gray decode columns
  [PDF::Content] ok 72 - png-8bit-gray decode predictor
  [PDF::Content] ok 73 - open png-16bit-gray - lives
  [PDF::Content] ok 74 - png-16bit-gray object
  [PDF::Content] ok 75 - png-16bit-gray type
  [PDF::Content] ok 76 - png-16bit-gray subtype
  [PDF::Content] ok 77 - png-16bit-gray width
  [PDF::Content] ok 78 - png-16bit-gray height
  [PDF::Content] ok 79 - png-16bit-gray filter
  [PDF::Content] ok 80 - png-16bit-gray color-space
  [PDF::Content] ok 81 - 
  [PDF::Content] ok 82 - png-16bit-gray decode bpc
  [PDF::Content] ok 83 - png-16bit-gray decode colors
  [PDF::Content] ok 84 - png-16bit-gray decode columns
  [PDF::Content] ok 85 - png-16bit-gray decode predictor
  [PDF::Content] ok 86 - open png-8bit-rgb - lives
  [PDF::Content] ok 87 - png-8bit-rgb object
  [PDF::Content] ok 88 - png-8bit-rgb type
  [PDF::Content] ok 89 - png-8bit-rgb subtype
  [PDF::Content] ok 90 - png-8bit-rgb width
  [PDF::Content] ok 91 - png-8bit-rgb height
  [PDF::Content] ok 92 - png-8bit-rgb filter
  [PDF::Content] ok 93 - png-8bit-rgb color-space
  [PDF::Content] ok 94 - 
  [PDF::Content] ok 95 - png-8bit-rgb decode bpc
  [PDF::Content] ok 96 - png-8bit-rgb decode colors
  [PDF::Content] ok 97 - png-8bit-rgb decode columns
  [PDF::Content] ok 98 - png-8bit-rgb decode predictor
  [PDF::Content] ok 99 - open png-16bit-rgb - lives
  [PDF::Content] ok 100 - png-16bit-rgb object
  [PDF::Content] ok 101 - png-16bit-rgb type
  [PDF::Content] ok 102 - png-16bit-rgb subtype
  [PDF::Content] ok 103 - png-16bit-rgb width
  [PDF::Content] ok 104 - png-16bit-rgb height
  [PDF::Content] ok 105 - png-16bit-rgb filter
  [PDF::Content] ok 106 - png-16bit-rgb color-space
  [PDF::Content] ok 107 - 
  [PDF::Content] ok 108 - png-16bit-rgb decode bpc
  [PDF::Content] ok 109 - png-16bit-rgb decode colors
  [PDF::Content] ok 110 - png-16bit-rgb decode columns
  [PDF::Content] ok 111 - png-16bit-rgb decode predictor
  [PDF::Content] ok 112 - open png-8bit-rgb+alpha - lives
  [PDF::Content] ok 113 - png-8bit-rgb+alpha object
  [PDF::Content] ok 114 - png-8bit-rgb+alpha type
  [PDF::Content] ok 115 - png-8bit-rgb+alpha subtype
  [PDF::Content] ok 116 - png-8bit-rgb+alpha width
  [PDF::Content] ok 117 - png-8bit-rgb+alpha height
  [PDF::Content] ok 118 - png-8bit-rgb+alpha filter
  [PDF::Content] ok 119 - png-8bit-rgb+alpha color-space
  [PDF::Content] ok 120 - 
  [PDF::Content] ok 121 - png-8bit-rgb+alpha decode bpc
  [PDF::Content] ok 122 - png-8bit-rgb+alpha decode colors
  [PDF::Content] ok 123 - png-8bit-rgb+alpha decode columns
  [PDF::Content] ok 124 - png-8bit-rgb+alpha decode predictor
  [PDF::Content] ok 125 - open png-2bit-palette - lives
  [PDF::Content] ok 126 - png-2bit-palette object
  [PDF::Content] ok 127 - png-2bit-palette type
  [PDF::Content] ok 128 - png-2bit-palette subtype
  [PDF::Content] ok 129 - png-2bit-palette width
  [PDF::Content] ok 130 - png-2bit-palette height
  [PDF::Content] ok 131 - png-2bit-palette filter
  [PDF::Content] ok 132 - png-2bit-palette color-space
  [PDF::Content] ok 133 - 
  [PDF::Content] ok 134 - png-2bit-palette decode bpc
  [PDF::Content] ok 135 - png-2bit-palette decode colors
  [PDF::Content] ok 136 - png-2bit-palette decode columns
  [PDF::Content] ok 137 - png-2bit-palette decode predictor
  [PDF::Content] ok 138 - open png-8bit-gray+alpha - lives
  [PDF::Content] ok 139 - png-8bit-gray+alpha object
  [PDF::Content] ok 140 - png-8bit-gray+alpha type
  [PDF::Content] ok 141 - png-8bit-gray+alpha subtype
  [PDF::Content] ok 142 - png-8bit-gray+alpha width
  [PDF::Content] ok 143 - png-8bit-gray+alpha height
  [PDF::Content] ok 144 - png-8bit-gray+alpha filter
  [PDF::Content] ok 145 - png-8bit-gray+alpha color-space
  [PDF::Content] ok 146 - png-8bit-gray+alpha SMask
  [PDF::Content] ok 147 - 
  [PDF::Content] ok 148 - png-8bit-gray+alpha decode bpc
  [PDF::Content] ok 149 - png-8bit-gray+alpha decode colors
  [PDF::Content] ok 150 - png-8bit-gray+alpha decode columns
  [PDF::Content] ok 151 - png-8bit-gray+alpha decode predictor
  [PDF::Content] ok 152 - open png-16bit-gray+alpha - lives
  [PDF::Content] ok 153 - png-16bit-gray+alpha object
  [PDF::Content] ok 154 - png-16bit-gray+alpha type
  [PDF::Content] ok 155 - png-16bit-gray+alpha subtype
  [PDF::Content] ok 156 - png-16bit-gray+alpha width
  [PDF::Content] ok 157 - png-16bit-gray+alpha height
  [PDF::Content] ok 158 - png-16bit-gray+alpha filter
  [PDF::Content] ok 159 - png-16bit-gray+alpha color-space
  [PDF::Content] ok 160 - png-16bit-gray+alpha SMask
  [PDF::Content] ok 161 - 
  [PDF::Content] ok 162 - png-16bit-gray+alpha decode bpc
  [PDF::Content] ok 163 - png-16bit-gray+alpha decode colors
  [PDF::Content] ok 164 - png-16bit-gray+alpha decode columns
  [PDF::Content] ok 165 - png-16bit-gray+alpha decode predictor
  [PDF::Content] ok 166 - open png-8bit-rgb+alpha - lives
  [PDF::Content] ok 167 - png-8bit-rgb+alpha object
  [PDF::Content] ok 168 - png-8bit-rgb+alpha type
  [PDF::Content] ok 169 - png-8bit-rgb+alpha subtype
  [PDF::Content] ok 170 - png-8bit-rgb+alpha width
  [PDF::Content] ok 171 - png-8bit-rgb+alpha height
  [PDF::Content] ok 172 - png-8bit-rgb+alpha filter
  [PDF::Content] ok 173 - png-8bit-rgb+alpha color-space
  [PDF::Content] ok 174 - png-8bit-rgb+alpha SMask
  [PDF::Content] ok 175 - 
  [PDF::Content] ok 176 - png-8bit-rgb+alpha decode bpc
  [PDF::Content] ok 177 - png-8bit-rgb+alpha decode colors
  [PDF::Content] ok 178 - png-8bit-rgb+alpha decode columns
  [PDF::Content] ok 179 - png-8bit-rgb+alpha decode predictor
  [PDF::Content] ok 180 - open png-16bit-rgb+alpha - lives
  [PDF::Content] ok 181 - png-16bit-rgb+alpha object
  [PDF::Content] ok 182 - png-16bit-rgb+alpha type
  [PDF::Content] ok 183 - png-16bit-rgb+alpha subtype
  [PDF::Content] ok 184 - png-16bit-rgb+alpha width
  [PDF::Content] ok 185 - png-16bit-rgb+alpha height
  [PDF::Content] ok 186 - png-16bit-rgb+alpha filter
  [PDF::Content] ok 187 - png-16bit-rgb+alpha color-space
  [PDF::Content] ok 188 - png-16bit-rgb+alpha SMask
  [PDF::Content] ok 189 - 
  [PDF::Content] ok 190 - png-16bit-rgb+alpha decode bpc
  [PDF::Content] ok 191 - png-16bit-rgb+alpha decode colors
  [PDF::Content] ok 192 - png-16bit-rgb+alpha decode columns
  [PDF::Content] ok 193 - png-16bit-rgb+alpha decode predictor
  [PDF::Content] ok 194 - 
  [PDF::Content] ok 195 - 
  [PDF::Content] ok 196 - save-images - lives
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/op-exceptions.t
  [PDF::Content] # Subtest: did we throws-like X::Method::NotFound?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::Method::NotFound)
  [PDF::Content]     ok 3 - .message matches No such method 'Blah' for invocant of type 'PDF::Content'
  [PDF::Content] ok 1 - did we throws-like X::Method::NotFound?
  [PDF::Content] ok 2 - valid Restore
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'Q' (Restore) operator not matched by preceeding 'q' (Save)
  [PDF::Content] ok 3 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 4 - valid SetFont
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::UnknownResource)
  [PDF::Content]     ok 3 - .message matches Unknown Font resource: /F2
  [PDF::Content] ok 5 - did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::ArgCount?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::ArgCount)
  [PDF::Content]     ok 3 - .message matches Incorrect number of arguments in 'SC' (SetStrokeColor) command, expected 3 DeviceRGB colors, got: 2
  [PDF::Content] ok 8 - did we throws-like X::PDF::Content::OP::ArgCount?
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - valid SetGraphicsState
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::UnknownResource)
  [PDF::Content]     ok 3 - .message matches Unknown ExtGState resource: /GS2
  [PDF::Content] ok 11 - did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content] ok 12 - valid EndMarkedContent
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'EMC' (EndMarkedContent) operator not matched by preceeding 'BMC' or 'BDC' (BeginMarkedContent)
  [PDF::Content] ok 13 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArrayArg?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArrayArg)
  [PDF::Content]     ok 3 - .message matches Invalid entry in 'TJ' (ShowSpaceText) array: ${}
  [PDF::Content] ok 16 - did we throws-like X::PDF::Content::OP::BadArrayArg?
  [PDF::Content] ok 17 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::Error?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::Error)
  [PDF::Content]     ok 3 - .message matches Error processing 'w' (SetLineWidth) operator: Type check failed in binding to parameter '$val'; expected Numeric but got Str ("Fat")
  [PDF::Content] ok 18 - did we throws-like X::PDF::Content::OP::Error?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArgs?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArgs)
  [PDF::Content]     ok 3 - .message matches Bad 'Td' (TextMove) argument list: "extra-arg", 10, 20
  [PDF::Content] ok 19 - did we throws-like X::PDF::Content::OP::BadArgs?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::TooFewArgs?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::TooFewArgs)
  [PDF::Content]     ok 3 - .message matches Too few arguments to 'SC' (SetStrokeColor)
  [PDF::Content] ok 20 - did we throws-like X::PDF::Content::OP::TooFewArgs?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArg?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArg)
  [PDF::Content]     ok 3 - .message matches Bad 'SC' (SetStrokeColor) argument: "Foo"
  [PDF::Content] ok 21 - did we throws-like X::PDF::Content::OP::BadArg?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Unclosed?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Unclosed)
  [PDF::Content]     ok 3 - .message matches 'q' (Save) unmatched by closing 'Q' (Restore) at end of content stream
  [PDF::Content] ok 22 - did we throws-like X::PDF::Content::Unclosed?
  [PDF::Content] ok 23 - 
  [PDF::Content] 1..23
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/ops-introspection.t
  [PDF::Content] 1..20
  [PDF::Content] ok 1 - gsave initial
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - gsave saved
  [PDF::Content] ok 5 - gsave saved :delta
  [PDF::Content] ok 6 - graphics-state :delta
  [PDF::Content] ok 7 - .ops
  [PDF::Content] ok 8 - PDF write content
  [PDF::Content] ok 9 - content-dump
  [PDF::Content] ok 10 - 
  [PDF::Content] ok 11 - 
  [PDF::Content] ok 12 - gsave saved :delta
  [PDF::Content] ok 13 - graphics-state :delta
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - 
  [PDF::Content] ok 16 - 
  [PDF::Content] ok 17 - 
  [PDF::Content] ok 18 - gsave final
  [PDF::Content] ok 19 - graphics-state file
  [PDF::Content] ok 20 - context final
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/ops.t
  [PDF::Content] 1..126
  [PDF::Content] ok 1 - $g.CTM - initial
  [PDF::Content] ok 2 - $g.GraphicMatrix - updated
  [PDF::Content] ok 3 - $g.GraphicMatrix - updated again
  [PDF::Content] ok 4 - BeginText
  [PDF::Content] ok 5 - Tf
  [PDF::Content] ok 6 - $g.font-size
  [PDF::Content] ok 7 - $g.StrokeColorSpace - initial
  [PDF::Content] ok 8 - SCN (/DeviceGray)
  [PDF::Content] ok 9 - CS
  [PDF::Content] ok 10 - $g.StrokeColor - updated
  [PDF::Content] ok 11 - $g.StrokeColorSpace - updated
  [PDF::Content] ok 12 - StrokColor Op added
  [PDF::Content] ok 13 - StrokeColor Op optimised
  [PDF::Content] ok 14 - $g.StrokeColorSpace - initial
  [PDF::Content] ok 15 - wrong number of colors - dies
  [PDF::Content] ok 16 - $g.StrokeColor - updated again
  [PDF::Content] ok 17 - SCN (/DeviceRGB)
  [PDF::Content] ok 18 - $g.BeginMarkedContent
  [PDF::Content] ok 19 - MoveShowText
  [PDF::Content] ok 20 - $g.EndMarkedContent
  [PDF::Content] ok 21 - tags
  [PDF::Content] ok 22 - $g.StrokeColor - deviceN
  [PDF::Content] ok 23 - $g.FillColorSpace - initial
  [PDF::Content] ok 24 - CS
  [PDF::Content] ok 25 - $g.FillColorSpace - updated
  [PDF::Content] ok 26 - $g.TextLeading - initial
  [PDF::Content] ok 27 - TextLeading Op added
  [PDF::Content] ok 28 - assigment type-checking
  [PDF::Content] ok 29 - Op ignored
  [PDF::Content] ok 30 - TextLeading Op optimised
  [PDF::Content] ok 31 - $g.TextLeading - updated
  [PDF::Content] ok 32 - $g.WordSpacing - initial
  [PDF::Content] ok 33 - $g.WordSpacing - updated
  [PDF::Content] ok 34 - $g.HorizScaling - initial
  [PDF::Content] ok 35 - $g.HorizScaling - updated
  [PDF::Content] ok 36 - $g.TextRise - initial
  [PDF::Content] ok 37 - $g.TextRise - updated
  [PDF::Content] ok 38 - $g.CharSpacing - initial
  [PDF::Content] ok 39 - $g.CharSpacing - updated
  [PDF::Content] ok 40 - DashPattern - initial
  [PDF::Content] ok 41 - DashPattern - updated
  [PDF::Content] ok 42 - DashPattern - updated
  [PDF::Content] ok 43 - $g.TextMatrix - initial
  [PDF::Content] ok 44 - $g.TextMatrix - moved
  [PDF::Content] ok 45 - $g.TextMatrix - moved
  [PDF::Content] ok 46 - text-position
  [PDF::Content] ok 47 - text-position
  [PDF::Content] ok 48 - $g.text-position - rw accessors
  [PDF::Content] ok 49 - $g.text-position - rw accessors
  [PDF::Content] ok 50 - $g.TextMatrix - updated
  [PDF::Content] ok 51 - $g.TextMatrix - updated again
  [PDF::Content] ok 52 - MoveSetShowText
  [PDF::Content] ok 53 - $g.WordSpacing - MoveSetShow
  [PDF::Content] ok 54 - $g.CharSpacing - MoveSetShow
  [PDF::Content] ok 55 - The object does role 'PDF::Content::Canvas'
  [PDF::Content] ok 56 - FillAlpha Optimized
  [PDF::Content] ok 57 - FillAlpha op
  [PDF::Content] ok 58 - FillAlpha graphics resource
  [PDF::Content] ok 59 - FillAlpha graphics resource
  [PDF::Content] ok 60 - scn
  [PDF::Content] ok 61 - TJ
  [PDF::Content] ok 62 - Named operator
  [PDF::Content] ok 63 - invalid argument dies
  [PDF::Content] ok 64 - invalid operator dies
  [PDF::Content] ok 65 - content with unclosed "BT" - dies
  [PDF::Content] ok 66 - EndText
  [PDF::Content] ok 67 - $g.TextMatrix - outside of text block
  [PDF::Content] ok 68 - $g.GraphicMatrix - outside of text block
  [PDF::Content] ok 69 - content with unclosed "q" (gsave) - dies
  [PDF::Content] ok 70 - $g.GraphicMatrix - restored
  [PDF::Content] ok 71 - $g.TextMatrix - restored
  [PDF::Content] ok 72 - $g.TextLeading - restored
  [PDF::Content] ok 73 - $g.StrokeColorSpace - restored
  [PDF::Content] ok 74 - content with matching BT ... ET  q ... Q - lives
  [PDF::Content] ok 75 - RenderingIntent, initial
  [PDF::Content] ok 76 - 
  [PDF::Content] ok 77 - rendering intent - updated
  [PDF::Content] ok 78 - Flatness, initial
  [PDF::Content] ok 79 - 
  [PDF::Content] ok 80 - rendering intent - updated
  [PDF::Content] ok 81 - Flatness, updated
  [PDF::Content] ok 82 - RenderingIntent, restored
  [PDF::Content] ok 83 - Flatness, restored
  [PDF::Content] ok 84 - initial BlendMode
  [PDF::Content] ok 85 - BlendMode proxy
  [PDF::Content] ok 86 - get BlendMode
  [PDF::Content] ok 87 - restored BlendMode
  [PDF::Content] ok 88 - default MiterLimit
  [PDF::Content] ok 89 - MiterLimit proxy
  [PDF::Content] ok 90 - get MiterLimit
  [PDF::Content] ok 91 - SetMiterLimit
  [PDF::Content] ok 92 - get MiterLimit
  [PDF::Content] ok 93 - restored BlendMode
  [PDF::Content] ok 94 - basic parse
  [PDF::Content] ok 95 - Image ID
  [PDF::Content] ok 96 - Image ID
  [PDF::Content] ok 97 - Image EI
  [PDF::Content] ok 98 - can write image data
  [PDF::Content] ok 99 - inline-images
  [PDF::Content] ok 100 - image lines
  [PDF::Content] ok 101 - compile time ops parse
  [PDF::Content] ok 102 - Text block parse
  [PDF::Content] ok 103 - parse and comment
  [PDF::Content] ok 104 - content with comments
  [PDF::Content] ok 105 - comments import - lives
  [PDF::Content] ok 106 - comments import - head
  [PDF::Content] ok 107 - comments import - tail
  [PDF::Content] ok 108 - graphics matrix assignment
  [PDF::Content] ok 109 - base coordinates
  [PDF::Content] ok 110 - chained matrix transforms
  [PDF::Content] ok 111 - graphics to base user coordinates
  [PDF::Content] ok 112 - 
  [PDF::Content] ok 113 - graphics+text to base user coordinates, :text
  [PDF::Content] ok 114 - 
  [PDF::Content] ok 115 - text to graphics coordinates
  [PDF::Content] ok 116 - 
  [PDF::Content] ok 117 - chained matrix transforms
  [PDF::Content] ok 118 - SetCharWidth
  [PDF::Content] ok 119 - SetCharWidth
  [PDF::Content] ok 120 - SetCharWidthBBox
  [PDF::Content] ok 121 - SetCharWidthBBox
  [PDF::Content] ok 122 - SetCharWidthBBox
  [PDF::Content] ok 123 - drawing and painting
  [PDF::Content] ok 124 - drawing/painting, block form
  [PDF::Content] not ok 125 - unknown method/operator: .? invocation # TODO failing on rakudo blead
  [PDF::Content] # Failed test 'unknown method/operator: .? invocation'
  [PDF::Content] # at t/ops.t line 347
  [PDF::Content] # No such method 'Junk' for invocant of type 'PDF::Content'
  [PDF::Content] ok 126 - unknown method/operator: . invocation
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/page-tree.t
  [PDF::Content] 1..18
  [PDF::Content] ok 1 - global resources scoping
  [PDF::Content] ok 2 - global resources scoping
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] # Subtest: tree structure
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - 
  [PDF::Content]     ok 9 - 
  [PDF::Content]     ok 10 - 
  [PDF::Content]     1..10
  [PDF::Content] ok 11 - tree structure
  [PDF::Content] ok 12 - 
  [PDF::Content] # Subtest: pages by page number
  [PDF::Content]     ok 1 - page number 1
  [PDF::Content]     ok 2 - page number 2
  [PDF::Content]     ok 3 - page number 3
  [PDF::Content]     ok 4 - page number 4
  [PDF::Content]     ok 5 - page number 5
  [PDF::Content]     ok 6 - page number 6
  [PDF::Content]     ok 7 - page number 7
  [PDF::Content]     ok 8 - page number 8
  [PDF::Content]     ok 9 - page number 9
  [PDF::Content]     ok 10 - page number 10
  [PDF::Content]     1..10
  [PDF::Content] ok 13 - pages by page number
  [PDF::Content] # Subtest: iterate-pages
  [PDF::Content]     1..10
  [PDF::Content]     ok 1 - page iteration 1
  [PDF::Content]     ok 2 - page iteration 2
  [PDF::Content]     ok 3 - page iteration 3
  [PDF::Content]     ok 4 - page iteration 4
  [PDF::Content]     ok 5 - page iteration 5
  [PDF::Content]     ok 6 - page iteration 6
  [PDF::Content]     ok 7 - page iteration 7
  [PDF::Content]     ok 8 - page iteration 8
  [PDF::Content]     ok 9 - page iteration 9
  [PDF::Content]     ok 10 - page iteration 10
  [PDF::Content] ok 14 - iterate-pages
  [PDF::Content] ok 15 - 
  [PDF::Content] ok 16 - serialized page-index
  [PDF::Content] ok 17 - 
  [PDF::Content] ok 18 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/page.t
  [PDF::Content] 1..9
  [PDF::Content] ok 1 - The object does role 'PDF::Content::Page'
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/patterns.t
  [PDF::Content] ok 1 - 
  [PDF::Content] 1..1
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-align.t
  [PDF::Content] 1..9
  [PDF::Content] ok 1 - valign
  [PDF::Content] ok 2 - baseline
  [PDF::Content] ok 3 - valign
  [PDF::Content] ok 4 - baseline
  [PDF::Content] ok 5 - valign
  [PDF::Content] ok 6 - baseline
  [PDF::Content] ok 7 - valign
  [PDF::Content] ok 8 - baseline
  [PDF::Content] ok 9 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-bidi.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - # SKIP Text::FriBidi v0.0.4+ is required for :bidi tests
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-direction.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - # SKIP Text::FriBidi v0.0.4+ is required for :bidi tests
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-hyphenation.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-indent.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-margin.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-offset.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-style.t
  [PDF::Content] 1..3
  [PDF::Content] ok 1 - hello world (with kerning)
  [PDF::Content] ok 2 - shaping
  [PDF::Content] ok 3 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-verbatim.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/tags.t
  [PDF::Content] 1..11
  [PDF::Content] ok 1 - mark tag name
  [PDF::Content] ok 2 - mark tag mcid
  [PDF::Content] ok 3 - $.actual-text
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting::MarkedContent?
  [PDF::Content]     1..2
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting::MarkedContent)
  [PDF::Content] ok 4 - did we throws-like X::PDF::Content::OP::BadNesting::MarkedContent?
  [PDF::Content] ok 5 - outer tag name
  [PDF::Content] ok 6 - inner tag name
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - $.actual-text
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] ok 11 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/text-box-images.t
  [PDF::Content] 1..3
  [PDF::Content] ok 1 - $gfx.do returned rectangle
  [PDF::Content] ok 2 - $gfx.say returned rectangle
  [PDF::Content] ok 3 - images
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/text-box.t
  [PDF::Content] 1..21
  [PDF::Content] ok 1 - text-box comb
  [PDF::Content] # Subtest: text box basic
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - default align
  [PDF::Content]     ok 5 - default valign
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - space-width
  [PDF::Content]     ok 9 - $.content-width
  [PDF::Content]     ok 10 - $.content-height
  [PDF::Content]     1..10
  [PDF::Content] ok 2 - text box basic
  [PDF::Content] # Subtest: text box line
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     1..6
  [PDF::Content] ok 3 - text box line
  [PDF::Content] # Subtest: baseline adjustments
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     1..4
  [PDF::Content] ok 4 - baseline adjustments
  [PDF::Content] # Subtest: text box cloning
  [PDF::Content]     ok 1 - $.text
  [PDF::Content]     ok 2 - $.lines
  [PDF::Content]     ok 3 - $.content-width
  [PDF::Content]     ok 4 - $.content-height
  [PDF::Content]     ok 5 - $.font-size
  [PDF::Content]     ok 6 - $.font
  [PDF::Content]     ok 7 - $.height
  [PDF::Content]     ok 8 - 
  [PDF::Content]     ok 9 - 
  [PDF::Content]     ok 10 - 
  [PDF::Content]     1..10
  [PDF::Content] ok 5 - text box cloning
  [PDF::Content] # Subtest: text box rendering
  [PDF::Content]     ok 1 - text position
  [PDF::Content]     ok 2 - text position
  [PDF::Content]     ok 3 - $.content-width (squished)
  [PDF::Content]     ok 4 - $.content-height (squished)
  [PDF::Content]     1..4
  [PDF::Content] ok 6 - text box rendering
  [PDF::Content] ok 7 - $.clone with width constraint
  [PDF::Content] ok 8 - $.clone content-width
  [PDF::Content] ok 9 - text-box height
  [PDF::Content] ok 10 - $.clone with width constraint
  [PDF::Content] ok 11 - first line height
  [PDF::Content] ok 12 - text-box height
  [PDF::Content] ok 13 - text-box height - adjusted
  [PDF::Content] # Subtest: text updated
  [PDF::Content]     ok 1 - $.lines
  [PDF::Content]     ok 2 - $.content-width
  [PDF::Content]     ok 3 - $.content-height
  [PDF::Content]     ok 4 - $.font-size
  [PDF::Content]     ok 5 - $.font
  [PDF::Content]     ok 6 - $.height
  [PDF::Content]     1..6
  [PDF::Content] ok 14 - text updated
  [PDF::Content] ok 15 - simple text box
  [PDF::Content] # Subtest: overflow
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     1..5
  [PDF::Content] ok 16 - overflow
  [PDF::Content] # Subtest: zero width spaces
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     1..5
  [PDF::Content] ok 17 - zero width spaces
  [PDF::Content] # Subtest: variable spaces
  [PDF::Content]     1..0
  [PDF::Content] ok 18 - variable spaces
  [PDF::Content] # Subtest: empty text box
  [PDF::Content]     ok 1 - 
  [PDF::Content]     1..1
  [PDF::Content] ok 19 - empty text box
  [PDF::Content] # Subtest: text box margins
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - 
  [PDF::Content]     1..8
  [PDF::Content] ok 20 - text box margins
  [PDF::Content] # Subtest: font loading from content stream
  [PDF::Content]     ok 1 - # SKIP PDF::Font::Loader is needed for this test
  [PDF::Content]     1..1
  [PDF::Content] ok 21 - font loading from content stream
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/threads.t
  [PDF::Content] 1..3
  [PDF::Content] ok 1 - page insert race
  [PDF::Content] ok 2 - page update race
  [PDF::Content] ok 3 - save-as
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/util-transform-matrix.t
  [PDF::Content] ok 1 - null transform
  [PDF::Content] ok 2 - translate transform
  [PDF::Content] ok 3 - translate transform
  [PDF::Content] ok 4 - reflect transform
  [PDF::Content] ok 5 - rotate transform
  [PDF::Content] ok 6 - scale transform
  [PDF::Content] ok 7 - scale transform
  [PDF::Content] ok 8 - identity dot product
  [PDF::Content] ok 9 - translated dot product
  [PDF::Content] ok 10 - rotated dot product
  [PDF::Content] ok 11 - scaled dot product
  [PDF::Content] ok 12 - skew transform
  [PDF::Content] ok 13 - skew transform
  [PDF::Content] ok 14 - skew transform
  [PDF::Content] ok 15 - skew transform
  [PDF::Content] ok 16 - chained transforms
  [PDF::Content] ok 17 - chained reflect and rotate transforms
  [PDF::Content] ok 18 - multiply matrix
  [PDF::Content] ok 19 - dot
  [PDF::Content] ok 20 - dot
  [PDF::Content] ok 21 - inverse-dot
  [PDF::Content] ok 22 - inverse
  [PDF::Content] ok 23 - inverse multiplication
  [PDF::Content] ok 24 - identity
  [PDF::Content] ok 25 - non-identity
  [PDF::Content] 1..25
  ===> Testing [OK] for PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  ===> Installing: PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  ===> Install [OK] for PDF::Content:ver<0.9.11>:auth<zef:dwarring>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 4min 53.020s
               CPU time consumed: 7min 17.740s
                     Memory peak: 3G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p785914-i752890.service; invocation ID: e129ced8587145cfa13c2500854d2340
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: PDF::Content
  ===> Found: PDF::Content:ver<0.9.11>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [PDF::Content] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266865.785915.6856.13974326131/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz https://360.zef.pm/P/DF/PDF_CONTENT/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Fetching [OK]: PDF::Content:ver<0.9.11>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266865.785915.6856.13974326131/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  [PDF::Content] Command: tar -t -f ./d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  [PDF::Content] Command: tar -xvf ./d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz -C ../d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Extraction [OK]: PDF::Content to /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz
  ===> Testing: PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/basic.t
  [PDF::Content] 1..6
  [PDF::Content] ok 1 - basic op
  [PDF::Content] ok 2 - push raw content
  [PDF::Content] ok 3 - push raw content
  [PDF::Content] ok 4 - can't push bad raw content
  [PDF::Content] ok 5 - content ops
  [PDF::Content] ok 6 - rendered content
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/canvas.t
  [PDF::Content] 1..4
  [PDF::Content] ok 1 - unsafe content has been wrapped
  [PDF::Content] ok 2 - .has-pre-gfx()
  [PDF::Content] ok 3 - :!tidy disables wrapping
  [PDF::Content] ok 4 - safe content detected
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/colors.t
  [PDF::Content] 1..11
  [PDF::Content] ok 1 - rgb export
  [PDF::Content] ok 2 - color enum
  [PDF::Content] ok 3 - cmyk color list
  [PDF::Content] ok 4 - cmyk color list
  [PDF::Content] ok 5 - rgb color list
  [PDF::Content] ok 6 - rgb 3 hex digits
  [PDF::Content] ok 7 - rgb 6 hex digits
  [PDF::Content] ok 8 - cmyk 3 hex digits
  [PDF::Content] ok 9 - cmyk 6 hex digits
  [PDF::Content] ok 10 - color object
  [PDF::Content] ok 11 - unknown color name
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/content-blocks.t
  [PDF::Content] 1..12
  [PDF::Content] ok 1 - .graphics block
  [PDF::Content] ok 2 - .text block
  [PDF::Content] ok 3 - .tag content block
  [PDF::Content] ok 4 - .tag content block with dict
  [PDF::Content] ok 5 - top level tags
  [PDF::Content] ok 6 - @tags[0]
  [PDF::Content] ok 7 - @tags[1]
  [PDF::Content] ok 8 - @tags[2]
  [PDF::Content] ok 9 - marked content id
  [PDF::Content] ok 10 - marked content name
  [PDF::Content] ok 11 - marked content op
  [PDF::Content] ok 12 - marked content id[1]
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/core-font.t
  [PDF::Content] 1..67
  [PDF::Content] ok 1 - core-font-name
  [PDF::Content] ok 2 - core-font-name
  [PDF::Content] ok 3 - core-font-name
  [PDF::Content] ok 4 - core-font-name
  [PDF::Content] ok 5 - font-name
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - is-embedded
  [PDF::Content] ok 8 - is-subset
  [PDF::Content] ok 9 - is-core-font
  [PDF::Content] ok 10 - font-name
  [PDF::Content] ok 11 - enc
  [PDF::Content] ok 12 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 13 - .encode(...) sanity
  [PDF::Content] ok 14 - .decode(...) sanity
  [PDF::Content] ok 15 - charset
  [PDF::Content] ok 16 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 17 - font-name
  [PDF::Content] ok 18 - .enc
  [PDF::Content] ok 19 - font height
  [PDF::Content] ok 20 - 
  [PDF::Content] ok 21 - font height hanging
  [PDF::Content] ok 22 - font height @ 12pt
  [PDF::Content] ok 23 - font base-height @ 12pt
  [PDF::Content] ok 24 - font hanging height @ 12pt
  [PDF::Content] ok 25 - .encode(...) sanity
  [PDF::Content] ok 26 - charset
  [PDF::Content] ok 27 - differences
  [PDF::Content] ok 28 - The object is-a '"Font::AFM"'
  [PDF::Content] ok 29 - font-name
  [PDF::Content] ok 30 - .encode(...) sanity
  [PDF::Content] ok 31 - :font-family => font-name
  [PDF::Content] ok 32 - font caching
  [PDF::Content] ok 33 - extended chars encoding
  [PDF::Content] ok 34 - extended chars decoding
  [PDF::Content] ok 35 - to-dict (extended chars)
  [PDF::Content] ok 36 - stringwidth :!kern
  [PDF::Content] ok 37 - stringwidth :kern
  [PDF::Content] ok 38 - .kern(...)
  [PDF::Content] ok 39 - .shape(...) kerning
  [PDF::Content] ok 40 - .shape(...) !kerning
  [PDF::Content] ok 41 - .shape(...) ligatures
  [PDF::Content] ok 42 - win encoding
  [PDF::Content] ok 43 - win decoding
  [PDF::Content] ok 44 - win raw decoding
  [PDF::Content] ok 45 - mac encoding
  [PDF::Content] ok 46 - mac decoding
  [PDF::Content] ok 47 - mac raw decoding
  [PDF::Content] ok 48 - The object is-a '"Font::Metrics::zapfdingbats"'
  [PDF::Content] ok 49 - .enc
  [PDF::Content] ok 50 - .encode(...)
  [PDF::Content] ok 51 - .decode(...)
  [PDF::Content] ok 52 - .decode(...)
  [PDF::Content] ok 53 - The object is-a '"Font::Metrics::courier-bold"'
  [PDF::Content] ok 54 - The object is-a '"Font::Metrics::symbol"'
  [PDF::Content] ok 55 - .enc
  [PDF::Content] ok 56 - .encode(...)
  [PDF::Content] ok 57 - .decode(...)
  [PDF::Content] ok 58 - win differences encoding
  [PDF::Content] ok 59 - dfferences to-dict
  [PDF::Content] ok 60 - mac-extra differences encoding
  [PDF::Content] ok 61 - mac-extra differences decoding
  [PDF::Content] ok 62 - dfferences to-dict
  [PDF::Content] ok 63 - 
  [PDF::Content] ok 64 - 
  [PDF::Content] ok 65 - PDF font caching
  [PDF::Content] ok 66 - font uniqueness 1
  [PDF::Content] ok 67 - font uniqueness 2
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/current-point.t
  [PDF::Content] 1..10
  [PDF::Content] ok 1 - 
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/do.t
  [PDF::Content] 1..5
  [PDF::Content] ok 1 - form position
  [PDF::Content] ok 2 - image position
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/extended-ops.t
  [PDF::Content] 1..7
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::Unknown?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::Unknown)
  [PDF::Content]     ok 3 - .message matches Unknown content operator: 'BAZINGA'
  [PDF::Content] ok 1 - did we throws-like X::PDF::Content::OP::Unknown?
  [PDF::Content] ok 2 - regular op, extensions enabled
  [PDF::Content] ok 3 - extended sequence lives
  [PDF::Content] ok 4 - unknown single op
  [PDF::Content] ok 5 - extended single op
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'EX' (EndExtended) operator not matched by preceeding 'BX' (BeginExtended)
  [PDF::Content] ok 6 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 7 - rendered content
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/forms.t
  [PDF::Content] 1..2
  [PDF::Content] ok 1 - 
  [PDF::Content] ok 2 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/image-exceptions.t
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Image::UnknownType?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::UnknownType)
  [PDF::Content]     ok 3 - .message matches Unable to open as an image: t/images.t
  [PDF::Content] ok 1 - did we throws-like X::PDF::Content::Image::UnknownType?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Image::UnknownMimeType?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::UnknownMimeType)
  [PDF::Content]     ok 3 - .message matches Expected mime-type 'image/*' or 'application/pdf', got 'text': data:text/plain;base64,
  [PDF::Content] ok 2 - did we throws-like X::PDF::Content::Image::UnknownMimeType?
  [PDF::Content] # Subtest: PNG header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/lightbulb.gif image doesn't have a PNG header: "GIF89a\x[13]\0"
  [PDF::Content] ok 3 - PNG header-check
  [PDF::Content] # Subtest: JPEG header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/lightbulb.gif image doesn't have a JPEG header: "GI"
  [PDF::Content] ok 4 - JPEG header-check
  [PDF::Content] # Subtest: GIF header-check
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Image::WrongHeader)
  [PDF::Content]     ok 3 - .message matches t/images/basn0g01.png image doesn't have a GIF header: "\x[89]PNG\r\n"
  [PDF::Content] ok 5 - GIF header-check
  [PDF::Content] 1..5
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/images.t
  [PDF::Content] 1..196
  [PDF::Content] ok 1 - open jpeg - lives
  [PDF::Content] ok 2 - jpeg object
  [PDF::Content] ok 3 - jpeg type
  [PDF::Content] ok 4 - jpeg subtype
  [PDF::Content] ok 5 - jpeg width
  [PDF::Content] ok 6 - jpeg height
  [PDF::Content] ok 7 - jpeg bpc
  [PDF::Content] ok 8 - jpeg cs
  [PDF::Content] ok 9 - jpeg dict length
  [PDF::Content] ok 10 - jpeg encoded length
  [PDF::Content] ok 11 - jpeg width
  [PDF::Content] ok 12 - jpeg height
  [PDF::Content] ok 13 - 
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - open gif - lives
  [PDF::Content] ok 16 - gif object
  [PDF::Content] ok 17 - gif type
  [PDF::Content] ok 18 - gif subtype
  [PDF::Content] ok 19 - gif width
  [PDF::Content] ok 20 - gif height
  [PDF::Content] ok 21 - gif bpc
  [PDF::Content] ok 22 - gif cs
  [PDF::Content] ok 23 - gif dict length
  [PDF::Content] ok 24 - gif encoded length
  [PDF::Content] ok 25 - data-uri from file
  [PDF::Content] ok 26 - open PDF as image - lives
  [PDF::Content] ok 27 - PDF image width
  [PDF::Content] ok 28 - PDF image height
  [PDF::Content] ok 29 - open GIF data url - lives
  [PDF::Content] ok 30 - data-uri from source string
  [PDF::Content] ok 31 - open PNG data url - lives
  [PDF::Content] ok 32 - data-uri from source string
  [PDF::Content] ok 33 - round-trip open of PNG uri
  [PDF::Content] ok 34 - open png-1bit-gray - lives
  [PDF::Content] ok 35 - png-1bit-gray object
  [PDF::Content] ok 36 - png-1bit-gray type
  [PDF::Content] ok 37 - png-1bit-gray subtype
  [PDF::Content] ok 38 - png-1bit-gray width
  [PDF::Content] ok 39 - png-1bit-gray height
  [PDF::Content] ok 40 - png-1bit-gray filter
  [PDF::Content] ok 41 - png-1bit-gray color-space
  [PDF::Content] ok 42 - 
  [PDF::Content] ok 43 - png-1bit-gray decode bpc
  [PDF::Content] ok 44 - png-1bit-gray decode colors
  [PDF::Content] ok 45 - png-1bit-gray decode columns
  [PDF::Content] ok 46 - png-1bit-gray decode predictor
  [PDF::Content] ok 47 - open png-4bit-gray - lives
  [PDF::Content] ok 48 - png-4bit-gray object
  [PDF::Content] ok 49 - png-4bit-gray type
  [PDF::Content] ok 50 - png-4bit-gray subtype
  [PDF::Content] ok 51 - png-4bit-gray width
  [PDF::Content] ok 52 - png-4bit-gray height
  [PDF::Content] ok 53 - png-4bit-gray filter
  [PDF::Content] ok 54 - png-4bit-gray color-space
  [PDF::Content] ok 55 - 
  [PDF::Content] ok 56 - png-4bit-gray decode bpc
  [PDF::Content] ok 57 - png-4bit-gray decode colors
  [PDF::Content] ok 58 - png-4bit-gray decode columns
  [PDF::Content] ok 59 - png-4bit-gray decode predictor
  [PDF::Content] ok 60 - open png-8bit-gray - lives
  [PDF::Content] ok 61 - png-8bit-gray object
  [PDF::Content] ok 62 - png-8bit-gray type
  [PDF::Content] ok 63 - png-8bit-gray subtype
  [PDF::Content] ok 64 - png-8bit-gray width
  [PDF::Content] ok 65 - png-8bit-gray height
  [PDF::Content] ok 66 - png-8bit-gray filter
  [PDF::Content] ok 67 - png-8bit-gray color-space
  [PDF::Content] ok 68 - 
  [PDF::Content] ok 69 - png-8bit-gray decode bpc
  [PDF::Content] ok 70 - png-8bit-gray decode colors
  [PDF::Content] ok 71 - png-8bit-gray decode columns
  [PDF::Content] ok 72 - png-8bit-gray decode predictor
  [PDF::Content] ok 73 - open png-16bit-gray - lives
  [PDF::Content] ok 74 - png-16bit-gray object
  [PDF::Content] ok 75 - png-16bit-gray type
  [PDF::Content] ok 76 - png-16bit-gray subtype
  [PDF::Content] ok 77 - png-16bit-gray width
  [PDF::Content] ok 78 - png-16bit-gray height
  [PDF::Content] ok 79 - png-16bit-gray filter
  [PDF::Content] ok 80 - png-16bit-gray color-space
  [PDF::Content] ok 81 - 
  [PDF::Content] ok 82 - png-16bit-gray decode bpc
  [PDF::Content] ok 83 - png-16bit-gray decode colors
  [PDF::Content] ok 84 - png-16bit-gray decode columns
  [PDF::Content] ok 85 - png-16bit-gray decode predictor
  [PDF::Content] ok 86 - open png-8bit-rgb - lives
  [PDF::Content] ok 87 - png-8bit-rgb object
  [PDF::Content] ok 88 - png-8bit-rgb type
  [PDF::Content] ok 89 - png-8bit-rgb subtype
  [PDF::Content] ok 90 - png-8bit-rgb width
  [PDF::Content] ok 91 - png-8bit-rgb height
  [PDF::Content] ok 92 - png-8bit-rgb filter
  [PDF::Content] ok 93 - png-8bit-rgb color-space
  [PDF::Content] ok 94 - 
  [PDF::Content] ok 95 - png-8bit-rgb decode bpc
  [PDF::Content] ok 96 - png-8bit-rgb decode colors
  [PDF::Content] ok 97 - png-8bit-rgb decode columns
  [PDF::Content] ok 98 - png-8bit-rgb decode predictor
  [PDF::Content] ok 99 - open png-16bit-rgb - lives
  [PDF::Content] ok 100 - png-16bit-rgb object
  [PDF::Content] ok 101 - png-16bit-rgb type
  [PDF::Content] ok 102 - png-16bit-rgb subtype
  [PDF::Content] ok 103 - png-16bit-rgb width
  [PDF::Content] ok 104 - png-16bit-rgb height
  [PDF::Content] ok 105 - png-16bit-rgb filter
  [PDF::Content] ok 106 - png-16bit-rgb color-space
  [PDF::Content] ok 107 - 
  [PDF::Content] ok 108 - png-16bit-rgb decode bpc
  [PDF::Content] ok 109 - png-16bit-rgb decode colors
  [PDF::Content] ok 110 - png-16bit-rgb decode columns
  [PDF::Content] ok 111 - png-16bit-rgb decode predictor
  [PDF::Content] ok 112 - open png-8bit-rgb+alpha - lives
  [PDF::Content] ok 113 - png-8bit-rgb+alpha object
  [PDF::Content] ok 114 - png-8bit-rgb+alpha type
  [PDF::Content] ok 115 - png-8bit-rgb+alpha subtype
  [PDF::Content] ok 116 - png-8bit-rgb+alpha width
  [PDF::Content] ok 117 - png-8bit-rgb+alpha height
  [PDF::Content] ok 118 - png-8bit-rgb+alpha filter
  [PDF::Content] ok 119 - png-8bit-rgb+alpha color-space
  [PDF::Content] ok 120 - 
  [PDF::Content] ok 121 - png-8bit-rgb+alpha decode bpc
  [PDF::Content] ok 122 - png-8bit-rgb+alpha decode colors
  [PDF::Content] ok 123 - png-8bit-rgb+alpha decode columns
  [PDF::Content] ok 124 - png-8bit-rgb+alpha decode predictor
  [PDF::Content] ok 125 - open png-2bit-palette - lives
  [PDF::Content] ok 126 - png-2bit-palette object
  [PDF::Content] ok 127 - png-2bit-palette type
  [PDF::Content] ok 128 - png-2bit-palette subtype
  [PDF::Content] ok 129 - png-2bit-palette width
  [PDF::Content] ok 130 - png-2bit-palette height
  [PDF::Content] ok 131 - png-2bit-palette filter
  [PDF::Content] ok 132 - png-2bit-palette color-space
  [PDF::Content] ok 133 - 
  [PDF::Content] ok 134 - png-2bit-palette decode bpc
  [PDF::Content] ok 135 - png-2bit-palette decode colors
  [PDF::Content] ok 136 - png-2bit-palette decode columns
  [PDF::Content] ok 137 - png-2bit-palette decode predictor
  [PDF::Content] ok 138 - open png-8bit-gray+alpha - lives
  [PDF::Content] ok 139 - png-8bit-gray+alpha object
  [PDF::Content] ok 140 - png-8bit-gray+alpha type
  [PDF::Content] ok 141 - png-8bit-gray+alpha subtype
  [PDF::Content] ok 142 - png-8bit-gray+alpha width
  [PDF::Content] ok 143 - png-8bit-gray+alpha height
  [PDF::Content] ok 144 - png-8bit-gray+alpha filter
  [PDF::Content] ok 145 - png-8bit-gray+alpha color-space
  [PDF::Content] ok 146 - png-8bit-gray+alpha SMask
  [PDF::Content] ok 147 - 
  [PDF::Content] ok 148 - png-8bit-gray+alpha decode bpc
  [PDF::Content] ok 149 - png-8bit-gray+alpha decode colors
  [PDF::Content] ok 150 - png-8bit-gray+alpha decode columns
  [PDF::Content] ok 151 - png-8bit-gray+alpha decode predictor
  [PDF::Content] ok 152 - open png-16bit-gray+alpha - lives
  [PDF::Content] ok 153 - png-16bit-gray+alpha object
  [PDF::Content] ok 154 - png-16bit-gray+alpha type
  [PDF::Content] ok 155 - png-16bit-gray+alpha subtype
  [PDF::Content] ok 156 - png-16bit-gray+alpha width
  [PDF::Content] ok 157 - png-16bit-gray+alpha height
  [PDF::Content] ok 158 - png-16bit-gray+alpha filter
  [PDF::Content] ok 159 - png-16bit-gray+alpha color-space
  [PDF::Content] ok 160 - png-16bit-gray+alpha SMask
  [PDF::Content] ok 161 - 
  [PDF::Content] ok 162 - png-16bit-gray+alpha decode bpc
  [PDF::Content] ok 163 - png-16bit-gray+alpha decode colors
  [PDF::Content] ok 164 - png-16bit-gray+alpha decode columns
  [PDF::Content] ok 165 - png-16bit-gray+alpha decode predictor
  [PDF::Content] ok 166 - open png-8bit-rgb+alpha - lives
  [PDF::Content] ok 167 - png-8bit-rgb+alpha object
  [PDF::Content] ok 168 - png-8bit-rgb+alpha type
  [PDF::Content] ok 169 - png-8bit-rgb+alpha subtype
  [PDF::Content] ok 170 - png-8bit-rgb+alpha width
  [PDF::Content] ok 171 - png-8bit-rgb+alpha height
  [PDF::Content] ok 172 - png-8bit-rgb+alpha filter
  [PDF::Content] ok 173 - png-8bit-rgb+alpha color-space
  [PDF::Content] ok 174 - png-8bit-rgb+alpha SMask
  [PDF::Content] ok 175 - 
  [PDF::Content] ok 176 - png-8bit-rgb+alpha decode bpc
  [PDF::Content] ok 177 - png-8bit-rgb+alpha decode colors
  [PDF::Content] ok 178 - png-8bit-rgb+alpha decode columns
  [PDF::Content] ok 179 - png-8bit-rgb+alpha decode predictor
  [PDF::Content] ok 180 - open png-16bit-rgb+alpha - lives
  [PDF::Content] ok 181 - png-16bit-rgb+alpha object
  [PDF::Content] ok 182 - png-16bit-rgb+alpha type
  [PDF::Content] ok 183 - png-16bit-rgb+alpha subtype
  [PDF::Content] ok 184 - png-16bit-rgb+alpha width
  [PDF::Content] ok 185 - png-16bit-rgb+alpha height
  [PDF::Content] ok 186 - png-16bit-rgb+alpha filter
  [PDF::Content] ok 187 - png-16bit-rgb+alpha color-space
  [PDF::Content] ok 188 - png-16bit-rgb+alpha SMask
  [PDF::Content] ok 189 - 
  [PDF::Content] ok 190 - png-16bit-rgb+alpha decode bpc
  [PDF::Content] ok 191 - png-16bit-rgb+alpha decode colors
  [PDF::Content] ok 192 - png-16bit-rgb+alpha decode columns
  [PDF::Content] ok 193 - png-16bit-rgb+alpha decode predictor
  [PDF::Content] ok 194 - 
  [PDF::Content] ok 195 - 
  [PDF::Content] ok 196 - save-images - lives
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/op-exceptions.t
  [PDF::Content] # Subtest: did we throws-like X::Method::NotFound?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::Method::NotFound)
  [PDF::Content]     ok 3 - .message matches No such method 'Blah' for invocant of type 'PDF::Content'
  [PDF::Content] ok 1 - did we throws-like X::Method::NotFound?
  [PDF::Content] ok 2 - valid Restore
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'Q' (Restore) operator not matched by preceeding 'q' (Save)
  [PDF::Content] ok 3 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 4 - valid SetFont
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::UnknownResource)
  [PDF::Content]     ok 3 - .message matches Unknown Font resource: /F2
  [PDF::Content] ok 5 - did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::ArgCount?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::ArgCount)
  [PDF::Content]     ok 3 - .message matches Incorrect number of arguments in 'SC' (SetStrokeColor) command, expected 3 DeviceRGB colors, got: 2
  [PDF::Content] ok 8 - did we throws-like X::PDF::Content::OP::ArgCount?
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - valid SetGraphicsState
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::UnknownResource)
  [PDF::Content]     ok 3 - .message matches Unknown ExtGState resource: /GS2
  [PDF::Content] ok 11 - did we throws-like X::PDF::Content::UnknownResource?
  [PDF::Content] ok 12 - valid EndMarkedContent
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting)
  [PDF::Content]     ok 3 - .message matches Bad nesting; 'EMC' (EndMarkedContent) operator not matched by preceeding 'BMC' or 'BDC' (BeginMarkedContent)
  [PDF::Content] ok 13 - did we throws-like X::PDF::Content::OP::BadNesting?
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArrayArg?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArrayArg)
  [PDF::Content]     ok 3 - .message matches Invalid entry in 'TJ' (ShowSpaceText) array: ${}
  [PDF::Content] ok 16 - did we throws-like X::PDF::Content::OP::BadArrayArg?
  [PDF::Content] ok 17 - 
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::Error?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::Error)
  [PDF::Content]     ok 3 - .message matches Error processing 'w' (SetLineWidth) operator: Type check failed in binding to parameter '$val'; expected Numeric but got Str ("Fat")
  [PDF::Content] ok 18 - did we throws-like X::PDF::Content::OP::Error?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArgs?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArgs)
  [PDF::Content]     ok 3 - .message matches Bad 'Td' (TextMove) argument list: "extra-arg", 10, 20
  [PDF::Content] ok 19 - did we throws-like X::PDF::Content::OP::BadArgs?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::TooFewArgs?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::TooFewArgs)
  [PDF::Content]     ok 3 - .message matches Too few arguments to 'SC' (SetStrokeColor)
  [PDF::Content] ok 20 - did we throws-like X::PDF::Content::OP::TooFewArgs?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadArg?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadArg)
  [PDF::Content]     ok 3 - .message matches Bad 'SC' (SetStrokeColor) argument: "Foo"
  [PDF::Content] ok 21 - did we throws-like X::PDF::Content::OP::BadArg?
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::Unclosed?
  [PDF::Content]     1..3
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::Unclosed)
  [PDF::Content]     ok 3 - .message matches 'q' (Save) unmatched by closing 'Q' (Restore) at end of content stream
  [PDF::Content] ok 22 - did we throws-like X::PDF::Content::Unclosed?
  [PDF::Content] ok 23 - 
  [PDF::Content] 1..23
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/ops-introspection.t
  [PDF::Content] 1..20
  [PDF::Content] ok 1 - gsave initial
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - gsave saved
  [PDF::Content] ok 5 - gsave saved :delta
  [PDF::Content] ok 6 - graphics-state :delta
  [PDF::Content] ok 7 - .ops
  [PDF::Content] ok 8 - PDF write content
  [PDF::Content] ok 9 - content-dump
  [PDF::Content] ok 10 - 
  [PDF::Content] ok 11 - 
  [PDF::Content] ok 12 - gsave saved :delta
  [PDF::Content] ok 13 - graphics-state :delta
  [PDF::Content] ok 14 - 
  [PDF::Content] ok 15 - 
  [PDF::Content] ok 16 - 
  [PDF::Content] ok 17 - 
  [PDF::Content] ok 18 - gsave final
  [PDF::Content] ok 19 - graphics-state file
  [PDF::Content] ok 20 - context final
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/ops.t
  [PDF::Content] 1..126
  [PDF::Content] ok 1 - $g.CTM - initial
  [PDF::Content] ok 2 - $g.GraphicMatrix - updated
  [PDF::Content] ok 3 - $g.GraphicMatrix - updated again
  [PDF::Content] ok 4 - BeginText
  [PDF::Content] ok 5 - Tf
  [PDF::Content] ok 6 - $g.font-size
  [PDF::Content] ok 7 - $g.StrokeColorSpace - initial
  [PDF::Content] ok 8 - SCN (/DeviceGray)
  [PDF::Content] ok 9 - CS
  [PDF::Content] ok 10 - $g.StrokeColor - updated
  [PDF::Content] ok 11 - $g.StrokeColorSpace - updated
  [PDF::Content] ok 12 - StrokColor Op added
  [PDF::Content] ok 13 - StrokeColor Op optimised
  [PDF::Content] ok 14 - $g.StrokeColorSpace - initial
  [PDF::Content] ok 15 - wrong number of colors - dies
  [PDF::Content] ok 16 - $g.StrokeColor - updated again
  [PDF::Content] ok 17 - SCN (/DeviceRGB)
  [PDF::Content] ok 18 - $g.BeginMarkedContent
  [PDF::Content] ok 19 - MoveShowText
  [PDF::Content] ok 20 - $g.EndMarkedContent
  [PDF::Content] ok 21 - tags
  [PDF::Content] ok 22 - $g.StrokeColor - deviceN
  [PDF::Content] ok 23 - $g.FillColorSpace - initial
  [PDF::Content] ok 24 - CS
  [PDF::Content] ok 25 - $g.FillColorSpace - updated
  [PDF::Content] ok 26 - $g.TextLeading - initial
  [PDF::Content] ok 27 - TextLeading Op added
  [PDF::Content] ok 28 - assigment type-checking
  [PDF::Content] ok 29 - Op ignored
  [PDF::Content] ok 30 - TextLeading Op optimised
  [PDF::Content] ok 31 - $g.TextLeading - updated
  [PDF::Content] ok 32 - $g.WordSpacing - initial
  [PDF::Content] ok 33 - $g.WordSpacing - updated
  [PDF::Content] ok 34 - $g.HorizScaling - initial
  [PDF::Content] ok 35 - $g.HorizScaling - updated
  [PDF::Content] ok 36 - $g.TextRise - initial
  [PDF::Content] ok 37 - $g.TextRise - updated
  [PDF::Content] ok 38 - $g.CharSpacing - initial
  [PDF::Content] ok 39 - $g.CharSpacing - updated
  [PDF::Content] ok 40 - DashPattern - initial
  [PDF::Content] ok 41 - DashPattern - updated
  [PDF::Content] ok 42 - DashPattern - updated
  [PDF::Content] ok 43 - $g.TextMatrix - initial
  [PDF::Content] ok 44 - $g.TextMatrix - moved
  [PDF::Content] ok 45 - $g.TextMatrix - moved
  [PDF::Content] ok 46 - text-position
  [PDF::Content] ok 47 - text-position
  [PDF::Content] ok 48 - $g.text-position - rw accessors
  [PDF::Content] ok 49 - $g.text-position - rw accessors
  [PDF::Content] ok 50 - $g.TextMatrix - updated
  [PDF::Content] ok 51 - $g.TextMatrix - updated again
  [PDF::Content] ok 52 - MoveSetShowText
  [PDF::Content] ok 53 - $g.WordSpacing - MoveSetShow
  [PDF::Content] ok 54 - $g.CharSpacing - MoveSetShow
  [PDF::Content] ok 55 - The object does role 'PDF::Content::Canvas'
  [PDF::Content] ok 56 - FillAlpha Optimized
  [PDF::Content] ok 57 - FillAlpha op
  [PDF::Content] ok 58 - FillAlpha graphics resource
  [PDF::Content] ok 59 - FillAlpha graphics resource
  [PDF::Content] ok 60 - scn
  [PDF::Content] ok 61 - TJ
  [PDF::Content] ok 62 - Named operator
  [PDF::Content] ok 63 - invalid argument dies
  [PDF::Content] ok 64 - invalid operator dies
  [PDF::Content] ok 65 - content with unclosed "BT" - dies
  [PDF::Content] ok 66 - EndText
  [PDF::Content] ok 67 - $g.TextMatrix - outside of text block
  [PDF::Content] ok 68 - $g.GraphicMatrix - outside of text block
  [PDF::Content] ok 69 - content with unclosed "q" (gsave) - dies
  [PDF::Content] ok 70 - $g.GraphicMatrix - restored
  [PDF::Content] ok 71 - $g.TextMatrix - restored
  [PDF::Content] ok 72 - $g.TextLeading - restored
  [PDF::Content] ok 73 - $g.StrokeColorSpace - restored
  [PDF::Content] ok 74 - content with matching BT ... ET  q ... Q - lives
  [PDF::Content] ok 75 - RenderingIntent, initial
  [PDF::Content] ok 76 - 
  [PDF::Content] ok 77 - rendering intent - updated
  [PDF::Content] ok 78 - Flatness, initial
  [PDF::Content] ok 79 - 
  [PDF::Content] ok 80 - rendering intent - updated
  [PDF::Content] ok 81 - Flatness, updated
  [PDF::Content] ok 82 - RenderingIntent, restored
  [PDF::Content] ok 83 - Flatness, restored
  [PDF::Content] ok 84 - initial BlendMode
  [PDF::Content] ok 85 - BlendMode proxy
  [PDF::Content] ok 86 - get BlendMode
  [PDF::Content] ok 87 - restored BlendMode
  [PDF::Content] ok 88 - default MiterLimit
  [PDF::Content] ok 89 - MiterLimit proxy
  [PDF::Content] ok 90 - get MiterLimit
  [PDF::Content] ok 91 - SetMiterLimit
  [PDF::Content] ok 92 - get MiterLimit
  [PDF::Content] ok 93 - restored BlendMode
  [PDF::Content] ok 94 - basic parse
  [PDF::Content] ok 95 - Image ID
  [PDF::Content] ok 96 - Image ID
  [PDF::Content] ok 97 - Image EI
  [PDF::Content] ok 98 - can write image data
  [PDF::Content] ok 99 - inline-images
  [PDF::Content] ok 100 - image lines
  [PDF::Content] ok 101 - compile time ops parse
  [PDF::Content] ok 102 - Text block parse
  [PDF::Content] ok 103 - parse and comment
  [PDF::Content] ok 104 - content with comments
  [PDF::Content] ok 105 - comments import - lives
  [PDF::Content] ok 106 - comments import - head
  [PDF::Content] ok 107 - comments import - tail
  [PDF::Content] ok 108 - graphics matrix assignment
  [PDF::Content] ok 109 - base coordinates
  [PDF::Content] ok 110 - chained matrix transforms
  [PDF::Content] ok 111 - graphics to base user coordinates
  [PDF::Content] ok 112 - 
  [PDF::Content] ok 113 - graphics+text to base user coordinates, :text
  [PDF::Content] ok 114 - 
  [PDF::Content] ok 115 - text to graphics coordinates
  [PDF::Content] ok 116 - 
  [PDF::Content] ok 117 - chained matrix transforms
  [PDF::Content] ok 118 - SetCharWidth
  [PDF::Content] ok 119 - SetCharWidth
  [PDF::Content] ok 120 - SetCharWidthBBox
  [PDF::Content] ok 121 - SetCharWidthBBox
  [PDF::Content] ok 122 - SetCharWidthBBox
  [PDF::Content] ok 123 - drawing and painting
  [PDF::Content] ok 124 - drawing/painting, block form
  [PDF::Content] not ok 125 - unknown method/operator: .? invocation # TODO failing on rakudo blead
  [PDF::Content] # Failed test 'unknown method/operator: .? invocation'
  [PDF::Content] # at t/ops.t line 347
  [PDF::Content] # No such method 'Junk' for invocant of type 'PDF::Content'
  [PDF::Content] ok 126 - unknown method/operator: . invocation
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/page-tree.t
  [PDF::Content] 1..18
  [PDF::Content] ok 1 - global resources scoping
  [PDF::Content] ok 2 - global resources scoping
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] # Subtest: tree structure
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - 
  [PDF::Content]     ok 9 - 
  [PDF::Content]     ok 10 - 
  [PDF::Content]     1..10
  [PDF::Content] ok 11 - tree structure
  [PDF::Content] ok 12 - 
  [PDF::Content] # Subtest: pages by page number
  [PDF::Content]     ok 1 - page number 1
  [PDF::Content]     ok 2 - page number 2
  [PDF::Content]     ok 3 - page number 3
  [PDF::Content]     ok 4 - page number 4
  [PDF::Content]     ok 5 - page number 5
  [PDF::Content]     ok 6 - page number 6
  [PDF::Content]     ok 7 - page number 7
  [PDF::Content]     ok 8 - page number 8
  [PDF::Content]     ok 9 - page number 9
  [PDF::Content]     ok 10 - page number 10
  [PDF::Content]     1..10
  [PDF::Content] ok 13 - pages by page number
  [PDF::Content] # Subtest: iterate-pages
  [PDF::Content]     1..10
  [PDF::Content]     ok 1 - page iteration 1
  [PDF::Content]     ok 2 - page iteration 2
  [PDF::Content]     ok 3 - page iteration 3
  [PDF::Content]     ok 4 - page iteration 4
  [PDF::Content]     ok 5 - page iteration 5
  [PDF::Content]     ok 6 - page iteration 6
  [PDF::Content]     ok 7 - page iteration 7
  [PDF::Content]     ok 8 - page iteration 8
  [PDF::Content]     ok 9 - page iteration 9
  [PDF::Content]     ok 10 - page iteration 10
  [PDF::Content] ok 14 - iterate-pages
  [PDF::Content] ok 15 - 
  [PDF::Content] ok 16 - serialized page-index
  [PDF::Content] ok 17 - 
  [PDF::Content] ok 18 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/page.t
  [PDF::Content] 1..9
  [PDF::Content] ok 1 - The object does role 'PDF::Content::Page'
  [PDF::Content] ok 2 - 
  [PDF::Content] ok 3 - 
  [PDF::Content] ok 4 - 
  [PDF::Content] ok 5 - 
  [PDF::Content] ok 6 - 
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - 
  [PDF::Content] ok 9 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/patterns.t
  [PDF::Content] ok 1 - 
  [PDF::Content] 1..1
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-align.t
  [PDF::Content] 1..9
  [PDF::Content] ok 1 - valign
  [PDF::Content] ok 2 - baseline
  [PDF::Content] ok 3 - valign
  [PDF::Content] ok 4 - baseline
  [PDF::Content] ok 5 - valign
  [PDF::Content] ok 6 - baseline
  [PDF::Content] ok 7 - valign
  [PDF::Content] ok 8 - baseline
  [PDF::Content] ok 9 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-bidi.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - # SKIP Text::FriBidi v0.0.4+ is required for :bidi tests
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-direction.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - # SKIP Text::FriBidi v0.0.4+ is required for :bidi tests
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-hyphenation.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-indent.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-margin.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-offset.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-style.t
  [PDF::Content] 1..3
  [PDF::Content] ok 1 - hello world (with kerning)
  [PDF::Content] ok 2 - shaping
  [PDF::Content] ok 3 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/pdf-text-verbatim.t
  [PDF::Content] 1..1
  [PDF::Content] ok 1 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/tags.t
  [PDF::Content] 1..11
  [PDF::Content] ok 1 - mark tag name
  [PDF::Content] ok 2 - mark tag mcid
  [PDF::Content] ok 3 - $.actual-text
  [PDF::Content] # Subtest: did we throws-like X::PDF::Content::OP::BadNesting::MarkedContent?
  [PDF::Content]     1..2
  [PDF::Content]     ok 1 - code dies
  [PDF::Content]     ok 2 - right exception type (X::PDF::Content::OP::BadNesting::MarkedContent)
  [PDF::Content] ok 4 - did we throws-like X::PDF::Content::OP::BadNesting::MarkedContent?
  [PDF::Content] ok 5 - outer tag name
  [PDF::Content] ok 6 - inner tag name
  [PDF::Content] ok 7 - 
  [PDF::Content] ok 8 - $.actual-text
  [PDF::Content] ok 9 - 
  [PDF::Content] ok 10 - 
  [PDF::Content] ok 11 - 
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/text-box-images.t
  [PDF::Content] 1..3
  [PDF::Content] ok 1 - $gfx.do returned rectangle
  [PDF::Content] ok 2 - $gfx.say returned rectangle
  [PDF::Content] ok 3 - images
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/text-box.t
  [PDF::Content] 1..21
  [PDF::Content] ok 1 - text-box comb
  [PDF::Content] # Subtest: text box basic
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - default align
  [PDF::Content]     ok 5 - default valign
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - space-width
  [PDF::Content]     ok 9 - $.content-width
  [PDF::Content]     ok 10 - $.content-height
  [PDF::Content]     1..10
  [PDF::Content] ok 2 - text box basic
  [PDF::Content] # Subtest: text box line
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     1..6
  [PDF::Content] ok 3 - text box line
  [PDF::Content] # Subtest: baseline adjustments
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     1..4
  [PDF::Content] ok 4 - baseline adjustments
  [PDF::Content] # Subtest: text box cloning
  [PDF::Content]     ok 1 - $.text
  [PDF::Content]     ok 2 - $.lines
  [PDF::Content]     ok 3 - $.content-width
  [PDF::Content]     ok 4 - $.content-height
  [PDF::Content]     ok 5 - $.font-size
  [PDF::Content]     ok 6 - $.font
  [PDF::Content]     ok 7 - $.height
  [PDF::Content]     ok 8 - 
  [PDF::Content]     ok 9 - 
  [PDF::Content]     ok 10 - 
  [PDF::Content]     1..10
  [PDF::Content] ok 5 - text box cloning
  [PDF::Content] # Subtest: text box rendering
  [PDF::Content]     ok 1 - text position
  [PDF::Content]     ok 2 - text position
  [PDF::Content]     ok 3 - $.content-width (squished)
  [PDF::Content]     ok 4 - $.content-height (squished)
  [PDF::Content]     1..4
  [PDF::Content] ok 6 - text box rendering
  [PDF::Content] ok 7 - $.clone with width constraint
  [PDF::Content] ok 8 - $.clone content-width
  [PDF::Content] ok 9 - text-box height
  [PDF::Content] ok 10 - $.clone with width constraint
  [PDF::Content] ok 11 - first line height
  [PDF::Content] ok 12 - text-box height
  [PDF::Content] ok 13 - text-box height - adjusted
  [PDF::Content] # Subtest: text updated
  [PDF::Content]     ok 1 - $.lines
  [PDF::Content]     ok 2 - $.content-width
  [PDF::Content]     ok 3 - $.content-height
  [PDF::Content]     ok 4 - $.font-size
  [PDF::Content]     ok 5 - $.font
  [PDF::Content]     ok 6 - $.height
  [PDF::Content]     1..6
  [PDF::Content] ok 14 - text updated
  [PDF::Content] ok 15 - simple text box
  [PDF::Content] # Subtest: overflow
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     1..5
  [PDF::Content] ok 16 - overflow
  [PDF::Content] # Subtest: zero width spaces
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     1..5
  [PDF::Content] ok 17 - zero width spaces
  [PDF::Content] # Subtest: variable spaces
  [PDF::Content]     1..0
  [PDF::Content] ok 18 - variable spaces
  [PDF::Content] # Subtest: empty text box
  [PDF::Content]     ok 1 - 
  [PDF::Content]     1..1
  [PDF::Content] ok 19 - empty text box
  [PDF::Content] # Subtest: text box margins
  [PDF::Content]     ok 1 - 
  [PDF::Content]     ok 2 - 
  [PDF::Content]     ok 3 - 
  [PDF::Content]     ok 4 - 
  [PDF::Content]     ok 5 - 
  [PDF::Content]     ok 6 - 
  [PDF::Content]     ok 7 - 
  [PDF::Content]     ok 8 - 
  [PDF::Content]     1..8
  [PDF::Content] ok 20 - text box margins
  [PDF::Content] # Subtest: font loading from content stream
  [PDF::Content]     ok 1 - # SKIP PDF::Font::Loader is needed for this test
  [PDF::Content]     1..1
  [PDF::Content] ok 21 - font loading from content stream
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/threads.t
  [PDF::Content] 1..3
  [PDF::Content] MoarVM oops: MVM_str_hash_entry_size called with a stale hashtable pointer
  [PDF::Content]    at src/Raku/Metamodel/RoleToRoleApplier.nqp:379  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:register)
  [PDF::Content]  from src/Raku/Metamodel/RoleToRoleApplier.nqp:460  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:)
  [PDF::Content]  from src/Raku/Metamodel/RoleToRoleApplier.nqp:440  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:)
  [PDF::Content]  from src/Raku/Metamodel/RoleToRoleApplier.nqp:3  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:apply)
  [PDF::Content]  from src/Raku/Metamodel/ConcreteRoleHOW.nqp:78  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:)
  [PDF::Content]  from NQP::src/core/NQPLock.nqp:17  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/nqp/lib/NQPCORE.setting.moarvm:protect)
  [PDF::Content]  from src/Raku/Metamodel/Naming.nqp:51  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:protect)
  [PDF::Content]  from src/Raku/Metamodel/ConcreteRoleHOW.nqp:74  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:compose)
  [PDF::Content]  from src/Raku/Metamodel/ParametricRoleHOW.nqp:320  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:specialize_with)
  [PDF::Content]  from src/Raku/Metamodel/ParametricRoleHOW.nqp:197  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:)
  [PDF::Content]  from NQP::src/core/NQPLock.nqp:17  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/nqp/lib/NQPCORE.setting.moarvm:protect)
  [PDF::Content]  from src/Raku/Metamodel/Naming.nqp:51  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:protect)
  [PDF::Content]  from src/Raku/Metamodel/ParametricRoleHOW.nqp:141  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:specialize)
  [PDF::Content]  from src/Raku/Metamodel/ParametricRoleGroupHOW.nqp:137  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:specialize)
  [PDF::Content]  from src/Raku/Metamodel/ClassHOW.nqp:163  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:compose)
  [PDF::Content]  from src/Raku/Metamodel/Mixins.nqp:111  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:generate_mixin)
  [PDF::Content]  from src/Raku/Metamodel/Mixins.nqp:21  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:)
  [PDF::Content]  from src/Raku/Metamodel/Mixins.nqp:46  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/lib/Raku/Metamodel.moarvm:mixin)
  [PDF::Content]  from SETTING::src/core.c/operators.rakumod:69  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:infix:<but>)
  [PDF::Content]  from /home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/sources/188249658C26CB9B93EF2687277168E8219F0E8E (PDF::COS):87  (/home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/18/188249658C26CB9B93EF2687277168E8219F0E8E:add-role)
  [PDF::Content]  from /home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/sources/188249658C26CB9B93EF2687277168E8219F0E8E (PDF::COS):124  (/home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/18/188249658C26CB9B93EF2687277168E8219F0E8E:coerce)
  [PDF::Content]  from /home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/sources/188249658C26CB9B93EF2687277168E8219F0E8E (PDF::COS):126  (/home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/18/188249658C26CB9B93EF2687277168E8219F0E8E:coerce)
  [PDF::Content]  from /home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/sources/944862396906B8C72C67F3C44BE711015C04D1B7 (PDF::COS::Util):121  (/home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/94/944862396906B8C72C67F3C44BE711015C04D1B7:from-ast)
  [PDF::Content]  from /home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/sources/944862396906B8C72C67F3C44BE711015C04D1B7 (PDF::COS::Util):95  (/home/coke/sandbox/blin/installed/PDF_zef:dwarring_0.6.17_0/precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/94/944862396906B8C72C67F3C44BE711015C04D1B7:from-ast)
  [PDF::Content]  from SETTING::src/core.c/Rakudo/Iterator.rakumod:5884  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:push-all)
  [PDF::Content]  from SETTING::src/core.c/Iterator.rakumod:66  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:push-until-lazy)
  [PDF::Content]  from SETTING::src/core.c/Array.rakumod:306  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:STORE)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content/Ops.rakumod (PDF::Content::Ops):919  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/43/43C45B9CFFEC0EDB8AF37193FE8CBC55DDC3B7F2:)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content/Ops.rakumod (PDF::Content::Ops):918  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/43/43C45B9CFFEC0EDB8AF37193FE8CBC55DDC3B7F2:)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content/Ops.rakumod (PDF::Content::Ops):916  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/43/43C45B9CFFEC0EDB8AF37193FE8CBC55DDC3B7F2:op)
  [PDF::Content]  from <unknown>:1  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/43/43C45B9CFFEC0EDB8AF37193FE8CBC55DDC3B7F2:)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content/Ops.rakumod (PDF::Content::Ops):1035  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/43/43C45B9CFFEC0EDB8AF37193FE8CBC55DDC3B7F2:ops)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content/Text/Box.rakumod (PDF::Content::Text::Box):514  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/12/125DF6BFD9207ECA44D67E714C398F54E07002AC:render)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):379  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:print)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):320  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:print)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):430  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:print)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):401  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:say)
  [PDF::Content]  from t/threads.t:17  (<ephemeral file>:)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):64  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:)
  [PDF::Content]  from /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/lib/PDF/Content.rakumod (PDF::Content):62  (/home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11/t/.precomp/AA8E6398FF2DA462325294AF88D46499A4C31176/E8/E81EE597555C6FCD9ADBA5D63B6690B1831529ED:graphics)
  [PDF::Content]  from SETTING::src/core.c/traits.rakumod:546  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from t/threads.t:15  (<ephemeral file>:)
  [PDF::Content]  from SETTING::src/core.c/Rakudo/Internals/HyperRaceSharedImpl.rakumod:113  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:process-batch)
  [PDF::Content]  from SETTING::src/core.c/Rakudo/Internals/HyperPipeline.rakumod:124  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/Rakudo/Internals/HyperPipeline.rakumod:123  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/Rakudo/Internals/HyperPipeline.rakumod:114  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/Promise.rakumod:370  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/ThreadPoolScheduler.rakumod:911  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/ThreadPoolScheduler.rakumod:271  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/ThreadPoolScheduler.rakumod:249  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:run-one)
  [PDF::Content]  from SETTING::src/core.c/ThreadPoolScheduler.rakumod:290  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:)
  [PDF::Content]  from SETTING::src/core.c/Thread.rakumod:84  (/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/runtime/CORE.c.setting.moarvm:THREAD-ENTRY)
  [PDF::Content] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/d08934a0c783a280271680c48d2193a73bd1cc9f.tar.gz/PDF-Content-0.9.11 t/util-transform-matrix.t
  [PDF::Content] ok 1 - null transform
  [PDF::Content] ok 2 - translate transform
  [PDF::Content] ok 3 - translate transform
  [PDF::Content] ok 4 - reflect transform
  [PDF::Content] ok 5 - rotate transform
  [PDF::Content] ok 6 - scale transform
  [PDF::Content] ok 7 - scale transform
  [PDF::Content] ok 8 - identity dot product
  [PDF::Content] ok 9 - translated dot product
  [PDF::Content] ok 10 - rotated dot product
  [PDF::Content] ok 11 - scaled dot product
  [PDF::Content] ok 12 - skew transform
  [PDF::Content] ok 13 - skew transform
  [PDF::Content] ok 14 - skew transform
  [PDF::Content] ok 15 - skew transform
  [PDF::Content] ok 16 - chained transforms
  [PDF::Content] ok 17 - chained reflect and rotate transforms
  [PDF::Content] ok 18 - multiply matrix
  [PDF::Content] ok 19 - dot
  [PDF::Content] ok 20 - dot
  [PDF::Content] ok 21 - inverse-dot
  [PDF::Content] ok 22 - inverse
  [PDF::Content] ok 23 - inverse multiplication
  [PDF::Content] ok 24 - identity
  [PDF::Content] ok 25 - non-identity
  [PDF::Content] 1..25
  ===> Testing [FAIL]: PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  [PDF::Content] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Content:ver<0.9.11>:auth<zef:dwarring>
  ===> Install [OK] for PDF::Content:ver<0.9.11>:auth<zef:dwarring>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 3min 1.809s
               CPU time consumed: 4min 23.083s
                     Memory peak: 2.2G (swap: 0B)

  ```
  </details>
* [ ] [RakuPM](https://raku.land/zef:skyter10086/RakuPM) – Fail, Bisected: [a9267d8](https://github.com/rakudo/rakudo/commit/a9267d86e25eb26b20c150f8138a45aedf017bc4)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p790944-i795958.service; invocation ID: 8ce6529d472f4648a4e63bb5f0bed18b
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: RakuPM
  ===> Found: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [RakuPM] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267043.790946.111.83790888062207/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz https://360.zef.pm/R/AK/RAKUPM/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Fetching [OK]: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267043.790946.111.83790888062207/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  [RakuPM] Command: tar -t -f ./3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  [RakuPM] Command: tar -xvf ./3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz -C ../3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Extraction [OK]: RakuPM to /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Testing: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-bump-docs.t
  [RakuPM] 1..14
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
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
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 11 - ③ --no-sync-docs：README 保持旧版本示例（不同步）
  [RakuPM] ok 12 - ③ --no-sync-docs 只关文档同步，版本照样递增
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-02）
  [RakuPM] ==> [dry] 文档版本示例：README.md×1（Gamma:ver<0.1.0> → Gamma:ver<0.1.1>）
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 13 - ④ --dry：README 一个字节都没改
  [RakuPM] ok 14 - ④ --dry：META6 版本保持原样
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-bump.t
  [RakuPM] 1..12
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 1 - patch：0.1.0 → 0.1.1
  [RakuPM] ok 2 - patch：Changes 加了  \# \# 0.1.1
  [RakuPM] ok 3 - patch：旧版本头  \# \# 0.1.0 保留
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.2.0
  [RakuPM] ==> Changes 顶部加 ## 0.2.0 - 2026-12-02
  [RakuPM] ok 4 - minor：0.1.0 → 0.2.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 1.0.0
  [RakuPM] ==> Changes 顶部加 ## 1.0.0 - 2026-12-02
  [RakuPM] ok 5 - major：0.1.0 → 1.0.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 2.5.0
  [RakuPM] ==> Changes 顶部加 ## 2.5.0 - 2026-12-02
  [RakuPM] ok 6 - to：→ 2.5.0
  [RakuPM] ok 7 - star：当前版本 * 无法推断，bump 报错
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-02）
  [RakuPM] ==> [dry] 文档版本示例：找不到 Bump::Sample:ver<0.1.0>，无需同步
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 8 - dry：META6 未被改动
  [RakuPM] ok 9 - dry：返回目标版本 0.1.1
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 10 - nochanges：缺失 Changes 时创建并加版本头
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 11 - headline：文件标题仍在最前面（没被新条目挤下去）
  [RakuPM] ok 12 - headline：新版本条目落在标题之后
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-check.t
  [RakuPM] 1..17
  [RakuPM] ==> 创建发行版骨架：/tmp/author-check-792348/Clean
  [RakuPM]   · lib/Clean/Mod.rakumod
  [RakuPM]   · .gitignore
  [RakuPM]   · t/01-basic.rakutest
  [RakuPM]   · META6.json
  [RakuPM]   · Changes
  [RakuPM]   ✓ 完成。下一步：cd /tmp/author-check-792348/Clean && raku-pm refresh && raku-pm install .
  [RakuPM] ==> 重建 META6.json 的 provides：/tmp/author-check-792348/Clean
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-dist.t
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
  [RakuPM] ==> [dry] 将打包 /tmp/rakupm-dist-test-1796267066/D-dry → /tmp/rakupm-dist-test-1796267066/Dist-Sample-0.1.0.tar.gz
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-publish.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 场景1：publish 返回 ok
  [RakuPM] ok 2 - 场景1：落点目录 <repo>/Dist-Sample-0.1.0/ 已创建
  [RakuPM] ok 3 - 场景1：落点含 META6.json 与 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：落点 META6 name 正确
  [RakuPM] ok 5 - 场景1：落点 META6 version 正确
  [RakuPM] ok 6 - 场景2：同版本已存在、无 --force → 拒绝
  [RakuPM] ok 7 - 场景3：--force 覆盖同版本目录，返回 ok
  [RakuPM] ok 8 - 场景3：覆盖后内容仍在
  [RakuPM] ==> [dry] 将把 sdist 解包到：/tmp/rakupm-publish-test-1796267067/repo4/Dist-Sample-0.1.0
  [RakuPM]   （未写入任何文件）
  [RakuPM] ok 9 - 场景4：--dry 返回 ok 且落点目录未创建
  [RakuPM] ok 10 - 场景5：--from 复用现成包，返回 ok
  [RakuPM] ok 11 - 场景5：复用包的落点含 META6.json
  [RakuPM] ok 12 - 场景6：version=* 预检不过，publish 拒发布
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-refresh.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-remote.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-upload.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/bin-path-order.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/build.t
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
  [RakuPM]   · BuildApp:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-build-793077-1796267146/app
  [RakuPM]   · 先装构建依赖：BuildHelper
  [RakuPM] ==> 存入存储：BuildHelper 0.1 (25f56f78)
  [RakuPM] ==> 已暂存 BuildHelper 0.1（待整链通过后晋升）
  [RakuPM]   · 构建：BuildApp 1.0（Build.pm）
  [RakuPM] ==> 存入存储：BuildApp 1.0 (09b5d5e5)
  [RakuPM] ==> 已暂存 BuildApp 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-build-793077-1796267146/client-target/raku-pm.lock
  [RakuPM] ok 24 - build-depends 被先安装进 site
  [RakuPM] ok 25 - 目标包 BuildApp 安装成功
  [RakuPM] ok 26 - 构建产物（借助 build-depends 生成）被复制进 store
  [RakuPM] ok 27 - 装完后加载 BuildApp 成功
  [RakuPM] ok 28 - 装完后 %?RESOURCES<built.txt> 读到构建时写入的内容
  [RakuPM] ok 29 - Linux 形状（lib<名>.so）的资源声明不被误判为过时
  [RakuPM] ok 30 - store META6 保留 libraries/mydemo 声明（磁盘上是 libmydemo.so）
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/builder-field.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/builder-quote.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/by-distro-depends.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/clean.t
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
  [RakuPM] ok 13 - 算出了可回收空间（1235 字节）
  [RakuPM] ok 14 - 试算后 1.0.0 仍在（plan 不删任何东西）
  [RakuPM] ok 15 - 试算后下载缓存仍在
  [RakuPM] ok 16 - --all 时回收索引缓存
  [RakuPM] ok 17 - --all 时回收 git 克隆缓存
  [RakuPM] ok 18 - --name 时只回收该发行版的条目（dist/index 等不受影响）
  [RakuPM] ok 19 - --older-than=1 天时刚建的缓存不回收
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-793890-1796267159
  [RakuPM] 旧版本快照（1 项，1.0 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.0 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-793890-1796267159/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-793890-1796267159/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] 这是【试算】，没有删除任何文件。
  [RakuPM] 确认无误后执行：raku-pm clean --yes
  [RakuPM] ok 20 - run(:dry) 不删任何东西
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-793890-1796267159
  [RakuPM] 旧版本快照（1 项，1.0 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.0 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-793890-1796267159/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-793890-1796267159/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-793890-1796267159/cache/index-zef.json.tmp-4242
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-flags.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-spec.t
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
  [RakuPM] ok 16 - 别的命令的旗标不在（version 没有 --pin）
  [RakuPM] ok 17 - 拼错的旗标不在白名单 —— 这正是它能被拦下的依据
  [RakuPM] ok 18 - 每个命令都有分组（漏登：无）
  [RakuPM] ok 19 - install 会写前缀
  [RakuPM] ok 20 - self-upgrade 会写前缀
  [RakuPM] ok 21 - installed 是读命令，不算写前缀
  [RakuPM] ok 22 - which 是读命令，不算写前缀
  [RakuPM] ok 23 - install 可能联网
  [RakuPM] ok 24 - search 可能联网
  [RakuPM] ok 25 - installed 不联网
  [RakuPM] ok 26 - help 不联网
  [RakuPM] ok 27 - completion-script(bash) 非空
  [RakuPM] ok 28 - completion-script(zsh) 非空
  [RakuPM] ok 29 - completion-script(fish) 非空
  [RakuPM] ok 30 - completion-script(pwsh) 非空
  [RakuPM] ok 31 - bash 补全含函数名 _raku_pm
  [RakuPM] ok 32 - zsh 走 bashcompinit
  [RakuPM] ok 33 - fish 用 complete -c
  [RakuPM] ok 34 - pwsh 用 Register-ArgumentCompleter
  [RakuPM] ok 35 - pwsh 与 powershell 是同一个别名（输出一致）
  [RakuPM] 1..35
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-version.t
  [RakuPM] ok 1 - bin/raku-pm.raku 存在
  [RakuPM] ok 2 - version 命令退出码 0
  [RakuPM] ok 3 - 报出版本号：raku-pm v1.1.6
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/client-write-lock.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/conflict-msg.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/depends.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/dist-cmdline.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/distribution-fields.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/eco-conditional-get.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/eco-memory-index.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/external-deps.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/file-lock-token.t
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
  [RakuPM] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [RakuPM] Could not obtain non-blocking, exclusive lock: Failed to lock filehandle: 11
  [RakuPM]   in method held-by-other at /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz/lib/RakuPM/FileLock.rakumod (RakuPM::FileLock) line 217
  [RakuPM]   in block <unit> at t/file-lock-token.t line 99
  [RakuPM] ok 20 - ⑦ 凭证对应的锁没被占 → 不放行
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/find-providers.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - find-providers(Log::Async) 非空
  [RakuPM] ok 2 - find-providers 每个元素都是 Str（无嵌套数组）
  [RakuPM] ok 3 - find-providers(Log::Async::Logger) 命中发行版 Log::Async
  [RakuPM] ok 4 - versions-providing 能消费 find-providers 的结果（无 Array 类型错误）
  [RakuPM] ok 5 - 结果含正主发行版 Log::Async
  [RakuPM] ok 6 - 结果含漂移发行版 Some::Other
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ghost-provides.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/git-cache-key-safety.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/help.t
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
  [RakuPM] ok 28 - help-all：是完整手册（实际 386 行）
  [RakuPM] 1..28
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-debug.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-post-json.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-wire.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - Tinyish：If-None-Match 真的出现在请求头里（不能塞进 .new）
  [RakuPM] ok 2 - Tinyish：304 被识别为「未修改」
  [RakuPM] ok 3 - Tinyish：停流时 2s 超时生效（实测 2.1s，未无限挂）
  [RakuPM] ok 4 - Tinyish：超时后后端按失败处理（不是静默成功）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-build-warning.t
  [RakuPM] ok 1 - NoRes：install 主动提示「构建痕迹」
  [RakuPM] ok 2 - NoRes：告警点名缺失的资源 libraries/ghost
  [RakuPM] ok 3 - NoRes：consistency-issues 仍能报出（抽取未破坏）
  [RakuPM] ok 4 - Skipped：install 提示被 --no-build 跳过
  [RakuPM] ok 5 - PlainY：正常包 install 不刷构建噪音
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-git-url-heuristic.t
  [RakuPM] ok 1 - A3: 本地 .git 目录未被误当 git URL 去 clone
  [RakuPM] ok 2 - A3: 本地 .git 目录被当本地安装（install-from-dir）
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-options.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - test-timeout 默认 0
  [RakuPM] ok 2 - pins 默认空
  [RakuPM] ok 3 - recursive 默认 False
  [RakuPM] ok 4 - keep-store 默认 False
  [RakuPM] ok 5 - 全默认时 describe 返回 (默认)
  [RakuPM] ok 6 - with 改 pins 生效
  [RakuPM] ok 7 - 原对象不被污染（不可变）
  [RakuPM] ok 8 - describe 含 test-timeout
  [RakuPM] ok 9 - describe 含 recursive
  [RakuPM] ok 10 - describe 含 keep-store
  [RakuPM] ok 11 - describe 含 pins 计数
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/installer-generations.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/installer-shell-templates.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-failure-nojson.t
  [RakuPM] ok 1 - JSON 缺失时，内置兜底规则仍识别 Log::Async 12-context（Windows）
  [RakuPM] ok 2 - JSON 缺失时，非 Log::Async 包仍不识别
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-test-failure.t
  [RakuPM] ok 1 - Log::Async 12-context 的 Windows 失败特征被正确识别（真实双反斜杠形态，仅 Windows）
  [RakuPM] ok 2 - Log::Async 12-context（理想单反斜杠形态）也能识别
  [RakuPM] ok 3 - 非 12-context 测试文件不识别
  [RakuPM] ok 4 - 非 Log::Async 包不识别
  [RakuPM] ok 5 - 通用语法错误不识别为已知失败
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-windows-failures-data.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ledger.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-index-cache.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-repo.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 传目录 → 识别为本地仓库（已添加本地仓库 'my-dists' → /tmp/rakupm-localrepo-795291-1796267198/my-dists（优先级  \#4）
  [RakuPM] #   目录即索引：往里放「含 META6.json 的子目录」就等于收录一个发行版）
  [RakuPM] ok 2 - 配置里写入了 1 条该目录的 local 条目
  [RakuPM] ok 3 - 名字默认取目录 basename
  [RakuPM] ok 4 - 本地仓库路径存为绝对路径
  [RakuPM] ok 5 - --name 可自定义本地仓库名字
  [RakuPM] ok 6 - 重复添加会被挡住（本地仓库 'my-dists' 已在列表中（/tmp/rakupm-localrepo-795291-1796267198/my-dists））
  [RakuPM] ok 7 - 重复添加后仍然只有 1 条
  [RakuPM] ok 8 - 按路径可移除本地仓库（已移除仓库 'my-dists'）
  [RakuPM] ok 9 - 移除后条目已消失
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-skip-bad-meta.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - 坏 META 文件被跳过，正常包 Good::Pkg 仍被索引
  [RakuPM] ok 2 - 根目录坏 META 数组未被当成发行版
  [RakuPM] ok 3 - 子目录坏 META 数组未被当成发行版
  [RakuPM] ok 4 - find-providers(Good::Pkg) 命中 Good::Pkg
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/lock-file.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-795337-1796267199/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-795337-1796267199/proj.lock
  [RakuPM] ok 1 - override: install-from-dir 不抛异常
  [RakuPM] ok 2 - override: 锁落到显式 lock-path
  [RakuPM] ok 3 - override: target 内不再生成 raku-pm.lock（已外置到项目路径）
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-795337-1796267199/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-795337-1796267199/target-default/raku-pm.lock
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/match.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/md5.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/message.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta-definedness.t
  [RakuPM] ok 1 - 不加守卫时确实喷 string-context 警告（这就是要防的坑）
  [RakuPM] ok 2 - 警告不影响退出码（所以它很容易被忽略，只在 stderr 上刷一行）
  [RakuPM] ok 3 - 不加守卫时语义仍正确（只是吵）
  [RakuPM] ok 4 - 加上 // 兜底后完全没有 string-context 警告
  [RakuPM] ok 5 - 加了守卫仍正常退出
  [RakuPM] ok 6 - 加了守卫语义不变
  [RakuPM] ok 7 - 两种写法的判定结果一致
  [RakuPM] ok 8 - 没有任何 meta<...> 直接做字符串比较的地方（都必须先 // 兜 undefined）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta-type-errors.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta6-local.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/multi-version.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/named-arg-check.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/named-arg-wiring.t
  [RakuPM] ok 1 - 前提：两个版本都已装
  [RakuPM] 已卸载 Wire 2.0.0
  [RakuPM] 以下 1 个包不再被任何已装包依赖（当初是作为依赖装进来的）：
  [RakuPM]   · Wire 1.1.0
  [RakuPM]   raku-pm autoremove        可以把它们一起清掉
  [RakuPM]   raku-pm autoremove --dry  只看不动
  [RakuPM] ok 2 - 按版本卸载：只清掉 2.0.0，1.1.0 保留（修复前 `:$ver` 被静默丢弃 → 两个版本全被删掉）
  [RakuPM] ok 3 - 账本条目仍在（不是把整包连根拔起）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-lib-scan.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-lib.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-normalize.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - Linux：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 2 - Linux：macOS/Windows 候选被丢弃
  [RakuPM] ok 3 - macOS：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 4 - macOS：Linux/Windows 候选被丢弃
  [RakuPM] ok 5 - Windows：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 6 - Windows：Linux/macOS 候选被丢弃
  [RakuPM] ok 7 - 未知/无扩展名库原样保留，不被误并
  [RakuPM] ok 8 - 单一平台无关库名保持不变
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-search-path.t
  [RakuPM] ok 1 - 搜索路径非空
  [RakuPM] ok 2 - 搜索路径没有重复项
  [RakuPM] ok 3 - 搜索路径没有以分隔符结尾的（避免拼出双斜杠）
  [RakuPM] ok 4 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] ok 5 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/p1-readonly-cmds.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/path-safety.t
  [RakuPM] 1..85
  [RakuPM] ok 1 - 合法分量「A::B::C」→「A-B-C」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 2 - 合法分量「2026.08」→「2026.08」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 3 - 合法分量「0.2」→「0.2」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 4 - 合法分量「File::Temp」→「File-Temp」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 5 - 合法分量「RakuPM」→「RakuPM」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 6 - 合法分量「JSON::Fast」→「JSON-Fast」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 7 - 合法分量「foo-bar」→「foo-bar」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 8 - 合法分量「v0.2.0」→「v0.2.0」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 9 - 合法分量「1.0.0+meta」→「1.0.0+meta」（与旧映射一致，历史条目不失联）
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
  [RakuPM] ok 32 - Windows 保留字符「|」编码成「%7C」（不拒绝，理由见上）
  [RakuPM] ok 33 - Windows 保留字符「<」编码成「%3C」（不拒绝，理由见上）
  [RakuPM] ok 34 - Windows 保留字符「?」编码成「%3F」（不拒绝，理由见上）
  [RakuPM] ok 35 - Windows 保留字符「"」编码成「%22」（不拒绝，理由见上）
  [RakuPM] ok 36 - Windows 保留字符「*」编码成「%2A」（不拒绝，理由见上）
  [RakuPM] ok 37 - Windows 保留字符「%」编码成「%25」（不拒绝，理由见上）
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/pin.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/platform-centralized.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/platform.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prefix-isolation.t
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
  [RakuPM]   · PromoProbe:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-prefix-iso-796189/src
  [RakuPM] ==> 存入存储：PromoProbe 1.0 (1d067b02)
  [RakuPM] ==> 已暂存 PromoProbe 1.0（待整链通过后晋升）
  [RakuPM] ==> bin/rakupm-promo-probe-796189 ← 复制
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-prefix-iso-796189/tgt-real/raku-pm.lock
  [RakuPM] ok 19 - 正控：bin wrapper 确实落进了自己的前缀 <前缀>/bin/
  [RakuPM] ok 20 - 自定义前缀装包后，全局 site/bin（/tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/share/perl6/site/bin）里没有该 wrapper
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prefix.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/provides-scan.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prune-other-versions.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/query-commands.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/query-installed-store.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.9.2>:auth<demo>   ← 本地目录: /tmp/rakupm-query-796397-1796267240/Dual-0.9.2-src
  [RakuPM] ==> 存入存储：Dual 0.9.2 (f135bec6)
  [RakuPM] ==> 已暂存 Dual 0.9.2（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-796397-1796267240/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.13.0>:auth<demo>   ← 本地目录: /tmp/rakupm-query-796397-1796267240/Dual-0.13.0-src
  [RakuPM] ==> 存入存储：Dual 0.13.0 (148562cd)
  [RakuPM] ==> 已暂存 Dual 0.13.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-796397-1796267240/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Lone:ver<1.2.3>:auth<demo>   ← 本地目录: /tmp/rakupm-query-796397-1796267240/Lone-1.2.3-src
  [RakuPM] ==> 存入存储：Lone 1.2.3 (57126e46)
  [RakuPM] ==> 已暂存 Lone 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-796397-1796267240/t/raku-pm.lock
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
  [RakuPM] ok 16 - store：显示版本目录完整路径（/tmp/rakupm-query-796397-1796267240/t/store/Dual/0.13.0）
  [RakuPM] ok 17 - store <模块> 退出码 0
  [RakuPM] ok 18 - store <模块>：标题带模块名
  [RakuPM] ok 19 - store <模块>：列出低版本
  [RakuPM] ok 20 - store <模块>：激活版本标 *
  [RakuPM] ok 21 - store <模块>：不列出其它包
  [RakuPM] ok 22 - store <模块>：低版本也带完整路径
  [RakuPM] ok 23 - store <不存在> 退出码 0
  [RakuPM] ok 24 - store <不存在>：提示没有
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/rakulib-shadow.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - 1) 链上无 RakuPM：静默
  [RakuPM] ok 2 - 2) 单一版本：静默
  [RakuPM] ok 3 - 3) 同版散落多仓库：静默
  [RakuPM] ok 4 - 4) 跨仓库多版本：打印警告
  [RakuPM] ok 5 - 4) 警告含当前版本号
  [RakuPM] ok 6 - 4) 警告含被遮蔽的旧版本号
  [RakuPM] ok 7 - 5) FileSystem 仓库被排除，不误报
  [RakuPM] ok 8 - 6) 单仓库内多版本：静默（CUR 取最高，无害）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/reinstall.t
  [RakuPM] 1..21
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
  [RakuPM] ok 11 - reinstall 未装包退化为 install 不抛异常
  [RakuPM] ok 12 - 退化 install 后 FreshPkg 落入账本
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 1.0.0 (e77ef466)
  [RakuPM]   · 运行测试：DuoPkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<2.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 2.0.0 (71fe69c9)
  [RakuPM]   · 运行测试：DuoPkg 2.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 2.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-796514-1796267245/target/raku-pm.lock
  [RakuPM] ok 18 - reinstall 未装包 + :version("")（CLI 修复前的兜底形态）不抛异常
  [RakuPM] ok 19 - 空串 version 走退化 install 后仍落入账本
  [RakuPM] ok 20 - 装的是仓库里那个版本（修复前会因"= "约束而报「找不到模块」）
  [RakuPM] ok 21 - 调 install/reinstall 时 version 的兜底值不是空串（须与 install 一致用未定义 Str）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/repositories-default.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 默认索引为 zef + cpan + rea + 本地
  [RakuPM] ok 2 - zef 是第一个默认索引
  [RakuPM] ok 3 - local 在默认列表末尾
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resolve-provides.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resolver-core-modules.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resources.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/run-suite-docs.t
  [RakuPM] 1..7
  [RakuPM] ok 1 - tools/run-suite.raku 存在（回归门禁脚本不许被删）
  [RakuPM] ok 2 - 发布包内容纪律检查（check-shipped-docs）仍作为独立一行接在 check-docs 上
  [RakuPM] ok 3 - 文档纪律校验通过（退出码 0）
  [RakuPM] ok 4 - 文档纪律校验没有 FAIL 项（版本号三处一致 / provides 与 lib 互为全集）
  [RakuPM] ok 5 - 耗时小结（print-timings）仍作为独立一行被调用
  [RakuPM] ok 6 - --no-timings 既在帮助文本里、也在参数解析里（两处缺一都是坑）
  [RakuPM] ok 7 - 防漏跑检查仍作为独立一行留在调度里（未执行的用例不许变成绿灯）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-ecosystem.t
  [RakuPM] 1..5
  [RakuPM] ==> 拉取生态索引 [cpan1]：https://example.com/cpan1.json
  [RakuPM] ok 1 - search-rows 按发行名找到 Terminal::Spinners（自加载索引）
  [RakuPM] ok 2 - search-rows 大小写不敏感
  [RakuPM] ok 3 - search-rows 按发行名子串命中 JSON::Fast
  [RakuPM] ok 4 - search-rows 不按 description 命中（太广问题已修）
  [RakuPM] ok 5 - find-providers 自加载索引后按发行名反向命中
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-local.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-rank.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - foo 命中全部 6 个包（名 3 档 + 模块名 3 档）
  [RakuPM] ok 2 - search 按相关度排序：名精确(0) < 名前缀(1) < 名子串(2) < 模块精确(3) < 模块前缀(4) < 模块子串(5)
  [RakuPM] ok 3 - Foo 名精确 _score=0
  [RakuPM] ok 4 - Foobar 名前缀 _score=1
  [RakuPM] ok 5 - Barfoo 名子串 _score=2
  [RakuPM] ok 6 - Qux 模块名精确 _score=3
  [RakuPM] ok 7 - Quux 模块名前缀 _score=4
  [RakuPM] ok 8 - Corge 模块名子串 _score=5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/shell-env.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/site-install.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · SubPkg:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-site-796984-1796267270/subdir-src
  [RakuPM] ==> 存入存储：SubPkg 1.0 (becf4af1)
  [RakuPM] ==> 已暂存 SubPkg 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-site-796984-1796267270/subdir-target/raku-pm.lock
  [RakuPM] ok 1 - CUR::Installation 认得 SubPkg（provides 路径生效）
  [RakuPM] ok 2 - CUR::Installation 里 SubPkg 的 provides 包含 Sub::Child（嵌套 hash）
  [RakuPM] ok 3 - raku -I <lib-spec> 能 use Sub::Child 并调 ping()
  [RakuPM] ok 4 - 子进程成功退出（不在编译时报"找不到模块"）
  [RakuPM] ok 5 - use 不存在的模块确实会失败（防假阳性）
  [RakuPM] ok 6 - lib/ 下所有 .rakumod 都在 META6 provides 里（缺失: 无）
  [RakuPM] 1..6
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/spec.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-depends-fidelity.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-lock.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-precomp.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - store 条目里不含 .precomp（否则指纹计算会慢十几倍）
  [RakuPM] ok 3 - 真正的源码文件仍然收进了 store
  [RakuPM] ok 4 - META.json 仍然写进了 store
  [RakuPM] ok 5 - 新条目的指纹与自身内容一致（verify 通过）
  [RakuPM] ok 6 - 源码目录自己的 .precomp 没有被破坏（只影响 store 副本）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-provides-ext.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - .rakumod 模块 Foo::Bar 仍然被识别进 META6 provides
  [RakuPM] ok 3 - .pm6 模块 Qux 仍然被识别进 META6 provides（没把有效扩展名一并误删）
  [RakuPM] ok 4 - .rakudoc 文档 Foo::Baz 不计入 META6 provides（C 修复：文档不是模块）
  [RakuPM] ok 5 - META6.json provides 的值里不含任何 .rakudoc 路径
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-verify.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/test-cwd-relative.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 测试文件的调用路径按 zef 语义计算为 t/ 相对形式
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RelProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-relpath-797088-1796267274/relsrc
  [RakuPM] ==> 存入存储：RelProbe 0.1.0 (75aae8cf)
  [RakuPM]   · 运行测试：RelProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-rel.rakutest
  [RakuPM] ==> 已暂存 RelProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-relpath-797088-1796267274/target/raku-pm.lock
  [RakuPM] ok 2 - 夹具测试记录 $?FILE 并断言调用形态 → 安装不炸
  [RakuPM] ok 3 - marker 记录路径以 t/01-rel.rakutest 结尾（zef 语义的相对调用），实际：/tmp/rakupm-relpath-797088-1796267274/relsrc/t/01-rel.rakutest
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/test-depends.t
  [RakuPM] ok 1 - 顶层 test-depends（数组）归一为 {模块 => 约束}
  [RakuPM] ok 2 - 顶层 test-depends（Hash 带约束）归一
  [RakuPM] ok 3 - 顶层 test-depends 为空数组时回退到 depends.test.requires
  [RakuPM] ok 4 - 无 test-depends → 空 Hash
  [RakuPM] ok 5 - from-meta-file 保留 test-depends
  [RakuPM] ok 6 - phase-depends-from(test) 等价于 test-depends-from
  [RakuPM] ok 7 - phase-depends-from(build) 归一顶层 build-depends
  [RakuPM] ok 8 - phase-depends-from(build) 等价于 build-depends-from
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/tester-log.t
  [RakuPM] 1..2
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · LogProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-tlog-797131-1796267276/logsrc
  [RakuPM] ==> 存入存储：LogProbe 0.1.0 (4e765b34)
  [RakuPM]   · 运行测试：LogProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-basic.rakutest
  [RakuPM] ==> 已暂存 LogProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-tlog-797131-1796267276/target/raku-pm.lock
  [RakuPM] ok 1 - 夹具测试通过 → 安装不炸（异步 tester 跑通）
  [RakuPM] ok 2 - 测试完整输出已落日志 <target>/log/<包>/<版本>/<测试>.log
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ui.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-missing.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-range.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-store.t
  [RakuPM] ok 1 - 前提：store 里两版快照都在
  [RakuPM] ok 2 - 整包卸载默认清掉 1.0.0 的 store 快照
  [RakuPM] ok 3 - 整包卸载默认清掉 2.0.0 的 store 快照
  [RakuPM] ok 4 - store 目录也一并清掉（不用再 clean）
  [RakuPM] ok 5 - --keep-store 时 store 快照保留
  [RakuPM] ok 6 - store 目录还在
  [RakuPM] ok 7 - 按 --version 卸载只清那一版的 store
  [RakuPM] ok 8 - 另一版 store 快照不受影响（仍留着）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/upgrade-mass-warning.t
  [RakuPM] ok 1 - upgrade 不带名时打印「升级全部」醒目提示（A2）
  [RakuPM] ok 2 - 提示里引导用户显式指定包名（A2）
  [RakuPM] ok 3 - upgrade --dry 不带名时不打印升级全部提示（A2）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/verify-consistency.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/version.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/which-conflicts.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - 空 per 返回空数组
  [RakuPM] ok 2 - 单仓库只有一个片段
  [RakuPM] ok 3 - 按仓库序号升序（与 Hash 插入顺序无关）
  [RakuPM] ok 4 - 序号按数值排序，[10] 不会排到 [2] 前面
  [RakuPM] ok 5 - raku-pm which 真跑不崩
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/why.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/wrapper-rakulib.t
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
  ===> Testing [OK] for RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  ===> Installing: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>

  1 bin/ script [raku-pm.raku] installed to:
  /tmp/HXN0qyiO5H/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 4min 28.389s
               CPU time consumed: 6min 31.988s
                     Memory peak: 2.2G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p779085-i811250.service; invocation ID: 4c34bc539cbb42fe8e063d2af4c01f39
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: RakuPM
  ===> Found: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [RakuPM] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266696.779089.9617.213093371192/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz https://360.zef.pm/R/AK/RAKUPM/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Fetching [OK]: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266696.779089.9617.213093371192/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  [RakuPM] Command: tar -t -f ./3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  [RakuPM] Command: tar -xvf ./3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz -C ../3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Extraction [OK]: RakuPM to /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz
  ===> Testing: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-bump-docs.t
  [RakuPM] 1..14
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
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
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 11 - ③ --no-sync-docs：README 保持旧版本示例（不同步）
  [RakuPM] ok 12 - ③ --no-sync-docs 只关文档同步，版本照样递增
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-02）
  [RakuPM] ==> [dry] 文档版本示例：README.md×1（Gamma:ver<0.1.0> → Gamma:ver<0.1.1>）
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 13 - ④ --dry：README 一个字节都没改
  [RakuPM] ok 14 - ④ --dry：META6 版本保持原样
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-bump.t
  [RakuPM] 1..12
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 1 - patch：0.1.0 → 0.1.1
  [RakuPM] ok 2 - patch：Changes 加了  \# \# 0.1.1
  [RakuPM] ok 3 - patch：旧版本头  \# \# 0.1.0 保留
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.2.0
  [RakuPM] ==> Changes 顶部加 ## 0.2.0 - 2026-12-02
  [RakuPM] ok 4 - minor：0.1.0 → 0.2.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 1.0.0
  [RakuPM] ==> Changes 顶部加 ## 1.0.0 - 2026-12-02
  [RakuPM] ok 5 - major：0.1.0 → 1.0.0
  [RakuPM] ==> META6.json 版本 0.1.0 → 2.5.0
  [RakuPM] ==> Changes 顶部加 ## 2.5.0 - 2026-12-02
  [RakuPM] ok 6 - to：→ 2.5.0
  [RakuPM] ok 7 - star：当前版本 * 无法推断，bump 报错
  [RakuPM] ==> [dry] 0.1.0 → 0.1.1（Changes 顶部加 ## 0.1.1 - 2026-12-02）
  [RakuPM] ==> [dry] 文档版本示例：找不到 Bump::Sample:ver<0.1.0>，无需同步
  [RakuPM]   （未修改任何文件）
  [RakuPM] ok 8 - dry：META6 未被改动
  [RakuPM] ok 9 - dry：返回目标版本 0.1.1
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 10 - nochanges：缺失 Changes 时创建并加版本头
  [RakuPM] ==> META6.json 版本 0.1.0 → 0.1.1
  [RakuPM] ==> Changes 顶部加 ## 0.1.1 - 2026-12-02
  [RakuPM] ok 11 - headline：文件标题仍在最前面（没被新条目挤下去）
  [RakuPM] ok 12 - headline：新版本条目落在标题之后
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-check.t
  [RakuPM] 1..17
  [RakuPM] ==> 创建发行版骨架：/tmp/author-check-781278/Clean
  [RakuPM]   · lib/Clean/Mod.rakumod
  [RakuPM]   · .gitignore
  [RakuPM]   · META6.json
  [RakuPM]   · t/01-basic.rakutest
  [RakuPM]   · Changes
  [RakuPM]   ✓ 完成。下一步：cd /tmp/author-check-781278/Clean && raku-pm refresh && raku-pm install .
  [RakuPM] ==> 重建 META6.json 的 provides：/tmp/author-check-781278/Clean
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-dist.t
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
  [RakuPM] ==> [dry] 将打包 /tmp/rakupm-dist-test-1796266739/D-dry → /tmp/rakupm-dist-test-1796266739/Dist-Sample-0.1.0.tar.gz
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-publish.t
  [RakuPM] 1..12
  [RakuPM] ok 1 - 场景1：publish 返回 ok
  [RakuPM] ok 2 - 场景1：落点目录 <repo>/Dist-Sample-0.1.0/ 已创建
  [RakuPM] ok 3 - 场景1：落点含 META6.json 与 lib/Dist/Sample.rakumod
  [RakuPM] ok 4 - 场景1：落点 META6 name 正确
  [RakuPM] ok 5 - 场景1：落点 META6 version 正确
  [RakuPM] ok 6 - 场景2：同版本已存在、无 --force → 拒绝
  [RakuPM] ok 7 - 场景3：--force 覆盖同版本目录，返回 ok
  [RakuPM] ok 8 - 场景3：覆盖后内容仍在
  [RakuPM] ==> [dry] 将把 sdist 解包到：/tmp/rakupm-publish-test-1796266740/repo4/Dist-Sample-0.1.0
  [RakuPM]   （未写入任何文件）
  [RakuPM] ok 9 - 场景4：--dry 返回 ok 且落点目录未创建
  [RakuPM] ok 10 - 场景5：--from 复用现成包，返回 ok
  [RakuPM] ok 11 - 场景5：复用包的落点含 META6.json
  [RakuPM] ok 12 - 场景6：version=* 预检不过，publish 拒发布
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-refresh.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-remote.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/author-upload.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/bin-path-order.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/build.t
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
  [RakuPM]   · BuildApp:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-build-782227-1796266827/app
  [RakuPM]   · 先装构建依赖：BuildHelper
  [RakuPM] ==> 存入存储：BuildHelper 0.1 (25f56f78)
  [RakuPM] ==> 已暂存 BuildHelper 0.1（待整链通过后晋升）
  [RakuPM]   · 构建：BuildApp 1.0（Build.pm）
  [RakuPM] ==> 存入存储：BuildApp 1.0 (09b5d5e5)
  [RakuPM] ==> 已暂存 BuildApp 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-build-782227-1796266827/client-target/raku-pm.lock
  [RakuPM] ok 24 - build-depends 被先安装进 site
  [RakuPM] ok 25 - 目标包 BuildApp 安装成功
  [RakuPM] ok 26 - 构建产物（借助 build-depends 生成）被复制进 store
  [RakuPM] ok 27 - 装完后加载 BuildApp 成功
  [RakuPM] ok 28 - 装完后 %?RESOURCES<built.txt> 读到构建时写入的内容
  [RakuPM] ok 29 - Linux 形状（lib<名>.so）的资源声明不被误判为过时
  [RakuPM] ok 30 - store META6 保留 libraries/mydemo 声明（磁盘上是 libmydemo.so）
  [RakuPM] 1..30
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/builder-field.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/builder-quote.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/by-distro-depends.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/clean.t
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
  [RakuPM] ok 13 - 算出了可回收空间（1255 字节）
  [RakuPM] ok 14 - 试算后 1.0.0 仍在（plan 不删任何东西）
  [RakuPM] ok 15 - 试算后下载缓存仍在
  [RakuPM] ok 16 - --all 时回收索引缓存
  [RakuPM] ok 17 - --all 时回收 git 克隆缓存
  [RakuPM] ok 18 - --name 时只回收该发行版的条目（dist/index 等不受影响）
  [RakuPM] ok 19 - --older-than=1 天时刚建的缓存不回收
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-783534-1796266844
  [RakuPM] 旧版本快照（1 项，1.1 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.1 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-783534-1796266844/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-783534-1796266844/cache/index-zef.json.tmp-4242
  [RakuPM] ────────────────────────────────────────
  [RakuPM] 可释放 1.2 KB（5 项），受保护保留 2 个版本（store 中共扫到 4 个版本目录）
  [RakuPM] 提示：索引缓存与 git 克隆缓存默认保留（重建要重新下载/克隆），加 --all 一并回收。
  [RakuPM] 这是【试算】，没有删除任何文件。
  [RakuPM] 确认无误后执行：raku-pm clean --yes
  [RakuPM] ok 20 - run(:dry) 不删任何东西
  [RakuPM] ==> 扫描缓存：/tmp/_t-clean-783534-1796266844
  [RakuPM] 旧版本快照（1 项，1.1 KB）：
  [RakuPM]   · JSON 1.0.0
  [RakuPM]       1.1 KB  该发行版已不在账本与锁文件里
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/JSON/1.0.0
  [RakuPM] 入库残骸（1 项，96 B）：
  [RakuPM]   · 9.9.9
  [RakuPM]       96 B  入库中断的残骸（没有 META.json）
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/Broken/9.9.9
  [RakuPM] 预编译缓存（1 项，64 B）：
  [RakuPM]   · 2.0.0/.precomp
  [RakuPM]       64 B  预编译字节码，会自动重建
  [RakuPM]       /tmp/_t-clean-783534-1796266844/store/JSON/2.0.0/.precomp
  [RakuPM] 下载缓存（1 项，2 B）：
  [RakuPM]   · cache/dist/zef
  [RakuPM]       2 B  已入库的源码包与解压目录（可重新下载）
  [RakuPM]       /tmp/_t-clean-783534-1796266844/cache/dist/zef
  [RakuPM] 临时文件残留（1 项，4 B）：
  [RakuPM]   · index-zef.json.tmp-4242
  [RakuPM]       4 B  原子写中断留下的临时文件
  [RakuPM]       /tmp/_t-clean-783534-1796266844/cache/index-zef.json.tmp-4242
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-flags.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-spec.t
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
  [RakuPM] ok 16 - 别的命令的旗标不在（version 没有 --pin）
  [RakuPM] ok 17 - 拼错的旗标不在白名单 —— 这正是它能被拦下的依据
  [RakuPM] ok 18 - 每个命令都有分组（漏登：无）
  [RakuPM] ok 19 - install 会写前缀
  [RakuPM] ok 20 - self-upgrade 会写前缀
  [RakuPM] ok 21 - installed 是读命令，不算写前缀
  [RakuPM] ok 22 - which 是读命令，不算写前缀
  [RakuPM] ok 23 - install 可能联网
  [RakuPM] ok 24 - search 可能联网
  [RakuPM] ok 25 - installed 不联网
  [RakuPM] ok 26 - help 不联网
  [RakuPM] ok 27 - completion-script(bash) 非空
  [RakuPM] ok 28 - completion-script(zsh) 非空
  [RakuPM] ok 29 - completion-script(fish) 非空
  [RakuPM] ok 30 - completion-script(pwsh) 非空
  [RakuPM] ok 31 - bash 补全含函数名 _raku_pm
  [RakuPM] ok 32 - zsh 走 bashcompinit
  [RakuPM] ok 33 - fish 用 complete -c
  [RakuPM] ok 34 - pwsh 用 Register-ArgumentCompleter
  [RakuPM] ok 35 - pwsh 与 powershell 是同一个别名（输出一致）
  [RakuPM] 1..35
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/cli-version.t
  [RakuPM] ok 1 - bin/raku-pm.raku 存在
  [RakuPM] ok 2 - version 命令退出码 0
  [RakuPM] ok 3 - 报出版本号：raku-pm v1.1.6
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/client-write-lock.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/conflict-msg.t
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
  [RakuPM] Cannot convert string to number: trailing characters after number in '2026.11<HERE>.48.g.40301.a.9523' (indicated by <HERE>)
  [RakuPM]   in block <unit> at t/conflict-msg.t line 127
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/depends.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/dist-cmdline.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/distribution-fields.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/eco-conditional-get.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/eco-memory-index.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/external-deps.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/file-lock-token.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/find-providers.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - find-providers(Log::Async) 非空
  [RakuPM] ok 2 - find-providers 每个元素都是 Str（无嵌套数组）
  [RakuPM] ok 3 - find-providers(Log::Async::Logger) 命中发行版 Log::Async
  [RakuPM] ok 4 - versions-providing 能消费 find-providers 的结果（无 Array 类型错误）
  [RakuPM] ok 5 - 结果含正主发行版 Log::Async
  [RakuPM] ok 6 - 结果含漂移发行版 Some::Other
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ghost-provides.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/git-cache-key-safety.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/help.t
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
  [RakuPM] ok 28 - help-all：是完整手册（实际 386 行）
  [RakuPM] 1..28
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-debug.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-post-json.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/http-wire.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - Tinyish：If-None-Match 真的出现在请求头里（不能塞进 .new）
  [RakuPM] ok 2 - Tinyish：304 被识别为「未修改」
  [RakuPM] ok 3 - Tinyish：停流时 2s 超时生效（实测 2.1s，未无限挂）
  [RakuPM] ok 4 - Tinyish：超时后后端按失败处理（不是静默成功）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-build-warning.t
  [RakuPM] ok 1 - NoRes：install 主动提示「构建痕迹」
  [RakuPM] ok 2 - NoRes：告警点名缺失的资源 libraries/ghost
  [RakuPM] ok 3 - NoRes：consistency-issues 仍能报出（抽取未破坏）
  [RakuPM] ok 4 - Skipped：install 提示被 --no-build 跳过
  [RakuPM] ok 5 - PlainY：正常包 install 不刷构建噪音
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-git-url-heuristic.t
  [RakuPM] ok 1 - A3: 本地 .git 目录未被误当 git URL 去 clone
  [RakuPM] ok 2 - A3: 本地 .git 目录被当本地安装（install-from-dir）
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/install-options.t
  [RakuPM] 1..11
  [RakuPM] ok 1 - test-timeout 默认 0
  [RakuPM] ok 2 - pins 默认空
  [RakuPM] ok 3 - recursive 默认 False
  [RakuPM] ok 4 - keep-store 默认 False
  [RakuPM] ok 5 - 全默认时 describe 返回 (默认)
  [RakuPM] ok 6 - with 改 pins 生效
  [RakuPM] ok 7 - 原对象不被污染（不可变）
  [RakuPM] ok 8 - describe 含 test-timeout
  [RakuPM] ok 9 - describe 含 recursive
  [RakuPM] ok 10 - describe 含 keep-store
  [RakuPM] ok 11 - describe 含 pins 计数
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/installer-generations.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/installer-shell-templates.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-failure-nojson.t
  [RakuPM] ok 1 - JSON 缺失时，内置兜底规则仍识别 Log::Async 12-context（Windows）
  [RakuPM] ok 2 - JSON 缺失时，非 Log::Async 包仍不识别
  [RakuPM] 1..2
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-test-failure.t
  [RakuPM] ok 1 - Log::Async 12-context 的 Windows 失败特征被正确识别（真实双反斜杠形态，仅 Windows）
  [RakuPM] ok 2 - Log::Async 12-context（理想单反斜杠形态）也能识别
  [RakuPM] ok 3 - 非 12-context 测试文件不识别
  [RakuPM] ok 4 - 非 Log::Async 包不识别
  [RakuPM] ok 5 - 通用语法错误不识别为已知失败
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/known-windows-failures-data.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ledger.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-index-cache.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-repo.t
  [RakuPM] 1..9
  [RakuPM] ok 1 - 传目录 → 识别为本地仓库（已添加本地仓库 'my-dists' → /tmp/rakupm-localrepo-785600-1796266890/my-dists（优先级  \#4）
  [RakuPM] #   目录即索引：往里放「含 META6.json 的子目录」就等于收录一个发行版）
  [RakuPM] ok 2 - 配置里写入了 1 条该目录的 local 条目
  [RakuPM] ok 3 - 名字默认取目录 basename
  [RakuPM] ok 4 - 本地仓库路径存为绝对路径
  [RakuPM] ok 5 - --name 可自定义本地仓库名字
  [RakuPM] ok 6 - 重复添加会被挡住（本地仓库 'my-dists' 已在列表中（/tmp/rakupm-localrepo-785600-1796266890/my-dists））
  [RakuPM] ok 7 - 重复添加后仍然只有 1 条
  [RakuPM] ok 8 - 按路径可移除本地仓库（已移除仓库 'my-dists'）
  [RakuPM] ok 9 - 移除后条目已消失
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/local-skip-bad-meta.t
  [RakuPM] 1..4
  [RakuPM] ok 1 - 坏 META 文件被跳过，正常包 Good::Pkg 仍被索引
  [RakuPM] ok 2 - 根目录坏 META 数组未被当成发行版
  [RakuPM] ok 3 - 子目录坏 META 数组未被当成发行版
  [RakuPM] ok 4 - find-providers(Good::Pkg) 命中 Good::Pkg
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/lock-file.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-785692-1796266893/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-785692-1796266893/proj.lock
  [RakuPM] ok 1 - override: install-from-dir 不抛异常
  [RakuPM] ok 2 - override: 锁落到显式 lock-path
  [RakuPM] ok 3 - override: target 内不再生成 raku-pm.lock（已外置到项目路径）
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · MyDist:ver<1.2.3>:auth<demo:raku>   ← 本地目录: /tmp/rakupm-lockfile-785692-1796266893/MyDist
  [RakuPM] ==> 存入存储：MyDist 1.2.3 (3f3a4276)
  [RakuPM] ==> 已暂存 MyDist 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-lockfile-785692-1796266893/target-default/raku-pm.lock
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/match.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/md5.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/message.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta-definedness.t
  [RakuPM] ok 1 - 不加守卫时确实喷 string-context 警告（这就是要防的坑）
  [RakuPM] ok 2 - 警告不影响退出码（所以它很容易被忽略，只在 stderr 上刷一行）
  [RakuPM] ok 3 - 不加守卫时语义仍正确（只是吵）
  [RakuPM] ok 4 - 加上 // 兜底后完全没有 string-context 警告
  [RakuPM] ok 5 - 加了守卫仍正常退出
  [RakuPM] ok 6 - 加了守卫语义不变
  [RakuPM] ok 7 - 两种写法的判定结果一致
  [RakuPM] ok 8 - 没有任何 meta<...> 直接做字符串比较的地方（都必须先 // 兜 undefined）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta-type-errors.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/meta6-local.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/multi-version.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/named-arg-check.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/named-arg-wiring.t
  [RakuPM] ok 1 - 前提：两个版本都已装
  [RakuPM] 已卸载 Wire 2.0.0
  [RakuPM] 以下 1 个包不再被任何已装包依赖（当初是作为依赖装进来的）：
  [RakuPM]   · Wire 1.1.0
  [RakuPM]   raku-pm autoremove        可以把它们一起清掉
  [RakuPM]   raku-pm autoremove --dry  只看不动
  [RakuPM] ok 2 - 按版本卸载：只清掉 2.0.0，1.1.0 保留（修复前 `:$ver` 被静默丢弃 → 两个版本全被删掉）
  [RakuPM] ok 3 - 账本条目仍在（不是把整包连根拔起）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-lib-scan.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-lib.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-normalize.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - Linux：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 2 - Linux：macOS/Windows 候选被丢弃
  [RakuPM] ok 3 - macOS：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 4 - macOS：Linux/Windows 候选被丢弃
  [RakuPM] ok 5 - Windows：crypto 多平台候选归并为单一逻辑名 crypto
  [RakuPM] ok 6 - Windows：Linux/macOS 候选被丢弃
  [RakuPM] ok 7 - 未知/无扩展名库原样保留，不被误并
  [RakuPM] ok 8 - 单一平台无关库名保持不变
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/native-search-path.t
  [RakuPM] ok 1 - 搜索路径非空
  [RakuPM] ok 2 - 搜索路径没有重复项
  [RakuPM] ok 3 - 搜索路径没有以分隔符结尾的（避免拼出双斜杠）
  [RakuPM] ok 4 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] ok 5 - # SKIP 非 Windows：rakudo/bin 的 DLL 搜索属 Windows 特有行为
  [RakuPM] 1..5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/p1-readonly-cmds.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/path-safety.t
  [RakuPM] 1..85
  [RakuPM] ok 1 - 合法分量「1.0.0+meta」→「1.0.0+meta」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 2 - 合法分量「2026.08」→「2026.08」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 3 - 合法分量「0.2」→「0.2」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 4 - 合法分量「v0.2.0」→「v0.2.0」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 5 - 合法分量「JSON::Fast」→「JSON-Fast」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 6 - 合法分量「A::B::C」→「A-B-C」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 7 - 合法分量「RakuPM」→「RakuPM」（与旧映射一致，历史条目不失联）
  [RakuPM] ok 8 - 合法分量「File::Temp」→「File-Temp」（与旧映射一致，历史条目不失联）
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
  [RakuPM] ok 33 - Windows 保留字符「<」编码成「%3C」（不拒绝，理由见上）
  [RakuPM] ok 34 - Windows 保留字符「>」编码成「%3E」（不拒绝，理由见上）
  [RakuPM] ok 35 - Windows 保留字符「*」编码成「%2A」（不拒绝，理由见上）
  [RakuPM] ok 36 - Windows 保留字符「?」编码成「%3F」（不拒绝，理由见上）
  [RakuPM] ok 37 - Windows 保留字符「%」编码成「%25」（不拒绝，理由见上）
  [RakuPM] ok 38 - Windows 保留字符「|」编码成「%7C」（不拒绝，理由见上）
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/pin.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/platform-centralized.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/platform.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prefix-isolation.t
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
  [RakuPM]   · PromoProbe:ver<1.0>:auth<demo:test>   ← 本地目录: /tmp/rakupm-prefix-iso-787403/src
  [RakuPM] ==> 存入存储：PromoProbe 1.0 (818d5623)
  [RakuPM] ==> 已暂存 PromoProbe 1.0（待整链通过后晋升）
  [RakuPM] ==> bin/rakupm-promo-probe-787403 ← 复制
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-prefix-iso-787403/tgt-real/raku-pm.lock
  [RakuPM] ok 19 - 正控：bin wrapper 确实落进了自己的前缀 <前缀>/bin/
  [RakuPM] ok 20 - 自定义前缀装包后，全局 site/bin（/tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/share/perl6/site/bin）里没有该 wrapper
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prefix.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/provides-scan.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/prune-other-versions.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/query-commands.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/query-installed-store.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.9.2>:auth<demo>   ← 本地目录: /tmp/rakupm-query-787899-1796266955/Dual-0.9.2-src
  [RakuPM] ==> 存入存储：Dual 0.9.2 (f135bec6)
  [RakuPM] ==> 已暂存 Dual 0.9.2（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-787899-1796266955/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Dual:ver<0.13.0>:auth<demo>   ← 本地目录: /tmp/rakupm-query-787899-1796266955/Dual-0.13.0-src
  [RakuPM] ==> 存入存储：Dual 0.13.0 (148562cd)
  [RakuPM] ==> 已暂存 Dual 0.13.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-787899-1796266955/t/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · Lone:ver<1.2.3>:auth<demo>   ← 本地目录: /tmp/rakupm-query-787899-1796266955/Lone-1.2.3-src
  [RakuPM] ==> 存入存储：Lone 1.2.3 (57126e46)
  [RakuPM] ==> 已暂存 Lone 1.2.3（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-query-787899-1796266955/t/raku-pm.lock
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
  [RakuPM] ok 16 - store：显示版本目录完整路径（/tmp/rakupm-query-787899-1796266955/t/store/Dual/0.13.0）
  [RakuPM] ok 17 - store <模块> 退出码 0
  [RakuPM] ok 18 - store <模块>：标题带模块名
  [RakuPM] ok 19 - store <模块>：列出低版本
  [RakuPM] ok 20 - store <模块>：激活版本标 *
  [RakuPM] ok 21 - store <模块>：不列出其它包
  [RakuPM] ok 22 - store <模块>：低版本也带完整路径
  [RakuPM] ok 23 - store <不存在> 退出码 0
  [RakuPM] ok 24 - store <不存在>：提示没有
  [RakuPM] 1..24
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/rakulib-shadow.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - 1) 链上无 RakuPM：静默
  [RakuPM] ok 2 - 2) 单一版本：静默
  [RakuPM] ok 3 - 3) 同版散落多仓库：静默
  [RakuPM] ok 4 - 4) 跨仓库多版本：打印警告
  [RakuPM] ok 5 - 4) 警告含当前版本号
  [RakuPM] ok 6 - 4) 警告含被遮蔽的旧版本号
  [RakuPM] ok 7 - 5) FileSystem 仓库被排除，不误报
  [RakuPM] ok 8 - 6) 单仓库内多版本：静默（CUR 取最高，无害）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/reinstall.t
  [RakuPM] 1..21
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RePkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：RePkg 1.0.0 (0785d614)
  [RakuPM]   · 运行测试：RePkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 RePkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
  [RakuPM] ok 11 - reinstall 未装包退化为 install 不抛异常
  [RakuPM] ok 12 - 退化 install 后 FreshPkg 落入账本
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<1.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 1.0.0 (e77ef466)
  [RakuPM]   · 运行测试：DuoPkg 1.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 1.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · DuoPkg:ver<2.0.0>:auth<demo:raku>
  [RakuPM] ==> 存入存储：DuoPkg 2.0.0 (71fe69c9)
  [RakuPM]   · 运行测试：DuoPkg 2.0.0（1 个文件，串行）
  [RakuPM]     ✓ basic.t
  [RakuPM] ==> 已暂存 DuoPkg 2.0.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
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
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-reinstall-788127-1796266962/target/raku-pm.lock
  [RakuPM] ok 18 - reinstall 未装包 + :version("")（CLI 修复前的兜底形态）不抛异常
  [RakuPM] ok 19 - 空串 version 走退化 install 后仍落入账本
  [RakuPM] ok 20 - 装的是仓库里那个版本（修复前会因"= "约束而报「找不到模块」）
  [RakuPM] ok 21 - 调 install/reinstall 时 version 的兜底值不是空串（须与 install 一致用未定义 Str）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/repositories-default.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 默认索引为 zef + cpan + rea + 本地
  [RakuPM] ok 2 - zef 是第一个默认索引
  [RakuPM] ok 3 - local 在默认列表末尾
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resolve-provides.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resolver-core-modules.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/resources.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/run-suite-docs.t
  [RakuPM] 1..7
  [RakuPM] ok 1 - tools/run-suite.raku 存在（回归门禁脚本不许被删）
  [RakuPM] ok 2 - 发布包内容纪律检查（check-shipped-docs）仍作为独立一行接在 check-docs 上
  [RakuPM] ok 3 - 文档纪律校验通过（退出码 0）
  [RakuPM] ok 4 - 文档纪律校验没有 FAIL 项（版本号三处一致 / provides 与 lib 互为全集）
  [RakuPM] ok 5 - 耗时小结（print-timings）仍作为独立一行被调用
  [RakuPM] ok 6 - --no-timings 既在帮助文本里、也在参数解析里（两处缺一都是坑）
  [RakuPM] ok 7 - 防漏跑检查仍作为独立一行留在调度里（未执行的用例不许变成绿灯）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-ecosystem.t
  [RakuPM] 1..5
  [RakuPM] ==> 拉取生态索引 [cpan1]：https://example.com/cpan1.json
  [RakuPM] ok 1 - search-rows 按发行名找到 Terminal::Spinners（自加载索引）
  [RakuPM] ok 2 - search-rows 大小写不敏感
  [RakuPM] ok 3 - search-rows 按发行名子串命中 JSON::Fast
  [RakuPM] ok 4 - search-rows 不按 description 命中（太广问题已修）
  [RakuPM] ok 5 - find-providers 自加载索引后按发行名反向命中
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-local.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/search-rank.t
  [RakuPM] 1..8
  [RakuPM] ok 1 - foo 命中全部 6 个包（名 3 档 + 模块名 3 档）
  [RakuPM] ok 2 - search 按相关度排序：名精确(0) < 名前缀(1) < 名子串(2) < 模块精确(3) < 模块前缀(4) < 模块子串(5)
  [RakuPM] ok 3 - Foo 名精确 _score=0
  [RakuPM] ok 4 - Foobar 名前缀 _score=1
  [RakuPM] ok 5 - Barfoo 名子串 _score=2
  [RakuPM] ok 6 - Qux 模块名精确 _score=3
  [RakuPM] ok 7 - Quux 模块名前缀 _score=4
  [RakuPM] ok 8 - Corge 模块名子串 _score=5
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/shell-env.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/site-install.t
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · SubPkg:ver<1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-site-789010-1796266993/subdir-src
  [RakuPM] ==> 存入存储：SubPkg 1.0 (becf4af1)
  [RakuPM] ==> 已暂存 SubPkg 1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-site-789010-1796266993/subdir-target/raku-pm.lock
  [RakuPM] ok 1 - CUR::Installation 认得 SubPkg（provides 路径生效）
  [RakuPM] ok 2 - CUR::Installation 里 SubPkg 的 provides 包含 Sub::Child（嵌套 hash）
  [RakuPM] ok 3 - raku -I <lib-spec> 能 use Sub::Child 并调 ping()
  [RakuPM] ok 4 - 子进程成功退出（不在编译时报"找不到模块"）
  [RakuPM] ok 5 - use 不存在的模块确实会失败（防假阳性）
  [RakuPM] ok 6 - lib/ 下所有 .rakumod 都在 META6 provides 里（缺失: 无）
  [RakuPM] 1..6
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/spec.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-depends-fidelity.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-lock.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-precomp.t
  [RakuPM] 1..6
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - store 条目里不含 .precomp（否则指纹计算会慢十几倍）
  [RakuPM] ok 3 - 真正的源码文件仍然收进了 store
  [RakuPM] ok 4 - META.json 仍然写进了 store
  [RakuPM] ok 5 - 新条目的指纹与自身内容一致（verify 通过）
  [RakuPM] ok 6 - 源码目录自己的 .precomp 没有被破坏（只影响 store 副本）
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-provides-ext.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - put 返回了内容指纹
  [RakuPM] ok 2 - .rakumod 模块 Foo::Bar 仍然被识别进 META6 provides
  [RakuPM] ok 3 - .pm6 模块 Qux 仍然被识别进 META6 provides（没把有效扩展名一并误删）
  [RakuPM] ok 4 - .rakudoc 文档 Foo::Baz 不计入 META6 provides（C 修复：文档不是模块）
  [RakuPM] ok 5 - META6.json provides 的值里不含任何 .rakudoc 路径
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/store-verify.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/test-cwd-relative.t
  [RakuPM] 1..3
  [RakuPM] ok 1 - 测试文件的调用路径按 zef 语义计算为 t/ 相对形式
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · RelProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-relpath-789247-1796266999/relsrc
  [RakuPM] ==> 存入存储：RelProbe 0.1.0 (75aae8cf)
  [RakuPM]   · 运行测试：RelProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-rel.rakutest
  [RakuPM] ==> 已暂存 RelProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-relpath-789247-1796266999/target/raku-pm.lock
  [RakuPM] ok 2 - 夹具测试记录 $?FILE 并断言调用形态 → 安装不炸
  [RakuPM] ok 3 - marker 记录路径以 t/01-rel.rakutest 结尾（zef 语义的相对调用），实际：/tmp/rakupm-relpath-789247-1796266999/relsrc/t/01-rel.rakutest
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/test-depends.t
  [RakuPM] ok 1 - 顶层 test-depends（数组）归一为 {模块 => 约束}
  [RakuPM] ok 2 - 顶层 test-depends（Hash 带约束）归一
  [RakuPM] ok 3 - 顶层 test-depends 为空数组时回退到 depends.test.requires
  [RakuPM] ok 4 - 无 test-depends → 空 Hash
  [RakuPM] ok 5 - from-meta-file 保留 test-depends
  [RakuPM] ok 6 - phase-depends-from(test) 等价于 test-depends-from
  [RakuPM] ok 7 - phase-depends-from(build) 归一顶层 build-depends
  [RakuPM] ok 8 - phase-depends-from(build) 等价于 build-depends-from
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/tester-log.t
  [RakuPM] 1..2
  [RakuPM] 将安装 1 个发行版（自底向上，依赖优先）：
  [RakuPM]   · LogProbe:ver<0.1.0>:auth<demo>   ← 本地目录: /tmp/rakupm-tlog-789278-1796267001/logsrc
  [RakuPM] ==> 存入存储：LogProbe 0.1.0 (4e765b34)
  [RakuPM]   · 运行测试：LogProbe 0.1.0（1 个文件，串行）
  [RakuPM]     ✓ 01-basic.rakutest
  [RakuPM] ==> 已暂存 LogProbe 0.1.0（待整链通过后晋升）
  [RakuPM] ✓ 完成。锁文件已更新：/tmp/rakupm-tlog-789278-1796267001/target/raku-pm.lock
  [RakuPM] ok 1 - 夹具测试通过 → 安装不炸（异步 tester 跑通）
  [RakuPM] ok 2 - 测试完整输出已落日志 <target>/log/<包>/<版本>/<测试>.log
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/ui.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-missing.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-range.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/uninstall-store.t
  [RakuPM] ok 1 - 前提：store 里两版快照都在
  [RakuPM] ok 2 - 整包卸载默认清掉 1.0.0 的 store 快照
  [RakuPM] ok 3 - 整包卸载默认清掉 2.0.0 的 store 快照
  [RakuPM] ok 4 - store 目录也一并清掉（不用再 clean）
  [RakuPM] ok 5 - --keep-store 时 store 快照保留
  [RakuPM] ok 6 - store 目录还在
  [RakuPM] ok 7 - 按 --version 卸载只清那一版的 store
  [RakuPM] ok 8 - 另一版 store 快照不受影响（仍留着）
  [RakuPM] 1..8
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/upgrade-mass-warning.t
  [RakuPM] ok 1 - upgrade 不带名时打印「升级全部」醒目提示（A2）
  [RakuPM] ok 2 - 提示里引导用户显式指定包名（A2）
  [RakuPM] ok 3 - upgrade --dry 不带名时不打印升级全部提示（A2）
  [RakuPM] 1..3
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/verify-consistency.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/version.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/which-conflicts.t
  [RakuPM] 1..5
  [RakuPM] ok 1 - 空 per 返回空数组
  [RakuPM] ok 2 - 单仓库只有一个片段
  [RakuPM] ok 3 - 按仓库序号升序（与 Hash 插入顺序无关）
  [RakuPM] ok 4 - 序号按数值排序，[10] 不会排到 [2] 前面
  [RakuPM] ok 5 - raku-pm which 真跑不崩
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/why.t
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
  [RakuPM] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3be6345c66ac8b6a638296f3ce6e1f59de2c5df8.tar.gz t/wrapper-rakulib.t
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
  ===> Testing [FAIL]: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  [RakuPM] Failed to get passing tests, but continuing with --force-test
  ===> Installing: RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>
  ===> Install [OK] for RakuPM:ver<1.1.6>:auth<zef:skyter10086>:api<1>

  1 bin/ script [raku-pm.raku] installed to:
  /home/coke/sandbox/blin/installed/RakuPM_zef:skyter10086_1.1.6_1/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 5min 34.526s
               CPU time consumed: 7min 54.597s
                     Memory peak: 1.4G (swap: 0B)

  ```
  </details>
* [ ] [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p776862-i758215.service; invocation ID: 84ec30586cfd4944991526219089b7e9
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266731.776871.9390.501101247091/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266731.776871.9390.501101247091/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
                 Service runtime: 1min 44.825s
               CPU time consumed: 1min 57.904s
                     Memory peak: 1.4G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p775234-i799386.service; invocation ID: 222d30e13b2045148d0085f3744ec188
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Parsing
  ===> Found: Rakudo::Perl6::Parsing:ver<1.0.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Parsing] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266627.775237.7602.79431138211/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3AParsing/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Parsing:ver<1.0.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266627.775237.7602.79431138211/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Parsing] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Parsing to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Parsing:ver<1.0.1>
  [Rakudo::Perl6::Parsing] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3AParsing%3Aver%3C1.0.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6parsing-master t/basic.t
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
                 Service runtime: 38.070s
               CPU time consumed: 31.930s
                     Memory peak: 1.2G (swap: 2.9M)

  ```
  </details>
* [ ] [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p794362-i796097.service; invocation ID: f6d433624bc941f786b650657e80043b
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267157.794363.5310.086459690292/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267157.794363.5310.086459690292/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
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
  /tmp/TEN29goNAN/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 34.086s
               CPU time consumed: 47.793s
                     Memory peak: 1.5G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p793904-i856361.service; invocation ID: 69287e3bf5144b91907ed3c22fb8c7c3
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: Rakudo::Perl6::Tracer
  ===> Found: Rakudo::Perl6::Tracer:ver<0.1.1> [via Zef::Repository::Ecosystems<rea>]
  [Rakudo::Perl6::Tracer] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267125.793905.581.6397767000481/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz https://raw.githubusercontent.com/raku/REA/main/archive/R/Rakudo%3A%3APerl6%3A%3ATracer/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Fetching [OK]: Rakudo::Perl6::Tracer:ver<0.1.1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267125.793905.581.6397767000481/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -t -f ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  [Rakudo::Perl6::Tracer] Command: tar -xvf ./Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz -C ../Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Extraction [OK]: Rakudo::Perl6::Tracer to /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz
  ===> Testing: Rakudo::Perl6::Tracer:ver<0.1.1>
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/00-use-module.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/01-shebang.t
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
  [Rakudo::Perl6::Tracer] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/Rakudo%3A%3APerl6%3A%3ATracer%3Aver%3C0.1.1%3E%3Aauth%3Cgithub%3Ajaffa4%3E.tar.gz/perl6tracer-master t/02-routines.t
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
                 Service runtime: 13.212s
               CPU time consumed: 14.616s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
* [ ] [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) – Fail, Bisected: [428aace](https://github.com/rakudo/rakudo/commit/428aace216c695bd2d311eb4ee2bf43d71502468)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p777348-i752556.service; invocation ID: 51628251a52542c5a98c3cb81b29a5d0
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266721.777349.8410.903056387697/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266721.777349.8410.903056387697/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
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
  /tmp/A5C1JfHKlG/bin
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 27.961s
               CPU time consumed: 1min 44.017s
                     Memory peak: 1G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p776331-i835688.service; invocation ID: 60a4fecc79ea4577ae6420293e296ed8
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: UML::Translators
  ===> Found: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> [via Zef::Repository::Ecosystems<fez>]
  [UML::Translators] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266628.776336.4387.295522786702/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz https://360.zef.pm/U/ML/UML_TRANSLATORS/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Fetching [OK]: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266628.776336.4387.295522786702/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -t -f ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  [UML::Translators] Command: tar -xvf ./2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz -C ../2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Extraction [OK]: UML::Translators to /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz
  ===> Testing: UML::Translators:ver<0.1.8>:auth<zef:antononcube>:api<1>
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/01-over-classes.rakutest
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
  [UML::Translators] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/2e2bb3a0fe12136317b0e7a899e84318a35e1efa.tar.gz/dist t/02-over-grammars.rakutest
  [UML::Translators] 1..5
  [UML::Translators] ok 1 - to-plant-uml-spec call
  [UML::Translators] ok 2 - to-wl-uml-spec call
  [UML::Translators] ok 3 - to-uml-spec call
  [UML::Translators] not ok 4 - Expected role relationships
  [UML::Translators] not ok 5 - Expected methods
  [UML::Translators] # Failed test 'Expected role relationships'
  [UML::Translators] # at t/02-over-grammars.rakutest line 36
  [UML::Translators] # expected: 'True'
  [UML::Translators] #      got: 'False'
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
                 Service runtime: 24.555s
               CPU time consumed: 24.042s
                     Memory peak: 843.2M (swap: 0B)

  ```
  </details>
* [ ] [CRDT](https://raku.land/zef:FCO/CRDT) – Fail, Bisected: [6dae5d1](https://github.com/rakudo/rakudo/commit/6dae5d1b6680f78413cd0cfa401d68b856dff6d7)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p780340-i839848.service; invocation ID: 4600910094c64b8a87db385293080ff3
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: CRDT
  ===> Found: CRDT:ver<0.0.16>:auth<zef:FCO> [via Zef::Repository::Ecosystems<fez>]
  [CRDT] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266753.780341.3840.044472173818/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz https://360.zef.pm/C/RD/CRDT/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Fetching [OK]: CRDT:ver<0.0.16>:auth<zef:FCO> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266753.780341.3840.044472173818/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  [CRDT] Command: tar -t -f ./ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  [CRDT] Command: tar -xvf ./ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz -C ../ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Extraction [OK]: CRDT to /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Testing: CRDT:ver<0.0.16>:auth<zef:FCO>
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/01-basic.rakutest
  [CRDT] ok 1 - replace me
  [CRDT] 1..1
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/02-g-counter.rakutest
  [CRDT] ok 1 - Starts with 0
  [CRDT] ok 2 - ... +again
  [CRDT] ok 3 - Right emited? expected: 1; iteration: 0; 
  [CRDT] ok 4 - Increments
  [CRDT] ok 5 - ... worked
  [CRDT] ok 6 - ... +again
  [CRDT] ok 7 - Right emited? expected: 2; iteration: 1; 
  [CRDT] ok 8 - Increments++
  [CRDT] ok 9 - ... works
  [CRDT] ok 10 - ... +again
  [CRDT] ok 11 - Right emited? expected: 3; iteration: 2; 
  [CRDT] ok 12 - X++
  [CRDT] ok 13 - ... ok
  [CRDT] ok 14 - Right emited? expected: 4; iteration: 3; 
  [CRDT] ok 15 - ++X
  [CRDT] ok 16 - ... ok
  [CRDT] ok 17 - Right emited? expected: 7; iteration: 4; 
  [CRDT] ok 18 - +=
  [CRDT] ok 19 - The object is-a 'G-Counter'
  [CRDT] ok 20 - 
  [CRDT] ok 21 - 
  [CRDT] ok 22 - 
  [CRDT] ok 23 - X + y
  [CRDT] ok 24 - ... did not change
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 25 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 26 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'G-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre incr?
  [CRDT]         ok 5 - does it post incr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - The object is-a 'G-Counter'
  [CRDT]         ok 8 - Is it 8?
  [CRDT]         ok 9 - Plus one equals 9
  [CRDT]         ok 10 - does it pre incr?
  [CRDT]         ok 11 - does it post incr?
  [CRDT]         ok 12 - ... ?
  [CRDT]         ok 13 - The object is-a 'G-Counter'
  [CRDT]         ok 14 - Is it 8?
  [CRDT]         ok 15 - Plus one equals 9
  [CRDT]         ok 16 - does it pre incr?
  [CRDT]         ok 17 - does it post incr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'G-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre incr?
  [CRDT]         ok 23 - does it post incr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - The object is-a 'G-Counter'
  [CRDT]         ok 26 - Is it 8?
  [CRDT]         ok 27 - Plus one equals 9
  [CRDT]         ok 28 - does it pre incr?
  [CRDT]         ok 29 - does it post incr?
  [CRDT]         ok 30 - ... ?
  [CRDT]         ok 31 - The object is-a 'G-Counter'
  [CRDT]         ok 32 - Is it 8?
  [CRDT]         ok 33 - Plus one equals 9
  [CRDT]         ok 34 - does it pre incr?
  [CRDT]         ok 35 - does it post incr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'G-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre incr?
  [CRDT]         ok 41 - does it post incr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - The object is-a 'G-Counter'
  [CRDT]         ok 44 - Is it 8?
  [CRDT]         ok 45 - Plus one equals 9
  [CRDT]         ok 46 - does it pre incr?
  [CRDT]         ok 47 - does it post incr?
  [CRDT]         ok 48 - ... ?
  [CRDT]         ok 49 - The object is-a 'G-Counter'
  [CRDT]         ok 50 - Is it 8?
  [CRDT]         ok 51 - Plus one equals 9
  [CRDT]         ok 52 - does it pre incr?
  [CRDT]         ok 53 - does it post incr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'G-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre incr?
  [CRDT]         ok 59 - does it post incr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - The object is-a 'G-Counter'
  [CRDT]         ok 62 - Is it 8?
  [CRDT]         ok 63 - Plus one equals 9
  [CRDT]         ok 64 - does it pre incr?
  [CRDT]         ok 65 - does it post incr?
  [CRDT]         ok 66 - ... ?
  [CRDT]         ok 67 - The object is-a 'G-Counter'
  [CRDT]         ok 68 - Is it 8?
  [CRDT]         ok 69 - Plus one equals 9
  [CRDT]         ok 70 - does it pre incr?
  [CRDT]         ok 71 - does it post incr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'G-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre incr?
  [CRDT]         ok 77 - does it post incr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - The object is-a 'G-Counter'
  [CRDT]         ok 80 - Is it 8?
  [CRDT]         ok 81 - Plus one equals 9
  [CRDT]         ok 82 - does it pre incr?
  [CRDT]         ok 83 - does it post incr?
  [CRDT]         ok 84 - ... ?
  [CRDT]         ok 85 - The object is-a 'G-Counter'
  [CRDT]         ok 86 - Is it 8?
  [CRDT]         ok 87 - Plus one equals 9
  [CRDT]         ok 88 - does it pre incr?
  [CRDT]         ok 89 - does it post incr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'G-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre incr?
  [CRDT]         ok 95 - does it post incr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - The object is-a 'G-Counter'
  [CRDT]         ok 98 - Is it 8?
  [CRDT]         ok 99 - Plus one equals 9
  [CRDT]         ok 100 - does it pre incr?
  [CRDT]         ok 101 - does it post incr?
  [CRDT]         ok 102 - ... ?
  [CRDT]         ok 103 - The object is-a 'G-Counter'
  [CRDT]         ok 104 - Is it 8?
  [CRDT]         ok 105 - Plus one equals 9
  [CRDT]         ok 106 - does it pre incr?
  [CRDT]         ok 107 - does it post incr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'G-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre incr?
  [CRDT]         ok 113 - does it post incr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - The object is-a 'G-Counter'
  [CRDT]         ok 116 - Is it 8?
  [CRDT]         ok 117 - Plus one equals 9
  [CRDT]         ok 118 - does it pre incr?
  [CRDT]         ok 119 - does it post incr?
  [CRDT]         ok 120 - ... ?
  [CRDT]         1..120
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 27 - Test merge exported data
  [CRDT] ok 28 - 
  [CRDT] ok 29 - 
  [CRDT] ok 30 - Right emited? expected: 7; iteration: 0; 
  [CRDT] ok 31 - Right emited? expected: 5; iteration: 0; 
  [CRDT] ok 32 - Right emited? expected: 7; iteration: 1; 
  [CRDT] ok 33 - Right emited? expected: 5; iteration: 1; 
  [CRDT] ok 34 - Right emited? expected: 7; iteration: 2; 
  [CRDT] ok 35 - Right emited? expected: 6; iteration: 2; 
  [CRDT] ok 36 - Right emited? expected: 8; iteration: 3 4 5 6 7; 
  [CRDT] ok 37 - Right emited? expected: 7; iteration: 3 4 5 6 7; 
  [CRDT] ok 38 - Right emited? expected: 1; iteration: 3 4 5 6 7; 
  [CRDT] 1..38
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/03-pn-counter.rakutest
  [CRDT] ok 1 - Starts with 0
  [CRDT] ok 2 - ... +again
  [CRDT] ok 3 - Right emited? expected: 1; iteration: 0; positive
  [CRDT] ok 4 - Right emited? expected: 0; iteration: 0; negative
  [CRDT] ok 5 - Increments
  [CRDT] ok 6 - ... worked
  [CRDT] ok 7 - ... +again
  [CRDT] ok 8 - Right emited? expected: 2; iteration: 1; positive
  [CRDT] ok 9 - Right emited? expected: 0; iteration: 1; negative
  [CRDT] ok 10 - Increments++
  [CRDT] ok 11 - ... works
  [CRDT] ok 12 - ... +again
  [CRDT] ok 13 - Right emited? expected: 3; iteration: 2; positive
  [CRDT] ok 14 - Right emited? expected: 0; iteration: 2; negative
  [CRDT] ok 15 - X++
  [CRDT] ok 16 - ... ok
  [CRDT] ok 17 - Right emited? expected: 4; iteration: 3; positive
  [CRDT] ok 18 - Right emited? expected: 0; iteration: 3; negative
  [CRDT] ok 19 - ++X
  [CRDT] ok 20 - ... ok
  [CRDT] ok 21 - Right emited? expected: 4; iteration: 0; positive
  [CRDT] ok 22 - Right emited? expected: 4; iteration: 0; negative
  [CRDT] ok 23 - Decrements
  [CRDT] ok 24 - ... worked
  [CRDT] ok 25 - ... +again
  [CRDT] ok 26 - Right emited? expected: 4; iteration: 1; positive
  [CRDT] ok 27 - Right emited? expected: 5; iteration: 1; negative
  [CRDT] ok 28 - Decrements--
  [CRDT] ok 29 - ... works
  [CRDT] ok 30 - ... +again
  [CRDT] ok 31 - Right emited? expected: 4; iteration: 2; positive
  [CRDT] ok 32 - Right emited? expected: 6; iteration: 2; negative
  [CRDT] ok 33 - X--
  [CRDT] ok 34 - ... ok
  [CRDT] ok 35 - Right emited? expected: 4; iteration: 3; positive
  [CRDT] ok 36 - Right emited? expected: 7; iteration: 3; negative
  [CRDT] ok 37 - --X
  [CRDT] ok 38 - ... ok
  [CRDT] ok 39 - Right emited? expected: 17; iteration: 0; positive
  [CRDT] ok 40 - Right emited? expected: 7; iteration: 0; negative
  [CRDT] ok 41 - +=
  [CRDT] ok 42 - Right emited? expected: 17; iteration: 1; positive
  [CRDT] ok 43 - Right emited? expected: 10; iteration: 1; negative
  [CRDT] ok 44 - -=
  [CRDT] ok 45 - The object is-a 'PN-Counter'
  [CRDT] ok 46 - 
  [CRDT] ok 47 - 
  [CRDT] ok 48 - 
  [CRDT] ok 49 - X + y
  [CRDT] ok 50 - X - y
  [CRDT] ok 51 - ... did not change
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 52 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 53 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - The object is-a 'PN-Counter'
  [CRDT]         ok 2 - Is it 8?
  [CRDT]         ok 3 - Plus one equals 9
  [CRDT]         ok 4 - does it pre decr?
  [CRDT]         ok 5 - does it post decr?
  [CRDT]         ok 6 - ... ?
  [CRDT]         ok 7 - does it pre decr?
  [CRDT]         ok 8 - does it post decr?
  [CRDT]         ok 9 - ... ?
  [CRDT]         ok 10 - The object is-a 'PN-Counter'
  [CRDT]         ok 11 - Is it 8?
  [CRDT]         ok 12 - Plus one equals 9
  [CRDT]         ok 13 - does it pre decr?
  [CRDT]         ok 14 - does it post decr?
  [CRDT]         ok 15 - ... ?
  [CRDT]         ok 16 - does it pre decr?
  [CRDT]         ok 17 - does it post decr?
  [CRDT]         ok 18 - ... ?
  [CRDT]         ok 19 - The object is-a 'PN-Counter'
  [CRDT]         ok 20 - Is it 8?
  [CRDT]         ok 21 - Plus one equals 9
  [CRDT]         ok 22 - does it pre decr?
  [CRDT]         ok 23 - does it post decr?
  [CRDT]         ok 24 - ... ?
  [CRDT]         ok 25 - does it pre decr?
  [CRDT]         ok 26 - does it post decr?
  [CRDT]         ok 27 - ... ?
  [CRDT]         ok 28 - The object is-a 'PN-Counter'
  [CRDT]         ok 29 - Is it 8?
  [CRDT]         ok 30 - Plus one equals 9
  [CRDT]         ok 31 - does it pre decr?
  [CRDT]         ok 32 - does it post decr?
  [CRDT]         ok 33 - ... ?
  [CRDT]         ok 34 - does it pre decr?
  [CRDT]         ok 35 - does it post decr?
  [CRDT]         ok 36 - ... ?
  [CRDT]         ok 37 - The object is-a 'PN-Counter'
  [CRDT]         ok 38 - Is it 8?
  [CRDT]         ok 39 - Plus one equals 9
  [CRDT]         ok 40 - does it pre decr?
  [CRDT]         ok 41 - does it post decr?
  [CRDT]         ok 42 - ... ?
  [CRDT]         ok 43 - does it pre decr?
  [CRDT]         ok 44 - does it post decr?
  [CRDT]         ok 45 - ... ?
  [CRDT]         ok 46 - The object is-a 'PN-Counter'
  [CRDT]         ok 47 - Is it 8?
  [CRDT]         ok 48 - Plus one equals 9
  [CRDT]         ok 49 - does it pre decr?
  [CRDT]         ok 50 - does it post decr?
  [CRDT]         ok 51 - ... ?
  [CRDT]         ok 52 - does it pre decr?
  [CRDT]         ok 53 - does it post decr?
  [CRDT]         ok 54 - ... ?
  [CRDT]         ok 55 - The object is-a 'PN-Counter'
  [CRDT]         ok 56 - Is it 8?
  [CRDT]         ok 57 - Plus one equals 9
  [CRDT]         ok 58 - does it pre decr?
  [CRDT]         ok 59 - does it post decr?
  [CRDT]         ok 60 - ... ?
  [CRDT]         ok 61 - does it pre decr?
  [CRDT]         ok 62 - does it post decr?
  [CRDT]         ok 63 - ... ?
  [CRDT]         ok 64 - The object is-a 'PN-Counter'
  [CRDT]         ok 65 - Is it 8?
  [CRDT]         ok 66 - Plus one equals 9
  [CRDT]         ok 67 - does it pre decr?
  [CRDT]         ok 68 - does it post decr?
  [CRDT]         ok 69 - ... ?
  [CRDT]         ok 70 - does it pre decr?
  [CRDT]         ok 71 - does it post decr?
  [CRDT]         ok 72 - ... ?
  [CRDT]         ok 73 - The object is-a 'PN-Counter'
  [CRDT]         ok 74 - Is it 8?
  [CRDT]         ok 75 - Plus one equals 9
  [CRDT]         ok 76 - does it pre decr?
  [CRDT]         ok 77 - does it post decr?
  [CRDT]         ok 78 - ... ?
  [CRDT]         ok 79 - does it pre decr?
  [CRDT]         ok 80 - does it post decr?
  [CRDT]         ok 81 - ... ?
  [CRDT]         ok 82 - The object is-a 'PN-Counter'
  [CRDT]         ok 83 - Is it 8?
  [CRDT]         ok 84 - Plus one equals 9
  [CRDT]         ok 85 - does it pre decr?
  [CRDT]         ok 86 - does it post decr?
  [CRDT]         ok 87 - ... ?
  [CRDT]         ok 88 - does it pre decr?
  [CRDT]         ok 89 - does it post decr?
  [CRDT]         ok 90 - ... ?
  [CRDT]         ok 91 - The object is-a 'PN-Counter'
  [CRDT]         ok 92 - Is it 8?
  [CRDT]         ok 93 - Plus one equals 9
  [CRDT]         ok 94 - does it pre decr?
  [CRDT]         ok 95 - does it post decr?
  [CRDT]         ok 96 - ... ?
  [CRDT]         ok 97 - does it pre decr?
  [CRDT]         ok 98 - does it post decr?
  [CRDT]         ok 99 - ... ?
  [CRDT]         ok 100 - The object is-a 'PN-Counter'
  [CRDT]         ok 101 - Is it 8?
  [CRDT]         ok 102 - Plus one equals 9
  [CRDT]         ok 103 - does it pre decr?
  [CRDT]         ok 104 - does it post decr?
  [CRDT]         ok 105 - ... ?
  [CRDT]         ok 106 - does it pre decr?
  [CRDT]         ok 107 - does it post decr?
  [CRDT]         ok 108 - ... ?
  [CRDT]         ok 109 - The object is-a 'PN-Counter'
  [CRDT]         ok 110 - Is it 8?
  [CRDT]         ok 111 - Plus one equals 9
  [CRDT]         ok 112 - does it pre decr?
  [CRDT]         ok 113 - does it post decr?
  [CRDT]         ok 114 - ... ?
  [CRDT]         ok 115 - does it pre decr?
  [CRDT]         ok 116 - does it post decr?
  [CRDT]         ok 117 - ... ?
  [CRDT]         ok 118 - The object is-a 'PN-Counter'
  [CRDT]         ok 119 - Is it 8?
  [CRDT]         ok 120 - Plus one equals 9
  [CRDT]         ok 121 - does it pre decr?
  [CRDT]         ok 122 - does it post decr?
  [CRDT]         ok 123 - ... ?
  [CRDT]         ok 124 - does it pre decr?
  [CRDT]         ok 125 - does it post decr?
  [CRDT]         ok 126 - ... ?
  [CRDT]         ok 127 - The object is-a 'PN-Counter'
  [CRDT]         ok 128 - Is it 8?
  [CRDT]         ok 129 - Plus one equals 9
  [CRDT]         ok 130 - does it pre decr?
  [CRDT]         ok 131 - does it post decr?
  [CRDT]         ok 132 - ... ?
  [CRDT]         ok 133 - does it pre decr?
  [CRDT]         ok 134 - does it post decr?
  [CRDT]         ok 135 - ... ?
  [CRDT]         ok 136 - The object is-a 'PN-Counter'
  [CRDT]         ok 137 - Is it 8?
  [CRDT]         ok 138 - Plus one equals 9
  [CRDT]         ok 139 - does it pre decr?
  [CRDT]         ok 140 - does it post decr?
  [CRDT]         ok 141 - ... ?
  [CRDT]         ok 142 - does it pre decr?
  [CRDT]         ok 143 - does it post decr?
  [CRDT]         ok 144 - ... ?
  [CRDT]         ok 145 - The object is-a 'PN-Counter'
  [CRDT]         ok 146 - Is it 8?
  [CRDT]         ok 147 - Plus one equals 9
  [CRDT]         ok 148 - does it pre decr?
  [CRDT]         ok 149 - does it post decr?
  [CRDT]         ok 150 - ... ?
  [CRDT]         ok 151 - does it pre decr?
  [CRDT]         ok 152 - does it post decr?
  [CRDT]         ok 153 - ... ?
  [CRDT]         ok 154 - The object is-a 'PN-Counter'
  [CRDT]         ok 155 - Is it 8?
  [CRDT]         ok 156 - Plus one equals 9
  [CRDT]         ok 157 - does it pre decr?
  [CRDT]         ok 158 - does it post decr?
  [CRDT]         ok 159 - ... ?
  [CRDT]         ok 160 - does it pre decr?
  [CRDT]         ok 161 - does it post decr?
  [CRDT]         ok 162 - ... ?
  [CRDT]         ok 163 - The object is-a 'PN-Counter'
  [CRDT]         ok 164 - Is it 8?
  [CRDT]         ok 165 - Plus one equals 9
  [CRDT]         ok 166 - does it pre decr?
  [CRDT]         ok 167 - does it post decr?
  [CRDT]         ok 168 - ... ?
  [CRDT]         ok 169 - does it pre decr?
  [CRDT]         ok 170 - does it post decr?
  [CRDT]         ok 171 - ... ?
  [CRDT]         ok 172 - The object is-a 'PN-Counter'
  [CRDT]         ok 173 - Is it 8?
  [CRDT]         ok 174 - Plus one equals 9
  [CRDT]         ok 175 - does it pre decr?
  [CRDT]         ok 176 - does it post decr?
  [CRDT]         ok 177 - ... ?
  [CRDT]         ok 178 - does it pre decr?
  [CRDT]         ok 179 - does it post decr?
  [CRDT]         ok 180 - ... ?
  [CRDT]         1..180
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 54 - Test merge exported data
  [CRDT] ok 55 - Right emited? expected: 17; iteration: 0; positive iid
  [CRDT] ok 56 - Right emited? expected: 1; iteration: 0; positive b
  [CRDT] ok 57 - Right emited? expected: 10; iteration: 0; negative iid
  [CRDT] ok 58 - 
  [CRDT] ok 59 - Right emited? expected: 17; iteration: 1; positive iid
  [CRDT] ok 60 - Right emited? expected: 1; iteration: 1; positive b
  [CRDT] ok 61 - Right emited? expected: 10; iteration: 1; negative iid
  [CRDT] ok 62 - Right emited? expected: 6; iteration: 1; negative c
  [CRDT] ok 63 - 
  [CRDT] 1..63
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/04-g-set.rakutest
  [CRDT] ok 1 - Right emited? expected: a; iteration: 0; 
  [CRDT] ok 2 - 
  [CRDT] ok 3 - 
  [CRDT] ok 4 - Right emited? expected: a b; iteration: 1; 
  [CRDT] ok 5 - 
  [CRDT] ok 6 - 
  [CRDT] ok 7 - 
  [CRDT] ok 8 - 
  [CRDT] ok 9 - Right emited? expected: a b d; iteration: 2; 
  [CRDT] ok 10 - 
  [CRDT] ok 11 - 
  [CRDT] ok 12 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 13 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 14 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 15 - Test merge exported data
  [CRDT] ok 16 - Right emited? expected: 1 2 3 a b d; iteration: 0; 
  [CRDT] ok 17 - Right emited? expected: 1 2 3 a b d; iteration: 1; 
  [CRDT] ok 18 - Right emited? expected: 1 2 3 A B a b d; iteration: 2; 
  [CRDT] ok 19 - 
  [CRDT] ok 20 - 
  [CRDT] ok 21 - 
  [CRDT] ok 22 - 
  [CRDT] ok 23 - 
  [CRDT] ok 24 - 
  [CRDT] ok 25 - 
  [CRDT] ok 26 - 
  [CRDT] ok 27 - 
  [CRDT] 1..27
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/05-2p-set.rakutest
  [CRDT] ok 1 - Right emited? expected: a; iteration: 0; 
  [CRDT] ok 2 - Right emited? expected: ; iteration: 0; 
  [CRDT] ok 3 - 
  [CRDT] ok 4 - 
  [CRDT] ok 5 - Right emited? expected: a b; iteration: 1; 
  [CRDT] ok 6 - Right emited? expected: ; iteration: 1; 
  [CRDT] ok 7 - 
  [CRDT] ok 8 - 
  [CRDT] ok 9 - Right emited? expected: a b; iteration: 2; 
  [CRDT] ok 10 - Right emited? expected: b; iteration: 2; 
  [CRDT] ok 11 - 
  [CRDT] ok 12 - 
  [CRDT] ok 13 - 
  [CRDT] ok 14 - 
  [CRDT] ok 15 - 
  [CRDT] ok 16 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 17 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 18 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         1..120
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 19 - Test merge exported data
  [CRDT] ok 20 - 
  [CRDT] ok 21 - 
  [CRDT] ok 22 - 
  [CRDT] ok 23 - 
  [CRDT] ok 24 - 
  [CRDT] ok 25 - 
  [CRDT] ok 26 - 
  [CRDT] ok 27 - 
  [CRDT] ok 28 - 
  [CRDT] ok 29 - 
  [CRDT] 1..29
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/06-lww-element-set.rakutest
  [CRDT] ok 1 - Right emited? expected: a; iteration: 0; 
  [CRDT] ok 2 - Right emited? expected: ; iteration: 0; 
  [CRDT] ok 3 - 
  [CRDT] ok 4 - 
  [CRDT] ok 5 - Right emited? expected: a b; iteration: 1; 
  [CRDT] ok 6 - Right emited? expected: ; iteration: 1; 
  [CRDT] ok 7 - 
  [CRDT] ok 8 - 
  [CRDT] ok 9 - Right emited? expected: a b; iteration: 2; 
  [CRDT] ok 10 - Right emited? expected: b; iteration: 2; 
  [CRDT] ok 11 - 
  [CRDT] ok 12 - 
  [CRDT] ok 13 - 
  [CRDT] ok 14 - 
  [CRDT] ok 15 - 
  [CRDT] ok 16 - 
  [CRDT] ok 17 - 
  [CRDT] ok 18 - 
  [CRDT] ok 19 - 
  [CRDT] ok 20 - 
  [CRDT] ok 21 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 22 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 23 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 24 - Test merge exported data
  [CRDT] ok 25 - Right emited? expected: 1 a b; iteration: 0; 
  [CRDT] ok 26 - Right emited? expected: b; iteration: 0; 
  [CRDT] ok 27 - 
  [CRDT] ok 28 - 
  [CRDT] ok 29 - 
  [CRDT] ok 30 - 
  [CRDT] ok 31 - 
  [CRDT] ok 32 - 
  [CRDT] ok 33 - 
  [CRDT] ok 34 - 
  [CRDT] ok 35 - 
  [CRDT] ok 36 - 
  [CRDT] ok 37 - 
  [CRDT] ok 38 - 
  [CRDT] ok 39 - 
  [CRDT] ok 40 - 
  [CRDT] ok 41 - 
  [CRDT] 1..41
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/07-or-set.rakutest
  [CRDT] ok 1 - Right emited? expected: a; iteration: 0; 
  [CRDT] ok 2 - Right emited? expected: ; iteration: 0; 
  [CRDT] ok 3 - 
  [CRDT] ok 4 - 
  [CRDT] ok 5 - Right emited? expected: a b; iteration: 1; 
  [CRDT] ok 6 - Right emited? expected: ; iteration: 1; 
  [CRDT] ok 7 - 
  [CRDT] ok 8 - 
  [CRDT] ok 9 - Right emited? expected: a b; iteration: 2; 
  [CRDT] ok 10 - Right emited? expected: b; iteration: 2; 
  [CRDT] ok 11 - 
  [CRDT] ok 12 - 
  [CRDT] ok 13 - 
  [CRDT] ok 14 - 
  [CRDT] ok 15 - 
  [CRDT] ok 16 - 
  [CRDT] ok 17 - 
  [CRDT] ok 18 - 
  [CRDT] ok 19 - 
  [CRDT] ok 20 - 
  [CRDT] ok 21 - 
  [CRDT] ok 22 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 23 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 24 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         ok 21 - 
  [CRDT]         ok 22 - 
  [CRDT]         ok 23 - 
  [CRDT]         ok 24 - 
  [CRDT]         ok 25 - 
  [CRDT]         ok 26 - 
  [CRDT]         ok 27 - 
  [CRDT]         ok 28 - 
  [CRDT]         ok 29 - 
  [CRDT]         ok 30 - 
  [CRDT]         ok 31 - 
  [CRDT]         ok 32 - 
  [CRDT]         ok 33 - 
  [CRDT]         ok 34 - 
  [CRDT]         ok 35 - 
  [CRDT]         ok 36 - 
  [CRDT]         ok 37 - 
  [CRDT]         ok 38 - 
  [CRDT]         ok 39 - 
  [CRDT]         ok 40 - 
  [CRDT]         ok 41 - 
  [CRDT]         ok 42 - 
  [CRDT]         ok 43 - 
  [CRDT]         ok 44 - 
  [CRDT]         ok 45 - 
  [CRDT]         ok 46 - 
  [CRDT]         ok 47 - 
  [CRDT]         ok 48 - 
  [CRDT]         ok 49 - 
  [CRDT]         ok 50 - 
  [CRDT]         ok 51 - 
  [CRDT]         ok 52 - 
  [CRDT]         ok 53 - 
  [CRDT]         ok 54 - 
  [CRDT]         ok 55 - 
  [CRDT]         ok 56 - 
  [CRDT]         ok 57 - 
  [CRDT]         ok 58 - 
  [CRDT]         ok 59 - 
  [CRDT]         ok 60 - 
  [CRDT]         ok 61 - 
  [CRDT]         ok 62 - 
  [CRDT]         ok 63 - 
  [CRDT]         ok 64 - 
  [CRDT]         ok 65 - 
  [CRDT]         ok 66 - 
  [CRDT]         ok 67 - 
  [CRDT]         ok 68 - 
  [CRDT]         ok 69 - 
  [CRDT]         ok 70 - 
  [CRDT]         ok 71 - 
  [CRDT]         ok 72 - 
  [CRDT]         ok 73 - 
  [CRDT]         ok 74 - 
  [CRDT]         ok 75 - 
  [CRDT]         ok 76 - 
  [CRDT]         ok 77 - 
  [CRDT]         ok 78 - 
  [CRDT]         ok 79 - 
  [CRDT]         ok 80 - 
  [CRDT]         ok 81 - 
  [CRDT]         ok 82 - 
  [CRDT]         ok 83 - 
  [CRDT]         ok 84 - 
  [CRDT]         ok 85 - 
  [CRDT]         ok 86 - 
  [CRDT]         ok 87 - 
  [CRDT]         ok 88 - 
  [CRDT]         ok 89 - 
  [CRDT]         ok 90 - 
  [CRDT]         ok 91 - 
  [CRDT]         ok 92 - 
  [CRDT]         ok 93 - 
  [CRDT]         ok 94 - 
  [CRDT]         ok 95 - 
  [CRDT]         ok 96 - 
  [CRDT]         ok 97 - 
  [CRDT]         ok 98 - 
  [CRDT]         ok 99 - 
  [CRDT]         ok 100 - 
  [CRDT]         ok 101 - 
  [CRDT]         ok 102 - 
  [CRDT]         ok 103 - 
  [CRDT]         ok 104 - 
  [CRDT]         ok 105 - 
  [CRDT]         ok 106 - 
  [CRDT]         ok 107 - 
  [CRDT]         ok 108 - 
  [CRDT]         ok 109 - 
  [CRDT]         ok 110 - 
  [CRDT]         ok 111 - 
  [CRDT]         ok 112 - 
  [CRDT]         ok 113 - 
  [CRDT]         ok 114 - 
  [CRDT]         ok 115 - 
  [CRDT]         ok 116 - 
  [CRDT]         ok 117 - 
  [CRDT]         ok 118 - 
  [CRDT]         ok 119 - 
  [CRDT]         ok 120 - 
  [CRDT]         ok 121 - 
  [CRDT]         ok 122 - 
  [CRDT]         ok 123 - 
  [CRDT]         ok 124 - 
  [CRDT]         ok 125 - 
  [CRDT]         ok 126 - 
  [CRDT]         ok 127 - 
  [CRDT]         ok 128 - 
  [CRDT]         ok 129 - 
  [CRDT]         ok 130 - 
  [CRDT]         ok 131 - 
  [CRDT]         ok 132 - 
  [CRDT]         ok 133 - 
  [CRDT]         ok 134 - 
  [CRDT]         ok 135 - 
  [CRDT]         ok 136 - 
  [CRDT]         ok 137 - 
  [CRDT]         ok 138 - 
  [CRDT]         ok 139 - 
  [CRDT]         ok 140 - 
  [CRDT]         ok 141 - 
  [CRDT]         ok 142 - 
  [CRDT]         ok 143 - 
  [CRDT]         ok 144 - 
  [CRDT]         ok 145 - 
  [CRDT]         ok 146 - 
  [CRDT]         ok 147 - 
  [CRDT]         ok 148 - 
  [CRDT]         ok 149 - 
  [CRDT]         ok 150 - 
  [CRDT]         ok 151 - 
  [CRDT]         ok 152 - 
  [CRDT]         ok 153 - 
  [CRDT]         ok 154 - 
  [CRDT]         ok 155 - 
  [CRDT]         ok 156 - 
  [CRDT]         ok 157 - 
  [CRDT]         ok 158 - 
  [CRDT]         ok 159 - 
  [CRDT]         ok 160 - 
  [CRDT]         1..160
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 25 - Test merge exported data
  [CRDT] ok 26 - Right emited? expected: 1 a b; iteration: 0; 
  [CRDT] ok 27 - Right emited? expected: b; iteration: 0; 
  [CRDT] ok 28 - 
  [CRDT] ok 29 - 
  [CRDT] ok 30 - 
  [CRDT] ok 31 - 
  [CRDT] ok 32 - 
  [CRDT] ok 33 - 
  [CRDT] ok 34 - 
  [CRDT] ok 35 - 
  [CRDT] ok 36 - 
  [CRDT] ok 37 - 
  [CRDT] ok 38 - 
  [CRDT] ok 39 - 
  [CRDT] ok 40 - 
  [CRDT] ok 41 - 
  [CRDT] ok 42 - 
  [CRDT] ok 43 - 
  [CRDT] 1..43
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/08-lww-register.rakutest
  [CRDT] ok 1 - Right emited? expected: 42; iteration: 0; 
  [CRDT] ok 2 - 
  [CRDT] ok 3 - Right emited? expected: 13; iteration: 1; 
  [CRDT] ok 4 - 
  [CRDT] ok 5 - The object is-a 'LWW-Register'
  [CRDT] ok 6 - 
  [CRDT] ok 7 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 8 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 9 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - 
  [CRDT]         ok 2 - 
  [CRDT]         ok 3 - 
  [CRDT]         ok 4 - 
  [CRDT]         ok 5 - 
  [CRDT]         ok 6 - 
  [CRDT]         ok 7 - 
  [CRDT]         ok 8 - 
  [CRDT]         ok 9 - 
  [CRDT]         ok 10 - 
  [CRDT]         ok 11 - 
  [CRDT]         ok 12 - 
  [CRDT]         ok 13 - 
  [CRDT]         ok 14 - 
  [CRDT]         ok 15 - 
  [CRDT]         ok 16 - 
  [CRDT]         ok 17 - 
  [CRDT]         ok 18 - 
  [CRDT]         ok 19 - 
  [CRDT]         ok 20 - 
  [CRDT]         1..20
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 10 - Test merge exported data
  [CRDT] ok 11 - Right emited? expected: 3.14; iteration: 0; 
  [CRDT] ok 12 - Right emited? expected: bla; iteration: 1; 
  [CRDT] 1..12
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/09-storage.rakutest
  [CRDT] ok 1 - 
  [CRDT] ok 2 - 
  [CRDT] ok 3 - 
  [CRDT] ok 4 - 
  [CRDT] ok 5 - 
  [CRDT] ok 6 - 
  [CRDT] ok 7 - 
  [CRDT] ok 8 - 
  [CRDT] ok 9 - 
  [CRDT] ok 10 - 
  [CRDT] 1..10
  [CRDT] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/10-lww-hash.rakutest
  [CRDT] ok 1 - Right emited? expected: 1; iteration: 0; 
  [CRDT] ok 2 - Right emited? expected: ; iteration: 0; 
  [CRDT] ok 3 - %a<a> = 1
  [CRDT] ok 4 - %a<a> is 1
  [CRDT] ok 5 - %a<b> not set
  [CRDT] ok 6 - Right emited? expected: 1 2; iteration: 1; 
  [CRDT] ok 7 - Right emited? expected: ; iteration: 1; 
  [CRDT] ok 8 - %a<a> is 1
  [CRDT] ok 9 - %a<b> is 2
  [CRDT] ok 10 - Right emited? expected: 1 2; iteration: 2; 
  [CRDT] ok 11 - Right emited? expected: b; iteration: 2; 
  [CRDT] ok 12 - 
  [CRDT] ok 13 - %a<a> is 1
  [CRDT] ok 14 - %a<b> not set
  [CRDT] ok 15 - $b<c> is 3
  [CRDT] ok 16 - %a<c> not set
  [CRDT] ok 17 - $b unset d
  [CRDT] ok 18 - $b<d> not set
  [CRDT] ok 19 - $b<d> set to 4
  [CRDT] ok 20 - $b<d> is 4
  [CRDT] ok 21 - $b unset d
  [CRDT] ok 22 - $b<d> not set
  [CRDT] ok 23 - $b<d> set to 5
  [CRDT] ok 24 - $b<d> is 5
  [CRDT] ok 25 - $b unset d
  [CRDT] ok 26 - $b<d> not set
  [CRDT] ok 27 - 
  [CRDT] ok 28 - 
  [CRDT] # Subtest: Test copy
  [CRDT]     ok 1 - 
  [CRDT]     ok 2 - 
  [CRDT]     ok 3 - 
  [CRDT]     ok 4 - 
  [CRDT]     ok 5 - 
  [CRDT]     ok 6 - 
  [CRDT]     ok 7 - 
  [CRDT]     ok 8 - 
  [CRDT]     ok 9 - 
  [CRDT]     ok 10 - 
  [CRDT]     ok 11 - 
  [CRDT]     ok 12 - 
  [CRDT]     ok 13 - 
  [CRDT]     ok 14 - 
  [CRDT]     ok 15 - 
  [CRDT]     ok 16 - 
  [CRDT]     ok 17 - 
  [CRDT]     ok 18 - 
  [CRDT]     ok 19 - 
  [CRDT]     ok 20 - 
  [CRDT]     ok 21 - 
  [CRDT]     ok 22 - 
  [CRDT]     ok 23 - 
  [CRDT]     ok 24 - 
  [CRDT]     ok 25 - 
  [CRDT]     ok 26 - 
  [CRDT]     ok 27 - 
  [CRDT]     ok 28 - 
  [CRDT]     ok 29 - 
  [CRDT]     ok 30 - 
  [CRDT]     1..30
  [CRDT] ok 29 - Test copy
  [CRDT] # Subtest: Test merge
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 4 - 
  [CRDT]     1..4
  [CRDT] ok 30 - Test merge
  [CRDT] # Subtest: Test merge exported data
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 1 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 2 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 3 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 4 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 5 - 
  [CRDT]     # Subtest
  [CRDT]         ok 1 - $res<a> is 1
  [CRDT]         ok 2 - $res<b> not set
  [CRDT]         ok 3 - $res<c> is 3
  [CRDT]         ok 4 - $res<d> not set
  [CRDT]         ok 5 - $res<d> is 4
  [CRDT]         ok 6 - $res<d> is 4
  [CRDT]         ok 7 - $res unset d
  [CRDT]         ok 8 - $res<d> not set
  [CRDT]         ok 9 - 5 = 5
  [CRDT]         ok 10 - $res<d> is 5
  [CRDT]         ok 11 - $res unset d
  [CRDT]         ok 12 - $res<d> not set
  [CRDT]         ok 13 - $res<a> is 1
  [CRDT]         ok 14 - $res<b> not set
  [CRDT]         ok 15 - $res<c> is 3
  [CRDT]         ok 16 - $res<d> not set
  [CRDT]         ok 17 - $res<d> is 4
  [CRDT]         ok 18 - $res<d> is 4
  [CRDT]         ok 19 - $res unset d
  [CRDT]         ok 20 - $res<d> not set
  [CRDT]         ok 21 - 5 = 5
  [CRDT]         ok 22 - $res<d> is 5
  [CRDT]         ok 23 - $res unset d
  [CRDT]         ok 24 - $res<d> not set
  [CRDT]         ok 25 - $res<a> is 1
  [CRDT]         ok 26 - $res<b> not set
  [CRDT]         ok 27 - $res<c> is 3
  [CRDT]         ok 28 - $res<d> not set
  [CRDT]         ok 29 - $res<d> is 4
  [CRDT]         ok 30 - $res<d> is 4
  [CRDT]         ok 31 - $res unset d
  [CRDT]         ok 32 - $res<d> not set
  [CRDT]         ok 33 - 5 = 5
  [CRDT]         ok 34 - $res<d> is 5
  [CRDT]         ok 35 - $res unset d
  [CRDT]         ok 36 - $res<d> not set
  [CRDT]         ok 37 - $res<a> is 1
  [CRDT]         ok 38 - $res<b> not set
  [CRDT]         ok 39 - $res<c> is 3
  [CRDT]         ok 40 - $res<d> not set
  [CRDT]         ok 41 - $res<d> is 4
  [CRDT]         ok 42 - $res<d> is 4
  [CRDT]         ok 43 - $res unset d
  [CRDT]         ok 44 - $res<d> not set
  [CRDT]         ok 45 - 5 = 5
  [CRDT]         ok 46 - $res<d> is 5
  [CRDT]         ok 47 - $res unset d
  [CRDT]         ok 48 - $res<d> not set
  [CRDT]         ok 49 - $res<a> is 1
  [CRDT]         ok 50 - $res<b> not set
  [CRDT]         ok 51 - $res<c> is 3
  [CRDT]         ok 52 - $res<d> not set
  [CRDT]         ok 53 - $res<d> is 4
  [CRDT]         ok 54 - $res<d> is 4
  [CRDT]         ok 55 - $res unset d
  [CRDT]         ok 56 - $res<d> not set
  [CRDT]         ok 57 - 5 = 5
  [CRDT]         ok 58 - $res<d> is 5
  [CRDT]         ok 59 - $res unset d
  [CRDT]         ok 60 - $res<d> not set
  [CRDT]         ok 61 - $res<a> is 1
  [CRDT]         ok 62 - $res<b> not set
  [CRDT]         ok 63 - $res<c> is 3
  [CRDT]         ok 64 - $res<d> not set
  [CRDT]         ok 65 - $res<d> is 4
  [CRDT]         ok 66 - $res<d> is 4
  [CRDT]         ok 67 - $res unset d
  [CRDT]         ok 68 - $res<d> not set
  [CRDT]         ok 69 - 5 = 5
  [CRDT]         ok 70 - $res<d> is 5
  [CRDT]         ok 71 - $res unset d
  [CRDT]         ok 72 - $res<d> not set
  [CRDT]         ok 73 - $res<a> is 1
  [CRDT]         ok 74 - $res<b> not set
  [CRDT]         ok 75 - $res<c> is 3
  [CRDT]         ok 76 - $res<d> not set
  [CRDT]         ok 77 - $res<d> is 4
  [CRDT]         ok 78 - $res<d> is 4
  [CRDT]         ok 79 - $res unset d
  [CRDT]         ok 80 - $res<d> not set
  [CRDT]         ok 81 - 5 = 5
  [CRDT]         ok 82 - $res<d> is 5
  [CRDT]         ok 83 - $res unset d
  [CRDT]         ok 84 - $res<d> not set
  [CRDT]         ok 85 - $res<a> is 1
  [CRDT]         ok 86 - $res<b> not set
  [CRDT]         ok 87 - $res<c> is 3
  [CRDT]         ok 88 - $res<d> not set
  [CRDT]         ok 89 - $res<d> is 4
  [CRDT]         ok 90 - $res<d> is 4
  [CRDT]         ok 91 - $res unset d
  [CRDT]         ok 92 - $res<d> not set
  [CRDT]         ok 93 - 5 = 5
  [CRDT]         ok 94 - $res<d> is 5
  [CRDT]         ok 95 - $res unset d
  [CRDT]         ok 96 - $res<d> not set
  [CRDT]         ok 97 - $res<a> is 1
  [CRDT]         ok 98 - $res<b> not set
  [CRDT]         ok 99 - $res<c> is 3
  [CRDT]         ok 100 - $res<d> not set
  [CRDT]         ok 101 - $res<d> is 4
  [CRDT]         ok 102 - $res<d> is 4
  [CRDT]         ok 103 - $res unset d
  [CRDT]         ok 104 - $res<d> not set
  [CRDT]         ok 105 - 5 = 5
  [CRDT]         ok 106 - $res<d> is 5
  [CRDT]         ok 107 - $res unset d
  [CRDT]         ok 108 - $res<d> not set
  [CRDT]         ok 109 - $res<a> is 1
  [CRDT]         ok 110 - $res<b> not set
  [CRDT]         ok 111 - $res<c> is 3
  [CRDT]         ok 112 - $res<d> not set
  [CRDT]         ok 113 - $res<d> is 4
  [CRDT]         ok 114 - $res<d> is 4
  [CRDT]         ok 115 - $res unset d
  [CRDT]         ok 116 - $res<d> not set
  [CRDT]         ok 117 - 5 = 5
  [CRDT]         ok 118 - $res<d> is 5
  [CRDT]         ok 119 - $res unset d
  [CRDT]         ok 120 - $res<d> not set
  [CRDT]         ok 121 - $res<a> is 1
  [CRDT]         ok 122 - $res<b> not set
  [CRDT]         ok 123 - $res<c> is 3
  [CRDT]         ok 124 - $res<d> not set
  [CRDT]         ok 125 - $res<d> is 4
  [CRDT]         ok 126 - $res<d> is 4
  [CRDT]         ok 127 - $res unset d
  [CRDT]         ok 128 - $res<d> not set
  [CRDT]         ok 129 - 5 = 5
  [CRDT]         ok 130 - $res<d> is 5
  [CRDT]         ok 131 - $res unset d
  [CRDT]         ok 132 - $res<d> not set
  [CRDT]         ok 133 - $res<a> is 1
  [CRDT]         ok 134 - $res<b> not set
  [CRDT]         ok 135 - $res<c> is 3
  [CRDT]         ok 136 - $res<d> not set
  [CRDT]         ok 137 - $res<d> is 4
  [CRDT]         ok 138 - $res<d> is 4
  [CRDT]         ok 139 - $res unset d
  [CRDT]         ok 140 - $res<d> not set
  [CRDT]         ok 141 - 5 = 5
  [CRDT]         ok 142 - $res<d> is 5
  [CRDT]         ok 143 - $res unset d
  [CRDT]         ok 144 - $res<d> not set
  [CRDT]         ok 145 - $res<a> is 1
  [CRDT]         ok 146 - $res<b> not set
  [CRDT]         ok 147 - $res<c> is 3
  [CRDT]         ok 148 - $res<d> not set
  [CRDT]         ok 149 - $res<d> is 4
  [CRDT]         ok 150 - $res<d> is 4
  [CRDT]         ok 151 - $res unset d
  [CRDT]         ok 152 - $res<d> not set
  [CRDT]         ok 153 - 5 = 5
  [CRDT]         ok 154 - $res<d> is 5
  [CRDT]         ok 155 - $res unset d
  [CRDT]         ok 156 - $res<d> not set
  [CRDT]         ok 157 - $res<a> is 1
  [CRDT]         ok 158 - $res<b> not set
  [CRDT]         ok 159 - $res<c> is 3
  [CRDT]         ok 160 - $res<d> not set
  [CRDT]         ok 161 - $res<d> is 4
  [CRDT]         ok 162 - $res<d> is 4
  [CRDT]         ok 163 - $res unset d
  [CRDT]         ok 164 - $res<d> not set
  [CRDT]         ok 165 - 5 = 5
  [CRDT]         ok 166 - $res<d> is 5
  [CRDT]         ok 167 - $res unset d
  [CRDT]         ok 168 - $res<d> not set
  [CRDT]         ok 169 - $res<a> is 1
  [CRDT]         ok 170 - $res<b> not set
  [CRDT]         ok 171 - $res<c> is 3
  [CRDT]         ok 172 - $res<d> not set
  [CRDT]         ok 173 - $res<d> is 4
  [CRDT]         ok 174 - $res<d> is 4
  [CRDT]         ok 175 - $res unset d
  [CRDT]         ok 176 - $res<d> not set
  [CRDT]         ok 177 - 5 = 5
  [CRDT]         ok 178 - $res<d> is 5
  [CRDT]         ok 179 - $res unset d
  [CRDT]         ok 180 - $res<d> not set
  [CRDT]         ok 181 - $res<a> is 1
  [CRDT]         ok 182 - $res<b> not set
  [CRDT]         ok 183 - $res<c> is 3
  [CRDT]         ok 184 - $res<d> not set
  [CRDT]         ok 185 - $res<d> is 4
  [CRDT]         ok 186 - $res<d> is 4
  [CRDT]         ok 187 - $res unset d
  [CRDT]         ok 188 - $res<d> not set
  [CRDT]         ok 189 - 5 = 5
  [CRDT]         ok 190 - $res<d> is 5
  [CRDT]         ok 191 - $res unset d
  [CRDT]         ok 192 - $res<d> not set
  [CRDT]         ok 193 - $res<a> is 1
  [CRDT]         ok 194 - $res<b> not set
  [CRDT]         ok 195 - $res<c> is 3
  [CRDT]         ok 196 - $res<d> not set
  [CRDT]         ok 197 - $res<d> is 4
  [CRDT]         ok 198 - $res<d> is 4
  [CRDT]         ok 199 - $res unset d
  [CRDT]         ok 200 - $res<d> not set
  [CRDT]         ok 201 - 5 = 5
  [CRDT]         ok 202 - $res<d> is 5
  [CRDT]         ok 203 - $res unset d
  [CRDT]         ok 204 - $res<d> not set
  [CRDT]         ok 205 - $res<a> is 1
  [CRDT]         ok 206 - $res<b> not set
  [CRDT]         ok 207 - $res<c> is 3
  [CRDT]         ok 208 - $res<d> not set
  [CRDT]         ok 209 - $res<d> is 4
  [CRDT]         ok 210 - $res<d> is 4
  [CRDT]         ok 211 - $res unset d
  [CRDT]         ok 212 - $res<d> not set
  [CRDT]         ok 213 - 5 = 5
  [CRDT]         ok 214 - $res<d> is 5
  [CRDT]         ok 215 - $res unset d
  [CRDT]         ok 216 - $res<d> not set
  [CRDT]         ok 217 - $res<a> is 1
  [CRDT]         ok 218 - $res<b> not set
  [CRDT]         ok 219 - $res<c> is 3
  [CRDT]         ok 220 - $res<d> not set
  [CRDT]         ok 221 - $res<d> is 4
  [CRDT]         ok 222 - $res<d> is 4
  [CRDT]         ok 223 - $res unset d
  [CRDT]         ok 224 - $res<d> not set
  [CRDT]         ok 225 - 5 = 5
  [CRDT]         ok 226 - $res<d> is 5
  [CRDT]         ok 227 - $res unset d
  [CRDT]         ok 228 - $res<d> not set
  [CRDT]         ok 229 - $res<a> is 1
  [CRDT]         ok 230 - $res<b> not set
  [CRDT]         ok 231 - $res<c> is 3
  [CRDT]         ok 232 - $res<d> not set
  [CRDT]         ok 233 - $res<d> is 4
  [CRDT]         ok 234 - $res<d> is 4
  [CRDT]         ok 235 - $res unset d
  [CRDT]         ok 236 - $res<d> not set
  [CRDT]         ok 237 - 5 = 5
  [CRDT]         ok 238 - $res<d> is 5
  [CRDT]         ok 239 - $res unset d
  [CRDT]         ok 240 - $res<d> not set
  [CRDT]         1..240
  [CRDT]     ok 6 - 
  [CRDT]     1..6
  [CRDT] ok 31 - Test merge exported data
  [CRDT] ok 32 - Right emited? expected: a b bla; iteration: 0; 
  [CRDT] ok 33 - Right emited? expected: b; iteration: 0; 
  [CRDT] ok 34 - 
  [CRDT] ok 35 - 
  [CRDT] ok 36 - 
  [CRDT] ok 37 - 
  [CRDT] ok 38 - 
  [CRDT] ok 39 - 
  [CRDT] ok 40 - 
  [CRDT] ok 41 - 
  [CRDT] ok 42 - 
  [CRDT] ok 43 - 
  [CRDT] ok 44 - 
  [CRDT] ok 45 - 
  [CRDT] ok 46 - 
  [CRDT] ok 47 - 
  [CRDT] ok 48 - keys
  [CRDT] ok 49 - values
  [CRDT] ok 50 - kv
  [CRDT] ok 51 - 
  [CRDT] ok 52 - keys
  [CRDT] ok 53 - values
  [CRDT] # Subtest: changing value
  [CRDT]     ok 1 - %n<d> is 1
  [CRDT]     ok 2 - %n<d> is 2
  [CRDT]     ok 3 - %n<d> is 3
  [CRDT]     ok 4 - %n<d> is 4
  [CRDT]     ok 5 - %n<d> is 5
  [CRDT]     1..5
  [CRDT] ok 54 - changing value
  [CRDT] 1..54
  ===> Testing [OK] for CRDT:ver<0.0.16>:auth<zef:FCO>
  ===> Installing: CRDT:ver<0.0.16>:auth<zef:FCO>
  ===> Install [OK] for CRDT:ver<0.0.16>:auth<zef:FCO>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 1min 21.021s
               CPU time consumed: 1min 59.279s
                     Memory peak: 1.2G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p778001-i843906.service
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: CRDT
  ===> Found: CRDT:ver<0.0.16>:auth<zef:FCO> [via Zef::Repository::Ecosystems<fez>]
  [CRDT] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796266669.778003.6286.425841914557/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz https://360.zef.pm/C/RD/CRDT/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Fetching [OK]: CRDT:ver<0.0.16>:auth<zef:FCO> to /home/coke/sandbox/blin/data/zef-data/tmp/1796266669.778003.6286.425841914557/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  [CRDT] Command: tar -t -f ./ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  [CRDT] Command: tar -xvf ./ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz -C ../ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Extraction [OK]: CRDT to /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz
  ===> Testing: CRDT:ver<0.0.16>:auth<zef:FCO>
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/01-basic.rakutest
  [CRDT] ok 1 - replace me
  [CRDT] 1..1
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/02-g-counter.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/02-g-counter.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a UInt(Any) type object instead)
  [CRDT] at t/02-g-counter.rakutest:4
  [CRDT] ------> <BOL><HERE>use G-Counter;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/03-pn-counter.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/03-pn-counter.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a UInt(Any) type object instead)
  [CRDT] at t/03-pn-counter.rakutest:4
  [CRDT] ------> <BOL><HERE>use PN-Counter;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/04-g-set.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/04-g-set.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/04-g-set.rakutest:5
  [CRDT] ------> <BOL><HERE>use G-Set;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/05-2p-set.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/05-2p-set.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/05-2p-set.rakutest:5
  [CRDT] ------> <BOL><HERE>use P2-Set;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/06-lww-element-set.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/06-lww-element-set.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/06-lww-element-set.rakutest:5
  [CRDT] ------> <BOL><HERE>use LWW-Element-Set;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/07-or-set.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/07-or-set.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/07-or-set.rakutest:5
  [CRDT] ------> <BOL><HERE>use OR-Set;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/08-lww-register.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/08-lww-register.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/08-lww-register.rakutest:5
  [CRDT] ------> <BOL><HERE>use LWW-Register;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/09-storage.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/09-storage.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a UInt(Any) type object instead)
  [CRDT] at t/09-storage.rakutest:3
  [CRDT] ------> <BOL><HERE>use G-Counter;
  [CRDT] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/ef8294cbc8534369b1a7eecc6b54a397692ebb65.tar.gz/CRDT-0.0.16 t/10-lww-hash.rakutest
  [CRDT] ===SORRY!=== Error while compiling t/10-lww-hash.rakutest
  [CRDT] ===SORRY!===
  [CRDT] existskey requires a concrete object (got a NQPMu type object instead)
  [CRDT] at t/10-lww-hash.rakutest:5
  [CRDT] ------> <BOL><HERE>use LWW-Hash;
  ===> Testing [FAIL]: CRDT:ver<0.0.16>:auth<zef:FCO>
  [CRDT] Failed to get passing tests, but continuing with --force-test
  ===> Installing: CRDT:ver<0.0.16>:auth<zef:FCO>
  ===> Install [FAIL] for CRDT:ver<0.0.16>:auth<zef:FCO>: ===SORRY!===
  existskey requires a concrete object (got a UInt(Any) type object instead)

  ===SORRY!===
  existskey requires a concrete object (got a UInt(Any) type object instead)

            Finished with result: exit-code
  Main processes terminated with: code=exited, status=1/FAILURE
                 Service runtime: 54.080s
               CPU time consumed: 58.822s
                     Memory peak: 1012.3M (swap: 0B)

  ```
  </details>
* [ ] [HTML::Canvas](https://raku.land/zef:dwarring/HTML::Canvas) – Fail, Bisected: [6dae5d1](https://github.com/rakudo/rakudo/commit/6dae5d1b6680f78413cd0cfa401d68b856dff6d7)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p791544-i708078.service; invocation ID: f91439b137074ecfa700fd6f1367fb16
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: HTML::Canvas
  ===> Found: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [HTML::Canvas] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267064.791545.4383.239067654168/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz https://360.zef.pm/H/TM/HTML_CANVAS/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Fetching [OK]: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267064.791545.4383.239067654168/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  [HTML::Canvas] Command: tar -t -f ./3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  [HTML::Canvas] Command: tar -xvf ./3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz -C ../3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Extraction [OK]: HTML::Canvas to /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Testing: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/00-readme.t
  [HTML::Canvas] 1..6
  [HTML::Canvas] ok 1 - code sample
  [HTML::Canvas] ok 2 - code sample
  [HTML::Canvas] ok 3 - code sample
  [HTML::Canvas] ok 4 - code sample
  [HTML::Canvas] ok 5 - code sample
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] ok 6 - code sample
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/01-basic.t
  [HTML::Canvas] 1..8
  [HTML::Canvas] ok 1 - basic API call - lives
  [HTML::Canvas] ok 2 - incorrect API call - dies
  [HTML::Canvas] ok 3 - incorrect API call - dies
  [HTML::Canvas] ok 4 - unknown call - dies
  [HTML::Canvas] ok 5 - 
  [HTML::Canvas] ok 6 - .TransformMatrix
  [HTML::Canvas] ok 7 - .calls
  [HTML::Canvas] ok 8 - .js
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/cairo-transforms.t
  [HTML::Canvas] 1..2
  [HTML::Canvas] ok 1 - completion of page 1
  [HTML::Canvas] ok 2 - write_png
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/direction.t
  [HTML::Canvas] 1..1
  [HTML::Canvas] ok 1 - 
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/images.t
  [HTML::Canvas] 1..1
  [HTML::Canvas] ok 1 - 
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/path-2d.t
  [HTML::Canvas] 1..1
  [HTML::Canvas] ok 1 - 
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/placement.t
  [HTML::Canvas] 1..1
  [HTML::Canvas] ok 1 - 
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/render-pdf-test-sheets.t
  [HTML::Canvas] 1..13
  [HTML::Canvas] ok 1 - completion of image 1
  [HTML::Canvas] ok 2 - MeasureText
  [HTML::Canvas] ok 3 - completion of image 2
  [HTML::Canvas] ok 4 - completion of image 3
  [HTML::Canvas] ok 5 - completion of image 4
  [HTML::Canvas] ok 6 - completion of image 5
  [HTML::Canvas] ok 7 - completion of image 6
  [HTML::Canvas] ok 8 - completion of image 7
  [HTML::Canvas] ok 9 - completion of image 8
  [HTML::Canvas] ok 10 - completion of image 9
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] ok 11 - completion of image 10
  [HTML::Canvas] o = 0 / r = 1 / g = 0.7843137254901961 / b = 0.7843137254901961
  [HTML::Canvas] o = 0.5 / r = 0.7843137254901961 / g = 1 / b = 0.7843137254901961
  [HTML::Canvas] o = 1 / r = 0.7843137254901961 / g = 0.7843137254901961 / b = 1
  [HTML::Canvas] ok 12 - completion of image 11
  [HTML::Canvas] ok 13 - surface.finish
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/render-png-basic.t
  [HTML::Canvas] 1..14
  [HTML::Canvas] ok 1 - renderer default width
  [HTML::Canvas] ok 2 - rendered default height
  [HTML::Canvas] ok 3 - canvas transform - initial
  [HTML::Canvas] ok 4 - basic API call - lives
  [HTML::Canvas] ok 5 - canvas transform - scaled
  [HTML::Canvas] ok 6 - canvas transform - scaled
  [HTML::Canvas] ok 7 - basic API call - lives
  [HTML::Canvas] ok 8 - incorrect API call - dies
  [HTML::Canvas] ok 9 - incorrect API call - dies
  [HTML::Canvas] ok 10 - unknown call - dies
  [HTML::Canvas] ok 11 - set font - lives
  [HTML::Canvas] ok 12 - font
  [HTML::Canvas] ok 13 - restored font
  [HTML::Canvas] ok 14 - restored transformMatrix
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/transforms.t
  [HTML::Canvas] 1..14
  [HTML::Canvas] ok 1 - canvas transform - initial
  [HTML::Canvas] ok 2 - basic API call - lives
  [HTML::Canvas] ok 3 - canvas transform - scaled
  [HTML::Canvas] ok 4 - canvas transform - scaled
  [HTML::Canvas] ok 5 - basic API call - lives
  [HTML::Canvas] ok 6 - incorrect API call - dies
  [HTML::Canvas] ok 7 - incorrect API call - dies
  [HTML::Canvas] ok 8 - unknown call - dies
  [HTML::Canvas] ok 9 - set font - lives
  [HTML::Canvas] ok 10 - font
  [HTML::Canvas] ok 11 - lineDash
  [HTML::Canvas] ok 12 - restored font
  [HTML::Canvas] ok 13 - restored transformMatrix
  [HTML::Canvas] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas] ok 14 - write_png
  ===> Testing [OK] for HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  ===> Installing: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  ===> Install [OK] for HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 3min 58.253s
               CPU time consumed: 5min 46.381s
                     Memory peak: 2.9G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p790415-i840186.service; invocation ID: 6b5e815d986a4421b57401d66893e947
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: HTML::Canvas
  ===> Found: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [HTML::Canvas] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796267005.790416.4119.123377061032/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz https://360.zef.pm/H/TM/HTML_CANVAS/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Fetching [OK]: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796267005.790416.4119.123377061032/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  [HTML::Canvas] Command: tar -t -f ./3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  [HTML::Canvas] Command: tar -xvf ./3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz -C ../3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Extraction [OK]: HTML::Canvas to /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz
  ===> Testing: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/00-readme.t
  [HTML::Canvas] 1..6
  [HTML::Canvas] not ok 1 - code sample
  [HTML::Canvas] # Failed test 'code sample'
  [HTML::Canvas] # at t/00-readme.t line 19
  [HTML::Canvas] # ===SORRY!===
  [HTML::Canvas] # existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] # 
  [HTML::Canvas] eval error: use v6;
  [HTML::Canvas] # Create a simple Canvas. Save as PNG and HTML
  [HTML::Canvas] use HTML::Canvas;
  [HTML::Canvas] my HTML::Canvas $canvas .= new: :width(150), :height(100);
  [HTML::Canvas] $canvas.context: -> \ctx {
  [HTML::Canvas]     ctx.strokeRect(0, 0, 150, 100);
  [HTML::Canvas]     ctx.save; {
  [HTML::Canvas]         ctx.fillStyle = "orange";
  [HTML::Canvas]         ctx.fillRect(10, 10, 50, 50);
  [HTML::Canvas]         ctx.fillStyle = "rgba(0, 0, 200, 0.3)";
  [HTML::Canvas]         ctx.fillRect(35, 35, 50, 50);
  [HTML::Canvas]     }; ctx.restore;
  [HTML::Canvas]     ctx.font = "18px Arial";
  [HTML::Canvas]     ctx.fillText("Hello World", 40, 75);
  [HTML::Canvas] }
  [HTML::Canvas] # save canvas as PNG
  [HTML::Canvas] use Cairo;
  [HTML::Canvas] my Cairo::Image $img = $canvas.image;
  [HTML::Canvas] $img.write_png: "examples/canvas-demo.png";
  [HTML::Canvas] # also save canvas as HTML, source and data URL:
  [HTML::Canvas] #  1. Save source Javascript
  [HTML::Canvas] my $html = "<html><body>{ $canvas.to-html }</body></html>";
  [HTML::Canvas] "examples/canvas-demo-js.html".IO.spurt: $html;
  [HTML::Canvas] #  2. Save data URL Image
  [HTML::Canvas] my $data-uri = $canvas.toDataURL();
  [HTML::Canvas] $html = "<html><body><img src='$data-uri'/></body></html>";
  [HTML::Canvas] "examples/canvas-demo-url.html".IO.spurt: $html;
  [HTML::Canvas]   in block  at t/00-readme.t line 19
  [HTML::Canvas]   in block <unit> at t/00-readme.t line 14
  [HTML::Canvas] # You planned 6 tests, but ran 1
  [HTML::Canvas] # You failed 1 test of 1
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/01-basic.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/01-basic.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/01-basic.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/cairo-transforms.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/cairo-transforms.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/cairo-transforms.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/direction.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/direction.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/direction.t:4
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/images.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/images.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/images.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/path-2d.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/path-2d.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/path-2d.t:6
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/placement.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/placement.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/placement.t:3
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/render-pdf-test-sheets.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/render-pdf-test-sheets.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/render-pdf-test-sheets.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/render-png-basic.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/render-png-basic.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/render-png-basic.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/3924eb74b38dbad70d080a21a3270826cfcf6fc7.tar.gz/HTML-Canvas-0.1.5 t/transforms.t
  [HTML::Canvas] ===SORRY!=== Error while compiling t/transforms.t
  [HTML::Canvas] ===SORRY!===
  [HTML::Canvas] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas] at t/transforms.t:5
  [HTML::Canvas] ------> <BOL><HERE>use HTML::Canvas;
  ===> Testing [FAIL]: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  [HTML::Canvas] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>
  ===> Install [FAIL] for HTML::Canvas:ver<0.1.5>:auth<zef:dwarring>: ===SORRY!===
  existskey requires a concrete object (got a NQPMu type object instead)

  ===SORRY!===
  existskey requires a concrete object (got a NQPMu type object instead)

            Finished with result: exit-code
  Main processes terminated with: code=exited, status=1/FAILURE
                 Service runtime: 36.653s
               CPU time consumed: 49.384s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>
* [ ] [HTML::Canvas::To::PDF](https://raku.land/zef:dwarring/HTML::Canvas::To::PDF) – Fail, Bisected: [6dae5d1](https://github.com/rakudo/rakudo/commit/6dae5d1b6680f78413cd0cfa401d68b856dff6d7)
  <details><Summary>Old Output</summary>

  ```
  Running as unit: run-p828801-i878003.service; invocation ID: 58fb65a8d3d341dbb69ae8deeac989d8
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: HTML::Canvas::To::PDF
  ===> Found: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [HTML::Canvas::To::PDF] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796269028.828802.5937.926544514102/f994348cba16099718fee975360aac2faa41b3c6.tar.gz https://360.zef.pm/H/TM/HTML_CANVAS_TO_PDF/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Fetching [OK]: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796269028.828802.5937.926544514102/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  [HTML::Canvas::To::PDF] Command: tar -t -f ./f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  [HTML::Canvas::To::PDF] Command: tar -xvf ./f994348cba16099718fee975360aac2faa41b3c6.tar.gz -C ../f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Extraction [OK]: HTML::Canvas::To::PDF to /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Testing: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/00-readme.t
  [HTML::Canvas::To::PDF] 1..1
  [HTML::Canvas::To::PDF] ok 1 - code sample
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/direction.t
  [HTML::Canvas::To::PDF] 1..1
  [HTML::Canvas::To::PDF] ok 1 - pdf.save-as
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/font-face.t
  [HTML::Canvas::To::PDF] 1..6
  [HTML::Canvas::To::PDF] ok 1 - pdf.save-as
  [HTML::Canvas::To::PDF] ok 2 - font sanity
  [HTML::Canvas::To::PDF] ok 3 - /Type
  [HTML::Canvas::To::PDF] ok 4 - /Subtype
  [HTML::Canvas::To::PDF] ok 5 - /Encoding
  [HTML::Canvas::To::PDF] ok 6 - 
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/path-2d.t
  [HTML::Canvas::To::PDF] 1..1
  [HTML::Canvas::To::PDF] ok 1 - 
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/render-pdf-basic.t
  [HTML::Canvas::To::PDF] 1..20
  [HTML::Canvas::To::PDF] ok 1 - renderer default width
  [HTML::Canvas::To::PDF] ok 2 - rendered default height
  [HTML::Canvas::To::PDF] ok 3 - canvas transform - initial
  [HTML::Canvas::To::PDF] ok 4 - pdf transform - initial
  [HTML::Canvas::To::PDF] ok 5 - basic API call - lives
  [HTML::Canvas::To::PDF] ok 6 - canvas transform - scaled
  [HTML::Canvas::To::PDF] ok 7 - pdf transform - scaled
  [HTML::Canvas::To::PDF] ok 8 - canvas transform - scaled
  [HTML::Canvas::To::PDF] ok 9 - pdf transform - scaled + translated
  [HTML::Canvas::To::PDF] ok 10 - basic API call - lives
  [HTML::Canvas::To::PDF] ok 11 - incorrect API call - dies
  [HTML::Canvas::To::PDF] ok 12 - incorrect API call - dies
  [HTML::Canvas::To::PDF] ok 13 - unknown call - dies
  [HTML::Canvas::To::PDF] ok 14 - content to-date
  [HTML::Canvas::To::PDF] ok 15 - set font - lives
  [HTML::Canvas::To::PDF] ok 16 - font
  [HTML::Canvas::To::PDF] ok 17 - restored font
  [HTML::Canvas::To::PDF] ok 18 - restored transformMatrix
  [HTML::Canvas::To::PDF] ok 19 - restored $gfx.CTM
  [HTML::Canvas::To::PDF] ok 20 - pdf.save-as
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/render-pdf-test-sheets.t
  [HTML::Canvas::To::PDF] 1..13
  [HTML::Canvas::To::PDF] ok 1 - completion of page 1
  [HTML::Canvas::To::PDF] ok 2 - MeasureText
  [HTML::Canvas::To::PDF] ok 3 - completion of page 2
  [HTML::Canvas::To::PDF] ok 4 - completion of page 3
  [HTML::Canvas::To::PDF] ok 5 - completion of page 4
  [HTML::Canvas::To::PDF] ok 6 - completion of page 5
  [HTML::Canvas::To::PDF] ok 7 - completion of page 6
  [HTML::Canvas::To::PDF] ok 8 - completion of page 7
  [HTML::Canvas::To::PDF] ok 9 - completion of page 8
  [HTML::Canvas::To::PDF] ok 10 - completion of page 9
  [HTML::Canvas::To::PDF] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas::To::PDF] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas::To::PDF] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas::To::PDF] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas::To::PDF] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas::To::PDF] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas::To::PDF] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas::To::PDF] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas::To::PDF] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas::To::PDF] o = 0 / r = 1 / g = 0 / b = 0
  [HTML::Canvas::To::PDF] o = 0.5 / r = 1 / g = 1 / b = 1
  [HTML::Canvas::To::PDF] o = 1 / r = 0 / g = 0 / b = 1
  [HTML::Canvas::To::PDF] ok 11 - completion of page 10
  [HTML::Canvas::To::PDF] o = 0 / r = 1 / g = 0.7843137254901961 / b = 0.7843137254901961
  [HTML::Canvas::To::PDF] o = 0.5 / r = 0.7843137254901961 / g = 1 / b = 0.7843137254901961
  [HTML::Canvas::To::PDF] o = 1 / r = 0.7843137254901961 / g = 0.7843137254901961 / b = 1
  [HTML::Canvas::To::PDF] ok 12 - completion of page 11
  [HTML::Canvas::To::PDF] ok 13 - pdf.save-as
  [HTML::Canvas::To::PDF] Saw 1 occurrence of deprecated code.
  [HTML::Canvas::To::PDF] ================================================================================
  [HTML::Canvas::To::PDF] Method to-html (from HTML::Canvas) seen at:
  [HTML::Canvas::To::PDF]   t/render-pdf-test-sheets.t, line 552
  [HTML::Canvas::To::PDF] Please use HTML::Canvas:D.to-html() instead.
  [HTML::Canvas::To::PDF] --------------------------------------------------------------------------------
  [HTML::Canvas::To::PDF] Please contact the author to have these occurrences of deprecated code
  [HTML::Canvas::To::PDF] adapted, so that this message will disappear!
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/cf806368ad0bc63ea56f8c44e90c5112c9b3c794/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/transforms.t
  [HTML::Canvas::To::PDF] 1..2
  [HTML::Canvas::To::PDF] ok 1 - completion of page 1
  [HTML::Canvas::To::PDF] ok 2 - pdf.save-as
  ===> Testing [OK] for HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  ===> Installing: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  ===> Install [OK] for HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
            Finished with result: success
  Main processes terminated with: code=exited, status=0/SUCCESS
                 Service runtime: 4min 5.458s
               CPU time consumed: 5min 49.230s
                     Memory peak: 3.3G (swap: 0B)

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  Running as unit: run-p828599-i877989.service; invocation ID: 1c9908040cd443dd96b4166c67d65832
  Press ^] three times within 1s to disconnect TTY.
  ===> Searching for: HTML::Canvas::To::PDF
  ===> Found: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  [HTML::Canvas::To::PDF] Command: curl --silent -L -o /home/coke/sandbox/blin/data/zef-data/tmp/1796268997.828600.1368.3853871148776/f994348cba16099718fee975360aac2faa41b3c6.tar.gz https://360.zef.pm/H/TM/HTML_CANVAS_TO_PDF/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Fetching [OK]: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring> to /home/coke/sandbox/blin/data/zef-data/tmp/1796268997.828600.1368.3853871148776/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  [HTML::Canvas::To::PDF] Command: tar -t -f ./f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  [HTML::Canvas::To::PDF] Command: tar -xvf ./f994348cba16099718fee975360aac2faa41b3c6.tar.gz -C ../f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Extraction [OK]: HTML::Canvas::To::PDF to /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz
  ===> Testing: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/00-readme.t
  [HTML::Canvas::To::PDF] 1..1
  [HTML::Canvas::To::PDF] not ok 1 - code sample
  [HTML::Canvas::To::PDF] # Failed test 'code sample'
  [HTML::Canvas::To::PDF] # at t/00-readme.t line 21
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] # ===SORRY!===
  [HTML::Canvas::To::PDF] # existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] # at /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):3
  [HTML::Canvas::To::PDF] # ------> <BOL><HERE>use HTML::Canvas :FillRule;
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] eval error: use v6;
  [HTML::Canvas::To::PDF] # Finish an existing PDF. Add a background color and page numbers
  [HTML::Canvas::To::PDF] use PDF::Lite;
  [HTML::Canvas::To::PDF] use PDF::Content;
  [HTML::Canvas::To::PDF] use PDF::Content::Page;
  [HTML::Canvas::To::PDF] use HTML::Canvas::To::PDF;
  [HTML::Canvas::To::PDF] # render to a PDF page
  [HTML::Canvas::To::PDF] my PDF::Lite $pdf .= open: "examples/render-pdf-test-sheets.pdf";
  [HTML::Canvas::To::PDF] # use a cache for shared resources such as fonts and images.
  [HTML::Canvas::To::PDF] # for faster production and smaller multi-page PDF files
  [HTML::Canvas::To::PDF] my HTML::Canvas::To::PDF::Cache $cache .= new;
  [HTML::Canvas::To::PDF] my UInt $pages = $pdf.page-count;
  [HTML::Canvas::To::PDF] for 1 .. $pages -> $page-num {
  [HTML::Canvas::To::PDF]     my PDF::Content::Page $page = $pdf.page($page-num);
  [HTML::Canvas::To::PDF]     my PDF::Content $gfx = $page.pre-gfx;
  [HTML::Canvas::To::PDF]     $gfx.html-canvas: :$cache, -> \ctx {
  [HTML::Canvas::To::PDF]         ctx.fillStyle = "rgba(0, 0, 200, 0.2)";
  [HTML::Canvas::To::PDF]         ctx.fillRect(10, 25, $page.width - 20, $page.height - 45);
  [HTML::Canvas::To::PDF]         ctx.font = "12px Arial";
  [HTML::Canvas::To::PDF]         ctx.fillStyle = "rgba(50, 50, 200, 0.8)";
  [HTML::Canvas::To::PDF]         ctx.fillText("Page $page-num/$pages", 550, 15);
  [HTML::Canvas::To::PDF]     }
  [HTML::Canvas::To::PDF] }
  [HTML::Canvas::To::PDF] $pdf.save-as: "examples/demo.pdf";
  [HTML::Canvas::To::PDF]   in block  at t/00-readme.t line 21
  [HTML::Canvas::To::PDF]   in block <unit> at t/00-readme.t line 14
  [HTML::Canvas::To::PDF] # You failed 1 test of 1
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/direction.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/direction.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/direction.t:5
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/font-face.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/font-face.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/font-face.t:5
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/path-2d.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/path-2d.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/path-2d.t:6
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/render-pdf-basic.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/render-pdf-basic.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/render-pdf-basic.t:6
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/render-pdf-test-sheets.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/render-pdf-test-sheets.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/render-pdf-test-sheets.t:7
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  [HTML::Canvas::To::PDF] Command: /tmp/whateverable/rakudo-moar/40301a952358352a8addcd60a553224f907abc1f/bin/perl6 -I /home/coke/sandbox/blin/data/zef-data/tmp/f994348cba16099718fee975360aac2faa41b3c6.tar.gz/HTML-Canvas-To-PDF-0.0.13 t/transforms.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling t/transforms.t
  [HTML::Canvas::To::PDF] ===SORRY!===
  [HTML::Canvas::To::PDF] existskey requires a concrete object (got a NQPMu type object instead)
  [HTML::Canvas::To::PDF] at t/transforms.t:6
  [HTML::Canvas::To::PDF] ------> <BOL><HERE>use HTML::Canvas;
  ===> Testing [FAIL]: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  [HTML::Canvas::To::PDF] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>
  ===> Install [FAIL] for HTML::Canvas::To::PDF:ver<0.0.13>:auth<zef:dwarring>: ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/HTML::Canvas::To::PDF_zef:dwarring_0.0.13_0/sources/03F1CB9D4CF4D7D191FB2A78B6A5BD4B1381B7D4 (HTML::Canvas::To::PDF)
  ===SORRY!===
  existskey requires a concrete object (got a NQPMu type object instead)

  at /home/coke/sandbox/blin/installed/HTML::Canvas::To::PDF_zef:dwarring_0.0.13_0/sources/03F1CB9D4CF4D7D191FB2A78B6A5BD4B1381B7D4 (HTML::Canvas::To::PDF):3
  ------> <BOL><HERE>use HTML::Canvas :FillRule;

  ===SORRY!=== Error while compiling /home/coke/sandbox/blin/installed/HTML::Canvas::To::PDF_zef:dwarring_0.0.13_0/sources/03F1CB9D4CF4D7D191FB2A78B6A5BD4B1381B7D4 (HTML::Canvas::To::PDF)
  ===SORRY!===
  existskey requires a concrete object (got a NQPMu type object instead)

  at /home/coke/sandbox/blin/installed/HTML::Canvas::To::PDF_zef:dwarring_0.0.13_0/sources/03F1CB9D4CF4D7D191FB2A78B6A5BD4B1381B7D4 (HTML::Canvas::To::PDF):3
  ------> <BOL><HERE>use HTML::Canvas :FillRule;

            Finished with result: exit-code
  Main processes terminated with: code=exited, status=1/FAILURE
                 Service runtime: 18.020s
               CPU time consumed: 21.967s
                     Memory peak: 1.3G (swap: 0B)

  ```
  </details>



| Status                    | Count |          Modules          |
| :------------------------ | :---: | :------------------------ |
| InstallableButUntested    |     1 | [IO::Socket::Async::SSL](https://raku.land/zef:raku-community-modules/IO::Socket::Async::SSL) |
| Fail                      |     8 | [CRDT](https://raku.land/zef:FCO/CRDT) [HTML::Canvas](https://raku.land/zef:dwarring/HTML::Canvas) [HTML::Canvas::To::PDF](https://raku.land/zef:dwarring/HTML::Canvas::To::PDF) [PDF::Content](https://raku.land/zef:dwarring/PDF::Content) [RakuPM](https://raku.land/zef:skyter10086/RakuPM) [Rakudo::Perl6::Parsing](https://raku.land//Rakudo::Perl6::Parsing) [Rakudo::Perl6::Tracer](https://raku.land//Rakudo::Perl6::Tracer) [UML::Translators](https://raku.land/zef:antononcube/UML::Translators) |
| AlwaysFail                |    14 | [Cairo](https://raku.land//Cairo) [DBIish](https://raku.land/github:raku-community-modules/DBIish) [Distribution::Builder::Cmake-alt](https://raku.land/zef:grizzlysmit/Distribution::Builder::Cmake-alt) [Gzz::Readline](https://raku.land/zef:grizzlysmit/Gzz::Readline) [JSON::Class](https://raku.land/zef:jonathanstowe/JSON::Class) [LibCurl](https://raku.land/github:CurtTilmes/LibCurl) [License::SPDX](https://raku.land/zef:jonathanstowe/License::SPDX) [META6](https://raku.land/zef:jonathanstowe/META6) [Pod::Load](https://raku.land/zef:jjmerelo/Pod::Load) [Pod::To::Markdown](https://raku.land/zef:raku-community-modules/Pod::To::Markdown) [Raku::Pod::Render](https://raku.land/github:finanalyst/Raku::Pod::Render) [Terminal::Width](https://raku.land/zef:raku-community-modules/Terminal::Width) [Test::Deeply::Relaxed](https://raku.land/github:ppentchev/Test::Deeply::Relaxed) [Test::META](https://raku.land/zef:jonathanstowe/Test::META) |
| OK                        |   101 | ⋯                         |



This run started on 2026-12-03T04:10:14Z and finished in ≈1 hour.

<!--
Graph of bisected modules and their dependencies:

⚠ Drag'n'drop the generated output/overview.png file here! ⚠
-->
