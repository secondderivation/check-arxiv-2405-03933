# Selected implementation excerpts

Verbatim functions from the two project implementations, provided for inspection. The complete programs and their inputs are outside this documentary edition.

## A · hcpl

Source file SHA-256 `5c972b779e29aef6b3f1bc7c27f86fc4cef4eb059925872d86ddef4be51326f1`.

```python
def hcpl(z, w0, wa, om):
    z = np.asarray(z, float)
    return np.sqrt(om * (1 + z) ** 3 + (1 - om) * (1 + z) ** (3 * (1 + w0 + wa)) * np.exp(-3 * wa * z / (1 + z)))
```

## B · cpl

Source file SHA-256 `55f36d165d00181449db2a21ca92ff2486140abe9c759c7736746e210591f65a`.

```python
def cpl(x,grid):
    w,a,o=x
    l,b,m=grid
    return np.sqrt(o*m+(1-o)*de(w,a,l,b))
```
