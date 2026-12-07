<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Helper functions for safe string and array handling
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

// Metadata & SEO
const businessTitle = computed(() => cleanString(b.value?.title) || 'Ultrasmile Dentistry & Implant Centre')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  description: `${businessTitle.value} is a professional ${businessCategory.value.toLowerCase()} located in ${city.value}, offering quality dental care and implant services.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental care and implant services in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional dental care and implant services in ${city.value}.`
})

// Mandatory Open Graph Images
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

// Structured Data
useSchemaOrg([
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: cleanString(b.value?.phone),
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: cleanString(b.value?.complete_address?.city),
      addressRegion: cleanString(b.value?.complete_address?.state),
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country)
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8791207,
      longitude: Number(b.value?.longitude) || 67.0840661
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '09:00',
        closes: '21:00'
      }
    ],
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 1
    } : undefined
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today's hours evaluation
const currentDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

// Reviews list computation
const allReviews = computed(() => {
  const userRev = safeArray(b.value?.user_reviews)
  const extRev = safeArray(b.value?.user_reviews_extended)
  const combined = [...userRev, ...extRev]
  const uniqueMap = new Map()
  for (const r of combined) {
    if (r && typeof r === 'object') {
      const id = (r as any).review_id || (r as any).Name || Math.random()
      if (!uniqueMap.has(id)) {
        uniqueMap.set(id, r)
      }
    }
  }
  return Array.from(uniqueMap.values()).slice(0, 6)
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Your message has been recorded.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const bizEmail = cleanString(safeArray(b.value?.emails)?.[0]) || 'info@ultrasmiledental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone)}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${bizEmail}.`

  window.location.href = `mailto:${bizEmail}?subject=${subject}&body=${body}`
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-700">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-bold text-xl text-zinc-900 tracking-tight">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-semibold">U</span>
          <span>{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand-ink) transition-colors flex items-center gap-1.5">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-xl shadow-xs transition-all">
            Contact Us
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">Dental Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-zinc-700 font-medium">Contact</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-sm font-semibold text-zinc-900 flex items-center gap-2">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" @click="closeMobileMenu" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-2.5 rounded-xl">
            Book Appointment / Enquire
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-zinc-50 to-white py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>Professional {{ businessCategory }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl">
                Dedicated dental care, advanced implant dentistry, and comprehensive oral health services in {{ city }}.
              </p>
              
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-2">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-zinc-900">{{ b.review_rating }} / 5.0</span>
                <span v-if="b?.review_count" class="text-sm text-zinc-500">({{ b.review_count }} verified review)</span>
              </div>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 rounded-xl shadow-md transition-all justify-center">
                  Book Consultation
                </UButton>
                <UButton v-if="b?.phone" :href="`tel:${b.phone}`" variant="outline" size="xl" class="border-zinc-300 text-zinc-700 hover:bg-zinc-50 font-semibold px-6 py-3.5 rounded-xl transition-all justify-center">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand-ink)" />
                  Call {{ b.phone }}
                </UButton>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-3 gap-6 pt-8 border-t border-zinc-200 text-sm text-zinc-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0" />
                  <span class="truncate">{{ city }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink) shrink-0" />
                  <span>Mon-Sat: 9 AM - 9 PM</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-badge-check" class="size-4 text-(--brand-ink) shrink-0" />
                  <span>Expert Care</span>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Illustration -->
            <div class="lg:col-span-5">
              <div class="relative bg-zinc-900 rounded-3xl p-8 shadow-2xl overflow-hidden text-white border border-zinc-800">
                <div class="absolute -right-10 -bottom-10 size-64 bg-(--brand) rounded-full blur-3xl opacity-20 pointer-events-none"></div>
                <div class="relative z-10 space-y-6">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-semibold tracking-widest uppercase text-zinc-400">Clinic Overview</span>
                    <UBadge variant="subtle" class="bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">Open Now</UBadge>
                  </div>
                  <div class="space-y-2">
                    <h2 class="text-2xl font-bold tracking-tight">{{ businessTitle }}</h2>
                    <p class="text-zinc-400 text-sm">Providing exceptional dental treatments with modern equipment and compassionate care.</p>
                  </div>
                  <div class="p-4 rounded-2xl bg-zinc-800/80 border border-zinc-700/50 space-y-3">
                    <div class="flex items-center justify-between text-sm">
                      <span class="text-zinc-400">Primary Category</span>
                      <span class="font-medium text-white">{{ businessCategory }}</span>
                    </div>
                    <div class="flex items-center justify-between text-sm">
                      <span class="text-zinc-400">Location Area</span>
                      <span class="font-medium text-white truncate max-w-[200px]">{{ b?.complete_address?.borough || city }}</span>
                    </div>
                  </div>
                  <div class="pt-2">
                    <a href="#location" class="inline-flex items-center gap-2 text-sm font-semibold text-cyan-400 hover:underline">
                      <span>Get directions & full address</span>
                      <UIcon name="i-lucide-arrow-right" class="size-4" />
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 bg-white rounded-2xl border border-zinc-200/80 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ b?.review_rating || '5.0' }}</div>
              <div class="text-xs text-zinc-500 mt-1">Overall Rating</div>
            </div>
            <div class="p-6 bg-white rounded-2xl border border-zinc-200/80 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ b?.review_count || '1' }}+</div>
              <div class="text-xs text-zinc-500 mt-1">Verified Reviews</div>
            </div>
            <div class="p-6 bg-white rounded-2xl border border-zinc-200/80 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">Mon - Sat</div>
              <div class="text-xs text-zinc-500 mt-1">9:00 AM - 9:00 PM</div>
            </div>
            <div class="p-6 bg-white rounded-2xl border border-zinc-200/80 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-zinc-900">{{ city }}</div>
              <div class="text-xs text-zinc-500 mt-1">Clinic Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Your Healthy Smile in {{ city }}
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                {{ cleanString(b?.description) || `${businessTitle} provides professional dental care and specialized implant treatments. Led by experienced practitioners, we ensure every patient receives personalized attention in a comfortable and hygienic environment.` }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Comprehensive Dental Solutions</h3>
                    <p class="text-sm text-zinc-500">From routine checkups to advanced implants and restorative procedures.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-zinc-500">Focused on pain-free treatments and long-term oral health education.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-zinc-100 rounded-3xl p-8 border border-zinc-200 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Quick Facts</h3>
                <div class="divide-y divide-zinc-200 text-sm">
                  <div class="py-3 flex justify-between">
                    <span class="text-zinc-500">Primary Specialty</span>
                    <span class="font-medium text-zinc-900">{{ businessCategory }}</span>
                  </div>
                  <div class="py-3 flex justify-between">
                    <span class="text-zinc-500">Contact Number</span>
                    <span class="font-medium text-zinc-900">{{ b?.phone || 'Available on request' }}</span>
                  </div>
                  <div class="py-3 flex justify-between">
                    <span class="text-zinc-500">Operating Days</span>
                    <span class="font-medium text-zinc-900">Monday – Saturday</span>
                  </div>
                  <div class="py-3 flex justify-between">
                    <span class="text-zinc-500">City / Region</span>
                    <span class="font-medium text-zinc-900">{{ city }}</span>
                  </div>
                </div>
                <UButton to="#contact" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl">
                  Schedule an Appointment
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Our Dental Services</h2>
            <p class="text-lg text-zinc-600">Professional dental and implant services tailored to your oral health requirements.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">Routine dental examinations, professional cleanings, preventive care, and diagnosis of oral health issues.</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Implant Centre</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">Advanced dental implant procedures to restore missing teeth securely and naturally with lasting durability.</p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">Treating dental problems, fillings, and corrective work to ensure your smile remains healthy and functional.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to Take Care of Your Dental Health?</h2>
          <p class="text-cyan-100 max-w-2xl mx-auto text-lg">Contact our team today to discuss your dental needs and schedule your appointment.</p>
          <div class="flex flex-wrap justify-center gap-4 pt-4">
            <UButton to="#contact" size="xl" class="bg-white text-zinc-900 hover:bg-zinc-100 font-semibold px-8 py-3.5 rounded-xl shadow-md">
              Book Consultation Now
            </UButton>
            <UButton v-if="b?.phone" :href="`tel:${b.phone}`" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 font-semibold px-8 py-3.5 rounded-xl">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected Reviews</h2>
              <p class="text-lg text-zinc-600">What our patients say about their experience at {{ businessTitle }}.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-zinc-50 p-4 rounded-2xl border border-zinc-200">
              <div class="text-3xl font-bold text-zinc-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-zinc-500 mt-1">Based on {{ b.review_count || 1 }} verified review</div>
              </div>
            </div>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in allReviews" :key="index" class="bg-zinc-50 p-8 rounded-3xl border border-zinc-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span v-if="review.published_at" class="text-xs text-zinc-400">{{ review.published_at.substring(0, 10) }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description || review.text_translated }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name || 'Reviewer'" size="md" />
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold flex items-center justify-center text-sm">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <div class="font-semibold text-zinc-900 text-sm">{{ review.Name || 'Patient' }}</div>
                  <div class="text-xs text-zinc-500">Verified Patient Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-zinc-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-lg text-zinc-600">Visit us during our operating hours for your dental care needs.</p>
          </div>

          <div class="bg-white rounded-3xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="(hours, day) in (b?.open_hours || {Monday: ['9 AM - 9 PM'], Tuesday: ['9 AM - 9 PM'], Wednesday: ['9 AM - 9 PM'], Thursday: ['9 AM - 9 PM'], Friday: ['9 AM - 9 PM'], Saturday: ['9 AM - 9 PM'], Sunday: ['Closed']})" 
                :key="day"
                class="px-8 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{'bg-cyan-50/50 font-semibold text-(--brand-ink)': currentDay === day}"
              >
                <div class="flex items-center gap-3">
                  <span>{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                </div>
                <div class="font-medium text-zinc-800">
                  <span v-if="Array.isArray(hours) && hours.length > 0">{{ hours.join(', ') }}</span>
                  <span v-else>Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                Our Location
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Visit Our Clinic in {{ city }}
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ b?.address || `${businessTitle}, ${city}, Pakistan` }}
              </p>
              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Phone Number</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-zinc-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Address Area</div>
                    <div class="font-semibold text-zinc-900">{{ b?.complete_address?.borough || city }}</div>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || businessTitle + ' ' + city)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-zinc-900 text-white font-medium hover:bg-zinc-800 transition-all text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-100 rounded-3xl overflow-hidden border border-zinc-200 h-[400px] shadow-xs relative">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-zinc-500 text-sm">
                  Map coordinates unavailable. Please check the address details.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-lg text-zinc-600">Common questions about our clinic, hours, and appointments.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 9:00 AM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily book a consultation by calling us directly at {{ b?.phone || 'our listed number' }} or by using the contact form on this page to send us a message.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                {{ b?.address || `Our clinic is located in ${city}, providing accessible dental care for local residents.` }}
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What services do you provide?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We specialize in general dentistry and implant treatments, ensuring comprehensive oral health care and restorative procedures.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Contact {{ businessTitle }}
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Have questions or need to book an appointment? Reach out to us via phone or fill out the form, and our team will get back to you.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Phone</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-zinc-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Location</div>
                    <div class="font-semibold text-zinc-900">{{ city }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Hours</div>
                    <div class="font-semibold text-zinc-900">Mon - Sat: 9 AM - 9 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100" 
                        autocomplete="name"
                        placeholder="John Doe" 
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254" 
                        autocomplete="email"
                        placeholder="john@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30" 
                      autocomplete="tel"
                      placeholder="+92 ..." 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000" 
                      placeholder="Please let us know how we can help you..." 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-sm" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold transition-all shadow-md text-base"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-center text-zinc-500">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 font-bold text-xl text-white tracking-tight">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-semibold">U</span>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional {{ businessCategory.toLowerCase() }} offering quality dental care and implant services in {{ city }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li><span>{{ city }}, Pakistan</span></li>
              <li><span>Mon - Sat: 9 AM - 9 PM</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div class="flex gap-6">
            <a href="#about" class="hover:text-zinc-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-zinc-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <UButton 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        variant="outline" 
        class="flex-1 justify-center border-zinc-300 text-zinc-800 font-semibold py-3 rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand-ink)" />
        Call Now
      </UButton>
      <UButton 
        to="#contact" 
        class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl shadow-xs"
      >
        Book Enquiry
      </UButton>
    </div>
  </div>
</template>
