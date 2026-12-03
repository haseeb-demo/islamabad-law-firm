<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: "Islamabad Law Firm",
  category: "Legal services",
  address: "Building 1B, Islamabad Law Firm, Awan Arcade, Office No K-02, 1st Floor, Block R F 6/4 F-6, Islamabad, 44010, Pakistan",
  phone: "+92 318 0549114",
  review_count: 16,
  review_rating: 4.9,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdwdxcsPwIPYwztD4jfxuGITFavrtwb0apfXPHr9gjps0lU3C_OD3sSwkgemjWFUyNWSSEtuT7tI97cvF3PGgEon5FQYeIx1nWyrzGHNkbEqlPUGQzIZA_ZJfp2h9puBSKy1_pWQl9Qxxav=w408-h306-k-no",
  images: [
    { title: "All", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Tad7BY1RQ0cFKpa8KGW1K6c68VjDSGIhps5jrkKm_za4Ap31evXd_QReyNxNP8qOBpmW5z7KfXJp8IAbbx2XkkU35eiuT9R1pPsSUbRu803BhV8nfZoydKsuyzCeFi750vCYDluKVEinKC=w397-h298-k-no" },
    { title: "Inside", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9StH76UjKuX0pFy4I2-T8ChDR05N6EYm9gLaoz0HWzwtf-g5oq5G466E9lcI3B9AeZW5dE_blwYgnEkuivAh0HG5XkiuSzofOeSHTtUGjZJTXSrshJiE5SwPLJSL5eFRXYGu5tPI4G-r8XN=w224-h298-k-no" },
    { title: "By owner", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TRVX6mgXvXMcE4_Lt61000S0eDu1Ds-jogTX6jk7qEJCR4yTnxlKOe_O-2j3DCQ4Jq-R3SbprRp93boBZZu82kybvTvm9I3AZDJZUlt-10UP4Ni_J4rhUFe3i4JYywQKP0A6yJ6hH5d9UX=w224-h298-k-no" }
  ],
  open_hours: {
    "Monday": ["9 AM–9 PM"],
    "Tuesday": ["9 AM–9 PM"],
    "Wednesday": ["9 AM–9 PM"],
    "Thursday": ["9 AM–9 PM"],
    "Friday": ["9 AM–9 PM"],
    "Saturday": ["9 AM–9 PM"],
    "Sunday": ["Closed"]
  },
  user_reviews: [
    { Name: "Mehar Shehryar", Rating: 5, Description: "Highly recommend. Best tax lawyer in the town. Islamabad law firm. Feel free to contact for your concerns Related to taxes.", When: "a year ago" },
    { Name: "Muhammad Usman Rafiq", Rating: 5, Description: "I had an excellent experience with Islamabad Law Firm. Their team was exceptionally professional, transparent, and communicative throughout the entire process.", When: "a year ago" },
    { Name: "Muhammad Jamal", Rating: 5, Description: "Islamabad law firm is a highly recommended law firm in Islamabad. They specialize in corporate, employment, taxation, and litigation matters.", When: "10 months ago" },
    { Name: "Dr Satti", Rating: 5, Description: "ILF is a concrete Legal and Humantarian Support Sytem easing client's legal and coporate issues with complete Professionalism and Honesty.", When: "a year ago" }
  ],
  coordinates: { lat: 33.7267949, lng: 73.0868207 },
  maps_link: "https://www.google.com/maps/place/Islamabad+Law+Firm/data=!4m7!3m6!1s0x38dfbffd8b443ef9:0xf70161bcbba91f7c!8m2!3d33.7267949!4d73.0868207!16s%2Fg%2F11xnvnjfmm!19sChIJ-T5Ei_2_3zgRfB-pu7xhAfc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

const services = [
  { title: "Taxation Law", description: "Specialized legal support for tax planning, compliance, and dispute resolution for individuals and businesses." },
  { title: "Corporate Law", description: "Comprehensive services for company formation, governance, mergers, and legal compliance in Pakistan." },
  { title: "Employment Law", description: "Expert guidance on workplace regulations, contracts, and dispute management for employers and employees." },
  { title: "Litigation", description: "Dedicated advocacy and representation across various legal forums for complex civil and commercial matters." }
]

const isMenuOpen = ref(false)

const today = new Date().toLocaleDateString('en-US', { weekday: 'long' })

useSeoMeta({
  title: `${business.title} | Professional Legal Services in Islamabad`,
  description: `Islamabad Law Firm offers expert legal services specializing in Corporate, Taxation, Employment, and Litigation matters. Highly rated legal support in the heart of Islamabad.`,
  ogTitle: business.title,
  ogDescription: `Professional Legal Advocacy and Consulting in Islamabad. Rated ${business.review_rating}/5.`,
  ogImage: business.thumbnail
})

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

const scrollTo = (id: string) => {
  isMenuOpen.value = false
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans">
    <!-- Navigation -->
    <header class="fixed top-0 w-full bg-white/95 backdrop-blur-sm z-50 border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2 cursor-pointer" @click="scrollTo('hero')">
          <div class="w-10 h-10 bg-blue-600 rounded flex items-center justify-center">
            <span class="text-white font-bold text-xl">I</span>
          </div>
          <span class="font-bold text-xl tracking-tight text-gray-900 hidden sm:block">Islamabad Law Firm</span>
          <span class="font-bold text-xl tracking-tight text-gray-900 sm:hidden">ILF</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <button @click="scrollTo('about')" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">About</button>
          <button @click="scrollTo('services')" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Services</button>
          <button @click="scrollTo('reviews')" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Reviews</button>
          <button @click="scrollTo('contact')" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Contact</button>
          <UButton
            icon="i-heroicons-phone"
            size="lg"
            color="blue"
            class="rounded-full shadow-md"
            :to="`tel:${business.phone}`"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <div class="md:hidden">
          <UButton
            variant="ghost"
            color="gray"
            icon="i-heroicons-bars-3"
            @click="isMenuOpen = !isMenuOpen"
          />
        </div>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 py-6 space-y-4">
        <button @click="scrollTo('about')" class="block w-full text-left py-2 text-gray-700 font-medium">About</button>
        <button @click="scrollTo('services')" class="block w-full text-left py-2 text-gray-700 font-medium">Services</button>
        <button @click="scrollTo('reviews')" class="block w-full text-left py-2 text-gray-700 font-medium">Reviews</button>
        <button @click="scrollTo('contact')" class="block w-full text-left py-2 text-gray-700 font-medium">Contact</button>
        <div class="pt-4">
          <UButton
            block
            size="xl"
            color="blue"
            :to="`tel:${business.phone}`"
          >
            Call +92 318 0549114
          </UButton>
        </div>
      </div>
    </header>

    <main class="pt-20">
      <!-- Hero Section -->
      <section id="hero" class="relative py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
              <div class="inline-flex items-center gap-2 bg-blue-50 px-4 py-2 rounded-full text-blue-700 font-medium text-sm">
                <UIcon name="i-heroicons-shield-check" class="w-5 h-5" />
                <span>Premier Legal Firm in Islamabad</span>
              </div>
              <h1 class="text-4xl lg:text-6xl font-bold text-gray-900 leading-tight">
                Professional Legal <span class="text-blue-600">Advocacy</span> & Consultation.
              </h1>
              <p class="text-lg text-gray-600 leading-relaxed max-w-xl">
                Providing expert legal solutions with integrity and dedication. Specialized in Taxation, Corporate law, and Civil Litigation to protect your interests.
              </p>
              <div class="flex flex-wrap gap-4">
                <UButton
                  size="xl"
                  color="blue"
                  class="px-8 py-4 rounded-xl shadow-lg shadow-blue-200"
                  icon="i-heroicons-calendar"
                  @click="scrollTo('contact')"
                >
                  Book Consultation
                </UButton>
                <div class="flex items-center gap-3 px-4">
                  <div class="flex -space-x-2">
                    <UAvatar v-for="i in 3" :key="i" src="" class="ring-2 ring-white" />
                  </div>
                  <div>
                    <div class="flex items-center text-orange-400">
                      <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-solid" class="w-4 h-4" />
                    </div>
                    <p class="text-sm font-semibold">{{ business.review_rating }} Rating ({{ business.review_count }} Reviews)</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="absolute -top-4 -left-4 w-24 h-24 bg-blue-100 rounded-full blur-3xl opacity-60"></div>
              <div class="absolute -bottom-4 -right-4 w-32 h-32 bg-blue-200 rounded-full blur-3xl opacity-40"></div>
              <img
                :src="business.thumbnail"
                alt="Islamabad Law Firm Interior"
                class="relative rounded-2xl shadow-2xl w-full h-[450px] object-cover"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-gray-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-gray-900">4.9</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider font-medium">Google Rating</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-gray-900">16+</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider font-medium">Happy Clients</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-gray-900">9AM</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider font-medium">Open Daily</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-gray-900">Onsite</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider font-medium">Services Available</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 grid grid-cols-2 gap-4">
              <img
                v-for="(img, idx) in business.images"
                :key="idx"
                :src="img.image"
                class="rounded-xl w-full h-64 object-cover shadow-md"
                :alt="img.title"
              />
            </div>
            <div class="order-1 lg:order-2 space-y-6">
              <h2 class="text-3xl font-bold text-gray-900">About Our Firm</h2>
              <div class="w-20 h-1.5 bg-blue-600 rounded-full"></div>
              <p class="text-lg text-gray-600 leading-relaxed">
                Islamabad Law Firm is a premier legal institution known for its professionalism, expertise, and unwavering dedication to clients. Located in the heart of Islamabad, we provide comprehensive legal support across multiple sectors.
              </p>
              <p class="text-gray-600">
                Our team is committed to delivering ethical legal assistance, ensuring every client feels fully supported and confident in our expertise. Whether it's complex corporate litigation or personal taxation matters, we bring a support system of honesty and efficiency.
              </p>
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-heroicons-check-badge" class="text-blue-600 w-6 h-6" />
                  <span>Transparent Processes</span>
                </div>
                <div class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-heroicons-check-badge" class="text-blue-600 w-6 h-6" />
                  <span>Expert Advocacy</span>
                </div>
                <div class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-heroicons-check-badge" class="text-blue-600 w-6 h-6" />
                  <span>Ethical Assistance</span>
                </div>
                <div class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-heroicons-check-badge" class="text-blue-600 w-6 h-6" />
                  <span>Personalized Solutions</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-gray-900 mb-4">Our Legal Expertise</h2>
            <p class="text-gray-600">Tailored legal solutions designed to meet the unique needs of corporate entities and private individuals alike.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition-all hover:-translate-y-1">
              <div class="w-14 h-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-heroicons-scale" class="w-8 h-8 text-blue-600" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
              <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-gray-900">What Our Clients Say</h2>
              <p class="text-gray-600">Join the numerous clients who have trusted us with their legal journeys.</p>
            </div>
            <div class="bg-white px-6 py-4 rounded-2xl shadow-sm border border-gray-100 flex items-center gap-4">
              <div class="text-right">
                <p class="font-bold text-2xl">{{ business.review_rating }}</p>
                <p class="text-xs text-gray-500 uppercase">Google Score</p>
              </div>
              <div class="flex items-center text-orange-400">
                <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-solid" class="w-5 h-5" />
              </div>
            </div>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in business.user_reviews" :key="review.Name" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center text-orange-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-heroicons-star-solid" class="w-4 h-4" />
                </div>
                <p class="text-gray-600 italic">"{{ review.Description }}"</p>
              </div>
              <div class="mt-8 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center font-bold text-blue-600">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <p class="font-bold text-gray-900 text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="py-20 bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-bold mb-6">Visit Our Office</h2>
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <UIcon name="i-heroicons-map-pin" class="w-6 h-6 text-blue-400 mt-1 flex-shrink-0" />
                    <div>
                      <p class="text-lg font-medium">Address</p>
                      <p class="text-gray-400 leading-relaxed">{{ business.address }}</p>
                      <UButton
                        variant="link"
                        color="blue"
                        class="mt-2 p-0 text-blue-400"
                        :to="business.maps_link"
                        target="_blank"
                        icon="i-heroicons-arrow-top-right-on-square"
                      >
                        Get Directions
                      </UButton>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <UIcon name="i-heroicons-phone" class="w-6 h-6 text-blue-400 mt-1 flex-shrink-0" />
                    <div>
                      <p class="text-lg font-medium">Phone</p>
                      <a :href="`tel:${business.phone}`" class="text-gray-400 hover:text-blue-400 transition-colors">{{ business.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <UIcon name="i-heroicons-envelope" class="w-6 h-6 text-blue-400 mt-1 flex-shrink-0" />
                    <div>
                      <p class="text-lg font-medium">Email</p>
                      <p class="text-gray-400">info@islamabadlawfirm.example</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-gray-800 p-8 rounded-2xl">
                <h3 class="text-xl font-bold mb-6">Business Hours</h3>
                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day"
                       class="flex justify-between items-center py-2 border-b border-gray-700 last:border-0"
                       :class="{ 'text-blue-400 font-bold': day === today }">
                    <span class="text-sm uppercase tracking-wider">{{ day }}</span>
                    <span class="text-sm">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 lg:p-12 shadow-2xl text-gray-900">
              <h3 class="text-2xl font-bold mb-8">Professional Inquiry</h3>
              <form class="space-y-6" @submit.prevent>
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label class="text-sm font-semibold">Full Name</label>
                    <input type="text" placeholder="John Doe" class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-semibold">Email Address</label>
                    <input type="email" placeholder="john@example.com" class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label class="text-sm font-semibold">Legal Matter Type</label>
                  <select class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none">
                    <option>Corporate Law</option>
                    <option>Taxation</option>
                    <option>Litigation</option>
                    <option>Other Services</option>
                  </select>
                </div>
                <div class="space-y-2">
                  <label class="text-sm font-semibold">Your Message</label>
                  <textarea rows="4" placeholder="Brief description of your legal concern..." class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none"></textarea>
                </div>
                <UButton
                  size="xl"
                  color="blue"
                  block
                  class="py-4 rounded-xl font-bold"
                  type="submit"
                >
                  Submit Inquiry
                </UButton>
                <p class="text-xs text-center text-gray-500 italic">Please note: Submitting this form does not establish an attorney-client relationship.</p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-50 border-t border-gray-100 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2 space-y-4">
            <div class="flex items-center gap-2">
              <div class="w-8 h-8 bg-blue-600 rounded flex items-center justify-center">
                <span class="text-white font-bold text-lg">I</span>
              </div>
              <span class="font-bold text-xl text-gray-900">Islamabad Law Firm</span>
            </div>
            <p class="text-gray-500 max-w-sm">
              Providing reliable and ethical legal assistance in Islamabad. Dedicated to excellence in Corporate and Taxation Law.
            </p>
            <div class="flex items-center gap-4 pt-2">
              <UButton icon="i-simple-icons-linkedin" variant="ghost" color="gray" />
              <UButton icon="i-simple-icons-facebook" variant="ghost" color="gray" />
              <UButton icon="i-simple-icons-x" variant="ghost" color="gray" />
            </div>
          </div>
          <div>
            <h4 class="font-bold text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-3">
              <li><button @click="scrollTo('about')" class="text-gray-500 hover:text-blue-600">Our Story</button></li>
              <li><button @click="scrollTo('services')" class="text-gray-500 hover:text-blue-600">Practice Areas</button></li>
              <li><button @click="scrollTo('reviews')" class="text-gray-500 hover:text-blue-600">Reviews</button></li>
              <li><button @click="scrollTo('contact')" class="text-gray-500 hover:text-blue-600">Contact Us</button></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-gray-900 mb-6">Practice Areas</h4>
            <ul class="space-y-3">
              <li class="text-gray-500">Taxation Law</li>
              <li class="text-gray-500">Corporate Law</li>
              <li class="text-gray-500">Employment Law</li>
              <li class="text-gray-500">Civil Litigation</li>
            </ul>
          </div>
        </div>
        <div class="border-t border-gray-200 pt-8 flex flex-col md:row items-center justify-between gap-4 text-gray-400 text-sm">
          <p>© {{ new Date().getFullYear() }} Islamabad Law Firm. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-blue-600">Privacy Policy</a>
            <a href="#" class="hover:text-blue-600">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}
</style>
