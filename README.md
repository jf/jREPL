# an enhanced Node.js REPL

A set of files to give you an enhanced Node.js REPL experience, with the following improvements:
- timestamped prompts
- a built-in `j_typeof` _function_, which detects and reveals more types than the standard `typeof` _operator_
- fix for `.clear` (you don't need to `.exit` and restart the REPL)

## Usage

```
$ git clone https://github.com/jf/jREPL.git /path/to/clone/to
$ cd /your/node/project && node /path/to/clone/to/jrepl.mjs
```

## License

Copyright (c) 2026 Jeffrey 'jf' Lim

This project is licensed under the [AGPLv3](LICENSE).
