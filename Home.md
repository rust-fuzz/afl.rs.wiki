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

## serde

* May 16, 2015
 * @frewsxcv
 * commit hash: ee45eb834080c12afc2e9c007eb2f007346573ca
 * Encountered bug

```
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate serde;

use std::io::{self, Read, Cursor};

use serde::json::{self, Value};


fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        let _: Result<Value, _> = json::from_str(&input);
    }
}
```

## tar-rs

* May 16, 2015
 * @frewsxcv
 * commit hash: 9e1b9b4928b93df47a2de80bfb0aab654af1a6d5
 * Finished

### Code

```rust
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate tar;

use std::io::{self, Read, Cursor};


fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        let cursor = Cursor::new(input.as_bytes());
        let archive = tar::Archive::new(cursor);
        if let Ok(files) = archive.files() {
            for file_result in files {
                if let Ok(file) = file_result {
                    let _ = file.size();
                }
            }
        }
    }
}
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

## rust-asn1

```rust
#![feature(core, std_misc)]
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

use std::io::{self, Read, Cursor};
use std::{env, rt, intrinsics, any};

extern crate asn1;

fn main() {
    fn crash(_msg: &(any::Any + Send), _file: &'static str, _line: u32) {
        unsafe {
            intrinsics::abort();
        }
    }

    unsafe { rt::unwind::register(crash); }

    let mut input = vec![];
    let result = io::stdin().read_to_end(&mut input);

    let result = asn1::from_vec(input, |d| {
        return d.read_sequence(|d| {;
            Ok((try!(d.read_int::<i64>()),
                try!(d.read_octet_string()),
                try!(d.read_object_identifier()),
                try!(d.read_bool())))
        });
    });
}
```

## flac

* 2016-01-26: found a crash

```rust
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate flac;

use std::io::{self, Read, Cursor};
use flac::{ByteStream, Stream};

fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        let s = Stream::<ByteStream>::from_buffer(input.as_bytes());
        if let Ok(mut stream) = s {
            let _ = stream.info();
            let _ = stream.metadata();
            let mut iter = stream.iter();
            while iter.next().is_some() {
            }
        }
    }
}
```

# cssparser

* 2016-01-27: finished, no crashes

```rust
#![feature(plugin)]
#![plugin(afl_coverage_plugin)]

extern crate afl_coverage;

extern crate cssparser;

use std::io::{self, Read, Cursor};
use cssparser::Parser;

fn main() {
    let mut input = String::new();
    let result = io::stdin().read_to_string(&mut input);
    if result.is_ok() {
        let mut parser = Parser::new(&input);
        while parser.next_including_whitespace_and_comments().is_ok() {
        }
    }
}
```