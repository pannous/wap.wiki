A function type can say more than what its functions take and give: it can name a kind of function. Each kind is a
type with a name and a glyph; the name is the canonical word.

| written | named | its functions |
|---|---|---|
| `A ↣ B` | `injection(A, B)` | give different results for different arguments |
| `A ↠ B` | `surjection(A, B)` | reach every value of B |
| `A ⤖ B`, also `A ≃ B` | `bijection(A, B)` | both: each value of B comes from exactly one argument |
| `A ↪ B` | `embedding(A, B)` | an injection that keeps the structure of A |
| `A ⟶ B` | `morphism(A, B)` | keep the structure of A |
| `A ≅ B`, also `A ⥲ B` | `isomorphism(A, B)` | a morphism with an inverse morphism |

# Injections, surjections, bijections

These three are [[subtype]]s of the function type, each with its condition:

```wap
injection(A, B) := (A -> B) where injective(it)
surjection(A, B) := (A -> B) where surjective(it)
bijection(A, B) := (A -> B) where bijective(it)
```

`injective(f)` is the [[proposition]] that `f(x) == f(y)` implies `x == y`, `surjective(f)` that every `y: B` is some
`f(x)`, and `bijective(f)` that both hold. A function fills the type as any value fills a subtype: the compiler must
see the condition hold ([[proof]]).

```wap
next: nat ↣ nat := x -> x + 1      // fine: x + 1 == y + 1 implies x == y
zero: nat ↣ nat := x -> 0          // refused: x -> 0 is not injective
flip: bool ≃ bool := b -> not b    // fine: flip is a bijection
type of flip                       // bijection(bool, bool)
```

# Embeddings, morphisms, isomorphisms

These three carry more than a function: the structure they keep, and the proofs that they keep it. A morphism of
groups maps products to products; an isomorphism is a morphism, its inverse, and the two laws that they undo each
other. Each is a class holding the function and its proofs, and it is called like the function it holds.
