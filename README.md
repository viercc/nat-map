# nat-map: Map-like data structure for partial natural transformations

Higher-order `Map`: `NatMap` and `PreNatMap`.

| | `Map k v` | `NatMap f g` | `PreNatMap f g` |
|-|-----------|----------|-------------|
| Key | `k :: *`  | `f :: * -> *` | `f :: * -> *` |
| Value | `v :: *`  | `g :: * -> *` | `g :: * -> *` |
| Represents | `k -> Maybe v` | `∀x. f x -> Maybe (g x)` | Partial specifications of `f ~> g` |