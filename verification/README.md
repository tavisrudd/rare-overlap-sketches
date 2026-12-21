# Proof dependencies

The proofs use probability estimates derived in the paper. The five
sources in imported-sources.json give comparisons with earlier models
and methods. Each entry identifies a passage and the convention needed
to compare it with the argument here. No numerical computation or formal
proof is an input to the bounds. The empty evidence registry and absent
Lean coverage in claims.json record that scope.

In dependency-graph.dot an arrow points from a statement to a result
that uses it. Solid arrows record direct proof dependencies and dashed
arrows record dependencies in statements. Dotted arrows link sources
to the passages that discuss them. The graph follows the manuscript
annotations. It omits incidental references in the surrounding prose.

Run `python3 verification/check_annotations.py` from the paper directory
to check the statements against their recorded digests, proof assignments,
source conventions and dependency graph. Run `make check` to check the PDF
as well.
