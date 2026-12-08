# Third-party notices

`SKILL.md` and `AGENTS.md.example` are condensed from
[theclaymethod/unslop](https://github.com/theclaymethod/unslop) (version 2.3.0).
Upstream has no LICENSE file. Its README says "Licensed MIT", and its
`SKILL.md` frontmatter lists `license: MIT` and `author: claytonkim`. The MIT
terms are reproduced below on that basis.

```
MIT License

Copyright (c) claytonkim (theclaymethod/unslop)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The upstream phrase catalog draws on Wikipedia's "Signs of AI writing",
Berens & Kobak (Science Advances, 2024), and hardikpandya/stop-slop.

This version keeps the core rewrite and audit behavior in one file. It drops
upstream's Python scanners, test suite, scoring rubric, and the voice-learning
features (`teach`, `mimic`). For those, install the upstream skill.
