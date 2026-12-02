<script setup>
import { ref } from 'vue'
import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import FeatureSection from './components/FeatureSection.vue'
import LeadForm from './components/LeadForm.vue'
import SiteFooter from './components/SiteFooter.vue'

const features = [
  { number: '01', title: 'A clearer direction', text: 'Bring your goals into focus and turn the next big idea into a practical plan.' },
  { number: '02', title: 'Made for momentum', text: 'Thoughtful tools and a steady process help your team keep moving.' },
  { number: '03', title: 'Progress you can see', text: 'Stay close to the work, learn as you go, and build on what is working.' },
]

const formKey = ref(0)
function resetLeadForm() {
  formKey.value += 1
  document.querySelector('#contact')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <SiteHeader @contact="resetLeadForm" />
  <main>
    <HeroSection @contact="resetLeadForm" />
    <FeatureSection :features="features" />
    <LeadForm :key="formKey" />
  </main>
  <SiteFooter />
</template>
