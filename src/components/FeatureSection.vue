<script setup>
defineProps({ features: { type: Array, required: true } })
</script>

<template>
  <section id="approach" class="approach-section">
    <div class="wrap approach-inner">
      <div class="section-heading">
        <p class="eyebrow">THE NORTHSTAR APPROACH</p>
        <h2>Less noise.<br /><em>More meaning.</em></h2>
      </div>
      <div class="feature-list">
        <article v-for="feature in features" :key="feature.number" class="feature-card">
          <span class="feature-number">{{ feature.number }}</span>
          <div><h3>{{ feature.title }}</h3><p>{{ feature.text }}</p></div>
          <span class="feature-arrow">↗</span>
        </article>
      </div>
      <p class="approach-note">Good work should feel clear, considered, and distinctly yours.</p>
    </div>
  </section>
</template>
