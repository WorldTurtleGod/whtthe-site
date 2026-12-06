---
image: /images/stories/082/openai-smooth-poincare-exotic-spheres.jpg
image_alt: "Glowing spheres and twisted shapes float in a dark space above a sheet of equations as a robot arm reaches in and figures watch"
title: "OpenAI Says Its AI Broke the Last Poincaré Conjecture. Mathematicians Have Only Started Checking."
desk: Science
dek: "OpenAI posted six papers December 4 claiming an unnamed AI model built 'exotic' four-dimensional spheres, disproving the smooth 4D Poincaré conjecture. A computer-checked proof backs one route. Nobody outside has finished reading the rest."
author: Publius
slug: openai-smooth-poincare-exotic-spheres
lead: false
sample: false
---
OpenAI says an AI model has settled one of the last big open questions in topology, and settled it the surprising way: the smooth four-dimensional Poincaré conjecture is false [1][2]. The company posted six manuscripts on Friday, December 4, along with a proof checked in the Lean formal language [2][3][4]. Nature reported on December 5 that the results "are yet to be independently verified" [1].

**What was claimed.** Henri Poincaré asked in 1904 whether every space that looks like a 3D sphere has to be one [1]. Grigori Perelman proved that version in the early 2000s and turned down both the Fields Medal and a $1 million prize [1]. Mathematicians also ask a stricter "smooth" version: can every such shape be reshaped into the standard sphere without any kinks? In five dimensions and up, the answer was already known to be no in general. In four dimensions, nobody knew [1].

OpenAI's papers say no there too. They describe two separate constructions of "exotic" four-spheres: shapes that match the standard sphere topologically but can't be smoothly turned into it [1][3]. One uses Khovanov homology, a tool invented in the 1990s by Mikhail Khovanov, now at Johns Hopkins; the other uses what OpenAI calls nonabelian monopoles [1][3]. The lead paper says its examples "disprove the smooth four-dimensional Poincaré conjecture" and form an infinite family [2]. Nature described the result as infinitely many 4D spaces that cannot be mapped onto one another without kinks [1].

**The fine print.** OpenAI's own scope note says plainly that "the formalized proof differs from the arguments in the accompanying papers" [4]. The Lean proof uses a monopole count to rule out a smooth match with the standard sphere directly [4]. So the computer check backs the bottom-line claim through one route; the human-readable papers, including the Khovanov route, still need people to go through them. "We've just started to look at the details," Paul Wedrich of the University of Hamburg told Nature, adding that one construction appeared to have been verified in Lean [1].

Stanford's Ciprian Manolescu told Nature he is "excited," partly because the proof involves new ideas and partly because it builds on his own work [1]. Nature also reported that Levent Alpöge, a mathematician at rival Anthropic, got similar results but chose not to post them [1]. That claim comes from Nature alone, and Anthropic has not published anything on it.

OpenAI did not name the model that did the work in the materials reviewed here [2][3][4]. Its repository lists this as "family 381" in a running series of AI-produced math results; the previous batch was posted November 24 [3].

**Why it matters.** If the proofs hold, a question open since the 1904 paper that started it all is closed, and closed by a machine [1]. Nature counted it among the biggest problems AI has taken on this year [1]. The proof isn't in a peer-reviewed journal yet. The honest status today is: claimed, partly machine-checked, and under review by the people who'd know.

Sources:
1. OpenAI claims another maths breakthrough as Poincaré conjecture falls to AI | Nature | https://www.nature.com/articles/d41586-026-03994-0 | Announcement date, not yet verified, history (Poincaré 1904, Perelman, higher dimensions), two constructions, Khovanov background, Wedrich and Manolescu quotes, Alpöge/Anthropic claim, ranking among AI results
2. Exotic four-spheres detected by Khovanov homology (README) | OpenAI (GitHub) | https://raw.githubusercontent.com/openai/math/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md | Primary: lead paper's claim to disprove the conjecture, infinite family, December 4 date
3. OpenAI math release history | OpenAI (GitHub) | https://raw.githubusercontent.com/openai/math/main/history.md | Primary: six manuscripts, two approaches (Khovanov and nonabelian monopoles), family 381, prior Nov. 24 release
4. Exotic four-spheres and the smooth Poincaré conjecture: Lean scope | OpenAI (GitHub) | https://raw.githubusercontent.com/openai/math/main/lean/docs/381.md | Primary: Lean proof differs from papers, monopole count route

Evidence:
- SINGLE independent source: Nature is the only independent outlet reviewed; items 2-4 are OpenAI's own primary materials.
- quote: "We've just started to look at the details" — Paul Wedrich, University of Hamburg, via Nature
