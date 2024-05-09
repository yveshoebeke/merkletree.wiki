### Test and Benchmark

Standard evocation:

A custom flag is provided to see a more detailed test result:

```shell
go test -detail
```

The benchmark will give you the processing times, running through a 10,000 element input slice for all 3 process types, using sha256.Sum256 encoding.

```shell
go test -bench=.
```

---

