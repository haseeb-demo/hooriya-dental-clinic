<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care services at ${b.value?.title || 'our clinic'} in Karachi. Providing comprehensive dental solutions for your oral health needs.`
})

// Mandatory OG Image calls
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const today = ref('')
onMounted(() => {
  today.value = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][new Date().getDay()]
})

// Contact Form State
const contactForm = reactive({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success'>('idle')

const submitContact = () => {
  const { name, email, message } = contactForm
  if (!name || !email || !message) return
  
  const mailto = `mailto:${b.value?.phone ? encodeURIComponent(b.value.phone) : ''}?subject=${encodeURIComponent('Enquiry from ' + name)}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.phone}\n\nMessage:\n${message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}

function cleanString(val: unknown) { return typeof val === 'string' ? val.trim() : '' }
</script>

<template>
  <div class="bg-white text-gray-900 font-sans min-h-dvh scroll-smooth" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="fixed top-0 inset-x-0 bg-white border-b border-gray-100 z-50">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl text-(--brand)">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-6 items-center font-medium text-sm">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="md:hidden bg-white border-b p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main" class="pt-16">
      <section class="max-w-7xl mx-auto px-4 py-20 text-center">
        <h1 class="text-4xl md:text-6xl font-bold mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional and gentle dental care in Bin Qasim Town, Karachi.</p>
        <div class="flex gap-4 justify-center">
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Call Now</a>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-6 text-center">About Our Clinic</h2>
          <p class="text-lg text-gray-700 leading-relaxed text-pretty">
            Hooriya Dental Clinic is dedicated to providing high-quality dental services to the residents of Bin Qasim Town, Karachi. 
            {{ b?.complete_address?.street ? `Located at ${b.complete_address.street}.` : '' }}
          </p>
        </div>
      </section>

      <section id="contact" class="max-w-5xl mx-auto px-4 py-20 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
          <div class="space-y-4">
            <p v-if="b?.phone" class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b.phone }}</p>
            <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
          </div>
        </div>

        <form @submit.prevent="submitContact" class="space-y-4 bg-gray-50 p-6 rounded-xl">
          <input type="text" name="website" tabindex="-1" aria-hidden="true" class="hidden">
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="contactForm.name" required class="w-full p-2 border rounded-md">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded-md">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="contactForm.message" required class="w-full p-2 border rounded-md h-32"></textarea>
          </div>
          <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md font-semibold hover:bg-(--brand-dark)">
            {{ formStatus === 'success' ? 'Opened Email' : 'Send Enquiry' }}
          </button>
          <p class="text-xs text-gray-500 italic text-center">This form opens your email app with your message ready to send.</p>
        </form>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 px-4 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 inset-x-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-md font-bold">Call</a>
      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" target="_blank" class="flex-1 border border-(--brand) text-(--brand) text-center py-3 rounded-md font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
