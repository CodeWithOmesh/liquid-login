# Liquid Login ↔ Sign Up

A login card that **melts** into a sign-up form 🌊. The amber panel is **one SVG path**: one edge sweeps out across the card while the other pours back in, with a little liquid wobble and a lighter trail behind it.

**Live demo:** https://codewithomesh.github.io/liquid-login/

- Plain HTML, CSS and JavaScript, no libraries, one file
- Type your name in *Full name* and the panel says hello to you
- SHOW / HIDE password, working inputs, keyboard friendly
- Respects *reduced motion* settings

## How it works
- `RA(u)` gives the curved edge of the panel (u = 0 at the top, 1 at the bottom).
- `wave(t, dir)` builds the panel's path at time `t` (0 → 1): the edges are sampled at 10 points and joined with smooth Catmull-Rom curves.
- Each frame of the switch (1.4 s, `DUR`) redraws the path with `requestAnimationFrame`.

## Customise
- Colours: the variables at the top of the `<style>` (`--g1`, `--g2`, `--g3`, …), plus the SVG gradient and sphere colours.
- Speed: `DUR` in the script.

---
Made by **Code with Omesh** · [codewithomesh.com](https://codewithomesh.com) · [YouTube @CodeWithOmesh](https://www.youtube.com/@CodeWithOmesh)
