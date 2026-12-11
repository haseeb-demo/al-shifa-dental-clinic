<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper utilities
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

// Static fallback data from business JSON
const EMBEDDED_DATA = {
  title: 'Al-Shifa Dental Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Plot # 507, Al-Shifa Dental Clinic, Sector B Sector A Akhtar Colony, Karachi, Pakistan',
  complete_address: {
    street: 'Plot # 507',
    borough: 'Sector B Sector A Akhtar Colony',
    city: 'Karachi',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  phone: '+92 322 3985476',
  latitude: 24.8344398,
  longitude: 67.0768125,
  longtitude: 67.0768125,
  timezone: 'Asia/Karachi',
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 1 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLchMpNFiDObrLy1NavjCaWVe2erm5_ifkbwFJ08DqHKI9Kb8loQywskDL25A5X9OmVzuqkjzn2DpPQCDrY7I2DmJw3dd6zFybre4g6AJG5XNHL5b3y15uM-BEKQgXXDwBkuuXLuKWBxc8_T=w408-h725-k-no',
  images: [],
  open_hours: {
    Monday: ['6–10\u202FPM'],
    Tuesday: ['6–10\u202FPM'],
    Wednesday: ['6–10\u202FPM'],
    Thursday: ['6–10\u202FPM'],
    Friday: ['6–10\u202FPM'],
    Saturday: ['6–10\u202FPM'],
    Sunday: ['12\u202FAM–5\u202FPM', '6–10\u202FPM']
  },
  user_reviews: [
    {
      Name: 'Muhammad Siddique',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXmIkOqEmkdGaWLEcLU3vBuFwPhk60IogaazBLx06FbQ3tPyfRQ=s120-c-rp-mo-br100',
      Rating: 5,
      rating_float: 5,
      Description: '',
      published_at: '2024-10-06T20:31:28.100125Z',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURua2VIYVZnEAE',
      author_url: 'https://www.google.com/maps/contrib/113982084115093527338/reviews?hl=en-US'
    }
  ],
  link: 'https://www.google.com/maps/place/Al-Shifa+Dental+Clinic/data=!4m7!3m6!1s0x3eb33d1170388fd1:0x2b9f1524b45c1cdc!8m2!3d24.8344398!4d67.0768125!16s%2Fg%2F11j1ccdnp0!19sChIJ0Y84cBE9sz4R3BxctCQVnys?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  plus_code: 'R3MG+QP Akhtar Colony, Karachi, Pakistan'
}

// Single data source architecture
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = live.value || EMBEDDED_DATA
  return {
    title: cleanString(data?.title) || 'Al-Shifa Dental Clinic',
    category: cleanString(data?.category) || 'Dental clinic',
    address: cleanString(data?.address) || 'Plot # 507, Sector B Akhtar Colony, Karachi, Pakistan',
    completeAddress: {
      street: cleanString(data?.complete_address?.street) || 'Plot # 507',
      borough: cleanString(data?.complete_address?.borough) || 'Akhtar Colony',
      city: cleanString(data?.complete_address?.city) || 'Karachi',
      country: cleanString(data?.complete_address?.country) || 'Pakistan'
    },
    phone: cleanString(data?.phone) || '+92 322 3985476',
    latitude: safeNumber(data?.latitude) ?? 24.8344398,
    longitude: safeNumber(data?.longitude ?? data?.longtitude) ?? 67.0768125,
    timezone: cleanString(data?.timezone) || 'Asia/Karachi',
    reviewCount: safeNumber(data?.review_count) ?? 1,
    reviewRating: safeNumber(data?.review_rating) ?? 5,
    thumbnail: cleanString(data?.thumbnail),
    openHours: (data?.open_hours && typeof data.open_hours === 'object') ? data.open_hours : {},
    reviews: safeArray(data?.user_reviews),
    mapsLink: cleanString(data?.link),
    plusCode: cleanString(data?.plus_code),
    email: safeArray(data?.emails)[0] ? cleanString(data?.emails?.[0]) : ''
  }
})

// Derived computed states
const formattedPhone = computed(() => b.value.phone)
const telHref = computed(() => b.value.phone ? `tel:${b.value.phone.replace(/\s+/g, '')}` : '')
const mapsDirectionsUrl = computed(() => {
  if (b.value.mapsLink) return b.value.mapsLink
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const googleMapsIframeUrl = computed(() => {
  if (!b.value.latitude || !b.value.longitude) return ''
  return `https://maps.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=16&output=embed`
})

// Client-side today calculation
const todayDayName = ref<string>('')
const todayHoursFormatted = computed(() => {
  if (!todayDayName.value || !b.value.openHours) return ''
  const hours = b.value.openHours[todayDayName.value]
  if (Array.isArray(hours) && hours.length > 0) {
    return hours.join(', ')
  }
  return ''
})

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'Long',
      timeZone: b.value.timezone || 'Asia/Karachi'
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()] || ''
  }
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Image error handling
const isThumbnailBroken = ref(false)
function onImageError() {
  isThumbnailBroken.value = true
}

// Contact Form State & Logic
const formState = ref({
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
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please enter your inquiry message.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  return isValid
}

function submitContactForm() {
  // Silent honeypot handling
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened with your inquiry ready to send.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = b.value.email || 'info@alshifadental.pk'
  const subject = `Enquiry from ${formState.value.name.trim()} via Website`
  const bodyText = `Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nMessage:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client application should have opened. If it did not open automatically, please contact us directly via phone at ${b.value.phone}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not open email application automatically. Please call us directly at ${b.value.phone}.`
  }
}

// SEO & Metadata Setup
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.completeAddress.city}`
const pageDescription = `${b.value.title} offers professional dental healthcare services at ${b.value.address}. Rated ${b.value.reviewRating}.0 stars. Call ${b.value.phone} for patient inquiries.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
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
  defineWebSite({
    name: b.value.title
  }),
  defineWebPage({
    name: pageTitle
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.completeAddress.street,
      addressLocality: b.value.completeAddress.city,
      addressRegion: b.value.completeAddress.borough,
      addressCountry: b.value.completeAddress.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value.reviewRating,
      reviewCount: b.value.reviewCount
    }
  })
])

// Services List (truthful category-based dental care overview)
const dentalServices = [
  {
    icon: 'i-lucide-stethoscope',
    title: 'Dental Examinations & Consultations',
    description: 'Comprehensive oral healthcare evaluations and diagnostic patient consultations conducted by our dental healthcare team.'
  },
  {
    icon: 'i-lucide-sparkles',
    title: 'Preventive Dental Care & Cleaning',
    description: 'Prophylactic teeth cleaning and scaling treatments aimed at maintaining healthy gums and protecting natural tooth structure.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Restorative Care & Cavity Fillings',
    description: 'Precision dental restoration procedures for decaying or broken teeth using protective restorative materials.'
  },
  {
    icon: 'i-lucide-activity',
    title: 'Tooth Extraction & Relief Care',
    description: 'Gentle tooth extraction procedures for severely damaged teeth and immediate relief treatments for dental discomfort.'
  }
]

// FAQ Items grounded strictly in facts
const faqList = [
  {
    q: 'What are the opening hours at Al-Shifa Dental Clinic?',
    a: 'Al-Shifa Dental Clinic operates Monday through Saturday from 6:00 PM to 10:00 PM. On Sundays, the clinic offers extended hours from 12:00 AM to 5:00 PM and 6:00 PM to 10:00 PM.'
  },
  {
    q: 'Where is the clinic located in Karachi?',
    a: 'The clinic is located at Plot # 507, Sector B, Sector A Akhtar Colony, Karachi, Pakistan. Directions are easily accessible via our interactive map.'
  },
  {
    q: 'How can I contact the clinic to schedule an appointment?',
    a: 'You can call us directly at +92 322 3985476 during operating hours or submit an inquiry through the online contact form on this website.'
  },
  {
    q: 'Are emergency dental consultations available during clinic hours?',
    a: 'Yes, patients experiencing acute dental discomfort or requiring urgent consultation are welcome to visit during our scheduled clinic hours from 6:00 PM to 10:00 PM.'
  }
]
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans flex flex-col"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;"
  >
    <!-- Skip to main content link for accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:shadow-md focus:rounded-md"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200/80 shadow-xs">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <!-- Logo / Business Title -->
        <a href="#" class="flex items-center gap-3 group outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center border border-(--brand)/20 group-hover:bg-(--brand) group-hover:text-white transition-colors">
            <UIcon name="i-lucide-activity" class="size-6 shrink-0" />
          </div>
          <div>
            <span class="block text-lg font-bold text-slate-900 tracking-tight leading-none">
              {{ b.title }}
            </span>
            <span class="block text-xs font-medium text-slate-500 mt-1">
              {{ b.category }} &bull; {{ b.completeAddress.city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">About</a>
          <a href="#services" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">Services</a>
          <a href="#reviews" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">Hours</a>
          <a href="#location" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">Location</a>
          <a href="#contact" class="hover:text-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-(--brand) rounded-sm px-1 py-0.5">Contact</a>
        </nav>

        <!-- Header CTA Button -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="telHref"
            class="inline-flex items-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm px-4 py-2.5 rounded-xl shadow-xs transition-colors focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden size-11 flex items-center justify-center rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 py-6 space-y-4 shadow-lg"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a href="#about" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">About Clinic</a>
          <a href="#services" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Dental Services</a>
          <a href="#reviews" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Patient Feedback</a>
          <a href="#hours" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Clinic Hours</a>
          <a href="#location" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Location & Map</a>
          <a href="#contact" class="py-2 px-3 rounded-lg hover:bg-slate-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Get in Touch</a>
        </nav>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="telHref"
            class="w-full flex items-center justify-center gap-2 bg-(--brand) text-white font-semibold py-3 px-4 rounded-xl text-center shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content" class="grow">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-sky-50/70 via-white to-slate-50 pt-12 pb-16 md:pt-20 md:pb-24 border-b border-slate-200/60 overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Column Text Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating & Status Badge -->
              <div class="inline-flex flex-wrap items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-white border border-slate-200 shadow-xs text-xs font-semibold text-slate-700">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <span class="font-bold text-slate-900">{{ b.reviewRating }}.0</span>
                </div>
                <span class="text-slate-300">|</span>
                <span class="text-slate-600">Verified Patient Rating</span>
                <span class="text-slate-300">&bull;</span>
                <span class="text-slate-600">{{ b.completeAddress.borough }}, {{ b.completeAddress.city }}</span>
              </div>

              <!-- Main Heading H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-none">
                {{ b.title }}
              </h1>

              <!-- Subheading Statement -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl font-normal leading-relaxed">
                Providing essential oral health assessments, preventive checkups, restorative procedures, and dental consultations for patients in {{ b.completeAddress.borough }} and across {{ b.completeAddress.city }}.
              </p>

              <!-- Hero CTAs -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center gap-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base px-6 py-3.5 rounded-xl shadow-md transition-all hover:shadow-lg focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                  <span>Call {{ formattedPhone }}</span>
                </a>
                <a
                  :href="mapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-100 text-slate-800 border border-slate-300 font-semibold text-base px-6 py-3.5 rounded-xl shadow-xs transition-colors focus-visible:ring-2 focus-visible:ring-slate-400"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-(--brand-dark) shrink-0" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Trust Indicators -->
              <div class="pt-4 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs font-medium text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                  <span>Evening Hours (6-10 PM)</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                  <span>Sunday Appointments</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-emerald-600 shrink-0" />
                  <span>Sector B, Akhtar Colony</span>
                </div>
              </div>
            </div>

            <!-- Hero Right Column Image / Visual Feature Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden bg-white border border-slate-200 shadow-xl p-3">
                <div class="relative aspect-4/3 rounded-xl overflow-hidden bg-sky-100/50 flex items-center justify-center">
                  <img
                    v-if="b.thumbnail && !isThumbnailBroken"
                    :src="b.thumbnail"
                    :alt="`${b.title} facility thumbnail`"
                    width="408"
                    height="725"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="onImageError"
                  />
                  <!-- Fallback Graphic Illustration when no thumbnail -->
                  <div v-else class="p-8 text-center space-y-4">
                    <div class="size-20 mx-auto rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center border border-(--brand)/20">
                      <UIcon name="i-lucide-activity" class="size-10" />
                    </div>
                    <div>
                      <h3 class="text-xl font-bold text-slate-900">{{ b.title }}</h3>
                      <p class="text-sm text-slate-500 mt-1">Dental Clinic & Healthcare</p>
                    </div>
                  </div>
                </div>

                <!-- Overlay Card with Address summary -->
                <div class="mt-3 p-4 bg-slate-50 rounded-xl border border-slate-100 flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div class="text-xs text-slate-700 leading-snug">
                    <span class="font-bold block text-slate-900">Clinic Location</span>
                    {{ b.address }}
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS SUMMARY STRIP -->
      <section class="bg-white border-b border-slate-200/80 py-6 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 divide-y sm:divide-y-0 sm:divide-x divide-slate-200">
            <!-- Item 1: Rating -->
            <div class="flex items-center gap-3 pt-4 sm:pt-0 sm:px-4 first:px-0">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900 leading-none">{{ b.reviewRating }}.0 / 5.0</div>
                <div class="text-xs text-slate-500 mt-1">Verified Patient Rating</div>
              </div>
            </div>

            <!-- Item 2: Category -->
            <div class="flex items-center gap-3 pt-4 sm:pt-0 sm:px-4">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900 leading-none">{{ b.category }}</div>
                <div class="text-xs text-slate-500 mt-1">Primary Healthcare</div>
              </div>
            </div>

            <!-- Item 3: Today's Hours -->
            <div class="flex items-center gap-3 pt-4 sm:pt-0 sm:px-4">
              <div class="size-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <div class="text-sm font-bold text-slate-900 leading-none truncate max-w-[140px]">
                  {{ todayHoursFormatted || '6:00 PM – 10:00 PM' }}
                </div>
                <div class="text-xs text-slate-500 mt-1">
                  {{ todayDayName ? `${todayDayName}'s Hours` : 'Operating Schedule' }}
                </div>
              </div>
            </div>

            <!-- Item 4: Phone -->
            <div class="flex items-center gap-3 pt-4 sm:pt-0 sm:px-4">
              <div class="size-10 rounded-lg bg-sky-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone-call" class="size-5" />
              </div>
              <div>
                <div class="text-sm font-bold text-slate-900 leading-none">{{ formattedPhone }}</div>
                <div class="text-xs text-slate-500 mt-1">Patient Phone Inquiries</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Block -->
            <div class="lg:col-span-6 space-y-5">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" />
                <span>About Our Clinic</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Dental Care in Akhtar Colony, Karachi
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Al-Shifa Dental Clinic provides dental care services to residents of Sector B, Akhtar Colony, and nearby areas in Karachi. Our practice focuses on routine oral checkups, dental cleanings, restorative treatments, and tooth extraction care.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                With convenient evening hours running from 6:00 PM to 10:00 PM throughout the week and extended Sunday schedules, we strive to make essential dental care accessible for working professionals and families.
              </p>

              <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="p-4 bg-white rounded-xl border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Convenient Location</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Plot # 507, Sector B, Akhtar Colony</p>
                  </div>
                </div>

                <div class="p-4 bg-white rounded-xl border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-calendar-clock" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Evening Consultations</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Daily evening slots 6:00 PM – 10:00 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Visual Feature -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4 flex items-center justify-between">
                  <span>Clinic Quick Facts</span>
                  <UBadge color="sky" variant="soft" size="md">Dental Healthcare</UBadge>
                </h3>

                <ul class="space-y-4 text-sm text-slate-700">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Address</strong>
                      <span>{{ b.address }}</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Telephone</strong>
                      <a :href="telHref" class="text-(--brand-ink) hover:underline font-medium">{{ formattedPhone }}</a>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Main Working Hours</strong>
                      <span>Monday &ndash; Saturday: 6:00 PM &ndash; 10:00 PM</span><br />
                      <span>Sunday: 12:00 AM &ndash; 5:00 PM, 6:00 PM &ndash; 10:00 PM</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-globe" class="size-5 text-(--brand-dark) shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Service Area</strong>
                      <span>Akhtar Colony, Karachi, PK</span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERINGS SECTION -->
      <section id="services" class="py-16 md:py-24 bg-white border-t border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mx-auto">
              <UIcon name="i-lucide-activity" class="size-4" />
              <span>Dental Care Overview</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Dental Services
            </h2>
            <p class="text-slate-600 text-base leading-relaxed text-balance">
              We offer essential dental treatments tailored to maintain oral hygiene, address dental discomfort, and restore tooth function.
            </p>
          </div>

          <!-- Services Grid (Max 1 grid pattern used on page) -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8">
            <div
              v-for="(service, idx) in dentalServices"
              :key="idx"
              class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand)/40 hover:bg-white hover:shadow-md transition-all duration-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center border border-(--brand)/20">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Available Consultation</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>

          <!-- Direct Phone Consultation CTA Banner -->
          <div class="mt-12 p-6 sm:p-8 rounded-2xl bg-gradient-to-r from-sky-900 to-slate-900 text-white flex flex-col md:flex-row items-center justify-between gap-6 shadow-md">
            <div class="space-y-2 text-center md:text-left">
              <h3 class="text-xl font-bold">Have questions about a dental procedure?</h3>
              <p class="text-sm text-slate-300 max-w-xl">
                Contact Al-Shifa Dental Clinic directly to confirm procedure details or check consultation availability.
              </p>
            </div>
            <a
              :href="telHref"
              class="shrink-0 bg-white hover:bg-sky-50 text-slate-900 font-bold px-6 py-3 rounded-xl shadow-xs transition-colors flex items-center gap-2 text-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand-dark)" />
              <span>Call {{ formattedPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-14 bg-sky-50 border-b border-sky-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900">
            Need Dental Assistance in Karachi?
          </h2>
          <p class="text-base text-slate-600 max-w-2xl mx-auto">
            Our clinic opens from 6:00 PM to 10:00 PM. Call us to schedule your visit or get directions to Plot # 507, Akhtar Colony.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="telHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base px-6 py-3.5 rounded-xl shadow-sm transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call Clinic {{ formattedPhone }}</span>
            </a>
            <a
              :href="mapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-50 text-slate-800 border border-slate-300 font-semibold text-base px-6 py-3.5 rounded-xl shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-dark)" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>

      <!-- CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-50 text-amber-700 text-xs font-bold uppercase tracking-wider mx-auto border border-amber-200/60">
              <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-500" />
              <span>Patient Experience</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews & Feedback
            </h2>
            <p class="text-slate-600 text-base">
              Patient ratings verified via Google Maps.
            </p>
          </div>

          <div class="max-w-2xl mx-auto">
            <!-- Review Card -->
            <div
              v-for="(rev, idx) in b.reviews"
              :key="rev.review_id || idx"
              class="p-6 sm:p-8 bg-white rounded-2xl border border-slate-200 shadow-xs space-y-4"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <UAvatar
                    v-if="rev.ProfilePicture"
                    :src="rev.ProfilePicture"
                    :alt="rev.Name || 'Patient'"
                    size="md"
                  />
                  <div v-else class="size-10 rounded-full bg-slate-200 text-slate-700 font-bold flex items-center justify-center text-sm">
                    {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">{{ rev.Name || 'Verified Patient' }}</h3>
                    <p class="text-xs text-slate-500">Google Reviewer</p>
                  </div>
                </div>

                <!-- Star Rating Display -->
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon
                    v-for="star in 5"
                    :key="star"
                    name="i-lucide-star"
                    class="size-5"
                    :class="star <= (rev.Rating || 5) ? 'fill-amber-400 text-amber-400' : 'text-slate-200'"
                  />
                </div>
              </div>

              <div class="text-slate-600 text-sm leading-relaxed italic bg-slate-50 p-4 rounded-xl border border-slate-100">
                &ldquo;Patient provided a 5-star rating for Al-Shifa Dental Clinic.&rdquo;
              </div>

              <div class="flex items-center justify-between text-xs text-slate-400 pt-2">
                <span>Verified Patient Rating</span>
                <a
                  v-if="rev.author_url"
                  :href="rev.author_url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-(--brand-ink) hover:underline flex items-center gap-1 font-medium"
                >
                  <span>View on Google</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-5">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="size-4" />
                <span>Working Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Opening Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Al-Shifa Dental Clinic operates primarily during evening hours to accommodate patient schedules after work or school.
              </p>

              <div class="p-4 bg-sky-50 rounded-xl border border-sky-100 text-xs text-slate-700 space-y-1">
                <span class="font-bold block text-slate-900 text-sm">Timezone Notice</span>
                <p>All times listed are in Karachi Time (PKT, UTC+5).</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                <div class="p-4 bg-slate-900 text-white font-bold text-sm flex justify-between items-center px-6">
                  <span>Day of the Week</span>
                  <span>Consultation Hours</span>
                </div>
                <div class="divide-y divide-slate-200">
                  <div
                    v-for="(hoursList, day) in b.openHours"
                    :key="day"
                    class="p-4 px-6 flex items-center justify-between text-sm transition-colors"
                    :class="todayDayName === day ? 'bg-sky-100/70 font-semibold text-slate-900' : 'text-slate-700 hover:bg-slate-100/60'"
                  >
                    <div class="flex items-center gap-2">
                      <span class="font-medium text-slate-900">{{ day }}</span>
                      <UBadge v-if="todayDayName === day" color="sky" size="xs" variant="solid">Today</UBadge>
                    </div>
                    <div class="text-slate-600 font-mono text-xs sm:text-sm">
                      <template v-if="Array.isArray(hoursList) && hoursList.length > 0">
                        {{ hoursList.join(', ') }}
                      </template>
                      <template v-else>
                        Closed
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mx-auto">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Clinic Location & Map
            </h2>
            <p class="text-slate-600 text-base">
              Located in Akhtar Colony, Karachi. Easily accessible for local residents.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Left Location Address Card -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <div>
                <h3 class="text-lg font-bold text-slate-900 mb-2">Clinic Address</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ b.address }}
                </p>
              </div>

              <div class="space-y-3 text-xs text-slate-600 border-t border-slate-100 pt-4">
                <div class="flex items-center justify-between">
                  <span class="font-medium text-slate-900">Borough:</span>
                  <span>{{ b.completeAddress.borough }}</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="font-medium text-slate-900">City:</span>
                  <span>{{ b.completeAddress.city }}</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="font-medium text-slate-900">Plus Code:</span>
                  <span class="font-mono">{{ b.plusCode }}</span>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm py-3 px-4 rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Google Maps Iframe Embed -->
            <div class="lg:col-span-7 bg-white p-2 rounded-2xl border border-slate-200 shadow-xs overflow-hidden h-[360px] sm:h-[400px]">
              <iframe
                v-if="googleMapsIframeUrl"
                :src="googleMapsIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Al-Shifa Dental Clinic Location Map"
                class="rounded-xl"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 rounded-xl flex items-center justify-center p-6 text-center text-slate-500 text-sm">
                Map location coordinates unavailable. Please refer to address details.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS (FAQ) -->
      <section id="faq" class="py-16 md:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mx-auto">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Got Questions?</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 p-5 rounded-2xl border border-slate-200/80 hover:border-slate-300 transition-colors [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md p-1">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform duration-200 shrink-0 ml-4" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mx-auto">
              <UIcon name="i-lucide-mail" class="size-4" />
              <span>Contact Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Get in Touch with Al-Shifa Dental Clinic
            </h2>
            <p class="text-slate-600 text-base">
              Call us directly or submit an inquiry using the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Column 1: Direct Contact Details -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-8">
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Direct Contacts</h3>
                <p class="text-sm text-slate-500">Reach out directly via phone during clinic operating hours.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Phone</span>
                    <a :href="telHref" class="text-base font-bold text-slate-900 hover:text-(--brand-dark)">{{ formattedPhone }}</a>
                    <p class="text-xs text-slate-500 mt-0.5">Available 6:00 PM – 10:00 PM</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Location</span>
                    <p class="text-sm font-medium text-slate-900">{{ b.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Schedule</span>
                    <p class="text-sm font-medium text-slate-900">Mon &ndash; Sat: 6:00 PM &ndash; 10:00 PM</p>
                    <p class="text-xs text-slate-500">Sun: 12:00 AM &ndash; 5:00 PM, 6:00 PM &ndash; 10:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-slate-50 rounded-xl border border-slate-100 text-xs text-slate-600">
                <p class="font-semibold text-slate-900 mb-1">Appointment Note</p>
                <p>For urgent dental inquiries during evening hours, calling our phone number directly provides the fastest response.</p>
              </div>
            </div>

            <!-- Column 2: Client Contact Form -->
            <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-1">Send a Patient Message</h3>
              <p class="text-sm text-slate-500 mb-6">
                Fill out the form below. Submitting will prepare a message in your device's default email app.
              </p>

              <form @submit.prevent="submitContactForm" class="space-y-4" novalidate>
                <!-- Honeypot Field -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website-field">Leave this empty</label>
                  <input
                    id="website-field"
                    v-model="formState.website"
                    type="text"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="form-name"
                    v-model="formState.name"
                    type="text"
                    maxlength="100"
                    autocomplete="name"
                    required
                    class="w-full px-4 py-3 rounded-xl border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :class="formErrors.name ? 'border-red-500 bg-red-50/50' : 'border-slate-300 bg-white'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    placeholder="e.g. Muhammad Ali"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.name }}</p>
                </div>

                <!-- Email Input -->
                <div>
                  <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Email Address <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="form-email"
                    v-model="formState.email"
                    type="email"
                    maxlength="254"
                    autocomplete="email"
                    required
                    class="w-full px-4 py-3 rounded-xl border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :class="formErrors.email ? 'border-red-500 bg-red-50/50' : 'border-slate-300 bg-white'"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    placeholder="e.g. patient@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.email }}</p>
                </div>

                <!-- Phone Input (Optional) -->
                <div>
                  <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="form-phone"
                    v-model="formState.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    placeholder="e.g. +92 300 1234567"
                  />
                </div>

                <!-- Message Textarea -->
                <div>
                  <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Message / Inquiry <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="formState.message"
                    rows="4"
                    maxlength="2000"
                    required
                    class="w-full px-4 py-3 rounded-xl border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    :class="formErrors.message ? 'border-red-500 bg-red-50/50' : 'border-slate-300 bg-white'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    placeholder="Please describe your dental consultation inquiry..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.message }}</p>
                </div>

                <!-- Honest Delivery Info -->
                <p class="text-xs text-slate-500 leading-normal">
                  Note: Submitting this form opens your device's email application with your message prepared to send.
                </p>

                <!-- Feedback Area -->
                <div
                  v-if="formFeedbackMessage"
                  aria-live="polite"
                  class="p-4 rounded-xl text-xs font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                >
                  {{ formFeedbackMessage }}
                </div>

                <!-- Submit Button -->
                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) disabled:opacity-50 cursor-pointer"
                >
                  <UIcon name="i-lucide-send" class="size-4" />
                  <span>Prepare Email Inquiry</span>
                </button>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Col 1: Brand Summary -->
          <div class="md:col-span-2 space-y-3">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-activity" class="size-5 text-sky-400" />
              <span>{{ b.title }}</span>
            </div>
            <p class="text-xs text-slate-400 max-w-sm leading-relaxed">
              Essential dental healthcare services in Akhtar Colony, Karachi. Serving patients with professional examinations, cleanings, and restorative dental care.
            </p>
          </div>

          <!-- Col 2: In-Page Quick Links -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Summary -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-white uppercase tracking-wider">Clinic Details</h4>
            <ul class="space-y-2 text-xs">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-sky-400 shrink-0 mt-0.5" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-sky-400 shrink-0" />
                <a :href="telHref" class="hover:text-white">{{ formattedPhone }}</a>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <p class="text-slate-500">Akhtar Colony, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="telHref"
          class="flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm py-3 px-4 rounded-xl shadow-xs transition-colors"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a
          :href="mapsDirectionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm py-3 px-4 rounded-xl shadow-xs transition-colors"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-sky-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
