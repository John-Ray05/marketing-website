<template>
  <header class="site-header wrap">
    <a class="wordmark" href="#top" aria-label="Northstar home"><span class="brand-mark">N</span> northstar</a>
    <nav aria-label="Main navigation">
      <a href="#approach">Our approach</a>
      <a href="#contact">Get in touch</a>
    </nav>
    <a class="header-cta" href="#contact" @click.prevent="$emit('contact')">Let's talk <span>↗</span></a>
  </header>
</template>
