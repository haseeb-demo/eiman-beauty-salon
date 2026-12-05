<script setup lang="ts">
/**
 * Eiman Beauty Salon - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. DATA FETCHING & NORMALIZATION
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || {
  title: 'Eiman Beauty Salon',
  category: 'Beauty Salon',
  address: 'G-9 Markaz, Islamabad, Pakistan',
  phone: '+92 336 6779977',
  review_rating: 4.8,
  review_count: 198,
  timezone: 'Asia/Karachi'
})

// Helpers for null safety and cleaning
const cleanStr = (v: any) => typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
const hasValue = (v: any) => !!cleanStr(v)

const phoneRaw = computed(() => b.value?.phone || '')
const phoneDisplay = computed(() => cleanStr(b.value?.phone) || 'Contact Us')
const phoneLink = computed(() => `tel:${phoneRaw.value.replace(/\s+/g, '')}`)

const addressDisplay = computed(() => cleanStr(b.value?.address) || '')
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude || b.value?.lat
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressDisplay.value)}`
})

// 2. SEO & METADATA
const pageTitle = computed(() => `${b.value?.title || 'Eiman Beauty Salon'} | Professional Beauty & Bridal Services in ${city.value}`)
const pageDesc = computed(() => {
  const base = `Experience premium bridal makeup, hydra facials, and hair styling at ${b.value?.title || 'Eiman Beauty Salon'}.`
  return `${base} Highly rated (${b.value?.review_rating || '4.8'}/5) beauty destination in ${city.value}.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// MANDATORY OG IMAGES
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// SCHEMA.ORG
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Eiman Beauty Salon',
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$',
    image: [b.value?.thumbnail].filter(Boolean) as string[]
  })
])

// 3. UI STATE
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Navigation Links
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' },
]

// 4. SERVICES (Derived from reviewer feedback as 'about' is null)
const services = [
  { name: 'Bridal & Party Makeup', desc: 'Expert makeup services for weddings and special occasions, highly praised by our clients.', icon: 'i-lucide-sparkles' },
  { name: 'Hydra Facial', desc: 'Deep cleansing and skin rejuvenation treatments for a healthy, glowing complexion.', icon: 'i-lucide-droplets' },
  { name: 'Hair Highlights & Cutting', desc: 'Modern hair styling, cutting, and professional color highlights.', icon: 'i-lucide-scissors' },
  { name: 'Full Body Waxing', desc: 'Hygienic and professional waxing services for smooth, clean skin.', icon: 'i-lucide-smile' },
  { name: 'Botox Treatments', desc: 'Professional skin care procedures performed by our experienced staff.', icon: 'i-lucide-shield-check' }
]

// 5. REVIEWS
const displayReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews
    .filter(r => hasValue(r?.Description || r?.text_original))
    .slice(0, 6)
})

// 6. CONTACT FORM LOGIC
const handleContact = () => {
  if (form.website) { // Honeypot
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Eiman Beauty Salon Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoLink = `mailto:${b.value?.phone ? '' : 'info@eimanbeauty.com'}?subject=${subject}&body=${body}`
  // Since no email is provided in JSON, we use a placeholder or leave blank if we want the user to fill it. 
  // Given prompt instructions, we use the business's actual email if available. If not, we prioritize direct info.
  
  window.location.href = `mailto:?to=${encodeURIComponent(b.value?.emails?.[0] || '')}&subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// 7. KEYBOARD NAVIGATION
const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape') closeMenu()
}
onMounted(() => window.addEventListener('keydown', handleEsc))
onUnmounted(() => window.removeEventListener('keydown', handleEsc))
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased" 
       style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fdf2f8; --brand-ink: #831843;">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl sm:text-2xl font-bold tracking-tight text-(--brand-ink)">
            {{ b?.title || 'Eiman Beauty' }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="phoneLink" color="pink" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) px-6 py-2.5 rounded-full font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" 
                class="md:hidden p-2 text-slate-600 focus:outline-none"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu"
                aria-label="Toggle navigation">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="closeMenu"
             class="text-lg font-medium p-2 text-slate-700 hover:bg-(--brand-soft) rounded-lg transition-colors">
            {{ link.name }}
          </a>
          <div class="pt-2">
            <UButton :to="phoneLink" block color="pink" size="xl" class="bg-(--brand) rounded-xl font-bold">
              Call {{ phoneDisplay }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-slate-50 min-h-[80dvh] flex items-center">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-24 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
              {{ b?.review_rating || '4.8' }} Rating in {{ city }}
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
              Expert Beauty & <span class="text-(--brand)">Bridal Services</span> for Every Occasion
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty">
              Discover the perfect blend of professional care and economical rates at {{ b?.title }}. Specialized in bridal makeup, hydra facials, and hygienic skin care.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
              <UButton :to="phoneLink" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-2xl shadow-lg shadow-pink-200 text-lg font-bold group">
                Book an Appointment
                <UIcon name="i-lucide-arrow-right" class="ml-2 transition-transform group-hover:translate-x-1" />
              </UButton>
              <UButton href="#services" variant="ghost" color="gray" size="xl" class="px-8 py-4 font-semibold text-slate-700">
                View Services
              </UButton>
            </div>
          </div>

          <div class="relative lg:h-[600px] flex items-center justify-center">
            <!-- Decorative circle -->
            <div class="absolute inset-0 bg-linear-to-tr from-pink-100 to-transparent rounded-full blur-3xl opacity-60"></div>
            
            <div class="relative rounded-3xl overflow-hidden shadow-2xl rotate-1 group transition-transform hover:rotate-0 duration-700">
              <img v-if="b?.thumbnail" 
                   :src="b.thumbnail" 
                   :alt="b.title"
                   referrerpolicy="no-referrer"
                   decoding="async"
                   fetchpriority="high"
                   class="w-full h-full object-cover aspect-[4/5] sm:aspect-auto sm:max-h-[500px]" />
              <div v-else class="w-full h-[400px] bg-linear-to-br from-slate-200 to-slate-100 flex items-center justify-center">
                <UIcon name="i-lucide-image" class="size-16 text-slate-300" />
              </div>
              
              <!-- Floating Highlight Card -->
              <div class="absolute bottom-6 left-6 right-6 p-4 bg-white/90 backdrop-blur-sm rounded-2xl border border-white/50 shadow-lg flex items-center gap-4">
                <div class="size-12 bg-(--brand) rounded-xl flex items-center justify-center text-white">
                  <UIcon name="i-lucide-check-circle" class="size-6" />
                </div>
                <div>
                  <p class="text-xs font-bold text-slate-500 uppercase tracking-wide">Client Satisfaction</p>
                  <p class="text-sm font-bold text-slate-900">Highly Recommended Professional Staff</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-white py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="stat in [
              { label: 'Rating', val: `${b?.review_rating || '4.8'}/5.0`, icon: 'i-lucide-star' },
              { label: 'Reviews', val: b?.review_count || '190+', icon: 'i-lucide-users' },
              { label: 'Experience', val: 'Professional', icon: 'i-lucide-award' },
              { label: 'Location', val: city, icon: 'i-lucide-map-pin' }
            ]" :key="stat.label" class="text-center space-y-1">
              <UIcon :name="stat.icon" class="size-6 text-(--brand) mb-2 mx-auto" />
              <p class="text-2xl font-black text-slate-900">{{ stat.val }}</p>
              <p class="text-sm font-medium text-slate-500">{{ stat.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-base font-bold text-(--brand) uppercase tracking-widest mb-4">Our Services</h2>
            <h3 class="text-3xl sm:text-5xl font-black text-slate-900 tracking-tight leading-tight">
              Premium Beauty Treatments at Economical Rates
            </h3>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" 
                 class="p-8 bg-slate-50 rounded-3xl hover:bg-white hover:shadow-xl hover:-translate-y-1 transition-all duration-300 border border-transparent hover:border-pink-100">
              <div class="size-14 bg-white rounded-2xl shadow-sm flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-7 text-(--brand)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-(--brand)/10 blur-3xl rounded-full"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <h2 class="text-4xl sm:text-5xl font-black leading-tight">
                Your Trusted Beauty <br />
                Partner in <span class="text-(--brand)">Islamabad</span>
              </h2>
              <p class="text-lg text-slate-300 leading-relaxed">
                Located in G-9 Markaz, {{ b?.title }} has built a reputation for excellence, hygiene, and affordability. Our clients frequently highlight our friendly environment and professional approach to skin and hair care.
              </p>
              <ul class="space-y-4">
                <li v-for="item in ['Hygienic and Clean Environment', 'Professional & Helpful Staff', 'Specialize in Bridal Transformations', 'Affordable & Transparent Pricing']" 
                    :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" />
                  <span class="text-lg font-medium text-slate-200">{{ item }}</span>
                </li>
              </ul>
              <div class="pt-4">
                <UButton :to="phoneLink" size="xl" class="bg-(--brand) px-8 py-4 rounded-xl font-bold">
                  Contact Us Today
                </UButton>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-3xl bg-slate-800 flex items-center justify-center p-8 text-center group">
                  <div class="transition-transform group-hover:scale-110">
                    <p class="text-4xl font-black text-(--brand)">190+</p>
                    <p class="text-sm font-bold text-slate-400 mt-2 uppercase tracking-widest">Happy Clients</p>
                  </div>
                </div>
                <div class="aspect-[3/4] rounded-3xl bg-slate-800 overflow-hidden">
                  <div class="w-full h-full bg-linear-to-br from-slate-700 to-slate-800 flex items-center justify-center">
                    <UIcon name="i-lucide-palette" class="size-12 text-slate-600" />
                  </div>
                </div>
              </div>
              <div class="space-y-4 pt-12">
                <div class="aspect-[3/4] rounded-3xl bg-slate-800 overflow-hidden">
                  <div class="w-full h-full bg-linear-to-br from-slate-700 to-slate-800 flex items-center justify-center">
                    <UIcon name="i-lucide-sparkles" class="size-12 text-slate-600" />
                  </div>
                </div>
                <div class="aspect-square rounded-3xl bg-(--brand) flex items-center justify-center p-8 text-center">
                  <div>
                    <p class="text-4xl font-black text-white">4.8</p>
                    <p class="text-sm font-bold text-pink-100 mt-2 uppercase tracking-widest">Star Rating</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-(--brand) uppercase tracking-widest mb-4">Testimonials</h2>
              <h3 class="text-3xl sm:text-5xl font-black text-slate-900 leading-tight">What Our Clients Say</h3>
            </div>
            <div class="flex items-center gap-4 p-6 bg-slate-50 rounded-3xl">
              <div class="text-center">
                <p class="text-3xl font-black text-slate-900 leading-none">{{ b?.review_rating || '4.8' }}</p>
                <div class="flex text-amber-400 mt-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="w-px h-12 bg-slate-200"></div>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-wide">Based on {{ b?.review_count || '198' }} Google Reviews</p>
            </div>
          </div>

          <div v-if="displayReviews.length" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in displayReviews" :key="review.review_id" 
                 class="p-8 bg-slate-50 rounded-3xl border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500 font-medium">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <p class="text-slate-700 leading-relaxed italic line-clamp-4">"{{ review.Description || review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- OPEN HOURS & LOCATION -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Business Info & Hours -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h3 class="text-3xl font-black text-slate-900 tracking-tight">Visit Us</h3>
                <div class="flex gap-4 items-start">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 text-lg">Address</p>
                    <p class="text-slate-600 leading-relaxed">{{ addressDisplay }}</p>
                    <UButton :href="googleMapsUrl" target="_blank" variant="link" class="p-0 text-(--brand) font-bold mt-2">
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div class="flex gap-4 items-start">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 text-lg">Phone</p>
                    <p class="text-slate-600">{{ phoneDisplay }}</p>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div v-if="b?.open_hours" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
                <h4 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  Opening Hours
                </h4>
                <div class="space-y-3">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                       class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                       :class="{ 'text-(--brand) font-black': day === todayDay }">
                    <span class="text-sm font-bold uppercase tracking-wide">{{ day }}</span>
                    <span class="text-sm font-medium">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="h-full min-h-[400px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner border border-slate-200 relative">
              <iframe 
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY_IF_NEEDED&q=${b.latitude},${b.longitude || b.longtitude}`"
                class="absolute inset-0 w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center p-12 text-center">
                <div class="space-y-4">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-400 mx-auto" />
                  <p class="text-slate-500 font-bold">Map view unavailable. Click "Get Directions" above to find us.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM SECTION -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[3rem] p-8 md:p-16 grid lg:grid-cols-2 gap-16 items-start overflow-hidden relative">
            <!-- Background Decoration -->
            <div class="absolute -bottom-24 -left-24 size-96 bg-(--brand)/20 blur-3xl rounded-full"></div>
            
            <div class="relative z-10">
              <h2 class="text-base font-bold text-(--brand) uppercase tracking-widest mb-6">Contact Us</h2>
              <h3 class="text-4xl sm:text-6xl font-black text-white leading-tight mb-8">
                Ready for a <br />Makeover?
              </h3>
              <p class="text-lg text-slate-300 leading-relaxed mb-8">
                Send us a message and we'll help you find the best time for your appointment. We specialize in bridal bookings and personalized beauty treatments.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-center gap-4 text-slate-300">
                  <div class="size-10 bg-slate-800 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-message-circle" class="size-5" />
                  </div>
                  <p class="text-lg font-medium">Professional Consultation</p>
                </div>
                <div class="flex items-center gap-4 text-slate-300">
                  <div class="size-10 bg-slate-800 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-5" />
                  </div>
                  <p class="text-lg font-medium">Hassle-free Booking</p>
                </div>
              </div>
            </div>

            <div class="relative z-10 bg-white p-8 md:p-10 rounded-[2rem] shadow-2xl">
              <form v-if="contactStatus !== 'success'" @submit.prevent="handleContact" class="space-y-5">
                <!-- HONEYPOT -->
                <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />

                <div>
                  <label for="name" class="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Full Name</label>
                  <input id="name" v-model="form.name" required type="text" maxlength="100"
                         class="w-full px-4 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                         placeholder="Jane Doe" />
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Email</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                           placeholder="jane@example.com" />
                  </div>
                  <div>
                    <label for="phone" class="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Phone (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                           placeholder="+92..." />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Message</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full px-4 py-3 bg-slate-50 border border-slate-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all resize-none"
                            placeholder="How can we help you?"></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" 
                          :disabled="contactStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-70 text-white font-bold py-4 rounded-xl shadow-lg transition-all flex items-center justify-center gap-2 group">
                    <span v-if="contactStatus === 'sending'">Opening Email App...</span>
                    <span v-else>Send Enquiry</span>
                    <UIcon v-if="contactStatus !== 'sending'" name="i-lucide-send" class="size-4 group-hover:translate-x-1 group-hover:-translate-y-1 transition-transform" />
                  </button>
                  <p class="mt-4 text-center text-xs text-slate-400 font-medium">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

              <div v-else class="text-center py-12 space-y-6">
                <div class="size-20 bg-(--brand-soft) text-(--brand) rounded-full flex items-center justify-center mx-auto mb-4">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <h4 class="text-2xl font-black text-slate-900">Enquiry Prepared!</h4>
                <p class="text-slate-600 leading-relaxed">
                  Your email app should have opened. If it did not, please contact us directly at <br />
                  <a :href="phoneLink" class="font-bold text-(--brand)">{{ phoneDisplay }}</a>.
                </p>
                <UButton variant="ghost" color="gray" @click="contactStatus = 'idle'" class="font-bold">
                  Send another message
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-100 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-6">
            <p class="text-2xl font-black text-(--brand-ink)">{{ b?.title || 'Eiman Beauty' }}</p>
            <p class="text-sm text-slate-500 leading-relaxed text-pretty">
              Premium Beauty & Bridal Salon located in the heart of Islamabad. Dedicated to providing professional services with care and quality.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 bg-slate-50 rounded-lg flex items-center justify-center text-slate-400 hover:text-(--brand) transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <p class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Quick Links</p>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm font-medium text-slate-500 hover:text-(--brand) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <p class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Contact</p>
            <ul class="space-y-4">
              <li class="flex gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ phoneDisplay }}
              </li>
              <li class="flex gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                {{ addressDisplay }}
              </li>
            </ul>
          </div>

          <div>
            <p class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Today's Hours</p>
            <div v-if="todayDay && b?.open_hours?.[todayDay]" class="p-4 bg-slate-50 rounded-xl border border-slate-100">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-wide">{{ todayDay }}</p>
              <p class="text-lg font-black text-slate-900 mt-1">{{ Array.isArray(b.open_hours[todayDay]) ? b.open_hours[todayDay][0] : 'Closed' }}</p>
            </div>
            <p v-else class="text-sm text-slate-500">Check our full schedule in the Visit Us section.</p>
          </div>
        </div>
        
        <div class="pt-12 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-400 font-medium">
            &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
          </p>
          <div class="flex gap-8">
            <span class="text-xs font-bold text-slate-300 uppercase tracking-widest">Islamabad Beauty Scene</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 shadow-[0_-8px_30px_rgb(0,0,0,0.12)] p-4 pb-[env(safe-area-inset-bottom,1rem)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <UButton :to="phoneLink" block size="xl" class="flex-1 bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold h-14">
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call
        </UButton>
        <UButton :href="googleMapsUrl" target="_blank" variant="solid" color="white" block size="xl" class="flex-1 border-slate-200 rounded-xl font-bold h-14 text-slate-700 shadow-sm">
          <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for use with bg-(--brand) syntax */
:root {
  --brand: #be185d;
  --brand-dark: #9d174d;
  --brand-soft: #fdf2f8;
  --brand-ink: #831843;
}

/* Base scroll behavior */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Ensure no horizontal overflow */
body {
  overflow-x: hidden;
  width: 100%;
}
</style>
