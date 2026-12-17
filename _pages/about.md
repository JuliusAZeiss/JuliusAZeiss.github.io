---
layout: home
title: "Julius A. Zeiss"
description: "Quantum information theory at RWTH Aachen. Algorithms with provable guarantees, entanglement, non-local games, and AI for science."
permalink: /
redirect_from:
  - /about/
  - /about.html
---

  <section class="wrap hero" aria-labelledby="name">
    <div>
      <p class="eyebrow">Quantum information theory</p>
      <h1 id="name">Julius A. Zeiss</h1>
      <p class="role">PhD researcher · RWTH Aachen University</p>
      <p class="intro">I develop classical algorithms for difficult quantum problems, study the power and limitations of quantum entanglement, and train neural networks to make provable algorithms more effective in practice.</p>
      <p class="intro-secondary">Final-year PhD student at the Institute for Quantum Information, supervised by Prof. Mario Berta.</p>
      <div class="hero-actions">
        <a class="button primary" href="#research">Explore my research <span aria-hidden="true">↓</span></a>
        <a class="button" href="mailto:julius.zeiss@icloud.com">Get in touch <span aria-hidden="true">↗</span></a>
      </div>
      <div class="profile-links" aria-label="Research profiles">
        <a href="{{ site.baseurl }}/files/CV_JAZ_revised_v6.pdf">CV (PDF) <span aria-hidden="true">↗</span></a>
        <a href="https://scholar.google.com/citations?user=H0WdhxQAAAAJ&amp;hl=en">Google Scholar <span aria-hidden="true">↗</span></a>
        <a href="{{ site.author.arxiv | escape }}">arXiv <span aria-hidden="true">↗</span></a>
        <a href="https://github.com/JuliusAZeiss">GitHub <span aria-hidden="true">↗</span></a>
      </div>
    </div>
    <figure class="hero-figure" id="hero-figure">
      <svg class="portrait-art" id="coloring-graph" viewBox="0 32 292 280" role="img" aria-labelledby="graph-title" aria-describedby="graph-description">
        <title id="graph-title">A proper coloring of the complete graph on five vertices</title>
        <desc id="graph-description">Every pair of vertices is connected by an edge. Five distinct colors (teal, blue, ochre, terracotta, and violet) cycle between the vertices to illustrate different proper graph colorings.</desc>
        <g fill="none" stroke="#8aa99a" stroke-width="1.1"><path d="M146 64 252 144 211 269 81 269 40 144Z"/><path d="m146 64 65 205L40 144h212L81 269Z"/><circle cx="146" cy="174" r="110" stroke-dasharray="3 7"/></g>
        <g stroke="#f8f7f3" stroke-width="2">
          <circle class="graph-vertex" cx="146" cy="64" r="8" fill="#235e53"/>
          <circle class="graph-vertex" cx="252" cy="144" r="8" fill="#3678a8"/>
          <circle class="graph-vertex" cx="211" cy="269" r="8" fill="#b58a2d"/>
          <circle class="graph-vertex" cx="81" cy="269" r="8" fill="#c46d50"/>
          <circle class="graph-vertex" cx="40" cy="144" r="8" fill="#8a6a9e"/>
        </g>
      </svg>
      <figcaption class="art-caption">Quantum information · RWTH Aachen</figcaption>
    </figure>
  </section>
  <section class="wrap section section-grid" id="research" aria-labelledby="research-heading">
    <div class="section-heading"><h2 id="research-heading">Research</h2><p>Mathematics and algorithms for quantum information.</p><a class="text-link" href="{{ "/research/" | relative_url }}">Research profile <span aria-hidden="true">↗</span></a></div>
    <div>
      <a class="research-row" href="{{ '/research/' | relative_url }}#algorithms" aria-labelledby="research-algorithms-title"><span class="number" aria-hidden="true">01</span><div><h3 id="research-algorithms-title">Algorithms with provable guarantees</h3><p>I combine group theory, quantum Shannon theory, and convex optimization to obtain rigorous, computable bounds, using de Finetti theorems and symmetry-reduced semidefinite programming hierarchies, and explore how machine learning can improve their performance in practice.</p></div></a>
      <a class="research-row" href="{{ '/research/' | relative_url }}#entanglement" aria-labelledby="research-entanglement-title"><span class="number" aria-hidden="true">02</span><div><h3 id="research-entanglement-title">Entanglement and non-local games</h3><p>I study how entanglement changes communication tasks and classical combinatorial constraints, with a particular interest in non-local games such as quantum graph coloring.</p></div></a>
      <p class="research-video-link"><a class="text-link" href="{{ '/research/' | relative_url }}#quantum-graph-colouring"><span aria-hidden="true">▶</span> Watch: Quantum graph colouring <span class="video-duration">· 1:13</span></a></p>
      <a class="research-row" href="{{ '/research/' | relative_url }}#verification" aria-labelledby="research-verification-title"><span class="number" aria-hidden="true">03</span><div><h3 id="research-verification-title">AI for science and formally verified mathematics</h3><p>I use AI agents to train neural networks that complement provable algorithms in practice, for example by searching for strategies in non-local games, and I formalize proofs in Lean.</p></div></a>
      <p class="research-note">My work also connects to quantum error correction and quantum causal compatibility.</p>
    </div>
  </section>
  <div class="publications">
    <section class="wrap section section-grid" id="publications" aria-labelledby="publications-heading">
      <div class="section-heading"><h2 id="publications-heading">Selected work</h2><p>A selection of preprints across my research interests.</p><a class="text-link" href="{{ site.baseurl }}/publications/">All publications <span aria-hidden="true">↗</span></a></div>
      <div>
        <article class="publication"><div class="publication-meta"><span>2026</span><span class="type">Preprint</span></div><h3><a href="{{ '/publication/ppt-quantum-de-finetti-theorems/' | relative_url }}">The Power of PPT in Quantum de Finetti Theorems</a></h3><p class="authors">Julius A. Zeiss, Mario Berta</p><div class="paper-links"><a href="https://arxiv.org/abs/2612.25029">arXiv <span aria-hidden="true">↗</span></a></div></article>
        <article class="publication"><div class="publication-meta"><span>2026</span><span class="type">Preprint</span></div><h3><a href="{{ '/publication/shannon-or-capacity-hedetniemi/' | relative_url }}">Hedetniemi's conjecture for Shannon OR-capacity: counterexamples and asymptotic separation</a></h3><p class="authors">Julius A. Zeiss</p><div class="paper-links"><a href="https://arxiv.org/abs/2610.41977">arXiv <span aria-hidden="true">↗</span></a></div></article>
        <article class="publication"><div class="publication-meta"><span>2026</span><span class="type">Preprint</span></div><h3><a href="https://arxiv.org/abs/2609.15757">Optimal entanglement-assisted source coding under a balanced-difference promise</a></h3><p class="authors">Julius A. Zeiss</p><div class="paper-links"><a href="https://arxiv.org/abs/2609.15757">arXiv <span aria-hidden="true">↗</span></a><a href="https://github.com/JuliusAZeiss/Lean-Verification-for-Optimal-entanglement-assisted-source-coding-under-a-balanced-di-erence-promise">Lean verification <span aria-hidden="true">↗</span></a></div></article>
        <article class="publication"><div class="publication-meta"><span>2026</span><span class="type">Preprint</span></div><h3><a href="https://arxiv.org/abs/2601.15184">Finite de Finetti for convex bodies and polynomial optimization</a></h3><p class="authors">Julius A. Zeiss, Gereon Koßmann, René Schwonnek, Martin Plávala</p><div class="paper-links"><a href="https://arxiv.org/abs/2601.15184">arXiv <span aria-hidden="true">↗</span></a></div></article>
        <article class="publication"><div class="publication-meta"><span>2025</span><span class="type">Preprint</span></div><h3><a href="https://arxiv.org/abs/2507.12302">Approximating fixed size quantum correlations in polynomial time</a></h3><p class="authors">Julius A. Zeiss, Gereon Koßmann, Omar Fawzi, Mario Berta</p><div class="paper-links"><a href="https://arxiv.org/abs/2507.12302">arXiv <span aria-hidden="true">↗</span></a></div></article>
      </div>
    </section>
  </div>
  <div class="updates">
    <section class="wrap section section-grid" aria-labelledby="updates-heading">
      <div class="section-heading"><h2 id="updates-heading">Recent updates</h2><p>Research, talks, and conversations.</p></div>
      <div>
        <article class="update"><time datetime="2026-12-16">16 Dec<br>2026</time><p><strong>New preprint on Hexagon.</strong> <a href="{{ '/publication/no-particle-left-behind-quantum-de-finetti/' | relative_url }}">No Particle Left Behind - A Quantum de Finetti Theorem Without a Partial Trace.</a> If a Bose-symmetric state of n particles stays positive under partial transpose across a balanced cut, the full state is close to a mixture of pure tensor powers, so no particles need to be discarded. <a href="https://hexagonmath.org/2612.03079v1">Hexagon:2612.03079v1 <span aria-hidden="true">↗</span></a></p></article>
        <article class="update"><time datetime="2026-12-15">15 Dec<br>2026</time><p><strong>New preprint on arXiv.</strong> <a href="{{ '/publication/ppt-quantum-de-finetti-theorems/' | relative_url }}">The Power of PPT in Quantum de Finetti Theorems.</a> Joint work with Mario Berta. We determine the optimal convergence rates of symmetric extension tests for quantum separability, with and without positive partial transpose (PPT) constraints. The paper extends my Hexagon preprint <a href="{{ '/publication/ppt-bose-symmetric-extensions/' | relative_url }}">The power of PPT in Bose-symmetric extensions</a>. <a href="https://arxiv.org/abs/2612.25029">arXiv:2612.25029 <span aria-hidden="true">↗</span></a></p></article>
        <article class="update"><time datetime="2026-12-04">4 Dec<br>2026</time><p><strong>Two new preprints on Hexagon.</strong> <a href="{{ '/publication/ppt-bose-symmetric-extensions/' | relative_url }}">The power of PPT in Bose-symmetric extensions</a> determines the worst-case rate at which PPT Bose-symmetric extensions approximate the separable states. <a href="{{ '/publication/explicit-graphs-quantum-chromatic-number-three/' | relative_url }}">Explicit graphs with quantum chromatic number three and large chromatic number</a> builds such graphs explicitly from the Mermin–Peres square. Read both on Hexagon: <a href="https://hexagonmath.org/2612.00375v1">Hexagon:2612.00375v1 <span aria-hidden="true">↗</span></a> · <a href="https://hexagonmath.org/2612.00421v1">Hexagon:2612.00421v1 <span aria-hidden="true">↗</span></a></p></article>
        <article class="update"><time datetime="2026-11-20">20 Nov<br>2026</time><p><strong>AI Workshop.</strong> Creating your personal knowledge base: collecting papers, notes, derivations, and code in one searchable place and connecting it to a language model. Friday, 15:00–16:00. <a href="{{ site.baseurl }}/workshop/#session-2026-11-20">Session details <span aria-hidden="true">↗</span></a></p></article>
        <article class="update"><time datetime="2026-10-30">30 Oct<br>2026</time><p><strong>New preprint.</strong> <a href="{{ '/publication/shannon-or-capacity-hedetniemi/' | relative_url }}">Hedetniemi's conjecture for Shannon OR-capacity: counterexamples and asymptotic separation.</a> Counterexamples connect graph products to limits on zero-error communication under random switching.</p></article>
      </div>
    </section>
  </div>
  <section class="wrap section community" aria-label="Teaching and scientific exchange">
    <div id="teaching"><p class="eyebrow">Teaching &amp; supervision</p><h2>Learning quantum information</h2><p>I enjoy teaching and supervising students, from foundational courses in physics to advanced topics in quantum information theory.</p><a class="text-link" href="{{ site.baseurl }}/teaching/">Courses &amp; supervised theses <span aria-hidden="true">↗</span></a></div>
    <div id="workshop"><p class="eyebrow">AI Workshop at RWTH</p><h2>A space to exchange ideas</h2><p>Hands-on sessions and open discussions on AI tools for research, teaching, and formally verified mathematics. Everyone interested is welcome.</p><a class="text-link" href="{{ site.baseurl }}/workshop/">Explore the workshop <span aria-hidden="true">↗</span></a></div>
  </section>
  <section class="wrap contact" aria-labelledby="contact-heading"><div><h2 id="contact-heading">Get in touch</h2><p>Research, teaching, or a conversation about quantum information.</p></div><a class="button primary" href="mailto:{{ site.author.email }}">Email me <span aria-hidden="true">↗</span></a></section>
