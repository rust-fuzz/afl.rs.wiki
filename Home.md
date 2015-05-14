# Queue

`nil`

# Log

##xml-rs

* May 13, 2015
 * @frewsxcv
 * commit hash: 858e5798551e6134b5616b593f5fb2fa82653346
 * Ended with a bug, didn't finish fuzzing
 * https://github.com/netvl/xml-rs/issues/93

### Code

```rust
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate xml;

use std::io::{self, Read};


fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        let mut reader = xml::reader::EventReader::from_str(&input);
        let _: Vec<_> = reader.events().collect();
    }
}
```

### Input

```
<![<CDATA[C%Ada b="c":]]]>
<a b="c">d</a>
```