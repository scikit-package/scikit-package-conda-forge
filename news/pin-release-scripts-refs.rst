**Added:**

* <news item>

**Changed:**

* <news item>

**Deprecated:**

* <news item>

**Removed:**

* <news item>

**Fixed:**

* <news item>

**Security:**

* Pin the release-scripts reusable workflow calls to the commit SHA the
  \`v0\` branch points at, so pushes to that branch no longer change the CI
  code that \`PAT_TOKEN\` and \`CODECOV_TOKEN\` flow into.
* Declare the \`permissions\` each caller workflow needs
  (\`contents: write\` for the release upload, \`contents: read\` for the
  test and matrix jobs) instead of inheriting the repo/org default.
