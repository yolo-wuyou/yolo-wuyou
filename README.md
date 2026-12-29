# yolo-wuyou

I work on Python developer tools and build parsers in Rust. My patches often start with a small example that reproduces a bug and becomes a regression test.

## Robot Framework tools

[**robotframework-rust-parser**](https://github.com/yolo-wuyou/robotframework-rust-parser) is my experimental parser and incremental workspace index for Robot Framework 7.5.x. It returns Robot Framework's Python objects so editors and analysis tools can reuse them.

The [outline example](https://github.com/yolo-wuyou/robotframework-rust-parser/blob/main/examples/outline.py) locates tests, tasks and keywords without running a suite. It can also emit JSON Lines for other tools.

```text
examples/greeting.robot:5:0  test  Greet the team
examples/shared.resource:2:0  keyword  Greet
```

[Try the example](https://github.com/yolo-wuyou/robotframework-rust-parser#find-a-test-or-keyword-without-running-a-suite) · [中文使用说明](https://github.com/yolo-wuyou/robotframework-rust-parser/blob/main/README.zh-CN.md) · [Benchmarks](https://github.com/yolo-wuyou/robotframework-rust-parser/blob/main/BENCHMARKS.md)

## Merged contributions

- [pyecharts #2510](https://github.com/pyecharts/pyecharts/pull/2510) · Fixed graph series placement when selecting Cartesian axes by index or ID.
- [SoulSync #2871](https://github.com/Nezreka/SoulSync/pull/2871) · Preserved individual track covers when refreshing mirrored playlists.
- [SoulSync #2872](https://github.com/Nezreka/SoulSync/pull/2872) · Kept saved settings intact when users revisited setup steps.
- [Marked #4586](https://github.com/markedjs/marked/pull/4586) · Restarted the GFM debounce when an edit arrives before polling.

## More patches

- [SymPy #31881](https://github.com/sympy/sympy/pull/31881) · Preserve assumptions and argument counts when printing undefined functions with `srepr`.
- [tox #4795](https://github.com/tox-dev/tox/pull/4795) · Support spaces in open-ended INI ranges such as `py3{13 -}`.
- [prompt-toolkit #2218](https://github.com/prompt-toolkit/python-prompt-toolkit/pull/2218) · Keep accented letters in the prefix used for word completion.

[Open pull requests](https://github.com/search?q=is%3Apr+author%3Ayolo-wuyou+is%3Aopen&type=pullrequests) · [Merged pull requests](https://github.com/search?q=is%3Apr+author%3Ayolo-wuyou+is%3Amerged&type=pullrequests)
