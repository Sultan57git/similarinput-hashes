# SimilarInput hashes

This repository is the public record for [SimilarInput](https://similarinput.xyz), which runs the same task on several AI models and shows the answers side by side.

Before a test set runs, the site commits a SHA-256 hash of the frozen set (tasks, models and settings) here. When the set is published, it commits a hash of every answer. Because each commit is time-stamped by GitHub, anyone can check that a set was frozen before its models ran and that published answers were not changed later.

- `sets/<slug>/v<version>/freeze.json` is written when the set is frozen.
- `sets/<slug>/v<version>/answers.json` is written when the set is published.

Files are only ever added. A file is never edited or deleted; a changed set gets a new version.

The site writes these files automatically. Please do not open pull requests.
