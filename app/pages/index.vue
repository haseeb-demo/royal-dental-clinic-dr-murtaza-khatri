
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source fallback with exhaustive mock/stub structure matching the input shape
const b = computed(() => {
  const source = live.value || {
    "longitude": 67.0337121,
    "title": "Royal Dental Clinic | Dr Murtaza Khatri",
    "category": "Dental clinic",
    "categories": ["Dental clinic"],
    "address": "Suite#01 Al, Royal Dental Clinic | Dr Murtaza Khatri, Kulsoom Apartments, Road, near Hashmani Hospital ARC, Central Jacob Lines Numaish, Karachi, 74200, Pakistan",
    "open_hours": {
      "Friday": ["10:30 AM–2 PM", "7:30–11 PM"],
      "Monday": ["10:30 AM–2 PM", "7:30–11 PM"],
      "Saturday": ["10:30 AM–2 PM", "7:30–11 PM"],
      "Sunday": ["Closed"],
      "Thursday": ["10:30 AM–2 PM", "7:30–11 PM"],
      "Tuesday": ["10:30 AM–2 PM", "7:30–11 PM"],
      "Wednesday": ["10:30 AM–2 PM", "7:30–11 PM"]
    },
    "phone": "+92 333 3591810",
    "review_count": 11,
    "review_rating": 5,
    "latitude": 24.8693992,
    "thumbnail": "https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=800&q=80",
    "timezone": "Asia/Karachi",
    "complete_address": {
      "borough": "Central Jacob Lines Numaish",
      "street": "Suite#01 Al, Kulsoom Apartments, Road, near Hashmani Hospital ARC",
      "city": "Karachi",
      "postal_code": "74200",
      "country": "PK"
    },
    "about": [
      {
        "id": "accessibility",
        "name": "Accessibility",
        "options": [
          { "name": "Wheelchair accessible seating", "enabled": true }
        ]
      }
    ],
    "order_online": [
      { "link": "http://wa.me/923333591810", "source": "wa.me" }
    ],
    "user_reviews": [
      {
        "Name": "zahra Raza",
        "ProfilePicture": "",
        "Rating": 5,
        "Description": "Had a really good experience with Dr. Murtaza Khatri. He was professional, attentive, and made the whole experience comfortable. Very satisfied with the service and would definitely recommend him.",
        "When": "2 months ago",
        "published_at": "2026-10-02T19:01:01.791348Z"
      },
      {
        "Name": "junaid asghar",
        "ProfilePicture": "",
        "Rating": 5,
        "Description": "I choose Dr Murtaza Khatri for root canal treatment.. I visited several dentist but he was proven the best dentist among all of them. His behavior, services, his staff environment every thing was so satisfying and relaxing.",
        "When": "a year ago",
        "published_at": "2025-08-23T03:24:57.40419Z"
      },
      {
        "Name": "Muhammad Zain Nasir",
        "ProfilePicture": "",
        "Rating": 5,
        "Description": "I'm thoroughly impressed with the service I received from Dr. Murtaza Khatri at Royal Dental Clinic! Dr. Khatri was incredibly helpful, professional, and made the entire experience painless and smooth.",
        "When": "a year ago",
        "published_at": "2025-07-17T08:06:55.547769Z"
      }
    ]
  }
  return source
})

useSeoMeta({
  title: `${b.value?.title || 'Royal Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care with Dr Murtaza Khatri at Royal Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}. Root canal treatment, scaling, extractions, and patient-first care.`,
  ogTitle: `${b.value?.title || 'Royal Dental Clinic'}`,
  ogDescription: `Professional and comfortable dental care in ${b.value?.complete_address?.city || 'Karachi'}. Read patient reviews and book your consultation.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Royal Dental Clinic'}`,
  twitterDescription: `Professional and comfortable dental care in ${b.value?.complete_address?.city || 'Karachi'}.`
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

// Reactive Helpers & State
const mobileMenuOpen = ref(false)
const todayName = ref('')
const activeImageModal = ref<string | null>(null)

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (formWebsite.value) {
    // Honeypot triggered, silently accept
    formStatus.value = 'success'
    return
  }
  const cleanName = formName.value.trim()
  const cleanEmail = formEmail.value.trim()
  const cleanMsg = formMessage.value.trim()

  if (!cleanName || cleanName.length > 100) {
    formError.value = 'Please provide a valid name (up to 100 characters).'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanEmail || !emailRegex.test(cleanEmail) || cleanEmail.length > 254) {
    formError.value = 'Please provide a valid email address.'
    return
  }
  if (!cleanMsg || cleanMsg.length > 2000) {
    formError.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${cleanName} via the website`)
  const bodyText = `Name: ${cleanName}\nEmail: ${cleanEmail}\nPhone: ${formPhone.value.trim()}\n\nMessage:\n${cleanMsg}`
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()]
})

const cleanPhone = computed(() => b.value?.phone || '')
const phoneUrl = computed(() => cleanPhone.value ? `tel:${cleanPhone.value.replace(/\s+/g, '')}` : '#')
const waUrl = computed(() => {
  const orderList = Array.isArray(b.value?.order_online) ? b.value.order_online : []
  const wa = orderList.find(o => o?.source === 'wa.me' || (o?.link && o.link.includes('wa.me')))
  if (wa?.link) return wa.link
  if (cleanPhone.value) return `http://wa.me/${cleanPhone.value.replace(/[^0-9]/g, '')}`
  return ''
})

const addressString = computed(() => {
  if (b.value?.address) return b.value.address
  const ca = b.value?.complete_address
  if (!ca) return ''
  return [ca.street, ca.borough, ca.city, ca.postal_code, ca.country].filter(Boolean).join(', ')
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (lat && lng && Number.isFinite(Number(lat)) && Number.isFinite(Number(lng))) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  if (addressString.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressString.value)}`
  }
  return ''
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (lat && lng && Number.isFinite(Number(lat)) && Number.isFinite(Number(lng))) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  if (addressString.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addressString.value)}&z=15&output=embed`
  }
  return ''
})

const allReviews = computed(() => {
  const base = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const ext = Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : []
  const combined = [...base, ...ext]
  const map = new Map()
  for (const r of combined) {
    if (r && (r.review_id || r.Name)) {
      map.set(r.review_id || r.Name, r)
    }
  }
  return Array.from(map.values()).filter(r => r?.Description && r.Description.trim().length > 0).slice(0, 6)
})

const enabledAccessibility = computed(() => {
  const aboutList = Array.isArray(b.value?.about) ? b.value.about : []
  for (const group of aboutList) {
    if (group?.id === 'accessibility' && Array.isArray(group.options)) {
      return group.options.filter(opt => opt?.enabled === true)
    }
  }
  return []
})

const galleryImages = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? b.value.images : []
  if (imgs.length > 0) return imgs.filter(Boolean).slice(0, 9)
  if (b.value?.thumbnail) return [b.value.thumbnail]
  return []
})
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-neutral-900 selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl text-neutral-900 tracking-tight flex items-center gap-2 max-w-[260px] sm:max-w-md truncate">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-extrabold shrink-0">
            {{ (b?.title || 'R').charAt(0) }}
          </span>
          <span class="truncate">{{ b?.title || 'Royal Dental Clinic' }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav aria-label="Main Navigation" class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="cleanPhone" :href="phoneUrl" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 rounded-lg transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2 text-neutral-500" />
            Call Now
          </a>
          <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-colors">
            <UIcon name="i-lucide-message-circle" class="size-4 mr-2" />
            WhatsApp
          </a>
          <a v-else href="#contact" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-colors">
            Enquire
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div v-if="mobileMenuOpen" id="mobile-navigation" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-2 font-medium text-neutral-700">
          <a @click="mobileMenuOpen = false" href="#about" class="px-3 py-2 rounded-md hover:bg-neutral-50">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="px-3 py-2 rounded-md hover:bg-neutral-50">Services</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="px-3 py-2 rounded-md hover:bg-neutral-50">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#hours" class="px-3 py-2 rounded-md hover:bg-neutral-50">Hours</a>
          <a @click="mobileMenuOpen = false" href="#location" class="px-3 py-2 rounded-md hover:bg-neutral-50">Location</a>
          <a @click="mobileMenuOpen = false" href="#faq" class="px-3 py-2 rounded-md hover:bg-neutral-50">FAQ</a>
          <a @click="mobileMenuOpen = false" href="#contact" class="px-3 py-2 rounded-md hover:bg-neutral-50">Contact Us</a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="cleanPhone" :href="phoneUrl" class="w-full text-center px-4 py-2.5 text-sm font-semibold text-neutral-700 bg-neutral-100 rounded-lg">
            Call Now: {{ cleanPhone }}
          </a>
          <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="w-full text-center px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) rounded-lg shadow-xs">
            Chat on WhatsApp
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="flex-grow">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs border border-neutral-200">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Healthcare' }}</span>
                <span v-if="b?.complete_address?.city" class="text-neutral-400">•</span>
                <span v-if="b?.complete_address?.city">{{ b.complete_address.city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance">
                {{ b?.title || 'Professional & Trusted Care' }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to our practice. Patients frequently praise our professional approach, comfortable environment, and attentive care. Experience tailored treatments designed around your wellbeing.
              </p>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-neutral-800">
                  {{ b.review_rating }} out of 5 stars 
                  <span v-if="b?.review_count" class="text-neutral-500 font-normal">({{ b.review_count }} verified reviews)</span>
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-4">
                <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all">
                  <UIcon name="i-lucide-message-circle" class="size-5 mr-2" />
                  Book via WhatsApp
                </a>
                <a v-else-if="cleanPhone" :href="phoneUrl" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Call Now
                </a>
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-neutral-700 bg-white hover:bg-neutral-50 border border-neutral-300 rounded-xl transition-all shadow-xs">
                  Send Enquiry
                </a>
                <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-4 py-3.5 text-sm font-semibold text-neutral-600 hover:text-neutral-900 transition-colors">
                  <UIcon name="i-lucide-map-pin" class="size-4 mr-1.5 text-neutral-400" />
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md aspect-4/5 rounded-2xl overflow-hidden shadow-xl border border-neutral-200 bg-white">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b?.title || 'Clinic preview'"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-neutral-100 text-neutral-400 p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-(--brand-ink)" />
                  <span class="font-semibold text-neutral-700 text-lg">{{ b?.title }}</span>
                  <span class="text-sm mt-1">Dedicated Professional Care</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="space-y-1">
              <div class="text-neutral-400 text-xs font-semibold uppercase tracking-wider">Category</div>
              <div class="text-neutral-900 font-semibold text-base sm:text-lg truncate px-2">
                {{ b?.category || 'Specialized Clinic' }}
              </div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-400 text-xs font-semibold uppercase tracking-wider">Location</div>
              <div class="text-neutral-900 font-semibold text-base sm:text-lg truncate px-2">
                {{ b?.complete_address?.city || 'Local Practice' }}
              </div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-400 text-xs font-semibold uppercase tracking-wider">Patient Rating</div>
              <div class="text-neutral-900 font-semibold text-base sm:text-lg flex items-center justify-center gap-1">
                <span>{{ b?.review_rating || '5.0' }}</span>
                <UIcon name="i-lucide-star" class="size-4 fill-amber-500 text-amber-500" />
                <span class="text-neutral-400 text-xs font-normal">({{ b?.review_count || 0 }})</span>
              </div>
            </div>

            <div class="space-y-1">
              <div class="text-neutral-400 text-xs font-semibold uppercase tracking-wider">Accessibility</div>
              <div class="text-neutral-900 font-semibold text-sm sm:text-base truncate px-2">
                {{ enabledAccessibility.length > 0 ? enabledAccessibility[0].name : 'Patient Friendly' }}
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
                Committed to Gentle, Professional, and Quality Care
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
                Located conveniently in {{ b?.complete_address?.borough || b?.complete_address?.city || 'the area' }}, our clinic provides attentive medical and clinical attention. We pride ourselves on transparent communication, gentle procedures, and ensuring every visitor feels comfortable and relaxed.
              </p>
              
              <div v-if="enabledAccessibility.length > 0" class="space-y-3 pt-2">
                <div class="text-sm font-semibold text-neutral-900">Clinic Amenities & Features:</div>
                <ul class="space-y-2">
                  <li v-for="(opt, idx) in enabledAccessibility" :key="idx" class="flex items-center gap-2 text-neutral-700 text-sm">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 shrink-0" />
                    <span>{{ opt.name }}</span>
                  </li>
                </ul>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a v-if="cleanPhone" :href="phoneUrl" class="inline-flex items-center font-semibold text-(--brand-ink) hover:underline">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  {{ cleanPhone }}
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Quick Practice Summary</h3>
                <div class="space-y-4 text-sm text-neutral-600 divide-y divide-neutral-200">
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-700">Primary Specialty</span>
                    <span>{{ b?.category || 'General Practice' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-700">City / Region</span>
                    <span>{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-700">Total Reviews</span>
                    <span>{{ b?.review_count || 0 }} Verified Ratings</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-700">Primary Contact</span>
                    <span>{{ cleanPhone || 'Available on request' }}</span>
                  </div>
                </div>
                <div class="pt-2">
                  <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
                    <UIcon name="i-lucide-message-circle" class="size-4 mr-2" />
                    Connect on WhatsApp
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Specialized Services Tailored For You
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Patient reviews frequently highlight our comprehensive treatments performed with precision, care, and affordability.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Clinical Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Thorough examinations and expert diagnoses provided in a calm and relaxing environment. We explain procedures step-by-step without panic.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Specialized Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Advanced treatments such as root canal therapy, scaling, and targeted extractions performed with utmost care and precision.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Gentle & Affordable Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Committed to transparent pricing and painless procedures, ensuring top-notch health care remains accessible when you need it most.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" class="py-20 sm:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              A Glimpse Inside Our Clinic
            </h2>
            <p class="text-neutral-600 text-base">
              Clean spaces, welcoming atmosphere, and professional equipment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="aspect-video rounded-xl overflow-hidden bg-neutral-100 border border-neutral-200 shadow-xs relative group cursor-pointer"
              @click="activeImageModal = img"
            >
              <img 
                :src="img" 
                :alt="`Clinic photo ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-cyan-400">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
                Trusted by Patients Across the Region
              </h2>
              <p class="text-neutral-300 text-base sm:text-lg leading-relaxed">
                Our patients consistently highlight our dedication, availability for queries, and gentle touch. We put your comfort first.
              </p>
              <div class="pt-2">
                <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-neutral-900 bg-white hover:bg-neutral-100 rounded-xl shadow-xs transition-colors">
                  <UIcon name="i-lucide-message-circle" class="size-5 mr-2 text-cyan-600" />
                  Chat With Us Now
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700 space-y-3">
                <div class="size-10 rounded-lg bg-cyan-950 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold">Attentive & Available</h3>
                <p class="text-neutral-400 text-sm">
                  Reviewers frequently note that doctor and staff are available for queries without any hesitation or irritation.
                </p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700 space-y-3">
                <div class="size-10 rounded-lg bg-cyan-950 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-shield" class="size-5" />
                </div>
                <h3 class="text-lg font-bold">Painless Procedures</h3>
                <p class="text-neutral-400 text-sm">
                  Procedures such as scaling and root canals performed smoothly, with clear explanations to prevent any panic.
                </p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700 space-y-3">
                <div class="size-10 rounded-lg bg-cyan-950 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <h3 class="text-lg font-bold">Top Quality Care</h3>
                <p class="text-neutral-400 text-sm">
                  Consistently rated 5 stars by verified patients who appreciate our high professional standards.
                </p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700 space-y-3">
                <div class="size-10 rounded-lg bg-cyan-950 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <h3 class="text-lg font-bold">Affordable Services</h3>
                <p class="text-neutral-400 text-sm">
                  Exceptional healthcare services provided at fair, accessible rates without ever compromising on quality.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-1">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-800">{{ b?.review_rating || '5.0' }} / 5.0</span>
              <span class="text-neutral-400">({{ b?.review_count || 0 }} total reviews)</span>
            </div>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="rev.review_id || idx" 
              class="bg-neutral-50 p-6 rounded-2xl border border-neutral-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200">
                <div class="size-9 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-xs shrink-0">
                  {{ (rev.Name || 'Patient').charAt(0).toUpperCase() }}
                </div>
                <div class="overflow-hidden">
                  <div class="font-semibold text-neutral-900 text-sm truncate">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-400">Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-neutral-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              Plan your visit accordingly. Today is <span class="font-semibold text-neutral-900">{{ todayName || 'today' }}</span>.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200 shadow-xs overflow-hidden">
            <div v-if="b?.open_hours" class="divide-y divide-neutral-200">
              <div 
                v-for="(times, day) in b.open_hours" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': day === todayName }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-neutral-900 font-medium">{{ day }}</span>
                  <span v-if="day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
                </div>
                <div class="text-neutral-600">
                  <template v-if="Array.isArray(times)">
                    <span v-for="(slot, sIdx) in times" :key="sIdx">
                      {{ slot }}{{ sIdx < times.length - 1 ? ' , ' : '' }}
                    </span>
                  </template>
                  <span v-else>{{ times }}</span>
                </div>
              </div>
            </div>
            <div v-else class="p-8 text-center text-neutral-500">
              Hours information is currently unavailable. Please call for details.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="addressString" id="location" class="py-20 sm:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
                Our Location & Contact
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ addressString }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="cleanPhone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-medium">Phone</div>
                    <a :href="phoneUrl" class="font-semibold text-neutral-900 hover:underline">{{ cleanPhone }}</a>
                  </div>
                </div>

                <div v-if="b?.complete_address?.city" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-medium">City / Area</div>
                    <div class="font-semibold text-neutral-900">{{ b.complete_address.borough || b.complete_address.city }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-5 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-2xl overflow-hidden border border-neutral-200 shadow-md bg-neutral-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                  Map preview unavailable
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Questions</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Everything you need to know before your visit.
            </p>
          </div>

          <div class="space-y-4">
            <details class="bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs group">
              <summary class="font-bold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>How can I book an appointment or consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily reach out to us via phone at {{ cleanPhone || 'our listed number' }} or connect with us directly on WhatsApp for prompt appointment scheduling.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs group">
              <summary class="font-bold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open Monday through Saturday with morning and evening sessions. Please check our opening hours section above for precise daily timings.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs group">
              <summary class="font-bold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at {{ addressString }}. You can use the directions button on our site to open exact coordinates in your navigation app.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs group">
              <summary class="font-bold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>Are wheelchair accessibility options available?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Yes, our clinic supports wheelchair accessible seating to ensure comfortable visits for all our patients.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
                We Are Here to Help
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions about our treatments, availability, or need directions? Reach out via phone, WhatsApp, or send us an enquiry using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="cleanPhone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-medium">Direct Phone</div>
                    <a :href="phoneUrl" class="font-semibold text-neutral-900 hover:underline">{{ cleanPhone }}</a>
                  </div>
                </div>

                <div v-if="waUrl" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-message-circle" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-medium">WhatsApp</div>
                    <a :href="waUrl" target="_blank" rel="noopener noreferrer" class="font-semibold text-(--brand-ink) hover:underline">Chat on WhatsApp</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Card -->
            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 shadow-xs">
                <h3 class="text-xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
                <p class="text-neutral-600 text-sm mb-6">
                  Fill out the form below. This form opens your email app with your message ready to send.
                </p>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1">
                      <label for="name" class="block text-xs font-semibold text-neutral-700">Your Name *</label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>

                    <div class="space-y-1">
                      <label for="email" class="block text-xs font-semibold text-neutral-700">Email Address *</label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div class="space-y-1">
                    <label for="phone" class="block text-xs font-semibold text-neutral-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 333 1234567"
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-1">
                    <label for="message" class="block text-xs font-semibold text-neutral-700">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <div v-if="formError" class="p-3 rounded-lg bg-red-50 text-red-700 text-xs font-medium" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-3 rounded-lg bg-emerald-50 text-emerald-800 text-xs font-medium" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at our listed phone or WhatsApp.
                  </div>

                  <button 
                    type="submit" 
                    class="w-full h-11 inline-flex items-center justify-center px-6 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors cursor-pointer"
                  >
                    Open Email & Send Enquiry
                  </button>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="text-white font-bold text-lg flex items-center gap-2">
              <span class="size-7 rounded-md bg-(--brand) text-white flex items-center justify-center font-bold text-xs">
                {{ (b?.title || 'R').charAt(0) }}
              </span>
              <span>{{ b?.title || 'Royal Dental Clinic' }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-md leading-relaxed">
              Committed to providing professional, gentle, and reliable clinical care in a comfortable environment.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-white text-sm font-semibold">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-white text-sm font-semibold">Contact</div>
            <ul class="space-y-2 text-sm">
              <li v-if="cleanPhone"><a :href="phoneUrl" class="hover:text-white transition-colors">{{ cleanPhone }}</a></li>
              <li v-if="addressString" class="text-neutral-400 text-xs leading-relaxed">{{ addressString }}</li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Royal Dental Clinic' }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">Professional healthcare practice.</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="cleanPhone" :href="phoneUrl" class="flex-1 inline-flex items-center justify-center px-4 py-2.5 text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 rounded-xl transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 mr-2 text-neutral-500" />
        Call
      </a>
      <a v-if="waUrl" :href="waUrl" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
        <UIcon name="i-lucide-message-circle" class="size-4 mr-2" />
        WhatsApp
      </a>
      <a v-else href="#contact" class="flex-1 inline-flex items-center justify-center px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
        Enquire
      </a>
    </div>

    <!-- Image Modal Lightbox -->
    <div v-if="activeImageModal" class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4" @click="activeImageModal = null">
      <div class="relative max-w-4xl max-h-[90vh] overflow-hidden rounded-2xl" @click.stop>
        <img :src="activeImageModal" alt="Enlarged gallery view" class="w-full h-auto max-h-[85vh] object-contain" />
        <button @click="activeImageModal = null" class="absolute top-4 right-4 bg-black/60 text-white p-2 rounded-full hover:bg-black">
          <UIcon name="i-lucide-x" class="size-6" />
        </button>
      </div>
    </div>

  </div>
</template>
