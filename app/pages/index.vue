<script setup lang="ts">
const business = {
  title: "Eiman Beauty Salon",
  category: "Beauty salon",
  address: "Flat no 5, First floor, Green plaza, near embalish bekrs, G-9 Markaz, Islamabad, 44000, Pakistan",
  phone: "+92 336 6779977",
  rating: 4.8,
  review_count: 198,
  open_hours: {
    Monday: ["10:30 AM–8 PM"],
    Tuesday: ["10:30 AM–8 PM"],
    Wednesday: ["10:30 AM–8 PM"],
    Thursday: ["10:30 AM–8 PM"],
    Friday: ["10:30 AM–8 PM"],
    Saturday: ["10:30 AM–8 PM"],
    Sunday: ["10 AM–8 PM"]
  },
  reviews: [
    { Name: "Beast editor", Rating: 5, Description: "You did a wonderful job with our bridal makeup. We are highly satisfied with your work." },
    { Name: "Waqas Ali", Rating: 5, Description: "I had done my Botox and full body wax from their salon, they have a very professional staff." },
    { Name: "M", Rating: 5, Description: "Best services are being provided on economical rates, iam very happy with my haircut." }
  ]
}

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title} for professional beauty services in G-9 Markaz, Islamabad. Rated ${business.rating}/5 stars. Book your appointment today.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <div class="text-xl font-bold text-gray-900">{{ business.title }}</div>
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-gray-600 hover:text-gray-900 transition-colors">{{ link.name }}</a>
          <UButton label="Book Now" :to="`tel:${business.phone}`" color="neutral" variant="solid" />
        </div>
      </nav>
    </header>

    <main class="max-w-7xl mx-auto px-6 py-12 md:py-20 space-y-24">
      <!-- Hero -->
      <section id="home" class="grid md:grid-cols-2 gap-12 items-center">
        <div class="space-y-6">
          <UBadge color="neutral" variant="subtle" size="lg">{{ business.category }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">Elevate Your Beauty at {{ business.title }}</h1>
          <p class="text-lg text-gray-600 max-w-lg">Experience professional beauty treatments in a clean, hygienic, and relaxing environment. Our expert staff is dedicated to making you feel your best.</p>
          <div class="flex gap-4 pt-4">
            <UButton label="Call to Book" :to="`tel:${business.phone}`" size="xl" />
            <UButton label="Get Directions" to="https://maps.app.goo.gl/uJzK665rE6dJ1Vj9A" variant="outline" size="xl" />
          </div>
          <div class="flex items-center gap-4 pt-4 text-gray-900">
            <div class="flex items-center gap-1 font-bold">
              <span>★</span> {{ business.rating }}
            </div>
            <span class="text-gray-400">|</span>
            <span>{{ business.review_count }}+ Happy Clients</span>
          </div>
        </div>
        <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-gray-100 aspect-[4/3]">
          <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdzknHnfk9-BqXffiof8D1LMeFWpQKp3HHNoUhyRqZxNs_sUICMoKmwrPBfM-Kx3t89izuJt3BJC6yPu6X9G70siIr1vtrigtcYGFyc5RtjMhrX6GnXUrvzSxLhCRdVMwzSehrB=w533-h240-k-no" alt="Salon Interior" class="w-full h-full object-cover">
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="space-y-12">
        <h2 class="text-3xl font-bold text-gray-900">Our Professional Services</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <UCard v-for="service in ['Bridal Makeup', 'Hydra Facial', 'Waxing & Grooming', 'Haircuts & Highlights', 'Botox Treatments', 'Skincare']" :key="service" class="border-gray-100">
            <template #header>
              <h3 class="font-semibold text-lg">{{ service }}</h3>
            </template>
            <p class="text-gray-600 text-sm">Professional and personalized {{ service.toLowerCase() }} tailored to your specific needs by our skilled experts.</p>
          </UCard>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="space-y-12 bg-gray-50 p-12 rounded-3xl">
        <h2 class="text-3xl font-bold text-gray-900">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <UCard v-for="review in business.reviews" :key="review.Name" class="border-gray-200">
            <div class="flex items-center gap-1 text-amber-500 pb-4">
              <span v-for="i in 5" :key="i">★</span>
            </div>
            <p class="text-gray-700 italic">"{{ review.Description }}"</p>
            <p class="pt-4 font-bold text-gray-900">- {{ review.Name }}</p>
          </UCard>
        </div>
      </section>

      <!-- Contact / Location -->
      <section id="contact" class="grid md:grid-cols-2 gap-12">
        <div class="space-y-6">
          <h2 class="text-3xl font-bold text-gray-900">Visit Us</h2>
          <p class="text-gray-600">{{ business.address }}</p>
          <div class="pt-4 space-y-2">
            <p class="font-bold text-gray-900">Phone: <a :href="`tel:${business.phone}`" class="text-blue-600 hover:underline">{{ business.phone }}</a></p>
          </div>
        </div>
        <div class="space-y-4">
          <h3 class="text-xl font-bold text-gray-900">Opening Hours</h3>
          <div class="grid grid-cols-2 gap-2 text-sm text-gray-600">
            <template v-for="(hours, day) in business.open_hours" :key="day">
              <div class="font-medium text-gray-900">{{ day }}</div>
              <div>{{ hours[0] }}</div>
            </template>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-gray-100 mt-20">
      <div class="max-w-7xl mx-auto px-6 py-12 text-center text-gray-500 text-sm">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </UApp>
</template>
