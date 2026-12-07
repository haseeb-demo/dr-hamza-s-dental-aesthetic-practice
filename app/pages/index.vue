<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const title = computed(() => `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Care'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => b.value?.description || `Professional dental and aesthetic services in ${b.value?.complete_address?.city || 'Karachi'}. Committed to your smile and oral health.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

// Navigation state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => { mobileMenuOpen.value = false }

// Form state
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

// Current day highlighting
const todayIndex = ref<number | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayIndex.value = new Date().getDay()
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft)">
    <!-- Custom Styles -->
    <style>
      :root {
        --brand: #0f766e;
        --brand-dark: #115e59;
        --brand-soft: #f0fdfa;
        --brand-ink: #0f766e;
      }
    </style>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="font-bold text-xl tracking-tight text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8 font-medium text-sm">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand-ink)">Contact</a>
        </div>
        <UButton to="tel:+923213280101" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main>
      <!-- Hero -->
      <section id="top" class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12">
          <div class="md:w-1/2 space-y-6">
            <h1 class="text-5xl md:text-6xl font-bold tracking-tighter text-balance">{{ b?.title }}</h1>
            <p class="text-xl text-gray-600 max-w-lg">Professional dental care and aesthetic treatments in the heart of Clifton, Karachi. Delivering healthy, beautiful smiles with precision and care.</p>
            <div class="flex gap-4">
              <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
            </div>
          </div>
          <div class="md:w-1/2 rounded-2xl overflow-hidden shadow-2xl">
            <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Dental Practice" class="w-full aspect-square object-cover" fetchpriority="high">
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating }}</div>
            <div class="text-sm text-gray-500">Rating</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count }}</div>
            <div class="text-sm text-gray-500">Google Reviews</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.complete_address?.borough || 'Clifton' }}</div>
            <div class="text-sm text-gray-500">Location</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand-ink)">Mon-Sat</div>
            <div class="text-sm text-gray-500">Open 9AM - 9PM</div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div class="text-sm font-semibold">{{ rev.Name }}</div>
              </div>
              <p class="text-gray-600 line-clamp-4 italic text-pretty">"{{ rev.Description || rev.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20">
        <div class="max-w-5xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-gray-600 mb-8">Ready for a smile upgrade? Reach out to schedule your consultation.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand-ink)" />
                <span>{{ b?.phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                <span>{{ b?.address }}</span>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" v-model="form.website" aria-hidden="true">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full border rounded-md p-2" autocomplete="name">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full border rounded-md p-2" autocomplete="email">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full border rounded-md p-2" />
            </div>
            <UButton type="submit" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark)">Send Enquiry</UButton>
            <p class="text-xs text-gray-400 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-12 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+923213280101" block class="bg-(--brand)">Call Now</UButton>
      <UButton to="#contact" block variant="outline">Book</UButton>
    </div>
  </div>
</template>
