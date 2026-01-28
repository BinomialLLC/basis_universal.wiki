## PR Submissions

We are **very conservative when accepting PRs**. Non-trivial PR's trigger a building and testing cycle on our end, and this takes up our time and bandwidth. **We are under enough NDA's that we may not be able to accept a PR because it conflicts with the next major release that you cannot see yet in a private repo, and we can't tell you exactly why.** Even seemingly simple changes can introduce subtle regressions, particularly in core systems or codecs, that may not be apparent without deep familiarity with the codebase, GPU texture formats, signal processing, or data compression.

Please keep PRs **as narrowly scoped as possible**. Changes to core systems or codecs require especially strong justification. At a minimum, PRs should be thoroughly tested on:

- Linux (GCC and Clang)
- macOS
- Windows
- Emscripten (WebGL builds)
- WASM WASI builds

In cases where a proposal is compelling but the implementation raises concerns, we may choose to implement the change internally rather than merging the PR as submitted.

## Compiler Warnings

**We primarily care about warnings produced by the compilers and compiler versions we actively test with, as well as newer versions**. The exact compiler versions used for testing are documented in our README.

Warnings from older compiler versions may be spurious or already addressed upstream. Spending excessive time investigating these warnings would significantly slow progress on adding new features and codecs.
