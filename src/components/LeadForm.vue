<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const status = ref('idle')
const endpoint = import.meta.env.VITE_GOOGLE_SHEETS_ENDPOINT

async function submitLead() {
  status.value = 'sending'
  const payload = { name: name.value.trim(), email: email.value.trim(), submittedAt: new Date().toISOString(), source: 'marketing-website' }

  try {
    if (!endpoint) throw new Error('Add the Google Sheets endpoint to .env.local')
    // Apps Script web apps commonly accept this no-cors request; the browser cannot read its response.
    await fetch(endpoint, { method: 'POST', mode: 'no-cors', headers: { 'Content-Type': 'text/plain;charset=utf-8' }, body: JSON.stringify(payload) })
    status.value = 'success'
    name.value = ''
    email.value = ''
  } catch (error) {
    status.value = 'error'
    console.error('Lead submission failed:', error)
  }
}
</script>

<template>
  <section id="contact" class="contact-section">
    <div class="wrap contact-grid">
      <div>
        <p class="eyebrow">START A CONVERSATION</p>
        <h2>Ready when<br />you <em>are.</em></h2>
        <p class="contact-copy">Tell us where you want to go. We’ll help you work out a good way to get there.</p>
      </div>
      <form class="lead-form" @submit.prevent="submitLead">
        <label for="name">Your name</label>
        <input id="name" v-model="name" name="name" autocomplete="name" required placeholder="Jane Smith" />
        <label for="email">Email address</label>
        <input id="email" v-model="email" name="email" type="email" autocomplete="email" required placeholder="jane@company.com" />
        <button class="button button-light" type="submit" :disabled="status === 'sending'">{{ status === 'sending' ? 'Sending…' : 'Get in touch' }} <span>↗</span></button>
        <p v-if="status === 'success'" class="form-message" role="status">Thanks — we’ll be in touch soon.</p>
        <p v-else-if="status === 'error'" class="form-message" role="alert">We couldn’t submit your details. Check the endpoint setup and try again.</p>
        <p class="privacy-note">Your details stay between us. No spam, ever.</p>
      </form>
    </div>
  </section>
</template>
