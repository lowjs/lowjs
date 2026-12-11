![Terminal typing whoami and displaying lowjs with a blinking cursor, beside a hexadecimal SHA-256 fingerprint.](./assets/whoami-terminal.svg)

I like problems with test cases and questions you can turn into experiments.

<details>
<summary><code>$ verify fingerprint</code></summary>

On macOS:

```sh
printf '%s' lowjs | shasum -a 256
```

On Linux:

```sh
printf '%s' lowjs | sha256sum
```

Both commands should return this SHA-256 fingerprint:

```text
0c94b8dca99bc87fbf447bffd4bbc0ef126a5be44525ac56c08e44cea105de58
```

</details>
