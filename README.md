![Terminal animating the whoami command and its output, lowjs, followed by a SHA-256 fingerprint.](https://raw.githubusercontent.com/lowjs/lowjs/a79215b6015a525ce4c550bcd38d044675135e54/assets/whoami-terminal.svg)

I like problems with test cases and questions you can turn into experiments.

<details>
<summary><code>$ verify fingerprint</code></summary>

```sh
printf '%s' lowjs | shasum -a 256
```

```text
0c94b8dca99bc87fbf447bffd4bbc0ef126a5be44525ac56c08e44cea105de58
```

</details>
