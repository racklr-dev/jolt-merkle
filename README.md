# jolt-merkle

RFC9162 Merkle trees and RFC 4 subtree algorithms for [Jolt](https://github.com/jolt-lang/jolt): bit/uint64 primitives, a pure-Clojure SHA-256, the Merkle tree node table + inclusion paths, subtree validity/inclusion/consistency proofs, and the two-subtree covering algorithm. Pure Clojure — no JVM, no native libraries.

## Use

```clojure
;; deps.edn
{:deps {racklr-dev/jolt-merkle
        {:git/url "https://github.com/racklr-dev/jolt-merkle"
         :git/sha "6f40fef761388f059cb75b3826b16481dbe8aaa5"}}}
```

```clojure
(require '[jolt.sha256 :as sha]
         '[jolt.merkle :as m])

(def leaf (m/leaf-hash (.getBytes "hello" "UTF-8")))
(def root (m/merkle-tree-hash [(.getBytes "a") (.getBytes "b")]))
```

## What's here

- `jolt.bit` — bit/uint64 primitives (Long-only, unchecked arithmetic)
- `jolt.sha256` — FIPS 180-4 SHA-256
- `jolt.merkle` — RFC9162 MTH, node table, inclusion paths
- `jolt.subtree` — RFC 4 validity, inclusion/consistency proofs (generate + verify)
- `jolt.covering` — RFC 4.5 two-subtree covering

## Test

```bash
for t in test/jolt/*_test.clj; do jolt run "$t"; done
```

Includes the RFC9162 accumulated vectors and the Merkle Tree Certificates draft's Appendix C large-tree vectors.
