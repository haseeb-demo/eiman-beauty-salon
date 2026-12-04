<script setup lang="ts">
/**
 * Eiman Beauty Salon - Landing Page
 * Nuxt 4, Nuxt UI, Tailwind CSS v4
 */

const business = {
  longitude: 73.0329422,
  latitude: 33.690287399999995,
  title: "Eiman Beauty Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Flat no 5, First floor, Eiman Beauty Salon, Green plaza, near embalish bekrs, G-9 Markaz G 9 Markaz G-9, Islamabad, 44000, Pakistan",
  phone: "+92 336 6779977",
  review_count: 198,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdzknHnfk9-BqXffiof8D1LMeFWpQKp3HHNoUhyRqZxNs_sUICMoKmwrPBfM-Kx3t89izuJt3BJC6yPu6X9G70siIr1vtrigtcYGFyc5RtjMhrX6GnXUrvzSxLhCRdVMwzSehrB=w533-h240-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["10:30 AM–8 PM"],
    "Tuesday": ["10:30 AM–8 PM"],
    "Wednesday": ["10:30 AM–8 PM"],
    "Thursday": ["10:30 AM–8 PM"],
    "Friday": ["10:30 AM–8 PM"],
    "Saturday": ["10:30 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  user_reviews: [
    {
      Name: "Beast editor",
      Rating: 5,
      Description: "You did a wonderful job with our bridal makeup. We are highly satisfied with your work. Inshallah, we will book you again next time.\"",
      When: "4 months ago",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIGZKbxyTS6FNSUK60OSoYGoZf1KnifV1RW-VSlDCjHf0P6PA=s120-c-rp-mo-br100"
    },
    {
      Name: "Waqas Ali",
      Rating: 5,
      Description: "I had done my Botox and full body wax from their salon ,they have a very professional staff ,clean environment,hygienic ....recommended from my side.",
      When: "3 months ago",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJKbdzke--D2Ev6GjgIVq6H_8jP8TLafYOcLGujzRfmfFLtrQ=s120-c-rp-mo-br100"
    },
    {
      Name: "M",
      Rating: 5,
      Description: "Best services are being provided on economical rates, iam very happy with my haircut and hightlighfs and owner is nice and cooperative, inshaa Allah never disap point you .",
      When: "5 months ago",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ-plQqbUV6ihE7DkBNsL-Lj2RWjsavYvQxk1O_z09WYrGqClYv=s120-c-rp-mo-ba12-br100"
    },
    {
      Name: "Zyrox Editor",
      Rating: 5,
      Description: "Amazing service at Eiman Beauty Salon . The staff is friendly, professional, and the results are always beautiful. Highly recommended.",
      When: "4 months ago",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV1WqOsjgowcrEq-U8y-tNkhEAEYK7XbA9Sw9Uh7KB3gZ4FY5k=s120-c-rp-mo-br100"
    },
    {
      Name: "Huma Nayab",
      Rating: 5,
      Description: "I got hydra facial done here and I am very satisfied with their work. Their work is very good and they are very helpful and treat their customers well.",
      When: "6 months ago",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLBu5xLTGW_eyGduukrI0zh6IWDyfmK1fwgySzk37CdEiNnaA=s120-c-rp-mo-br100"
    }
  ],
  google_maps_link: "https://www.google.com/maps/place/Eiman+Beauty+Salon/@33.6902874,73.0329422,17z"
}

// Inferred services from reviews
const services = [
  { title: 'Bridal Makeup', icon: 'i-lucide-sparkles', description: 'Exquisite bridal transformations tailored to your special day.' },
  { title: 'Skin Care & Facials', icon: 'i-lucide-flower-2', description: 'Revitalizing Hydra facials and professional skin treatments for a glowing look.' },
  { title: 'Hair Styling', icon: 'i-lucide-scissors', description: 'Expert haircuts, highlights, and styling at economical rates.' },
  { title: 'Waxing & Grooming', icon: 'i-lucide-heart-pulse', description: 'Hygienic and professional full body waxing and grooming services.' },
  { title: 'Advanced Treatments', icon: 'i-lucide-shield-check', description: 'Professional Botox and specialized beauty procedures.' },
  { title: 'Professional Consultation', icon: 'i-lucide-users', description: 'Helpful staff and expert advice for your unique beauty needs.' }
]

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// SEO Metadata
useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in Islamabad`,
  description: `Eiman Beauty Salon in G-9 Markaz, Islamabad offers professional bridal makeup, Hydra facials, hair styling, and body waxing in a hygienic environment. Rated ${business.review_rating}/5.`,
  ogTitle: business.title,
  ogDescription: `Visit Eiman Beauty Salon for professional beauty services in Islamabad. Bridal makeup, skin care, and more.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

// MANDATORY OG IMAGE CALL
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }

// Current Day Highlighter
const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const currentDayName = days[new Date().getDay()]

const formattedPhone = computed(() => business.phone.replace(/\s/g, ''))
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 antialiased selection:bg-rose-100 selection:text-rose-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-rose-600 text-white">
            <UIcon name="i-lucide-flower-2" class="h-6 w-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center space-x-8 md:flex">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600">
            {{ link.name }}
          </a>
          <UButton
            :to="`tel:${formattedPhone}`"
            size="lg"
            color="rose"
            variant="solid"
            class="rounded-full shadow-sm shadow-rose-200"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <UButton
            color="gray"
            variant="ghost"
            icon="i-lucide-menu"
            @click="toggleMobileMenu"
          />
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMobileMenuOpen" class="absolute inset-x-0 top-full border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col space-y-4">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMobileMenuOpen = false" class="text-base font-medium text-gray-700">
              {{ link.name }}
            </a>
            <UButton
              :to="`tel:${formattedPhone}`"
              block
              size="lg"
              color="rose"
              label="Call Now"
            />
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="home" class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full bg-rose-50 px-3 py-1 text-sm font-medium text-rose-700 ring-1 ring-inset ring-rose-600/20">
                <UIcon name="i-lucide-star" class="h-4 w-4 fill-current" />
                <span>{{ business.review_rating }} Rating ({{ business.review_count }} Reviews)</span>
              </div>
              <h1 class="mt-6 text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl">
                Elevate Your Natural Beauty at <span class="text-rose-600">Eiman Salon</span>
              </h1>
              <p class="mt-6 text-lg leading-8 text-gray-600 max-w-2xl">
                Experience world-class bridal makeup, skin revitalization, and hair styling in the heart of Islamabad. Our professional team is dedicated to providing hygienic, high-quality services at economical rates.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton
                  :to="`tel:${formattedPhone}`"
                  size="xl"
                  color="rose"
                  class="px-8 py-4 text-lg font-semibold rounded-full"
                >
                  Book Appointment
                </UButton>
                <UButton
                  href="#services"
                  size="xl"
                  color="gray"
                  variant="ghost"
                  class="px-8 py-4 text-lg font-semibold rounded-full"
                >
                  View Our Services
                </UButton>
              </div>
              
              <!-- Location Hint -->
              <div class="mt-10 flex items-center gap-3 text-sm text-gray-500">
                <UIcon name="i-lucide-map-pin" class="h-5 w-5 text-rose-500" />
                <span>G-9 Markaz, Green Plaza, Islamabad</span>
              </div>
            </div>
            
            <div class="mt-12 lg:col-span-5 lg:mt-0">
              <div class="relative flex justify-center">
                <div class="aspect-square w-full max-w-md overflow-hidden rounded-3xl bg-gray-100 shadow-2xl ring-1 ring-gray-900/10">
                  <img
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="h-full w-full object-cover"
                  />
                </div>
                <!-- Floating Decorative Element -->
                <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl ring-1 ring-gray-900/5 sm:block">
                  <div class="flex items-center gap-4">
                    <div class="flex -space-x-2">
                      <img v-for="review in business.user_reviews.slice(0, 3)" :key="review.Name" :src="review.ProfilePicture" class="inline-block h-8 w-8 rounded-full ring-2 ring-white" />
                    </div>
                    <div class="text-sm font-medium text-gray-900">Trusted by 200+ Clients</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div v-for="stat in [
              { label: 'Rating', value: '4.8/5' },
              { label: 'Happy Clients', value: '190+' },
              { label: 'Location', value: 'G-9 Islamabad' },
              { label: 'Services', value: 'Professional' }
            ]" :key="stat.label" class="text-center">
              <p class="text-2xl font-bold text-gray-900">{{ stat.value }}</p>
              <p class="mt-1 text-sm font-medium text-gray-500 uppercase tracking-wider">{{ stat.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:items-center lg:gap-24">
            <div class="relative order-2 lg:order-1">
              <div class="overflow-hidden rounded-2xl bg-gray-100 shadow-lg">
                <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&q=80&w=1000" alt="Salon Interior" class="aspect-[4/3] w-full object-cover" />
              </div>
              <div class="absolute -right-4 -top-4 -z-10 h-32 w-32 rounded-full bg-rose-100"></div>
            </div>
            <div class="mt-12 order-1 lg:order-2 lg:mt-0">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Hygienic Environment & Professional Care</h2>
              <p class="mt-6 text-lg text-gray-600">
                Eiman Beauty Salon is founded on the principles of professionalism and hygiene. We understand that beauty is personal, which is why we provide a clean, welcoming environment for all our clients.
              </p>
              <p class="mt-4 text-lg text-gray-600">
                From specialized bridal makeup that stays perfect for your big day to advanced hydra facials that rejuvenate your skin, our staff uses high-quality products and the latest techniques to ensure you leave feeling satisfied and beautiful.
              </p>
              <ul class="mt-8 space-y-4">
                <li v-for="item in ['Professional & Friendly Staff', 'Clean & Hygienic Salon', 'Economical & Fair Rates', 'Highly Satisfied Bridal Clients']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="h-6 w-6 text-rose-500" />
                  <span class="text-gray-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="bg-gray-50 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-base font-semibold uppercase tracking-wide text-rose-600">Our Services</h2>
          <p class="mt-2 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Expert Care for Every Detail</p>
          <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">Discover our range of beauty treatments designed to enhance your natural features and boost your confidence.</p>
          
          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in services" :key="service.title" class="group relative rounded-3xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1 ring-1 ring-gray-900/5">
              <div class="inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-rose-50 text-rose-600 transition-colors group-hover:bg-rose-600 group-hover:text-white">
                <UIcon :name="service.icon" class="h-6 w-6" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="mt-2 text-gray-600">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">What Our Clients Say</h2>
            <div class="mt-4 flex items-center justify-center gap-1">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-6 w-6 text-yellow-400 fill-current" />
              <span class="ml-2 text-lg font-bold text-gray-900">{{ business.review_rating }}</span>
              <span class="ml-1 text-gray-500">({{ business.review_count }} Reviews)</span>
            </div>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in business.user_reviews" :key="review.review_id" class="flex flex-col justify-between rounded-3xl bg-white p-8 shadow-sm ring-1 ring-gray-900/5">
              <div>
                <div class="flex items-center gap-1 mb-4">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="h-4 w-4 text-yellow-400 fill-current" />
                </div>
                <p class="italic text-gray-700">"{{ review.Description }}"</p>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <img :src="review.ProfilePicture" :alt="review.Name" class="h-10 w-10 rounded-full" />
                <div>
                  <p class="text-sm font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Section (Hours & Map) -->
      <section id="contact" class="bg-gray-900 py-20 text-white lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <div>
              <h2 class="text-3xl font-bold tracking-tight">Visit Us in G-9 Markaz</h2>
              <p class="mt-4 text-lg text-gray-400">Our salon is conveniently located in Green Plaza, Islamabad. Walk-ins and bookings are both welcome.</p>
              
              <div class="mt-10 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="rounded-lg bg-white/10 p-2">
                    <UIcon name="i-lucide-map-pin" class="h-6 w-6 text-rose-400" />
                  </div>
                  <div>
                    <h3 class="font-bold">Address</h3>
                    <p class="mt-1 text-gray-400">{{ business.address }}</p>
                    <a :href="business.google_maps_link" target="_blank" class="mt-2 inline-flex items-center gap-1 text-rose-400 hover:underline">
                      Get Directions <UIcon name="i-lucide-external-link" class="h-4 w-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="rounded-lg bg-white/10 p-2">
                    <UIcon name="i-lucide-phone" class="h-6 w-6 text-rose-400" />
                  </div>
                  <div>
                    <h3 class="font-bold">Phone</h3>
                    <p class="mt-1 text-gray-400">{{ business.phone }}</p>
                    <a :href="`tel:${formattedPhone}`" class="mt-2 inline-flex items-center gap-1 text-rose-400 hover:underline">
                      Call Now to Book
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0">
              <div class="rounded-3xl bg-white/5 p-8 ring-1 ring-white/10">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="text-rose-400" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day" 
                    class="flex justify-between border-b border-white/5 pb-2 last:border-0"
                    :class="{ 'text-rose-400 font-bold': day === currentDayName }"
                  >
                    <span>{{ day }}</span>
                    <span>{{ hours[0] }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="relative isolate py-16">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="relative overflow-hidden rounded-3xl bg-rose-600 px-6 py-20 text-center shadow-2xl sm:px-16">
            <h2 class="mx-auto max-w-2xl text-3xl font-bold tracking-tight text-white sm:text-4xl">Ready for a beautiful transformation?</h2>
            <p class="mx-auto mt-6 max-w-xl text-lg leading-8 text-rose-100">Contact us today to book your bridal makeup, hydra facial, or hair treatment at Islamabad's trusted beauty destination.</p>
            <div class="mt-10 flex items-center justify-center gap-x-6">
              <UButton
                :to="`tel:${formattedPhone}`"
                size="xl"
                color="white"
                class="px-8 py-3 text-rose-600 font-bold rounded-full"
              >
                Call {{ business.phone }}
              </UButton>
            </div>
            <!-- Decorative circle -->
            <svg viewBox="0 0 1024 1024" class="absolute left-1/2 top-1/2 -z-10 h-[64rem] w-[64rem] -translate-x-1/2 -translate-y-1/2 [mask-image:radial-gradient(closest-side,white,transparent)]" aria-hidden="true">
              <circle cx="512" cy="512" r="512" fill="url(#rose-gradient)" fill-opacity="0.25" />
              <defs>
                <radialGradient id="rose-gradient">
                  <stop stop-color="white" />
                  <stop offset="1" stop-color="#fff" />
                </radialGradient>
              </defs>
            </svg>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-50 pt-16 pb-8 border-t border-gray-100">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-rose-600 text-white">
                <UIcon name="i-lucide-flower-2" class="h-5 w-5" />
              </div>
              <span class="text-lg font-bold text-gray-900">{{ business.title }}</span>
            </div>
            <p class="text-gray-500 text-sm leading-relaxed">
              Premium beauty and bridal services in Islamabad. Dedicated to hygiene, professional results, and client satisfaction.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-gray-500 hover:text-rose-600 transition-colors text-sm">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Services</h4>
            <ul class="space-y-4">
              <li v-for="service in services.slice(0, 5)" :key="service.title" class="text-gray-500 text-sm">{{ service.title }}</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Location</h4>
            <p class="text-gray-500 text-sm leading-relaxed mb-4">{{ business.address }}</p>
            <p class="text-gray-900 font-bold text-sm">{{ business.phone }}</p>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-gray-200 text-center">
          <p class="text-gray-400 text-sm">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Fixed Booking Button for Mobile -->
    <div class="fixed bottom-6 right-6 z-40 md:hidden">
      <UButton
        :to="`tel:${formattedPhone}`"
        size="xl"
        color="rose"
        icon="i-lucide-phone"
        class="rounded-full shadow-2xl h-14 w-14 p-0 flex items-center justify-center"
      />
    </div>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

/* Custom scrollbar for better aesthetic */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f1f1f1;
}
::-webkit-scrollbar-thumb {
  background: #e11d48; /* rose-600 */
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #be123c;
}
</style>
</template>
