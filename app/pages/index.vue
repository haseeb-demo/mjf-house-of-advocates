<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Legal Services'} | Advocates in ${b.value?.complete_address?.city || 'Lahore'}`),
  description: 'Professional legal advocacy and consultation services in Lahore. Expert guidance on family law, property matters, and civil disputes with a focus on practical, transparent advice.',
  ogTitle: computed(() => b.value?.title || 'MJF House of Advocates'),
  ogDescription: 'Providing professional, practical and timely legal assistance in Lahore. Schedule a consultation for expert guidance on your legal matters.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: computed(() => b.value?.title || 'MJF House of Advocates'),
  twitterDescription: 'Professional legal advocacy and consultation services in Lahore.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const navOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const status = ref<'idle' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // honeypot triggered
  
  const mailto = `mailto:${b.value?.phone ? 'info@mjfadvocates.pk' : ''}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name + ' via website')}&body=${encodeURIComponent('Name: ' + contactForm.value.name + '\nEmail: ' + contactForm.value.email + '\nPhone: ' + contactForm.value.phone + '\n\nMessage:\n' + contactForm.value.message)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur border-b border-slate-200">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main Navigation">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold tracking-tight text-(--brand)">{{ b?.title }}</div>
        
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <button class="md:hidden" @click="navOpen = !navOpen" aria-label="Toggle Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="navOpen" class="absolute inset-x-0 top-full bg-white border-b p-4 md:hidden">
        <div class="flex flex-col gap-4">
          <a href="#about" @click="navOpen = false">About</a>
          <a href="#reviews" @click="navOpen = false">Reviews</a>
          <a href="#contact" @click="navOpen = false">Contact</a>
        </div>
      </div>
    </header>

    <main id="skip">
      <section class="relative bg-(--brand-soft) py-24 px-4 text-center">
        <div class="mx-auto max-w-3xl">
          <h1 class="text-5xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">{{ b?.title }}</h1>
          <p class="mt-6 text-xl text-slate-600">Professional legal advocacy and consultation in Lahore. Providing transparent, strategic, and welfare-centered advice for your legal matters.</p>
          <div class="mt-10 flex gap-4 justify-center">
            <a href="#contact" class="rounded-md bg-(--brand) px-6 py-3 text-white hover:bg-(--brand-dark)">Book Consultation</a>
            <a :href="`tel:${b?.phone}`" class="rounded-md bg-white px-6 py-3 text-(--brand) ring-1 ring-slate-200 hover:bg-slate-50">Call Now</a>
          </div>
        </div>
      </section>

      <section id="about" class="py-24 px-4 mx-auto max-w-5xl">
        <h2 class="text-3xl font-bold mb-8">About MJF House of Advocates</h2>
        <div class="grid md:grid-cols-2 gap-12 text-slate-600">
          <p>Located at Turner Road in Lahore, MJF House of Advocates specializes in delivering clear, practical, and highly professional legal assistance. We understand that legal issues—whether family, property, or civil disputes—can be stressful, which is why our approach is rooted in transparency and objective guidance.</p>
          <p>Our team prioritizes welfare-centered strategies rather than one-size-fits-all solutions. We believe in being honest about the strengths and challenges of your case, helping you make informed decisions every step of the way without making unrealistic promises.</p>
        </div>
      </section>

      <section id="reviews" class="py-24 px-4 bg-slate-50">
        <div class="mx-auto max-w-5xl">
          <div class="flex items-center gap-4 mb-12">
            <h2 class="text-3xl font-bold">Selected Reviews</h2>
            <div class="flex items-center gap-1 text-(--brand)">
              <span class="text-2xl font-bold">{{ b?.review_rating }}</span>
              <UIcon name="i-lucide-star" class="size-6 fill-current" />
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in b?.user_reviews?.slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-lg shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-sm text-slate-600 italic">"{{ review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 px-4 mx-auto max-w-5xl">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8 text-slate-600">We are ready to provide the professional legal counsel you need. Contact us directly or use the form to send us your enquiry.</p>
            <div class="space-y-4">
              <div class="flex gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</div>
              <div class="flex gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</div>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl shadow-md border border-slate-100">
            <div class="space-y-4">
              <input type="hidden" name="website" tabindex="-1" v-model="contactForm.website" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full p-2 border rounded-md" rows="4"></textarea>
              </div>
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md font-bold">Open Email App</button>
              <p class="text-xs text-slate-500 text-center">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-(--brand) text-white py-12 px-4 text-center text-sm">
      <div class="mx-auto max-w-7xl">
        <p class="font-bold">{{ b?.title }}</p>
        <p class="mt-2 text-slate-300">Providing strategic and professional legal services for the community in Lahore.</p>
        <p class="mt-8 text-slate-400">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center bg-(--brand) text-white py-3 rounded-md font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center bg-slate-100 py-3 rounded-md font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
