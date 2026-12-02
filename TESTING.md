# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build and all 225 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| test | PASS | 4s | `TZ=America/Los_Angeles npm test 2>&1 \| tail -8` |
| build | PASS | 32s | `npm run build:chrome 2>&1 \| tail -5` |

## What this means

`npm ci`, `npm test` and the Chrome build pass: 225 tests in 18 files. One template test assumes the US Pacific time zone; on a machine in another zone it fails on the timestamp's offset only (same moment), so the suite was run with `TZ=America/Los_Angeles`.

## Output

<details><summary>test — PASS</summary>

```text
RUN  v4.1.12 .
 Test Files  18 passed (18)
      Tests  225 passed (225)
   Start at  04:20:42
   Duration  3.34s (transform 2.56s, setup 0ms, import 4.95s, tests 2.84s, environment 14.17s)
```

</details>

<details><summary>build — PASS</summary>

```text
WARNING in webpack performance recommendations: 
You can limit the size of your bundles by using import() or require.ensure to lazy load some parts of your application.
For more info visit https://webpack.js.org/guides/code-splitting/
webpack 5.105.4 compiled with 3 warnings in 31004 ms
```

</details>


## Agent Stack guide check

Browser store links and the default-folder setup match the README.
