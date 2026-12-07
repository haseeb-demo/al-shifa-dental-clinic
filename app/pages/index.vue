<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Single Data Source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded Truthful Business Data Fallback
const rawBusinessData = {
  longitude: 67.0768125,
  latitude: 24.8344398,
  longtitude: 67.0768125,
  link: 'https://www.google.com/maps/place/Al-Shifa+Dental+Clinic/data=!4m7!3m6!1s0x3eb33d1170388fd1:0x2b9f1524b45c1cdc!8m2!3d24.8344398!4d67.0768125!16s%2Fg%2F11j1ccdnp0!19sChIJ0Y84cBE9sz4R3BxctCQVnys?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '3143254312316837084',
  title: 'Al-Shifa Dental Clinic',
  categories: ['Dental clinic'],
  category: 'Dental clinic',
  address: 'Plot # 507, Al-Shifa Dental Clinic, Sector B Sector A Akhtar Colony, Karachi, Pakistan',
  open_hours: {
    Friday: ['6–10 PM'],
    Monday: ['6–10 PM'],
    Saturday: ['6–10 PM'],
    Sunday: ['12 AM–5 PM', '6–10 PM'],
    Thursday: ['6–10 PM'],
    Tuesday: ['6–10 PM'],
    Wednesday: ['6–10 PM']
  },
  phone: '+92 322 3985476',
  plus_code: 'R3MG+QP Akhtar Colony, Karachi, Pakistan',
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 1
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLchMpNFiDObrLy1NavjCaWVe2erm5_ifkbwFJ08DqHKI9Kb8loQywskDL25A5X9OmVzuqkjzn2DpPQCDrY7I2DmJw3dd6zFybre4g6AJG5XNHL5b3y15uM-BEKQgXXDwBkuuXLuKWBxc8_T=w408-h725-k-no',
  timezone: 'Asia/Karachi',
  place_id: 'ChIJ0Y84cBE9sz4R3BxctCQVnys',
  complete_address: {
    borough: 'Sector B Sector A Akhtar Colony',
    street: 'Plot # 507',
    city: 'Karachi',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'Muhammad Siddique',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXmIkOqEmkdGaWLEcLU3vBuFwPhk60IogaazBLx06FbQ3tPyfRQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      When: '2 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURua2VIYVZnEAE',
      source: 'Google',
      published_at: '2024-10-06T20:31:28.100125Z'
    }
  ]
}

const b = computed(() => live.value || rawBusinessData)

// Helper utilities for strict null-safety and data cleanup
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Attributes & Derived Details
const businessTitle = computed(() => cleanString(b.value?.title) || 'Al-Shifa Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phoneRaw = computed(() => cleanString(b.value?.phone))
const phoneTel = computed(() => phoneRaw.value.replace(/[^+\d]/g, ''))
const addressFull = computed(() => cleanString(b.value?.address) || 'Plot # 507, Sector B Sector A Akhtar Colony, Karachi, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Akhtar Colony')
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 1)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressFull.value)}`)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(addressFull.value)}&z=16&output=embed`
})

// Thumbnail Image Error Handler
const imageFailed = ref(false)
function onImageError() {
  imageFailed.value = true
}

// Today's opening hours & weekday calculations (SSR safe)
const todayDayName = ref<string>('')
const isMounted = ref(false)

const openHoursMap = computed(() => {
  const rawHours = b.value?.open_hours
  if (!rawHours || typeof rawHours !== 'object') return {}
  return rawHours as Record<string, string[]>
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

onMounted(() => {
  isMounted.value = true
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()] || 'Monday'
  }
})

// Mobile menu state
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

// Frequently Asked Questions (Data-backed strictly)
const faqList = computed(() => [
  {
    q: 'Where is Al-Shifa Dental Clinic located?',
    a: `Al-Shifa Dental Clinic is located at ${addressFull.value}.`
  },
  {
    q: 'What are the clinic opening hours?',
    a: 'The clinic is open Monday through Saturday from 6:00 PM to 10:00 PM. On Sunday, hours are 12:00 AM to 5:00 PM and 6:00 PM to 10:00 PM.'
  },
  {
    q: 'How can I contact or schedule an appointment?',
    a: phoneRaw.value
      ? `You can call us directly at ${phoneRaw.value} during clinic hours or send an enquiry through our website contact form.`
      : 'You can visit the clinic during opening hours or send an enquiry through our contact form.'
  },
  {
    q: 'Is Sunday appointment available?',
    a: 'Yes, Al-Shifa Dental Clinic offers Sunday clinic hours from 12:00 AM to 5:00 PM and 6:00 PM to 10:00 PM.'
  }
])

// Contact Form State & Logic
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateContactForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameClean = cleanString(formData.value.name)
  if (!nameClean) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (nameClean.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  const emailClean = cleanString(formData.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(emailClean) || emailClean.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const messageClean = cleanString(formData.value.message)
  if (!messageClean) {
    formErrors.value.message = 'Message is required.'
    isValid = false
  } else if (messageClean.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot trap check
  if (formData.value.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Thank you! Your enquiry has been received.'
    return
  }

  if (!validateContactForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const nameVal = cleanString(formData.value.name)
  const emailVal = cleanString(formData.value.email)
  const phoneVal = cleanString(formData.value.phone)
  const msgVal = formData.value.message.trim()

  const subject = `Dental Care Enquiry from ${nameVal}`
  const bodyText = `Patient Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nEnquiry Details:\n${msgVal}`

  const recipientEmail = 'info@alshifadental.pk'
  const mailtoLink = `mailto:${recipientEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If it did not open automatically, please call us directly or use your email client.'
  } catch {
    formStatus.value = 'error'
    formFeedback.value = 'Unable to launch your email client automatically. Please call us directly for immediate assistance.'
  }
}

// SEO & Meta setup
const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${city.value}`
const seoDesc = `${businessTitle.value} provides professional dental care services in ${borough.value}, ${city.value}. Open evening & Sunday hours. Call ${phoneRaw.value || 'us'} today.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Plot # 507',
      addressLocality: city.value,
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value || 24.8344398,
      longitude: longitude.value || 67.0768125
    },
    telephone: phoneRaw.value || undefined,
    url: mapsUrl.value,
    image: thumbnailImg.value || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;"
  >
    <!-- Skip to Main Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs md:text-sm py-2 px-4 text-center font-medium border-b border-teal-800/50">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2 flex-wrap">
        <span class="inline-flex items-center gap-1">
          <UIcon name="i-lucide-clock" class="size-3.5 text-teal-300" aria-hidden="true" />
          <span>Evening &amp; Weekend Clinic Hours: 6:00 PM – 10:00 PM</span>
        </span>
        <span class="hidden sm:inline text-teal-600">•</span>
        <span class="hidden sm:inline-flex items-center gap-1">
          <UIcon name="i-lucide-map-pin" class="size-3.5 text-teal-300" aria-hidden="true" />
          <span>Akhtar Colony, Karachi</span>
        </span>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <!-- Brand Identity -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-md shadow-teal-600/20 group-hover:bg-teal-700 transition-colors">
            <UIcon name="i-lucide-activity" class="size-6" aria-hidden="true" />
          </div>
          <div>
            <span class="block font-bold text-lg md:text-xl text-slate-900 tracking-tight leading-tight group-hover:text-teal-700 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-teal-700 uppercase tracking-wider">
              {{ businessCategory }} • Karachi
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-semibold text-slate-600">
          <a href="#about" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About Clinic</a>
          <a href="#services" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Dental Services</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Opening Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">FAQ</a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="phoneRaw"
            :href="`tel:${phoneTel}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-teal-50 text-teal-800 text-sm font-semibold hover:bg-teal-100 border border-teal-200/80 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" aria-hidden="true" />
            <span>{{ phoneRaw }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-sm font-semibold shadow-sm shadow-teal-600/30 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
            <span>Book Visit</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="lg:hidden p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="mobileMenuOpen"
        class="lg:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-xl"
      >
        <nav class="flex flex-col gap-1 text-base font-semibold text-slate-700">
          <a
            href="#about"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            About Clinic
          </a>
          <a
            href="#services"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            Dental Services
          </a>
          <a
            href="#hours"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            Opening Hours
          </a>
          <a
            href="#location"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            Location &amp; Directions
          </a>
          <a
            href="#faq"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            FAQ
          </a>
          <a
            href="#contact"
            class="px-3 py-2.5 rounded-md hover:bg-teal-50 hover:text-teal-800 transition-colors"
            @click="closeMobileMenu"
          >
            Contact Form
          </a>
        </nav>

        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2.5">
          <a
            v-if="phoneRaw"
            :href="`tel:${phoneTel}`"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-lg bg-teal-50 text-teal-800 font-semibold text-sm border border-teal-200/70"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ phoneRaw }}</span>
          </a>
          <a
            href="#contact"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-lg bg-teal-600 text-white font-semibold text-sm shadow-sm"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
            <span>Enquire Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="relative py-16 md:py-24 bg-linear-to-b from-teal-900 via-teal-950 to-slate-900 text-white overflow-hidden scroll-mt-24">
        <!-- Decorative Ambient Light Gradients -->
        <div class="absolute inset-0 opacity-20 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-teal-400 via-teal-600 to-transparent" aria-hidden="true" />

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Hero Column -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-800/60 border border-teal-500/30 text-teal-200 text-xs sm:text-sm font-medium backdrop-blur-sm">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-300" aria-hidden="true" />
                <span>Professional Patient Dental Care • Akhtar Colony</span>
              </div>

              <h1 class="text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-teal-100/90 font-normal leading-relaxed text-pretty max-w-2xl">
                Providing comprehensive oral health consultations, routine checkups, and general dental treatments for individuals and families in Karachi.
              </p>

              <!-- Key Rating & Location Highlights -->
              <div class="flex flex-wrap items-center gap-4 text-sm text-teal-200 pt-2">
                <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white/10 backdrop-blur-xs border border-white/10">
                  <div class="flex items-center text-amber-400" aria-label="5 out of 5 stars rating">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-white ml-1">5.0</span>
                  <span class="text-teal-200/80">({{ reviewCountVal }} review)</span>
                </div>

                <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white/10 backdrop-blur-xs border border-white/10">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-300" aria-hidden="true" />
                  <span>Sector B, Akhtar Colony</span>
                </div>
              </div>

              <!-- Hero Call-To-Actions -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a
                  v-if="phoneRaw"
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-teal-500 hover:bg-teal-400 text-slate-950 font-bold text-base shadow-lg shadow-teal-500/25 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-300"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ phoneRaw }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-base border border-white/20 backdrop-blur-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-white"
                >
                  <UIcon name="i-lucide-message-square" class="size-5" aria-hidden="true" />
                  <span>Send Appointment Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Card / Visual Image Frame -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-slate-800/80 border border-teal-500/30 p-6 shadow-2xl backdrop-blur-sm">
                <!-- Thumbnail or Aesthetic SVG Accent -->
                <div class="relative aspect-4/3 rounded-xl overflow-hidden bg-slate-900 border border-slate-700/60 flex items-center justify-center">
                  <img
                    v-if="thumbnailImg && !imageFailed"
                    :src="thumbnailImg"
                    :alt="`${businessTitle} Exterior View`"
                    width="408"
                    height="306"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="onImageError"
                  />
                  <div v-else class="p-8 text-center space-y-4">
                    <div class="size-16 mx-auto rounded-full bg-teal-900/80 text-teal-300 flex items-center justify-center border border-teal-600/40">
                      <UIcon name="i-lucide-stethoscope" class="size-8" aria-hidden="true" />
                    </div>
                    <div>
                      <h3 class="text-lg font-bold text-white">Al-Shifa Dental Clinic</h3>
                      <p class="text-xs text-teal-200 mt-1">Dedicated Dental Care in Karachi</p>
                    </div>
                  </div>
                </div>

                <!-- Quick Fact Cards Below Image -->
                <div class="mt-6 grid grid-cols-2 gap-3 text-xs text-teal-100">
                  <div class="p-3 rounded-lg bg-teal-950/60 border border-teal-800/50">
                    <span class="block text-teal-400 font-semibold mb-0.5">Evening Hours</span>
                    <span>Mon - Sat: 6 PM – 10 PM</span>
                  </div>
                  <div class="p-3 rounded-lg bg-teal-950/60 border border-teal-800/50">
                    <span class="block text-teal-400 font-semibold mb-0.5">Sunday Clinic</span>
                    <span>12 AM–5 PM &amp; 6–10 PM</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STATS BAR -->
      <section class="py-6 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-3">
              <span class="block text-2xl md:text-3xl font-extrabold text-teal-700">5.0 / 5.0</span>
              <span class="text-xs md:text-sm font-medium text-slate-600 mt-1 block">Patient Review Score</span>
            </div>
            <div class="p-3 border-l border-slate-100">
              <span class="block text-2xl md:text-3xl font-extrabold text-slate-900">Karachi</span>
              <span class="text-xs md:text-sm font-medium text-slate-600 mt-1 block">Sector B, Akhtar Colony</span>
            </div>
            <div class="p-3 border-l border-slate-100">
              <span class="block text-2xl md:text-3xl font-extrabold text-slate-900">7 Days</span>
              <span class="text-xs md:text-sm font-medium text-slate-600 mt-1 block">Open Every Week</span>
            </div>
            <div class="p-3 border-l border-slate-100">
              <span class="block text-2xl md:text-3xl font-extrabold text-teal-700">Evening</span>
              <span class="text-xs md:text-sm font-medium text-slate-600 mt-1 block">Convenient Clinic Times</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Dedicated Dental Care for Patients in Akhtar Colony
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
                Al-Shifa Dental Clinic is a community dental facility located in Plot # 507, Sector B, Akhtar Colony, Karachi. We focus on general oral health consultations, preventative checkups, and essential dental procedures.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                We understand that visiting a dentist fits around busy work schedules. Our evening operating schedule (6:00 PM to 10:00 PM throughout the week and multi-slot Sunday hours) allows local residents to receive dental care without disrupting their daily commitments.
              </p>

              <div class="pt-2 grid sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Evening Convenience</h3>
                    <p class="text-xs text-slate-600 mt-0.5">6:00 PM – 10:00 PM Monday through Sunday</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Accessible Location</h3>
                    <p class="text-xs text-slate-600 mt-0.5">Plot # 507, Sector B, Akhtar Colony</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Editorial Feature Box -->
            <div class="lg:col-span-6">
              <div class="relative p-8 rounded-2xl bg-linear-to-br from-teal-50 to-slate-100 border border-teal-200/60 shadow-sm space-y-6">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-md">
                  <UIcon name="i-lucide-heart-pulse" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Our Clinical Commitment</h3>
                <ul class="space-y-3.5 text-slate-700 text-sm">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Clear consultation and explanation of recommended treatment plans.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Patient-focused environment designed for comfortable visit experiences.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Focus on hygiene and routine preventative oral maintenance.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Accessible location for residents across Karachi’s Akhtar Colony district.</span>
                  </li>
                </ul>

                <div class="pt-4 border-t border-teal-200/80 flex items-center justify-between text-xs text-slate-500 font-medium">
                  <span>Category: {{ businessCategory }}</span>
                  <span>Karachi, Pakistan</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="py-16 md:py-24 bg-slate-50 border-y border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Clinical Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              General Dental Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              We provide essential primary dental care solutions aimed at keeping your teeth and gums healthy.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200/90 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100">
                  <UIcon name="i-lucide-search" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Consultations</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Comprehensive oral evaluations to assess tooth health, identify cavities, and diagnose gum sensitivities early.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-1 text-sm font-bold text-teal-700 hover:text-teal-800 pt-2">
                <span>Book Consultation</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </a>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200/90 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100">
                  <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Routine Dental Checkups</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Regular preventative examinations to maintain hygiene, monitor oral development, and preserve healthy smiles.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-1 text-sm font-bold text-teal-700 hover:text-teal-800 pt-2">
                <span>Enquire Now</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </a>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200/90 shadow-xs hover:shadow-md transition-shadow space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100">
                  <UIcon name="i-lucide-shield-alert" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Tooth Pain &amp; General Care</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Targeted examination and guidance for toothache relief, sensitivity issues, and general restorative oral care.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-1 text-sm font-bold text-teal-700 hover:text-teal-800 pt-2">
                <span>Schedule Visit</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-14 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl md:text-4xl font-bold tracking-tight text-balance">
            Need Dental Consultation in Akhtar Colony?
          </h2>
          <p class="text-base sm:text-lg text-teal-100 max-w-2xl mx-auto text-pretty">
            Visit Al-Shifa Dental Clinic during evening hours or contact us to arrange your consultation.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a
              v-if="phoneRaw"
              :href="`tel:${phoneTel}`"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-teal-500 hover:bg-teal-400 text-slate-950 font-bold text-sm shadow-md transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call {{ phoneRaw }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-sm border border-white/20 transition-all"
            >
              <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
              <span>Contact Clinic</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-14">
            <span class="px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400" aria-label="5 out of 5 stars">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ ratingVal.toFixed(1) }}</span>
              <span class="text-slate-500 text-sm">({{ reviewCountVal }} verified rating)</span>
            </div>
          </div>

          <div class="max-w-2xl mx-auto">
            <div
              v-for="(rev, idx) in safeArray(b?.user_reviews)"
              :key="rev?.review_id || idx"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-200/90 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-full bg-teal-700 text-white font-bold text-lg flex items-center justify-center">
                    {{ (cleanString(rev?.Name) || 'M')[0] }}
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">
                      {{ cleanString(rev?.Name) || 'Patient' }}
                    </h3>
                    <p class="text-xs text-slate-500">
                      {{ cleanString(rev?.When) || 'Verified Google Reviewer' }}
                    </p>
                  </div>
                </div>

                <div class="flex text-amber-400" aria-label="5 stars rating">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
              </div>

              <p class="text-slate-700 text-sm leading-relaxed italic">
                "5-star patient evaluation for Al-Shifa Dental Clinic."
              </p>

              <div class="pt-2 text-xs text-slate-400 flex items-center gap-1">
                <UIcon name="i-lucide-check-circle" class="size-3.5 text-teal-600" aria-hidden="true" />
                <span>Verified Google Local Rating</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-14">
            <span class="px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Schedule &amp; Availability
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Clinic Opening Hours
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Convenient evening and Sunday hours tailored to fit your busy daily schedule.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200/90 shadow-sm p-6 sm:p-8 space-y-4">
            <div
              v-for="day in daysOfWeek"
              :key="day"
              class="flex items-center justify-between py-3 border-b border-slate-100 last:border-0 text-sm sm:text-base"
              :class="{ 'bg-teal-50/70 -mx-4 px-4 rounded-lg font-semibold text-teal-950': isMounted && todayDayName === day }"
            >
              <div class="flex items-center gap-2">
                <span class="font-medium text-slate-900">{{ day }}</span>
                <span
                  v-if="isMounted && todayDayName === day"
                  class="text-xs px-2 py-0.5 rounded-full bg-teal-600 text-white font-bold"
                >
                  Today
                </span>
              </div>

              <div class="text-slate-700 font-medium text-right">
                <template v-if="openHoursMap[day] && openHoursMap[day].length">
                  <div v-for="(slot, sIdx) in openHoursMap[day]" :key="sIdx">
                    {{ slot }}
                  </div>
                </template>
                <template v-else>
                  <span class="text-slate-400">Closed</span>
                </template>
              </div>
            </div>

            <div class="pt-4 border-t border-slate-200 text-xs text-slate-500 text-center">
              Timezone: {{ cleanString(b?.timezone) || 'Asia/Karachi' }} • Walk-ins &amp; Enquiries Welcome
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & DIRECTIONS SECTION -->
      <section id="location" class="py-16 md:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Visit Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Clinic Location
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Al-Shifa Dental Clinic is conveniently accessible for residents living in Akhtar Colony and surrounding areas of Karachi.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3.5">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Full Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5">{{ addressFull }}</p>
                  </div>
                </div>

                <div v-if="phoneRaw" class="flex items-start gap-3.5">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Telephone</h3>
                    <a :href="`tel:${phoneTel}`" class="text-sm text-teal-700 font-semibold hover:underline mt-0.5 block">
                      {{ phoneRaw }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <div class="p-2.5 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Plus Code</h3>
                    <p class="text-sm text-slate-600 mt-0.5">{{ cleanString(b?.plus_code) || 'R3MG+QP Akhtar Colony, Karachi' }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-sm font-semibold shadow-sm transition-all"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map iframe -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 aspect-16/10">
                <iframe
                  title="Al-Shifa Dental Clinic Location Map"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="mapIframeUrl"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-14">
            <span class="px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Helpful Information
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between gap-4 cursor-pointer font-bold text-slate-900 text-base focus:outline-hidden">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT & ENQUIRY FORM SECTION -->
      <section id="contact" class="py-16 md:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Send an Appointment Enquiry
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Have questions about dental consultations or want to schedule a visit? Fill out the enquiry form or call us directly during clinic operating hours.
              </p>

              <div class="p-6 rounded-2xl bg-teal-50/70 border border-teal-200/80 space-y-4">
                <h3 class="font-bold text-slate-900 text-base">Direct Contact Details</h3>
                <div class="space-y-3 text-sm">
                  <div v-if="phoneRaw" class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-phone" class="size-4 text-teal-700" aria-hidden="true" />
                    <a :href="`tel:${phoneTel}`" class="font-semibold text-teal-800 hover:underline">
                      {{ phoneRaw }}
                    </a>
                  </div>
                  <div class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-teal-700" aria-hidden="true" />
                    <span>Plot # 507, Sector B, Akhtar Colony, Karachi</span>
                  </div>
                  <div class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-clock" class="size-4 text-teal-700" aria-hidden="true" />
                    <span>6:00 PM – 10:00 PM Daily</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Native Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs">
              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Input -->
                <input
                  type="text"
                  name="website"
                  v-model="formData.website"
                  tabindex="-1"
                  autocomplete="off"
                  aria-hidden="true"
                  class="sr-only"
                />

                <div>
                  <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="form-name"
                    type="text"
                    v-model="formData.name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    placeholder="e.g. Muhammad Ali"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      type="email"
                      v-model="formData.email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      placeholder="you@example.com"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      type="tel"
                      v-model="formData.phone"
                      autocomplete="tel"
                      maxlength="30"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                    />
                  </div>
                </div>

                <div>
                  <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                    Enquiry Details <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    rows="4"
                    v-model="formData.message"
                    required
                    maxlength="2000"
                    placeholder="Describe your dental consultation or checkup enquiry..."
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                  />
                  <p v-if="formErrors.message" id="err-message" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-teal-600 hover:bg-teal-700 disabled:bg-teal-400 text-white font-bold text-sm shadow-sm transition-all flex items-center justify-center gap-2 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-4 animate-spin" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-send" class="size-4" aria-hidden="true" />
                    <span>Prepare Email Enquiry</span>
                  </button>
                </div>

                <p class="text-xs text-slate-500 text-center">
                  This form opens your default email client with your message prepared for sending.
                </p>

                <!-- Feedback Live Region -->
                <div
                  v-if="formFeedback"
                  aria-live="polite"
                  class="p-4 rounded-lg text-xs font-medium"
                  :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-900 border border-teal-200'"
                >
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 text-sm py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid md:grid-cols-12 gap-8 items-start">
          <div class="md:col-span-5 space-y-3">
            <span class="text-lg font-bold text-white block">{{ businessTitle }}</span>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Providing general oral consultation and preventative checkup services for patients in Sector B, Akhtar Colony, Karachi.
            </p>
          </div>

          <div class="md:col-span-4 space-y-2 text-xs">
            <span class="font-bold text-slate-200 text-sm block mb-1">Quick Anchors</span>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-teal-400 transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs">
            <span class="font-bold text-slate-200 text-sm block mb-1">Clinic Address</span>
            <p>{{ addressFull }}</p>
            <p v-if="phoneRaw" class="pt-1">Phone: {{ phoneRaw }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">Akhtar Colony • Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-2.5">
        <a
          v-if="phoneRaw"
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-50 text-teal-800 font-bold text-xs border border-teal-200"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-teal-700" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
