<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 67.06728489999999,
  input_id: "8656dd96-a306-404d-8d8d-890c8711178d",
  link: "https://www.google.com/maps/place/City+Dental+Clinics/data=!4m7!3m6!1s0x3eb33de6e17ad8d1:0x16726508d829d3d0!8m2!3d24.8322918!4d67.0672849!16s%2Fg%2F11r2kfgpqg!19sChIJ0dh64eY9sz4R0NMp2AhlchY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "1617466304840192976",
  title: "City Dental Clinics",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Sunset, 16-C, 1 Lane, Phase 2 Ext Defence Housing Authority, Karachi, 75400, Pakistan",
  open_hours: {
    "Friday": ["12–10 PM"],
    "Monday": ["12–10 PM"],
    "Saturday": ["12–10 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["12–10 PM"],
    "Tuesday": ["12–10 PM"],
    "Wednesday": ["Open 24 hours"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 333 2231843",
  plus_code: "R3J8+WW Defence Housing Authority, Karachi, Pakistan",
  review_count: 33,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 32 },
  latitude: 24.8322918,
  longtitude: 67.06728489999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeOdiL-oX6P2tCII_IvPw8AjEm265fsbqeYan9rt3njcJlxC2H5mClmX5GQA9p3bvrSwQJU7Pjz-09thpxIgmp2FjbaHw0aMACAXWY9i2fuyiiKKurUSD-_TAz6KVzv0dCvEtzr=w408-h725-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33de6e17ad8d1:0x16726508d829d3d0",
  street_view_url: "",
  place_id: "ChIJ0dh64eY9sz4R0NMp2AhlchY",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "100904141817463596829", name: "City Dental Clinics (Owner)", link: "https://www.google.com/maps/contrib/100904141817463596829" },
  complete_address: {
    borough: "D.H.A Phase II Extension Phase 2 Ext Defence Housing Authority",
    street: "Sunset, 16-C, 1 Lane",
    city: "Karachi",
    postal_code: "75400",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Hina Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIvHUti5XE4OTUB3c3VGZmXvmvOVnvvXDW3Oj-2JVuK87s6zw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a very good experience at City Dental Clinic. Dr. Hassan did my scaling and polishing very gently, and I felt comfortable during the whole process. He is very professional, caring, and polite. The clinic is clean and well‑managed, which makes the visit pleasant. My teeth feel fresh, clean, and shiny now. I am very happy with the service and will recommend Dr. Hassan and City Dental Clinic to anyone who wants quality dental care in a comfortable environment.",
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tOR09WRnRNbTkyV1V0V1owNXZiWGhHVFhwalIyYxAB",
      source: "Google",
      published_at: "2026-07-02T13:21:31.921039Z"
    },
    {
      Name: "Aiman Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVZBLKfU4830Bzk6pV6XqiDhrjSYlSPQOrpvfoIOKRlG1Olqhnm=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I visited Dr. Hassan for my impacted wisdom tooth extraction and had a really smooth experience. The extraction itself was quick and virtually painless because of good anesthesia. The staff was very caring and healing is going well. Highly recommend if you’re scared of wisdom tooth surgery. Clean clinic, honest advice, no unnecessary procedures. Thank you!",
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xCeVF6Y3RjVnAyYlVsR2J6RjBTWGhzU0VkdGNtYxAB",
      source: "Google",
      published_at: "2026-06-28T07:58:33.73639Z"
    },
    {
      Name: "Theresa Jones",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLo9501m4ZovpAvFx23P-81Wk-mr5Xuaq5us1fG8kfGk_iu6jwg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "had a great experience with Dr. Hassan. He took the time to explain everything clearly and made sure I was comfortable throughout the treatment. He did a fantastic job on my teeth, and the results speak for themselves. Thank you for the excellent care!",
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21aSmVEZHZkblE1U1c5dWQwcHVZblZRUjNkTFJVRRAB",
      source: "Google",
      published_at: "2026-06-25T20:17:07.332606Z"
    },
    {
      Name: "Sharoon Gill",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJFWHtKa2f4Vt2nDPra0tH8VpcKdWcp8WMGkN0dzuITFLXWJL4=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Our family has been regulars to this clinic over the years. Although I no longer live in Karachi, I always make it a point to visit them when I am visiting. Dr Hassan is very approachable, respectful and professional. There is genuine care as your visit would extend from general dental care to advise on good practices that you can easily embed in your daily routine. A reliable and recommended clinic.",
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214bFNrNUVURTVaUkdKYWJHUnFTMlJGZDFOQlJrRRAB",
      source: "Google",
      published_at: "2026-04-10T03:54:28.352415Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => (live.value && typeof live.value === 'object' && Object.keys(live.value).length > 0) ? live.value : fallbackData)

const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const safeArray = <T = unknown>(value: unknown): T[] => {
  return Array.isArray(value) ? (value as T[]) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'City Dental Clinics')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 333 2231843')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Sunset, 16-C, 1 Lane, Phase 2 Ext Defence Housing Authority, Karachi, 75400, Pakistan')

const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const seoDescription = computed(() => cleanString(b.value?.description) || `${businessTitle.value} offers professional dental care services in ${businessCity.value}. Trusted by patients with a ${b.value?.review_rating || 5}-star rating based on ${b.value?.review_count || 33} reviews.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: seoTitle.value
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: cleanString(b.value?.thumbnail) || undefined,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || businessAddress.value,
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75400',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8322918,
      longitude: Number(b.value?.longitude || b.value?.longtitude) || 67.0672849
    },
    priceRange: cleanString(b.value?.price_range) || '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: Number(b.value?.review_rating) || 5,
      reviewCount: Number(b.value?.review_count) || 33
    }
  }),
  defineWebPage({
    name: seoTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  })
])

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return []
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => {
    const val = (oh as Record<string, unknown>)[day]
    let hoursStr = 'Closed'
    if (Array.isArray(val) && val.length > 0) {
      hoursStr = val.join(', ')
    } else if (typeof val === 'string' && val.trim()) {
      hoursStr = val.trim()
    }
    return { day, hours: hoursStr }
  })
})

const reviewsList = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter(r => cleanString(r?.Description || r?.text_original)).slice(0, 6)
})

const faqList = [
  {
    q: 'What are your clinic opening hours?',
    a: 'We are open Monday through Saturday from 12:00 PM to 10:00 PM, and Wednesday with 24-hour availability. We are closed on Sundays.'
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is located at ${businessAddress.value}.`
  },
  {
    q: 'How can I schedule an appointment or contact the clinic?',
    a: `You can reach us directly by phone at ${businessPhone.value} or send us an inquiry through our contact form on this page.`
  },
  {
    q: 'What dental care services do patients frequently recommend here?',
    a: 'Patients frequently highlight gentle scaling and polishing, painless wisdom tooth extractions, and comprehensive family dental care in a clean and well-managed environment.'
  }
]

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const submitContactForm = () => {
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)
  const phone = cleanString(contactForm.value.phone)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields (Name, Email, Message).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = cleanString(b.value?.emails?.[0]) || 'info@citydentalclinics.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email client automatically. Please contact us directly at phone or email.'
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-sky-700 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-sky-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="font-bold text-lg text-slate-900 tracking-tight block group-hover:text-(--brand) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium block">
              {{ businessCategory }} in {{ businessCity }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav aria-label="Main Navigation" class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Clinic Details</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) px-3 py-2">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-sm px-4 py-2.5">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile menu toggle -->
        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#highlights" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Clinic Details</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2 flex flex-col gap-2">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full py-3 bg-slate-50 text-slate-800 rounded-xl font-medium">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <UButton as="a" href="#contact" class="w-full justify-center bg-(--brand) text-white py-3 rounded-xl font-medium" @click="mobileMenuOpen = false">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-gradient-to-b from-sky-50/60 to-white py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="size-4 fill-current text-amber-500" />
                <span>{{ b?.review_rating || 5 }}.0 Rating from {{ b?.review_count || 33 }} Verified Patients</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-[1.1]">
                Gentle, professional dental care in <span class="text-(--brand)">{{ businessCity }}</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Welcome to <span class="font-semibold text-slate-800">{{ businessTitle }}</span>. Patients consistently highlight our gentle scaling and polishing, painless wisdom tooth extractions, and clean, well-managed environment. Experience quality dental care tailored to your comfort.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base px-8 py-3.5 rounded-xl shadow-md text-center justify-center">
                  Book an Appointment
                </UButton>
                <UButton as="a" href="#services" variant="outline" class="border-slate-300 hover:border-slate-400 text-slate-700 font-medium text-base px-6 py-3.5 rounded-xl text-center justify-center">
                  View Our Services
                </UButton>
              </div>
              <div class="pt-6 border-t border-slate-200/80 flex flex-wrap items-center gap-6 text-sm text-slate-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ businessCity }} Defence Housing Authority</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
                  <span>Experienced Dental Professional</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1.5 rounded-3xl bg-gradient-to-tr from-sky-400 to-cyan-200 opacity-30 blur-lg"></div>
                <div class="relative rounded-2xl overflow-hidden bg-white shadow-xl border border-slate-100 aspect-[4/5]">
                  <img 
                    :src="b?.thumbnail || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=800&q=80'" 
                    alt="City Dental Clinics interior and equipment" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex flex-col justify-end p-6 text-white">
                    <span class="text-xs uppercase tracking-wider font-semibold text-sky-200">Patient Comfort First</span>
                    <span class="text-lg font-bold">State-of-the-art clinic management</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="inline-flex size-10 rounded-full bg-amber-100 text-amber-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div class="text-2xl font-bold text-slate-900">{{ b?.review_rating || 5 }}.0 / 5.0</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Based on {{ b?.review_count || 33 }} patient reviews</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="inline-flex size-10 rounded-full bg-sky-100 text-(--brand) items-center justify-center mb-3">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Professional</div>
              <div class="text-xs text-slate-500 font-medium mt-1">{{ businessCategory }} Care</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="inline-flex size-10 rounded-full bg-emerald-100 text-emerald-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Karachi</div>
              <div class="text-xs text-slate-500 font-medium mt-1">D.H.A. Phase 2 Extension</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50/80 border border-slate-100">
              <div class="inline-flex size-10 rounded-full bg-purple-100 text-purple-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Flexible</div>
              <div class="text-xs text-slate-500 font-medium mt-1">Open 6 days a week</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">About Our Practice</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                At <span class="font-semibold text-slate-800">{{ businessTitle }}</span>, we prioritize patient well-being above all else. Located in {{ businessCity }}, our practice provides reliable dental care ranging from routine preventive maintenance to specialized treatments.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Patients consistently highlight our gentle approach, clean and well-managed facility, and honest clinical advice without unnecessary procedures. Whether you require a routine checkup or specialized care, we ensure your visit is comfortable and reassuring.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Gentle scaling and polishing</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Painless wisdom tooth extractions</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Clean & well-managed clinic</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Honest advice & care</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/5] bg-slate-100">
                  <img 
                    src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=600&q=80" 
                    alt="Modern dental clinic equipment" 
                    class="w-full h-full object-cover" 
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/5] bg-slate-100">
                  <img 
                    src="https://images.unsplash.com/photo-1519494026892-80bbd2d6fd0d?auto=format&fit=crop&w=600&q=80" 
                    alt="Comfortable clinic environment" 
                    class="w-full h-full object-cover" 
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50/70 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Our Services</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Professional dental treatments for your oral health
            </h2>
            <p class="text-slate-600 text-base">
              Explore our core dental care services backed by patient-verified experiences.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Scaling & Polishing</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Gentle professional teeth cleaning that removes plaque, tartar, and surface stains while keeping you comfortable throughout the process.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-sm">
                <span class="text-slate-500 font-medium">Gentle & Professional</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-alert" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Wisdom Tooth Extraction</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Expert evaluation and smooth extractions for impacted or problematic wisdom teeth with effective anesthesia for a virtually painless procedure.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-sm">
                <span class="text-slate-500 font-medium">Safe & Smooth</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-12 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">General Dental Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Comprehensive family dental care, regular checkups, and preventive guidance designed to be easily embedded in your daily routine.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-sm">
                <span class="text-slate-500 font-medium">Reliable Advice</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Why Patients Trust Us</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                A reliable dental clinic with a proven patient satisfaction record
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                With 32 out of 33 patient reviews rating us 5 stars, our commitment to gentle, professional, and honest dental care speaks for itself.
              </p>
              <div class="pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-6 py-3">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>
            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Approachable & Polite Care</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Patients frequently highlight the respectful, caring, and professional approach that makes dental visits pleasant and stress-free.
                </p>
              </div>
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Clean & Well-Managed</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Our facility is maintained to high standards of cleanliness and organization to ensure a safe environment for every visitor.
                </p>
              </div>
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Honest Advice</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  We provide transparent clinical advice focused entirely on your oral health without pushing unnecessary procedures.
                </p>
              </div>
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 space-y-3">
                <div class="size-10 rounded-xl bg-purple-100 text-purple-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Long-Term Patient Trust</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Many families remain regular visitors over the years, returning even when traveling from outside the city.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready for a healthier, brighter smile?
          </h2>
          <p class="text-sky-100 text-lg max-w-2xl mx-auto">
            Book your appointment at {{ businessTitle }} today and experience comfortable, professional dental care in {{ businessCity }}.
          </p>
          <div class="flex flex-col sm:flex-row justify-center items-center gap-4 pt-2">
            <UButton as="a" href="#contact" class="bg-white hover:bg-slate-100 text-slate-900 font-semibold px-8 py-3.5 rounded-xl shadow-md">
              Book Appointment Now
            </UButton>
            <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-white font-semibold hover:underline px-6 py-3.5">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>{{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Patient Feedback</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected reviews from our patients
            </h2>
            <p class="text-slate-600 text-base">
              Read verified feedback from patients who have experienced our dental care services.
            </p>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-slate-900 ml-1">{{ b?.review_rating || 5 }}.0 / 5.0</span>
              <span class="text-slate-500 font-medium">({{ b?.review_count || 33 }} total reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-8">
            <div v-for="(rev, idx) in reviewsList" :key="rev.review_id || idx" class="bg-slate-50 rounded-2xl p-8 border border-slate-100 flex flex-col justify-between shadow-2xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Patient'" 
                      class="size-11 rounded-full object-cover border border-slate-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-11 rounded-full bg-sky-100 text-(--brand) font-bold flex items-center justify-center">
                      {{ (rev.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-base">{{ rev.Name || 'Verified Patient' }}</h3>
                      <span class="text-xs text-slate-500">{{ rev.When || 'Recent review' }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>
              <div class="pt-4 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs text-slate-500">
                <span class="font-medium text-emerald-700 flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="size-3.5" />
                  <span>Verified Google Review</span>
                </span>
                <a v-if="rev.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline font-medium">
                  View Source
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50/70 border-t border-slate-100">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Business Hours</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              When we are open
            </h2>
            <p class="text-slate-600 text-base">
              Plan your visit to our clinic according to our weekly schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden max-w-3xl mx-auto">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="item in openHoursMap" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'bg-sky-50/70 font-semibold text-(--brand-ink)': item.day === todayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-medium text-slate-900">{{ item.day }}</span>
                  <span v-if="item.day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </div>
                <div class="flex items-center gap-2">
                  <span :class="item.hours === 'Closed' ? 'text-rose-600 font-medium' : 'text-slate-700'">
                    {{ item.hours }}
                  </span>
                </div>
              </div>
            </div>
            <div class="bg-slate-50 px-6 py-4 border-t border-slate-100 text-xs text-slate-500 text-center">
              Timezone: {{ b?.timezone || 'Asia/Karachi' }}. Hours may vary on public holidays.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Our Location</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Visit our clinic in {{ businessCity }}
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Conveniently located in Phase 2 Extension Defence Housing Authority, our clinic is easily accessible for patients across the area.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-1 leading-relaxed">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) hover:underline mt-1 block font-medium">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  as="a" 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-6 py-3"
                >
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-slate-200 aspect-[16/10] bg-slate-100 relative">
                <iframe
                  title="City Dental Clinics Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(businessAddress)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50/70 border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">FAQ</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently asked questions
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers to common questions about our dental clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            <div v-for="(item, idx) in faqList" :key="idx" class="bg-white rounded-2xl p-6 shadow-2xs border border-slate-100">
              <details class="group">
                <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none text-base sm:text-lg">
                  <span>{{ item.q }}</span>
                  <span class="transition group-open:rotate-180 text-slate-400">
                    <UIcon name="i-lucide-chevron-down" class="size-5" />
                  </span>
                </summary>
                <p class="text-slate-600 text-sm sm:text-base mt-4 leading-relaxed">
                  {{ item.a }}
                </p>
              </details>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink)">Contact Us</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Get in touch with our team
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have questions about our dental services or want to schedule an appointment? Reach out to us directly or send an inquiry using our contact form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) hover:underline font-medium mt-0.5 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5 leading-relaxed">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Hours Summary</h3>
                    <p class="text-sm text-slate-600 mt-0.5">Mon–Sat: 12:00 PM – 10:00 PM (Wed: 24 Hours)</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send us an enquiry</h3>
              <p class="text-slate-600 text-sm mb-6">
                Fill out the form below and your email application will open with your message ready to send.
              </p>

              <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="name" class="block text-sm font-semibold text-slate-700">
                      Your Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      placeholder="e.g. John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-sky-600 focus:ring-2 focus:ring-sky-600/20 bg-white text-slate-900 text-sm outline-hidden transition-all"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="email" class="block text-sm font-semibold text-slate-700">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-sky-600 focus:ring-2 focus:ring-sky-600/20 bg-white text-slate-900 text-sm outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-sm font-semibold text-slate-700">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-sky-600 focus:ring-2 focus:ring-sky-600/20 bg-white text-slate-900 text-sm outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-sm font-semibold text-slate-700">
                    Message <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-sky-600 focus:ring-2 focus:ring-sky-600/20 bg-white text-slate-900 text-sm outline-hidden transition-all resize-y"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-sm">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1">
                  <p class="font-semibold">Your email app should have opened with your message ready.</p>
                  <p class="text-xs text-emerald-700">If it did not open automatically, please contact us directly at <span class="font-medium">{{ businessPhone }}</span>.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-xl shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:ring-offset-2 min-h-[44px]"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          <div class="space-y-4 md:col-span-1">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-sky-600 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional {{ businessCategory.toLowerCase() }} services in {{ businessCity }}, dedicated to patient comfort and oral health.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Clinic Details</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Information</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#hours" class="hover:text-white transition-colors">Business Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li class="leading-relaxed">{{ businessAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional {{ businessCategory }} in {{ businessCity }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex items-center justify-between gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        :href="`tel:${businessPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-semibold text-sm active:bg-slate-200 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm active:opacity-90 transition-opacity"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
