# IN THEIR WAKE // WALK AGAIN

```text
   *      @      +      %
  \|/    \|/    \|/    \|/
  [#]    [#]    [#]    [#]
```

> A pure ASCII matrix-grid snake game treating the board like a live Vim buffer — gathering petals into growing potted flowers across shifting landscapes, aligning with the ghost `(@)` to cross over, and choosing to **Walk Again** whenever you stumble.

### Play Live: [pixels-nyc.github.io/snake](https://pixels-nyc.github.io/snake/)

- **Full Vim Buffer Navigation (High Skill Ceiling)**:
  - `h` `j` `k` `l` — directional steer (or counted jump: `5l`, `3j`, `4k`, `6h`)
  - `0` / `^` / `$` — snap head to start or end of current row
  - `gg` / `G` / `<N>G` / `<N>gg` — snap head to top, bottom, or row `N`
  - `H` / `M` / `L` — snap head to High (top), Middle, or Low (bottom)
  - `e` / `b` — word-hop to next / previous petal (or `(@)` when ready) in reading order
  - `%` — mirror across the matrix (or snap straight onto `(@)`'s row when alignment is unlocked)
  - `Esc` — clear pending count/operator; live `:motion` echo shown in the terminal bar
- **Ghost `(@)` Trajectory Alignment**: After gathering 5 petals, align with `(@)` along your trajectory to illuminate the alignment beam (`-`/`|`) and cross into the next landscape & color scheme.
- **Mobile Vertical Grid + Seamless Edge Passthrough**: Portrait `13×18` grid with swipe + ASCII D-pad and glowing paired exit/entry edge ripples.
