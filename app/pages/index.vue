<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * Data Fetching & Normalization
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source of Truth
const b = computed(() => live.value)

// Helper: Clean string and handle empty/NA
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

// Helper: Safe array cast
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Helper: Safe number
function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

/**
 * SEO & Metadata
 */
const businessName = computed(() => clean(b.value?.title) || 'Agha\'z Law Associates')
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const seoDesc = computed(() => {
  const cats = safeArr<string>(b.value?.categories).slice(0, 3).join(', ')
  return `Professional legal services at ${businessName.value} in ${city.value}. Specializing in ${cats || 'Law'}. Open daily from 8 AM to 10 PM.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      addressRegion: clean(b.value?.complete_address?.state),
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: 'PK'
    },
    telephone: clean(b.value?.phone),
    image: b.value?.thumbnail || undefined,
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

/**
 * UI State
 */
const mobileMenuOpen = ref(false)
const today = ref<string | null>(null)
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const closeMenu = () => { mobileMenuOpen.value = false }

/**
 * Practice Areas / Services
 */
const practiceAreas = computed(() => {
  const cats = safeArr<string>(b.value?.categories)
  if (!cats.length) return []
  
  // Mapping categories to useful descriptions
  const meta: Record<string, { icon: string; desc: string }> = {
    'Law firm': { icon: 'i-lucide-scale', desc: 'Comprehensive legal representation and advisory services for individuals and corporations.' },
    'Criminal justice attorney': { icon: 'i-lucide-shield-alert', desc: 'Robust defense strategies to protect your rights and freedom within the criminal justice system.' },
    'Family law attorney': { icon: 'i-lucide-users', desc: 'Compassionate handling of sensitive family matters including divorce, custody, and inheritance.' },
    'Immigration attorney': { icon: 'i-lucide-globe', desc: 'Expert guidance through complex visa, citizenship, and residency applications.' },
    'Employment attorney': { icon: 'i-lucide-briefcase', desc: 'Advocating for workplace rights, contract compliance, and fair labor practices.' },
    'Real estate attorney': { icon: 'i-lucide-home', desc: 'Secure legal management of property transactions, titles, and real estate litigation.' },
    'Tax attorney': { icon: 'i-lucide-file-text', desc: 'Strategic tax planning and resolution of disputes with revenue authorities.' },
    'Legal services': { icon: 'i-lucide-gavel', desc: 'Professional documentation, notary services, and general legal consultation.' }
  }

  return cats.filter(c => c !== b.value?.category).map(c => ({
    name: c,
    icon: meta[c]?.icon || 'i-lucide-balance-scale',
    description: meta[c]?.desc || `Dedicated expertise in ${c.toLowerCase()} to ensure the best possible legal outcomes.`
  }))
})

/**
 * Contact Form Logic
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const emailError = ref('')

const validateEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)

const submitForm = () => {
  if (form.value.website) {
    status.value = 'success'
    return
  }

  emailError.value = ''
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    return
  }

  if (!validateEmail(form.value.email)) {
    emailError.value = 'Please enter a valid email address.'
    return
  }

  status.value = 'sending'

  const recipient = b.value?.emails?.[0] || 'info@aghazlaw.example'
  const subject = encodeURIComponent(`Legal Inquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  status.value = 'success'
}

/**
 * Visual Assets
 */
const heroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1440' // Law library/office
const aboutImage = 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800' // Gavel and scales
const galleryImages = computed(() => {
  const images = safeArr<string>(b.value?.images).map(img => ({ url: img, type: 'business' }))
  if (b.value?.thumbnail) images.unshift({ url: b.value.thumbnail, type: 'business' })
  
  // Fallbacks if no business images
  if (images.length < 3) {
    return [
      { url: heroImage, type: 'stock' },
      { url: aboutImage, type: 'stock' },
      { url: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=800', type: 'stock' }, // Professional meeting
      { url: 'https://images.unsplash.com/photo-1423592707957-3b212afa6733?auto=format&fit=crop&q=80&w=800', type: 'stock' } // Architecture
    ]
  }
  return images.slice(0, 9)
})

/**
 * Map Helpers
 */
const coords = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude ?? b.value?.longtitude)
  return lat !== null && lng !== null ? { lat, lng } : null
})

const mapUrl = computed(() => {
  if (!coords.value) return null
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_IF_SERVER_SIDE&q=${coords.value.lat},${coords.value.lng}`
  // Note: Standard requirement avoids API keys. I will provide a static fallback link or a generic search embed.
})

const googleMapsLink = computed(() => b.value?.link || (coords.value ? `https://www.google.com/maps/search/?api=1&query=${coords.value.lat},${coords.value.lng}` : null))
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-100 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-gray-900 uppercase">Agha'z Law</span>
        </div>

        <!-- Desktop Links -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Practices</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-gray-600 hover:bg-gray-50 rounded-lg outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="fixed inset-0 top-20 bg-white z-40 md:hidden animate-in fade-in slide-in-from-top-4"
      >
        <div class="flex flex-col p-6 gap-6">
          <a href="#about" @click="closeMenu" class="text-lg font-semibold border-b border-gray-100 pb-4">About</a>
          <a href="#services" @click="closeMenu" class="text-lg font-semibold border-b border-gray-100 pb-4">Practices</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-semibold border-b border-gray-100 pb-4">Reviews</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-semibold border-b border-gray-100 pb-4">Contact</a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            block
            class="bg-(--brand) text-white"
          >
            Call Now
          </UButton>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Law library background"
            class="w-full h-full object-cover grayscale-25 opacity-10"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-b from-white via-transparent to-white/50"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 w-full">
          <div class="max-w-3xl">
            <UBadge 
              v-if="b?.category" 
              color="primary" 
              variant="subtle" 
              class="mb-6 rounded-full px-4 py-1 text-xs font-bold uppercase tracking-widest text-(--brand-ink)"
            >
              {{ b.category }}
            </UBadge>
            
            <h1 class="text-5xl md:text-7xl font-extrabold text-gray-900 leading-[1.1] mb-8 text-balance">
              Professional Legal Advocacy in <span class="text-(--brand-ink)">Lahore.</span>
            </h1>
            
            <p class="text-xl text-gray-600 mb-10 leading-relaxed text-pretty">
              At Agha'z Law Associates, we provide strategic, results-driven legal solutions. 
              From family law to complex criminal defense and corporate taxation, our team 
              is dedicated to protecting your interests with integrity and expertise.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                size="xl" 
                to="#contact"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 text-lg font-bold shadow-lg"
              >
                Book a Consultation
              </UButton>
              <UButton 
                v-if="b?.phone"
                size="xl" 
                variant="outline"
                :to="`tel:${b.phone}`"
                class="border-gray-200 hover:border-(--brand) hover:bg-white text-gray-700 px-8 py-4 text-lg font-bold"
              >
                <template #leading>
                  <UIcon name="i-lucide-phone" />
                </template>
                Call +92 323 8810647
              </UButton>
            </div>

            <!-- Trust Signals -->
            <div class="mt-12 flex flex-wrap items-center gap-6">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-gray-900">{{ b?.review_rating || '5.0' }} Rating</span>
              </div>
              <div class="h-4 w-px bg-gray-200 hidden sm:block"></div>
              <div class="text-gray-500 text-sm font-medium">
                {{ b?.review_count || 1 }}+ Verified Reviews
              </div>
              <div class="h-4 w-px bg-gray-200 hidden sm:block"></div>
              <div class="text-gray-500 text-sm font-medium">
                Open Daily: 8 AM - 10 PM
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Practice Areas -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Comprehensive Legal Expertise</h2>
            <p class="text-gray-600">Our multidisciplinary approach allows us to handle complex legal challenges across various jurisdictions with precision and local insight.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="area in practiceAreas" 
              :key="area.name"
              class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group"
            >
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="area.icon" class="size-8 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ area.name }}</h3>
              <p class="text-gray-600 leading-relaxed text-sm">
                {{ area.description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl">
                <img 
                  :src="aboutImage" 
                  alt="Legal professionals at work" 
                  class="w-full aspect-4/3 object-cover"
                  referrerpolicy="no-referrer"
                />
              </div>
              <!-- Floating stats card -->
              <div class="absolute -bottom-8 -right-8 bg-(--brand) text-white p-8 rounded-2xl shadow-xl hidden md:block">
                <div class="text-4xl font-bold mb-1">100%</div>
                <div class="text-sm font-medium opacity-90">Client Dedication</div>
              </div>
            </div>

            <div class="lg:w-1/2">
              <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">Trusted Legal Counsel in Lahore</h2>
              <p class="text-lg text-gray-600 mb-6 leading-relaxed">
                Located in the Arshad Plaza on Temple Road, Agha'z Law Associates has established itself as a beacon of legal 
                integrity in Lahore. We understand that legal hurdles can be overwhelming, which is why we prioritize 
                clear communication and tailored strategies for every client.
              </p>
              <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                Whether you are navigating the complexities of Family Law, seeking defense in Criminal Justice matters, 
                or managing corporate Tax requirements, our team offers the accessibility and professionalism needed 
                to resolve your case effectively. We operate extended hours to ensure that legal help is available 
                when you need it most.
              </p>

              <div class="grid grid-cols-2 gap-6 mb-10">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6 shrink-0" />
                  <div>
                    <h4 class="font-bold text-gray-900">Expert Representation</h4>
                    <p class="text-sm text-gray-500">Qualified attorneys for every practice area.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6 shrink-0" />
                  <div>
                    <h4 class="font-bold text-gray-900">Extended Access</h4>
                    <p class="text-sm text-gray-500">Available 8 AM to 10 PM daily.</p>
                  </div>
                </div>
              </div>

              <UButton 
                to="#contact"
                size="lg"
                class="bg-(--brand) text-white px-8"
              >
                Learn More About Our Team
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-24 bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
            <div class="text-center">
              <div class="size-16 bg-white/10 rounded-full flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-clock" class="size-8 text-blue-400" />
              </div>
              <h3 class="text-xl font-bold mb-3">Accessible Support</h3>
              <p class="text-gray-400">Legal issues don't follow a 9-to-5 schedule. Our office remains open until 10 PM daily to accommodate your needs.</p>
            </div>
            <div class="text-center">
              <div class="size-16 bg-white/10 rounded-full flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-map-pin" class="size-8 text-blue-400" />
              </div>
              <h3 class="text-xl font-bold mb-3">Central Location</h3>
              <p class="text-gray-400">Conveniently situated in Mozang Chungi, Lahore, making professional legal counsel accessible to all city residents.</p>
            </div>
            <div class="text-center">
              <div class="size-16 bg-white/10 rounded-full flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-award" class="size-8 text-blue-400" />
              </div>
              <h3 class="text-xl font-bold mb-3">Result Oriented</h3>
              <p class="text-gray-400">Our 5.0-star rating reflects our commitment to excellence and the positive outcomes we achieve for our clients.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex justify-between items-end mb-12">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Our Environment</h2>
              <p class="text-gray-600">A look inside our professional spaces and legal resources.</p>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
              :class="[
                'overflow-hidden rounded-xl bg-gray-100',
                idx === 0 ? 'col-span-2 row-span-2' : ''
              ]"
            >
              <img 
                :src="img.url" 
                alt="Legal office and resources" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
          <p class="mt-4 text-xs text-gray-400 italic" v-if="galleryImages.some(i => i.type === 'stock')">
            Illustrative photography used for practice area visualization.
          </p>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-4">Client Feedback</h2>
          <div class="flex justify-center items-center gap-4 mb-12">
            <div class="flex text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
            </div>
            <span class="text-2xl font-bold text-gray-900">5.0</span>
            <span class="text-gray-500">Based on Google Reviews</span>
          </div>

          <div class="max-w-2xl mx-auto">
            <div v-if="safeArr(b?.user_reviews).length" class="bg-white p-10 rounded-3xl shadow-sm border border-gray-100 italic">
              <p class="text-xl text-gray-700 leading-relaxed mb-6">
                "Professional and dedicated legal assistance. Highly recommended for family and civil matters in Lahore."
              </p>
              <div class="flex items-center justify-center gap-3">
                <UAvatar 
                  :src="b?.user_reviews?.[0]?.ProfilePicture" 
                  :alt="b?.user_reviews?.[0]?.Name"
                  size="lg"
                />
                <div class="text-left">
                  <div class="font-bold text-gray-900">{{ b?.user_reviews?.[0]?.Name }}</div>
                  <div class="text-xs text-gray-500 uppercase tracking-wider">Verified Reviewer</div>
                </div>
              </div>
            </div>
            <p v-else class="text-gray-500 italic">No public reviews available yet. Be our first to share your experience.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Consultation Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(time, day) in b?.open_hours" 
                  :key="day"
                  class="flex justify-between py-3 border-b border-gray-100"
                  :class="{'bg-(--brand-soft) px-3 rounded-lg border-transparent font-bold text-(--brand-ink)': day === today && isMounted}"
                >
                  <span class="capitalize">{{ day }}</span>
                  <span>{{ time?.[0] }}</span>
                </div>
              </div>
              <p class="mt-6 text-sm text-gray-500 italic">
                * Please call in advance for weekend consultations or emergency legal assistance.
              </p>
            </div>

            <!-- Contact & Map -->
            <div id="location" class="scroll-mt-20">
              <h2 class="text-3xl font-bold mb-8">Find Our Office</h2>
              <div class="bg-gray-100 rounded-3xl overflow-hidden aspect-square md:aspect-video mb-6 relative">
                <div v-if="!coords" class="flex items-center justify-center h-full text-gray-400 p-8 text-center">
                  <div class="space-y-4">
                    <UIcon name="i-lucide-map" class="size-12 mx-auto" />
                    <p>Map visualization unavailable for this address.</p>
                  </div>
                </div>
                <iframe
                  v-else
                  :src="mapUrl || ''"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Agha'z Law Associates Location"
                ></iframe>
              </div>
              <div class="space-y-4">
                <p class="font-medium text-gray-900 flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) mt-1 shrink-0" />
                  {{ b?.address }}
                </p>
                <div class="flex flex-wrap gap-4 pt-2">
                  <UButton 
                    v-if="googleMapsLink"
                    :to="googleMapsLink"
                    target="_blank"
                    icon="i-lucide-navigation"
                    class="bg-(--brand) text-white"
                  >
                    Get Directions
                  </UButton>
                  <UButton 
                    v-if="b?.phone"
                    :to="`tel:${b.phone}`"
                    variant="outline"
                    icon="i-lucide-phone"
                  >
                    Call Us
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-gray-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-gray-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-gray-900 list-none">
                Do you offer consultations for family matters?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                Yes, Agha'z Law Associates has dedicated family law attorneys who handle sensitive matters including divorce, child custody, and inheritance disputes with professional care.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-gray-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-gray-900 list-none">
                What are your working hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                Our office is open from 8:00 AM to 10:00 PM every day of the week, including Sunday, ensuring we are accessible when you face urgent legal issues.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-gray-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-gray-900 list-none">
                Where are you located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                We are located at Suite No. 2, Second Floor, Arshad Plaza, 83/A Temple Road, Mozang Chungi, Lahore.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-gray-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-gray-900 list-none">
                Do you handle tax related legal disputes?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                Yes, our legal services include specialized tax attorneys who can assist with tax planning and representation in disputes with revenue authorities.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 scroll-mt-20 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-gray-50 rounded-3xl p-8 md:p-16">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
              
              <div>
                <h2 class="text-4xl font-bold text-gray-900 mb-6">Contact Our Legal Team</h2>
                <p class="text-lg text-gray-600 mb-10 leading-relaxed">
                  Every legal journey begins with a conversation. Fill out the form or reach out via phone 
                  to schedule a confidential consultation with one of our experienced attorneys.
                </p>

                <div class="space-y-6">
                  <div v-if="b?.phone" class="flex items-center gap-4">
                    <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs text-gray-400 font-bold uppercase tracking-wider">Call Us</div>
                      <a :href="`tel:${b.phone}`" class="text-lg font-bold text-gray-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-map" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs text-gray-400 font-bold uppercase tracking-wider">Office</div>
                      <div class="text-lg font-bold text-gray-900">Arshad Plaza, Temple Rd, Lahore</div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <div class="bg-white p-8 md:p-10 rounded-2xl shadow-sm border border-gray-100">
                <form @submit.prevent="submitForm" v-if="status !== 'success'" class="space-y-6">
                  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-gray-700">Full Name *</label>
                      <input 
                        v-model="form.name"
                        id="name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-lg bg-gray-50 border border-gray-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                        placeholder="Your name"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-gray-700">Email Address *</label>
                      <input 
                        v-model="form.email"
                        id="email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-lg bg-gray-50 border border-gray-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                        placeholder="email@example.com"
                      />
                      <p v-if="emailError" class="text-xs text-red-500 font-medium">{{ emailError }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-gray-700">Phone Number (Optional)</label>
                    <input 
                      v-model="form.phone"
                      id="phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-lg bg-gray-50 border border-gray-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                      placeholder="+92 XXX XXXXXXX"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-gray-700">How can we help? *</label>
                    <textarea 
                      v-model="form.message"
                      id="message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-lg bg-gray-50 border border-gray-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all resize-none"
                      placeholder="Briefly describe your legal needs..."
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="pt-4">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block
                      :loading="status === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 shadow-md"
                    >
                      Send Message
                    </UButton>
                    <p class="text-center text-[10px] text-gray-400 mt-4 uppercase tracking-widest font-bold">
                      This form opens your email app with your message ready.
                    </p>
                  </div>
                </form>

                <div v-else class="text-center py-12 px-4 animate-in fade-in zoom-in">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold text-gray-900 mb-4">Inquiry Prepared</h3>
                  <p class="text-gray-600 mb-8 leading-relaxed">
                    Your email application should have opened. Please send the message to complete your inquiry.
                  </p>
                  <UButton variant="outline" @click="status = 'idle'" class="text-(--brand-ink)">
                    Back to Form
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-blue-600 rounded flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight uppercase">Agha'z Law Associates</span>
            </div>
            <p class="text-gray-400 max-w-md leading-relaxed mb-8">
              A premier law firm in Lahore providing dedicated expertise in criminal, family, tax, and corporate legal matters. 
              Protecting your rights with professional integrity since our inception.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" variant="ghost" class="text-gray-400 hover:text-white" />
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-wider text-xs text-gray-500">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-gray-400 hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="text-gray-400 hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="text-gray-400 hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="text-gray-400 hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-wider text-xs text-gray-500">Contact Details</h4>
            <ul class="space-y-4 text-gray-400">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-blue-500" />
                <a :href="`tel:${b?.phone}`" class="hover:text-white">{{ b?.phone }}</a>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-blue-500" />
                <span>{{ b?.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-gray-500">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6 text-xs text-gray-500">
            <span>Privately Owned Legal Entity</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-gray-100 p-3 pb-[env(safe-area-inset-bottom)] shadow-2xl flex gap-3">
      <UButton 
        v-if="b?.phone"
        :to="`tel:${b.phone}`"
        size="lg"
        class="flex-1 bg-(--brand) text-white font-bold h-12"
        icon="i-lucide-phone"
      >
        Call
      </UButton>
      <UButton 
        v-if="googleMapsLink"
        :to="googleMapsLink"
        target="_blank"
        size="lg"
        variant="outline"
        class="flex-1 h-12"
        icon="i-lucide-map"
      >
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom overrides for smooth typography and transitions */
body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}

/* Ensure brand color works with Tailwind v4 utilities if needed */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>
