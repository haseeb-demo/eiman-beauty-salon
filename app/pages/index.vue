<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Eiman Beauty Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Flat no 5, First floor, Eiman Beauty Salon, Green plaza, near embalish bekrs, G-9 Markaz G 9 Markaz G-9, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "G-9 Markaz",
    street: "Flat no 5, First floor, Green plaza, near embalish bekrs",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 336 6779977",
  review_count: 198,
  review_rating: 4.8,
  reviews_per_rating: { "1": 6, "2": 2, "3": 2, "4": 2, "5": 186 },
  latitude: 33.6902874,
  longitude: 73.0329422,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdzknHnfk9-BqXffiof8D1LMeFWpQKp3HHNoUhyRqZxNs_sUICMoKmwrPBfM-Kx3t89izuJt3BJC6yPu6X9G70siIr1vtrigtcYGFyc5RtjMhrX6GnXUrvzSxLhCRdVMwzSehrB=w1200-h630-k-no",
  open_hours: {
    "Monday": ["10:30 AM–8 PM"],
    "Tuesday": ["10:30 AM–8 PM"],
    "Wednesday": ["10:30 AM–8 PM"],
    "Thursday": ["10:30 AM–8 PM"],
    "Friday": ["10:30 AM–8 PM"],
    "Saturday": ["10:30 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  user_reviews: [
    {
      Name: "Beast editor",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIGZKbxyTS6FNSUK60OSoYGoZf1KnifV1RW-VSlDCjHf0P6PA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "You did a wonderful job with our bridal makeup. We are highly satisfied with your work. Inshallah, we will book you again next time.\"",
      published_at: "2026-07-10T04:35:56.597737Z"
    },
    {
      Name: "Waqas Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJKbdzke--D2Ev6GjgIVq6H_8jP8TLafYOcLGujzRfmfFLtrQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had done my Botox and full body wax from their salon ,they have a very professional staff ,clean environment,hygienic ....recommended from my side.",
      published_at: "2026-08-06T14:45:48.164305Z"
    },
    {
      Name: "M",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ-plQqbUV6ihE7DkBNsL-Lj2RWjsavYvQxk1O_z09WYrGqClYv=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Best services are being provided on economical rates, iam very happy with my haircut and hightlighfs and owner is nice and cooperative, inshaa Allah never disap point you .",
      published_at: "2026-06-13T15:53:48.642569Z"
    },
    {
      Name: "Zyrox Editor",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV1WqOsjgowcrEq-U8y-tNkhEAEYK7XbA9Sw9Uh7KB3gZ4FY5k=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service at Eiman Beauty Salon . The staff is friendly, professional, and the results are always beautiful. Highly recommended.",
      published_at: "2026-08-03T08:17:08.911299Z"
    },
    {
      Name: "Huma Nayab",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLBu5xLTGW_eyGduukrI0zh6IWDyfmK1fwgySzk37CdEiNnaA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got hydra facial done here and I am very satisfied with their work. Their work is very good and they are very helpful and treat their customers well.",
      published_at: "2026-05-22T16:19:06.817714Z"
    }
  ]
}

const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#881337' // rose-900
}

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const cleanPhone = computed(() => business.phone.replace(/\D/g, ''))
const telLink = computed(() => `tel:+${cleanPhone.value}`)

const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)

const formattedHours = computed(() => {
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    hours: business.open_hours[day as keyof typeof business.open_hours]?.join(', ') || 'Closed'
  }))
})

const ratingDistribution = computed(() => {
  return [5, 4, 3, 2, 1].map(star => {
    const count = parseInt(business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || '0')
    const percentage = (count / business.review_count) * 100
    return { star, count, percentage }
  })
})

const formatDate = (iso: string) => {
  const d = new Date(iso)
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
}

const services = [
  { title: 'Bridal Makeup', description: 'Professional makeup services for your special day, ensuring a beautiful and lasting look.' },
  { title: 'Skin Treatments', description: 'Revitalizing skin care including Hydra Facials and specialized aesthetic treatments.' },
  { title: 'Hair Styling', description: 'Expert haircuts, professional highlights, and coloring tailored to your style.' },
  { title: 'Full Body Waxing', description: 'Professional waxing services provided in a clean and hygienic environment.' }
]

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Professional Beauty Salon in Islamabad`,
  description: `Visit Eiman Beauty Salon in G-9 Markaz, Islamabad for expert bridal makeup, Hydra Facials, hair styling, and body waxing. Highly rated professional service.`,
  ogTitle: business.title,
  ogDescription: `Professional beauty treatments and bridal makeup at G-9 Markaz, Islamabad. Over 190 5-star reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-gray-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-md focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-gray-100 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex shrink-0 items-center">
          <a href="#" class="font-serif text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ business.title }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-x-8">
          <a href="#about" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Contact</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-xs transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
            Book Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden">
          <button 
            type="button" 
            class="inline-flex items-center justify-center rounded-md p-2 text-gray-600 hover:bg-gray-100 hover:text-gray-900"
            :aria-expanded="isMenuOpen"
            @click="isMenuOpen = !isMenuOpen"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <transition 
        enter-active-class="transition duration-150 ease-out" 
        enter-from-class="opacity-0 scale-95" 
        enter-to-class="opacity-100 scale-100" 
        leave-active-class="transition duration-100 ease-in" 
        leave-from-class="opacity-100 scale-100" 
        leave-to-class="opacity-0 scale-95"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-16 z-50 origin-top bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-y-4">
            <a href="#about" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="block rounded-lg px-3 py-2 text-base font-medium text-gray-700 hover:bg-gray-50">Contact</a>
            <a :href="telLink" class="block w-full rounded-lg bg-(--brand) px-4 py-3 text-center text-base font-semibold text-white shadow-sm">
              Call to Book
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-white pt-12 pb-24 sm:pt-16 lg:pt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-x-12">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-x-2 rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-medium text-(--brand-ink) ring-1 ring-inset ring-(--brand)/20">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span>{{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews</span>
              </div>
              <h1 class="mt-6 font-serif text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl">
                Elevate Your Beauty at <span class="text-(--brand)">{{ business.title }}</span>
              </h1>
              <p class="mt-6 max-w-2xl text-lg leading-relaxed text-gray-600 sm:text-xl">
                Professional bridal makeup, Hydra Facials, and aesthetic treatments in the heart of G-9 Markaz, Islamabad. Experience hygienic, professional care tailored to you.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-full bg-(--brand) px-8 text-base font-semibold text-white shadow-md transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
                  Book Appointment
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center rounded-full bg-white px-8 text-base font-semibold text-gray-700 ring-1 ring-gray-200 transition-all hover:bg-gray-50">
                  Get Directions
                </a>
              </div>
            </div>
            <div class="mt-12 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-4/3 overflow-hidden rounded-2xl shadow-2xl ring-1 ring-gray-900/5">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.closest('section').style.display = 'none'"
                >
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Strip -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Rating</p>
              <p class="mt-2 text-2xl font-bold text-gray-900">{{ business.review_rating }} / 5.0</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Reviews</p>
              <p class="mt-2 text-2xl font-bold text-gray-900">{{ business.review_count }}+ Happy Clients</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Location</p>
              <p class="mt-2 text-2xl font-bold text-gray-900">{{ business.complete_address.borough }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Status</p>
              <p v-if="todayDay" class="mt-2 text-2xl font-bold text-emerald-600">
                Open Today
              </p>
              <p v-else class="mt-2 text-2xl font-bold text-gray-400">—</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Excellence in Beauty & Aesthetics</h2>
              <div class="mt-6 space-y-6 text-lg leading-relaxed text-gray-600">
                <p>
                  Located in Green Plaza, Islamabad, Eiman Beauty Salon is dedicated to providing high-quality beauty services in a clean and professional environment. Our team focuses on delivering satisfied results with every visit.
                </p>
                <p>
                  Clients recommend us for our professional staff and hygienic environment. Whether you are looking for stunning bridal makeup or economical hair services, we are committed to making your experience exceptional.
                </p>
              </div>
              <ul class="mt-10 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li class="flex items-center gap-x-3 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                  Professional Staff
                </li>
                <li class="flex items-center gap-x-3 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                  Hygienic Environment
                </li>
                <li class="flex items-center gap-x-3 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                  Economical Rates
                </li>
                <li class="flex items-center gap-x-3 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                  Bridal Specialists
                </li>
              </ul>
            </div>
            <div class="lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-3/4 overflow-hidden rounded-xl bg-gray-100">
                    <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&q=80&w=800" alt="Salon Interior" class="h-full w-full object-cover">
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="aspect-3/4 overflow-hidden rounded-xl bg-gray-100">
                    <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&q=80&w=800" alt="Beauty Treatment" class="h-full w-full object-cover">
                  </div>
                  <div class="aspect-square overflow-hidden rounded-xl bg-gray-100">
                    <img src="https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?auto=format&fit=crop&q=80&w=800" alt="Makeup Detail" class="h-full w-full object-cover">
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-(--brand-soft) py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Our Professional Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">
              Expert beauty treatments provided with precision and care.
            </p>
          </div>
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon :name="service.title === 'Bridal Makeup' ? 'i-lucide-sparkles' : service.title === 'Skin Treatments' ? 'i-lucide-heart' : service.title === 'Hair Styling' ? 'i-lucide-scissors' : 'i-lucide-droplets'" class="size-6" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="mt-4 text-gray-600">{{ service.description }}</p>
            </div>
          </div>
          <div class="mt-16 text-center">
            <a :href="telLink" class="inline-flex items-center gap-x-2 text-lg font-semibold text-(--brand-ink) hover:underline">
              View full price list & book appointment
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-4">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">What Our Clients Say</h2>
              <div class="mt-8">
                <div class="flex items-center gap-x-4">
                  <div class="text-5xl font-bold text-gray-900">{{ business.review_rating }}</div>
                  <div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                    <div class="mt-1 text-sm text-gray-500">Based on {{ business.review_count }} Google reviews</div>
                  </div>
                </div>
                <div class="mt-8 space-y-3">
                  <div v-for="dist in ratingDistribution" :key="dist.star" class="flex items-center gap-x-4">
                    <div class="flex w-10 items-center text-sm font-medium text-gray-600">{{ dist.star }} <UIcon name="i-lucide-star" class="ml-1 size-3" /></div>
                    <div class="h-2 flex-1 rounded-full bg-gray-100">
                      <div class="h-2 rounded-full bg-amber-400" :style="{ width: `${dist.percentage}%` }"></div>
                    </div>
                    <div class="w-10 text-right text-sm text-gray-400">{{ dist.count }}</div>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:col-span-8 lg:mt-0">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="review in business.user_reviews" :key="review.published_at" class="flex flex-col rounded-2xl border border-gray-100 p-6 shadow-xs transition-all hover:border-(--brand)/20 hover:bg-gray-50/30">
                  <div class="flex items-center gap-x-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-semibold text-gray-900">{{ review.Name }}</div>
                      <div class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="mt-4 flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="mt-4 flex-1 whitespace-pre-line text-sm leading-relaxed text-gray-600">
                    "{{ review.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Visit -->
      <section id="contact" class="scroll-mt-24 border-t border-gray-100 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24">
            <div>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Visit Us</h2>
              <p class="mt-6 text-lg text-gray-600">
                We are conveniently located in G-9 Markaz, Islamabad. Drop by or call to schedule your visit.
              </p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-x-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900">Address</h3>
                    <p class="mt-1 text-gray-600">{{ business.address }}</p>
                    <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                      Open in Google Maps
                    </a>
                  </div>
                </div>

                <div class="flex gap-x-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900">Phone</h3>
                    <p class="mt-1 text-gray-600">{{ business.phone }}</p>
                    <a :href="telLink" class="mt-2 inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                      Call to Book
                    </a>
                  </div>
                </div>

                <div class="flex gap-x-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-gray-900">Opening Hours</h3>
                    <div class="mt-4 divide-y divide-gray-100 rounded-xl border border-gray-100 bg-white shadow-xs">
                      <div 
                        v-for="item in formattedHours" 
                        :key="item.day" 
                        class="flex justify-between px-4 py-3 text-sm"
                        :class="item.day === todayDay ? 'bg-(--brand-soft) font-bold text-(--brand-ink)' : 'text-gray-600'"
                      >
                        <span>{{ item.day }}</span>
                        <span>{{ item.hours }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0">
              <div class="h-[400px] w-full overflow-hidden rounded-2xl shadow-lg ring-1 ring-gray-900/10 lg:h-full lg:min-h-[600px]">
                <iframe 
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer-when-downgrade" 
                  :title="`Map showing ${business.title}`"
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="relative isolate overflow-hidden bg-(--brand-ink) py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="font-serif text-3xl font-bold tracking-tight text-white sm:text-4xl">Ready to Shine?</h2>
          <p class="mx-auto mt-6 max-w-xl text-lg text-rose-100">
            Book your professional makeover or treatment today at Islamabad's preferred beauty destination.
          </p>
          <div class="mt-10 flex flex-wrap justify-center gap-4">
            <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-full bg-white px-8 text-base font-semibold text-(--brand-ink) shadow-md transition-all hover:bg-rose-50">
              Call {{ business.phone }}
            </a>
            <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center rounded-full bg-rose-500/20 px-8 text-base font-semibold text-white ring-1 ring-white/30 transition-all hover:bg-rose-500/30">
              Our Location
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-16 text-gray-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div>
            <h3 class="font-serif text-xl font-bold text-white">{{ business.title }}</h3>
            <p class="mt-4 text-sm leading-relaxed">
              Professional beauty salon providing bridal makeup, aesthetic treatments, and hair styling services in Islamabad.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest">Navigation</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Visit Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest">Contact</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li class="flex gap-x-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                {{ business.complete_address.borough }}, Islamabad
              </li>
              <li class="flex gap-x-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ business.phone }}
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest">Quick Hours</h4>
            <p class="mt-4 text-sm">Mon–Sat: 10:30 AM – 8 PM</p>
            <p class="mt-1 text-sm">Sun: 10 AM – 8 PM</p>
          </div>
        </div>
        <div class="mt-16 border-t border-white/10 pt-8 flex flex-col gap-4 sm:flex-row sm:justify-between items-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>
            <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --font-serif: "Playfair Display", Georgia, serif;
}

h1, h2, h3, .font-serif {
  font-family: var(--font-serif);
}

.scroll-smooth {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
