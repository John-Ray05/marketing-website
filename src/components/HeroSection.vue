<template>
  <section id="top" class="hero wrap">
    <div class="hero-copy">
      <p class="eyebrow"><span class="eyebrow-dot"></span> A little more forward</p>
      <h1>Good things<br />start with a <em>clear</em><br />next step.</h1>
      <p class="hero-intro">We help ambitious teams find their focus, tell their story, and make meaningful progress.</p>
      <a class="button button-dark" href="#contact" @click.prevent="$emit('contact')">Let's find your next step <span>↗</span></a>
      <p class="hero-note">A thoughtful partner for what comes next.</p>
    </div>
    <div class="hero-art" aria-label="Abstract layered green landscape illustration" role="img">
      <div class="sun"></div>
      <div class="art-label">A brighter<br />way forward</div>
      <div class="hill hill-back"></div><div class="hill hill-mid"></div><div class="hill hill-front"></div>
      <div class="art-caption"><span>Fig. 01</span><span>Room to grow</span></div>
    </div>
    <div class="hero-bottom"><span>INDEPENDENT BY NATURE</span><span>BUILT AROUND YOUR NEXT CHAPTER</span><span>SCROLL TO EXPLORE ↓</span></div>
  </section>
</template>
