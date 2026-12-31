![ShardFS · Distributed storage](cover.png)

ShardFS lets people keep downloading files while the system recovers from a storage node failure.

- Readers get a complete file version even when two uploads compete to replace it.
- If a download fails, the previous local file stays intact.

> In a single-reader test on one laptop, **all 20 downloads** made during repair matched the original files.

---

[GitHub profile](https://github.com/eatncodee) · Source code is private.
