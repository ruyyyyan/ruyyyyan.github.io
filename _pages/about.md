---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<!-- Campus Banner -->
<div class="ac-banner">
  <img src="{{ '/images/suda-campus.jpg' | relative_url }}" alt="Soochow University Tiancizhuang Campus - School of Physical Science and Technology">
  <div class="ac-banner__scrim"></div>
  <div class="ac-banner__caption">
    School of Physical Science and Technology &bull; Soochow University (Tiancizhuang Campus)
  </div>
</div>

<!-- Hero Introduction -->
<div class="ac-hero">
  <p class="ac-hero__lead">
    I am a Ph.D. student in <b>Theoretical Physics</b> advised by <a href="https://web.suda.edu.cn/binxu19/index.html" target="_blank"><b>Prof. Bin XU</b></a> in the <a href="https://physics.suda.edu.cn/" target="_blank"><b>School of Physical Science and Technology</b></a> at <a href="https://eng.suda.edu.cn/" target="_blank"><b>Soochow University</b></a>.
  </p>
  <p>
    My research lies in computational condensed matter and theoretical physics. For my doctoral work under <a href="https://web.suda.edu.cn/binxu19/index.html" target="_blank"><b>Prof. Bin XU</b></a>, I study <b>ferroelectric physics</b> via <b>first-principles (<i>ab initio</i>) calculations</b> and <b>effective Hamiltonian methods</b>, focusing on <b>chaotic and nonlinear dynamics in two-dimensional (2D) sliding ferroelectrics</b> and emergent <b>topological chaos in PbTiO<sub>3</sub>/SrTiO<sub>3</sub> (PTO/STO) superlattices</b>. Previously, during my master's studies with <a href="https://physics.suda.edu.cn/a8/a7/c32869a567463/page.htm" target="_blank"><b>Prof. Mi JIANG</b></a>, I investigated <b>strongly correlated electron systems</b> and <b>high-<i>T</i><sub>c</sub> superconductivity</b>.
  </p>
  <div class="ac-hero__links">
    <a href="{{ '/publications/' | relative_url }}">Publications &rarr;</a>
    <a href="{{ '/cv/' | relative_url }}">Curriculum Vitae &rarr;</a>
    <a href="https://academictree.org/physics/tree.php?pid=980247&fontsize=1&pnodecount=4&cnodecount=2" target="_blank">Academic Genealogy &rarr;</a>
  </div>
</div>

<!-- Section: Recent News -->
<div class="ac-section-head">
  <h2>Recent News</h2>
</div>

<ul class="ac-news">
  <li class="ac-news__item">
    <span class="ac-news__date">Nov 2026</span>
    <span class="ac-news__text">
      Attended <b>The 2nd Workshop on Materials Simulation Software and Applications (MSSA 2026)</b> hosted by Fudan University in Shanghai, China (Nov 22–24, 2026).
    </span>
  </li>
  <li class="ac-news__item">
    <span class="ac-news__date">Sep 2026</span>
    <span class="ac-news__text">
      Our paper <i>"Checkerboard-type Zhang-Rice states in overdoped cuprate superconductors"</i> was published in <b><i>Nature Communications</i></b>. <a href="https://doi.org/10.1038/s41467-026-77985-0" target="_blank">[DOI]</a>
    </span>
  </li>
  <li class="ac-news__item">
    <span class="ac-news__date">2026</span>
    <span class="ac-news__text">
      Exploring <b>chaotic and nonlinear dynamical behaviors</b> in 2D sliding ferroelectrics and emergent <b>topological chaos</b> in PbTiO<sub>3</sub>/SrTiO<sub>3</sub> (PTO/STO) superlattices.
    </span>
  </li>
  <li class="ac-news__item">
    <span class="ac-news__date">2025</span>
    <span class="ac-news__text">
      Awarded the <b>National Scholarship for Graduate Students</b> by the Ministry of Education of China.
    </span>
  </li>
</ul>

<!-- Section: Featured Research -->
<div class="ac-section-head">
  <h2>Featured Research</h2>
  <a class="ac-section-head__link" href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
</div>

<div id="featured-research-card" class="ac-featured" tabindex="0">
  <div class="ac-featured__grid">

    <!-- Left: 4-Image Interactive Carousel -->
    <div id="feat-carousel-box" class="ac-featured__media">
      <div class="ac-featured__viewport">
        <div id="feat-track" class="ac-featured__track">
          <div class="ac-featured__slide">
            <img src="{{ '/images/featured-fig1a-checkerboard.png' | relative_url }}" alt="Fig. 1a: Checkerboard ZRS Configuration">
          </div>
          <div class="ac-featured__slide">
            <img src="{{ '/images/featured-fig3ef-zrs-splitting.png' | relative_url }}" alt="Fig. 3e,f: Observed ZRS Splitting">
          </div>
          <div class="ac-featured__slide">
            <img src="{{ '/images/featured-fig2e-xas-peak-a.png' | relative_url }}" alt="Fig. 2e: Emergence of Peak A* in XAS">
          </div>
          <div class="ac-featured__slide">
            <img src="{{ '/images/featured-fig4b-dqmc-dos.png' | relative_url }}" alt="Fig. 4b: DQMC Simulated Density of States">
          </div>
          <!-- Seamless Loop Clone of Slide 0 -->
          <div class="ac-featured__slide">
            <img src="{{ '/images/featured-fig1a-checkerboard.png' | relative_url }}" alt="Fig. 1a: Checkerboard ZRS Configuration">
          </div>
        </div>

        <button type="button" class="ac-featured__nav ac-featured__nav--prev" onclick="changeFeaturedSlide(-1)" aria-label="Previous slide">&#10094;</button>
        <button type="button" class="ac-featured__nav ac-featured__nav--next" onclick="changeFeaturedSlide(1)" aria-label="Next slide">&#10095;</button>
        <span id="feat-counter" class="ac-featured__counter">1 / 4</span>
      </div>

      <div class="ac-featured__dots">
        <button type="button" class="feat-dot is-active" onclick="setFeaturedSlide(0)" title="Fig. 1a: Checkerboard Order"></button>
        <button type="button" class="feat-dot" onclick="setFeaturedSlide(1)" title="Fig. 3e,f: ZRS Splitting"></button>
        <button type="button" class="feat-dot" onclick="setFeaturedSlide(2)" title="Fig. 2e: Shoulder A* in XAS"></button>
        <button type="button" class="feat-dot" onclick="setFeaturedSlide(3)" title="Fig. 4b: DQMC Spectral Function"></button>
      </div>

      <div id="feat-caption-box" class="ac-featured__caption">
        <div id="feat-caption-tag" class="ac-featured__caption-tag">Proposed Picture</div>
        <div id="feat-caption-title" class="ac-featured__caption-title">Fig. 1a: Checkerboard Zhang-Rice Order</div>
        <div id="feat-caption-desc" class="ac-featured__caption-desc">
          A spontaneous checkerboard-type Zhang-Rice order (alternating ZRS and Cu<sup>2+</sup>-like sites) proposed to govern the heavily overdoped regime.
        </div>
      </div>
    </div>

    <!-- Right: Paper Information -->
    <div class="ac-featured__body">
      <div class="ac-featured__badges">
        <span class="ac-badge ac-badge--nc">Nature Communications</span>
        <span class="ac-badge ac-badge--neutral">2026</span>
        <span class="ac-badge ac-badge--neutral">Open Access</span>
      </div>

      <h3 class="ac-featured__title">
        <a href="https://doi.org/10.1038/s41467-026-77985-0" target="_blank">Checkerboard-type Zhang-Rice states in overdoped cuprate superconductors</a>
      </h3>

      <p class="ac-featured__citation">
        X. Liu, K. Han, <b>Y. Peng</b>, Y. Ning, J. Wu, Z. Luo, D. Zhou, Z. Zeng, Q. He, C. Cai, M. B. H. Breese, A. Ariando, C. S. Tang, G. A. Sawatzky, M. Jiang, and X. Yin.<br>
        <i>Nature Communications</i>, 2026. DOI: <a href="https://doi.org/10.1038/s41467-026-77985-0" target="_blank">10.1038/s41467-026-77985-0</a>
      </p>

      <div class="ac-featured__footer">
        <span class="ac-featured__keywords">Cuprates &middot; Superconductivity &middot; Zhang–Rice Singlet &middot; DQMC</span>
        <a href="https://doi.org/10.1038/s41467-026-77985-0" target="_blank" class="ac-featured__cta">
          <span>Read Paper (DOI)</span>
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path><polyline points="15 3 21 3 21 9"></polyline><line x1="10" y1="14" x2="21" y2="3"></line></svg>
        </a>
      </div>
    </div>

  </div>
</div>

<script>
(function() {
  var slides = [
    {
      tag: 'Proposed Picture',
      title: 'Fig. 1a: Checkerboard Zhang-Rice Order',
      desc: 'A spontaneous checkerboard-type Zhang-Rice order (alternating ZRS and Cu<sup>2+</sup>-like sites) proposed to govern the heavily overdoped regime.'
    },
    {
      tag: 'Spectroscopic Evidence',
      title: 'Fig. 3e,f: Observed ZRS Splitting',
      desc: 'Spectroscopy reveals ZRS breakdown for <i>x</i> &gt; 0.2, evidenced by ZRS splitting into ZR1 and ZR2 subbands in the heavily overdoped regime (0.2 &lt; <i>x</i> &le; 0.6).'
    },
    {
      tag: 'X-ray Absorption Spectroscopy',
      title: 'Fig. 2e: Emergence of Low-Energy Shoulder A*',
      desc: 'O <i>K</i>-edge XAS and spectral fitting reveal a new low-energy shoulder A* for <i>x</i> &gt; 0.2, indicating a modification of the ZRS-related unoccupied states.'
    },
    {
      tag: 'DQMC Simulation',
      title: 'Fig. 4b: Orbital-Resolved Spectral Function',
      desc: 'At a doped-hole concentration of <i>p</i><sub>h</sub> &approx; 0.5 relative to half-filling, calculated spectra exhibit split features and weakened Cu-O coupling, qualitatively supporting ZRS breakdown.'
    }
  ];

  var currentIndex = 0;
  var trackPos = 0;
  var autoPlayTimer = null;
  var autoPlayDelay = 4000;

  var track = document.getElementById('feat-track');
  var counterEl = document.getElementById('feat-counter');
  var captionBox = document.getElementById('feat-caption-box');
  var tagEl = document.getElementById('feat-caption-tag');
  var titleEl = document.getElementById('feat-caption-title');
  var descEl = document.getElementById('feat-caption-desc');
  var dots = document.querySelectorAll('.feat-dot');

  function updateMeta(index) {
    if (counterEl) counterEl.textContent = (index + 1) + ' / ' + slides.length;
    if (captionBox) {
      captionBox.style.opacity = '0';
      setTimeout(function() {
        if (tagEl) tagEl.textContent = slides[index].tag;
        if (titleEl) titleEl.innerHTML = slides[index].title;
        if (descEl) descEl.innerHTML = slides[index].desc;
        captionBox.style.opacity = '1';
      }, 190);
    } else {
      if (tagEl) tagEl.textContent = slides[index].tag;
      if (titleEl) titleEl.innerHTML = slides[index].title;
      if (descEl) descEl.innerHTML = slides[index].desc;
    }
    for (var d = 0; d < dots.length; d++) {
      if (d === index) dots[d].classList.add('is-active');
      else dots[d].classList.remove('is-active');
    }
  }

  function nextSlide() {
    if (!track) return;
    if (trackPos >= 4) {
      track.style.transition = 'none';
      track.style.transform = 'translateX(0%)';
      trackPos = 0;
      void track.offsetHeight;
    }
    trackPos++;
    currentIndex = (trackPos === 4) ? 0 : trackPos;
    track.style.transition = 'transform 0.6s cubic-bezier(0.25, 1, 0.5, 1)';
    track.style.transform = 'translateX(-' + (trackPos * 20) + '%)';
    updateMeta(currentIndex);

    if (trackPos === 4) {
      setTimeout(function() {
        if (track && trackPos === 4) {
          track.style.transition = 'none';
          track.style.transform = 'translateX(0%)';
          trackPos = 0;
          void track.offsetHeight;
        }
      }, 600);
    }
  }

  function prevSlide() {
    if (!track) return;
    if (trackPos === 0) {
      track.style.transition = 'none';
      track.style.transform = 'translateX(-80%)';
      trackPos = 4;
      void track.offsetHeight;
      setTimeout(function() {
        trackPos = 3;
        currentIndex = 3;
        track.style.transition = 'transform 0.6s cubic-bezier(0.25, 1, 0.5, 1)';
        track.style.transform = 'translateX(-60%)';
        updateMeta(currentIndex);
      }, 20);
    } else {
      trackPos--;
      currentIndex = trackPos;
      track.style.transition = 'transform 0.6s cubic-bezier(0.25, 1, 0.5, 1)';
      track.style.transform = 'translateX(-' + (trackPos * 20) + '%)';
      updateMeta(currentIndex);
    }
  }

  function goToSlide(index) {
    if (!track || index < 0 || index >= 4) return;
    trackPos = index;
    currentIndex = index;
    track.style.transition = 'transform 0.6s cubic-bezier(0.25, 1, 0.5, 1)';
    track.style.transform = 'translateX(-' + (trackPos * 20) + '%)';
    updateMeta(currentIndex);
  }

  function startAutoPlay() {
    stopAutoPlay();
    autoPlayTimer = setInterval(function() {
      nextSlide();
    }, autoPlayDelay);
  }

  function stopAutoPlay() {
    if (autoPlayTimer) {
      clearInterval(autoPlayTimer);
      autoPlayTimer = null;
    }
  }

  window.setFeaturedSlide = function(index) {
    goToSlide(index);
    startAutoPlay();
  };

  window.changeFeaturedSlide = function(step) {
    if (step > 0) nextSlide();
    else prevSlide();
    startAutoPlay();
  };

  var carouselBox = document.getElementById('feat-carousel-box');
  if (carouselBox) {
    carouselBox.addEventListener('mouseenter', stopAutoPlay);
    carouselBox.addEventListener('mouseleave', startAutoPlay);
  }

  var card = document.getElementById('featured-research-card');
  if (card) {
    card.addEventListener('keydown', function(e) {
      if (e.key === 'ArrowLeft') {
        prevSlide();
        startAutoPlay();
      } else if (e.key === 'ArrowRight') {
        nextSlide();
        startAutoPlay();
      }
    });
  }

  startAutoPlay();
})();
</script>

<!-- Section: Research Interests -->
<div class="ac-section-head">
  <h2>Research Interests</h2>
</div>

<div class="ac-interests">
  <div class="ac-interests__card">
    <div>
      <h3>Ferroelectric Physics &amp; Superlattices</h3>
      <p>Sliding ferroelectricity, PbTiO<sub>3</sub>/SrTiO<sub>3</sub> (PTO/STO) superlattices, polarization switching, and topological polar textures (vortices, skyrmions, domain walls).</p>
    </div>
    <div class="ac-interests__meta">Sliding Ferroelectrics &middot; PTO/STO &middot; Polar Topologies</div>
  </div>

  <div class="ac-interests__card">
    <div>
      <h3>Nonlinear Dynamics &amp; Topological Chaos</h3>
      <p>Topological chaos, nonlinear bifurcations, and dynamical response of polar configurations in 2D sliding ferroelectrics and PTO/STO superlattice heterostructures.</p>
    </div>
    <div class="ac-interests__meta">Topological Chaos &middot; Nonlinear Dynamics &middot; Superlattices</div>
  </div>

  <div class="ac-interests__card">
    <div>
      <h3>First-Principles &amp; Effective Models</h3>
      <p>Density functional theory (DFT) electronic structure calculations, effective Hamiltonian construction, and multiscale atomistic simulations.</p>
    </div>
    <div class="ac-interests__meta">DFT &middot; Effective Hamiltonian &middot; VASP</div>
  </div>

  <div class="ac-interests__card">
    <div>
      <h3>Correlated Electrons &amp; Superconductivity</h3>
      <p>Many-body physics, electronic correlations, Zhang–Rice singlet states, and mechanisms of unconventional high-temperature superconductivity.</p>
    </div>
    <div class="ac-interests__meta">Cuprates &middot; DQMC &middot; High-<i>T</i><sub>c</sub></div>
  </div>
</div>

<!-- Section: Previous Research (Prior to Ph.D.) -->
<div class="ac-section-head">
  <h2>Previous Research</h2>
  <span class="ac-section-head__meta">M.S. &amp; earlier</span>
</div>

<div class="ac-prev-research">
  <p>
    Before turning to ferroelectrics, I studied strongly correlated electron systems and the low-energy electronic structure of cuprates and infinite-layer nickelates. Using multiorbital impurity calculations and determinant quantum Monte Carlo (DQMC), this work examined how orbital hybridization, Coulomb interactions, charge-transfer energy, and doping shape the Zhang&ndash;Rice singlet picture and the competing magnetic correlations.
  </p>
  <p>
    Key findings include the sensitivity of Zhang&ndash;Rice singlets to anisotropic <i>d</i>&ndash;<i>p</i> hybridization, numerical support for local hole clustering around a 4&times;4 CuO<sub>2</sub> supercell, pseudogap weakening at large charge-transfer energy, and spectral signatures of a possible Zhang&ndash;Rice singlet breakdown in the heavily overdoped regime. A collaborative study on overdoped LSCO further motivated a proposed checkerboard-type Zhang&ndash;Rice configuration for the coexistence of itinerant and localized carriers.
  </p>
  <div class="ac-prev-research__footer">
    <span class="ac-prev-research__topics">Emery Model &middot; DQMC &middot; Cuprates &middot; Nickelates</span>
    <a class="ac-prev-research__link" href="{{ '/publications/' | relative_url }}">Full list of five publications &rarr;</a>
  </div>
</div>

<!-- Section: Education & Research Background -->
<div class="ac-section-head">
  <h2>Education</h2>
  <a class="ac-section-head__link" href="{{ '/cv/' | relative_url }}">Full CV &rarr;</a>
</div>

<div class="ac-timeline">
  <div class="ac-timeline__item">
    <span class="ac-timeline__dot"></span>
    <div class="ac-timeline__top">
      <h3>Ph.D. in Theoretical Physics</h3>
      <span class="ac-timeline__period">2026 – Present</span>
    </div>
    <div class="ac-timeline__sub">
      Soochow University &bull; Advisor: <a href="https://web.suda.edu.cn/binxu19/index.html" target="_blank">Prof. Bin XU</a>
    </div>
    <p class="ac-timeline__note">
      Ferroelectric physics, first-principles calculations, effective Hamiltonian methods, nonlinear / chaotic dynamics in 2D sliding ferroelectrics, and topological chaos in PTO/STO superlattices.
    </p>
  </div>

  <div class="ac-timeline__item">
    <span class="ac-timeline__dot"></span>
    <div class="ac-timeline__top">
      <h3>M.S. in Theoretical Physics</h3>
      <span class="ac-timeline__period">2024 – 2026</span>
    </div>
    <div class="ac-timeline__sub">
      Soochow University &bull; Advisor: <a href="https://physics.suda.edu.cn/a8/a7/c32869a567463/page.htm" target="_blank">Prof. Mi JIANG</a>
    </div>
    <p class="ac-timeline__note">
      Strongly correlated electron systems, high-<i>T</i><sub>c</sub> superconductivity, and three-orbital Emery model DQMC simulations.
    </p>
  </div>

  <div class="ac-timeline__item">
    <span class="ac-timeline__dot ac-timeline__dot--muted"></span>
    <div class="ac-timeline__top">
      <h3>B.S. in Physics</h3>
      <span class="ac-timeline__period">2020 – 2024</span>
    </div>
    <div class="ac-timeline__sub">Soochow University</div>
  </div>
</div>

<!-- Section: Honors, Teaching & Memberships (Balanced 2-Column Layout) -->
<div class="ac-section-head">
  <h2>Honors, Teaching &amp; Memberships</h2>
</div>

<div class="ac-two-col">
  <!-- Left Column: Honors & Awards -->
  <div class="ac-card">
    <h3 class="ac-card__title">Honors &amp; Awards</h3>
    <div class="ac-card__list">
      <div class="ac-card__row">
        <div>
          <div class="ac-card__row-main">National Scholarship for Graduate Students</div>
          <div class="ac-card__row-sub">Ministry of Education of China</div>
        </div>
        <span class="ac-card__year">2025</span>
      </div>
      <div class="ac-card__row">
        <div>
          <div class="ac-card__row-main">Second-Class Graduate Academic Scholarship</div>
          <div class="ac-card__row-sub">Soochow University</div>
        </div>
        <span class="ac-card__year">2024</span>
      </div>
      <div class="ac-card__row">
        <div>
          <div class="ac-card__row-main">National Encouragement Scholarship</div>
          <div class="ac-card__row-sub">Department of Education of Jiangsu Province (2022–2023)</div>
        </div>
        <span class="ac-card__year">2023</span>
      </div>
    </div>
  </div>

  <!-- Right Column: Teaching + Memberships (Balanced Height) -->
  <div class="ac-two-col__stack">
    <div class="ac-card">
      <h3 class="ac-card__title">Teaching Experience</h3>
      <div class="ac-card__sub">Teaching Assistant &bull; School of Physical Science and Technology, Soochow University</div>
      <div class="ac-card__list">
        <div class="ac-card__row">
          <div>
            <div class="ac-card__row-main">Electrodynamics</div>
            <div class="ac-card__row-sub">2 sections</div>
          </div>
          <span class="ac-card__year">Spring 2025–2026</span>
        </div>
        <div class="ac-card__row">
          <div>
            <div class="ac-card__row-main">Quantum Mechanics</div>
            <div class="ac-card__row-sub">2 sections</div>
          </div>
          <span class="ac-card__year">Fall 2024–2025</span>
        </div>
      </div>
    </div>

    <div class="ac-card">
      <h3 class="ac-card__title">Professional Memberships</h3>
      <div class="ac-card__row-main">
        Student Member, <a href="https://www.cps-net.org.cn/home/index/index_en.do" target="_blank">Chinese Physical Society (CPS)</a>
      </div>
    </div>
  </div>
</div>

<!-- Bottom: Interactive Global Visitors Strip -->
<div class="ac-visitors">
  <div class="ac-visitors__info">
    <div class="ac-visitors__label">Global Visitors</div>
    <p class="ac-visitors__desc">Interactive 3D globe tracking real-time visitor locations. Drag to rotate.</p>
    <div id="visitor-live-badge" class="ac-visitors__badge">
      <span style="width: 6px; height: 6px; border-radius: 50%; background: #10b981; display: inline-block;"></span> Locating visitor...
    </div>
    <div id="visitor-stats-row" class="ac-visitors__stats">
      <i class="fas fa-eye" style="font-size: 0.85em; opacity: 0.7;"></i>
      <span><span id="site_pv_value">--</span> views</span>
      <span style="opacity: 0.5;">&bull;</span>
      <span><span id="site_uv_value">--</span> visits</span>
    </div>
  </div>
  <div class="ac-visitors__globe-wrap">
    <canvas id="visitor-globe-canvas"></canvas>
  </div>
</div>

<!-- 3D Interactive Visitor Globe Script -->
<script src="{{ '/assets/js/visitor-globe.js' | relative_url }}"></script>
