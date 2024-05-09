### Signature

```go
type Merkletree func(string, [][]byte, int, ...bool) ([]byte, error)
```

---

### Implementation

```go
import github.com/yveshoebeke/Merkletree
```

```go
root, err := merkletree.DeriveRoot(algorithm, data, processType, initialEncoding)
```

---

