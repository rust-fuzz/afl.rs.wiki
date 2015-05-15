# Queue

`nil`

# Log

## httparse

* May 15, 2015
 * @frewsxcv
 * commit hash: 0aba95124f0bbf1d398daa322ee77fadc6a003c5
 * Finished fuzzing, no bugs

### Code

```rust
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate httparse;

use std::io::{self, Read, Cursor};

fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        {
            let mut headers = [httparse::EMPTY_HEADER; 16];
            let mut req = httparse::Request::new(&mut headers);
            req.parse(input.as_bytes());
        }

        {
            let mut headers = [httparse::EMPTY_HEADER; 16];
            let mut res = httparse::Response::new(&mut headers);
            res.parse(input.as_bytes());
        }
    }
}
```

### Inputs

```
GET /index.html HTTP/1.1\r\nHost
```

```
HTTP/1.1 200 OK\r\n\r\n
```

## xml-rs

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

### Inputs

```
<![<CDATA[C%Ada b="c":]]]>
<a b="c">d</a>
```