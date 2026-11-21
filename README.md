# jolt-merkle

RFC9162 Merkle trees and RFC 4 subtree algorithms for jolt: bit/uint64
primitives, a pure-Clojure SHA-256, the Merkle tree node table + inclusion
paths, subtree validity/inclusion/consistency proofs, and the two-subtree
covering algorithm.

Part of the Merkle Tree Certificates work, split out for reuse by any
append-only transparency log.

Run tests:

    for t in test/jolt/*_test.clj; do jolt run "$t"; done
