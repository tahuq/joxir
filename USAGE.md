# Using joxir

This usage guide shows how to run joxir on archives, from a one-off store summary check to a step in a CI job.

```sh
python -m joxir sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
