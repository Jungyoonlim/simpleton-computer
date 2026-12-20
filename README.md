# Simpleton Computer 

A prototype of type-directed computing 

## Blog series

The ideas behind this repo, in order:

1. [Simple Computer](https://www.limjungyoon.com/blog/simple-computer)
2. [Type Substrate](https://www.limjungyoon.com/blog/type-substrate)
3. [Unification and Planning as Type Search](https://www.limjungyoon.com/blog/type-system)

## Oct 18 — the world engine

A world of typed things that you and an agent share. Tools gather around each
thing by its kind; changing arrows make new versions, making arrows make new
things that remember where they came from; every change is in an append-only
log; the agent works freely when it only adds and asks when it would touch your
things or reach outside. No model anywhere yet. See [docs/WORLD.md](docs/WORLD.md).

```bash
uv run python -m examples.world_demo
```

## Aug 17 
Takes a piece of data, checks its type, shows only the actions that make sense for that type. 

### Steps
1. Load a file 
2. Suggest actions
- Because the handle is a Doc, the system looks up the registry and lists only the actions that unify w/ Doc. 
3. Run the action 
4. Output is typed 
- The system can now decide what to do next based on the type 

### Type-theoretic machine in embryo
- Objects = types (Doc, List[Doc], Event)
- Morphisms = actions (Summarize, Extract_titles, Schedule)
- Composition = pipelines
- Pullbacks = reindexing context 
- Σ = exposing all contextualized variants (browse the whole menu of (context, action))
- Π = design guarantees (system ensures universal consistency: every type has at least one valid action, every doc can be summarized, etc.)

So Σ view: explore all possible actions or data-context pairs at once. 
Π-panel: see which global constraints are being enforced.
A pullback lens: shift perspective. Reindex the same data by a different context. 

## Why Type Theory?
- Can enforce a type discipline on every action, every resource, and every effect.
- Lets you: 
    - Filter out nonsense plans before they even run.
    - Offer provable guarantees 
    - Interop multiple LLMs 
- Adaptive UI as a first-class effect
    - Instead of AI bolted on top of an OS, the system is the compositor 

- Resource + Capability security model 
    - Most AI agents are unsafe. 
    - Baking in a linear/affine resource discipline and explicit permit tokens. 
- Planner + Heuristics tuned for human-scaled OS
    - Move towards A with type distance heuristics + caching + learned preferences (from brute force BFS or ReAct)
    - Cheap enough to run on device

## Known limitations

- **Rows are compared in field order.** `{x: Int, y: String}` and `{y: String, x: Int}` are not equal and do not unify.
- **The `Top` rule in `unify` is symmetric.** `Top` unifies with any type on either side, so it acts as a wildcard, not as the top of a subtype order.
- **`core/typesys/subtype.py` is a stub.** There is no working subtype check yet.
