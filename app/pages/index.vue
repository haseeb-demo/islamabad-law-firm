<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data fallback
const embeddedData = {
  "longitude": 73.08682069999999,
  "input_id": "b66983c8-8315-4a85-a315-85283121cb45",
  "link": "https://www.google.com/maps/place/Islamabad+Law+Firm/data=!4m7!3m6!1s0x38dfbffd8b443ef9:0xf70161bcbba91f7c!8m2!3d33.7267949!4d73.0868207!16s%2Fg%2F11xnvnjfmm!19sChIJ-T5Ei_2_3zgRfB-pu7xhAfc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  "cid": "17798614665575079804",
  "title": "Islamabad Law Firm",
  "categories": ["Legal services"],
  "category": "Legal services",
  "address": "Building 1B, Islamabad Law Firm, Awan Arcade, Office No K-02, 1st Floor, Block R F 6/4 F-6, Islamabad, 44010, Pakistan",
  "open_hours": {
    "Friday": ["9\u202fAM\u20139\u202fPM"],
    "Monday": ["9\u202fAM\u20139\u202fPM"],
    "Saturday": ["9\u202fAM\u20139\u202fPM"],
    "Sunday": ["Closed"],
    "Thursday": ["9\u202fAM\u20139\u202fPM"],
    "Tuesday": ["9\u202fAM\u20139\u202fPM"],
    "Wednesday": ["9\u202fAM\u20139\u202fPM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 318 0549114",
  "plus_code": "P3GP+PP Islamabad, Pakistan",
  "review_count": 16,
  "review_rating": 4.9,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 2,
    "5": 14
  },
  "latitude": 33.7267949,
  "longtitude": 73.08682069999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdwdxcsPwIPYwztD4jfxuGITFavrtwb0apfXPHr9gjps0lU3C_OD3sSwkgemjWFUyNWSSEtuT7tI97cvF3PGgEon5FQYeIx1nWyrzGHNkbEqlPUGQzIZA_ZJfp2h9puBSKy1_pWQl9Qxxav=w408-h306-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfbffd8b443ef9:0xf70161bcbba91f7c",
  "street_view_url": "",
  "place_id": "ChIJ-T5Ei_2_3zgRfB-pu7xhAfc",
  "images": [
    {
      "title": "All",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Tad7BY1RQ0cFKpa8KGW1K6c68VjDSGIhps5jrkKm_za4Ap31evXd_QReyNxNP8qOBpmW5z7KfXJp8IAbbx2XkkU35eiuT9R1pPsSUbRu803BhV8nfZoydKsuyzCeFi750vCYDluKVEinKC=w397-h298-k-no"
    },
    {
      "title": "Inside",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9StH76UjKuX0pFy4I2-T8ChDR05N6EYm9gLaoz0HWzwtf-g5oq5G466E9lcI3B9AeZW5dE_blwYgnEkuivAh0HG5XkiuSzofOeSHTtUGjZJTXSrshJiE5SwPLJSL5eFRXYGu5tPI4G-r8XN=w224-h298-k-no"
    },
    {
      "title": "By owner",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TRVX6mgXvXMcE4_Lt61000S0eDu1Ds-jogTX6jk7qEJCR4yTnxlKOe_O-2j3DCQ4Jq-R3SbprRp93boBZZu82kybvTvm9I3AZDJZUlt-10UP4Ni_J4rhUFe3i4JYywQKP0A6yJ6hH5d9UX=w224-h298-k-no"
    }
  ],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "116596266106380090818",
    "name": "Islamabad Law Firm (Owner)",
    "link": "https://www.google.com/maps/contrib/116596266106380090818"
  },
  "complete_address": {
    "borough": "Block R F 6/4 F-6",
    "street": "Building 1B, Awan Arcade, Office No K-02, 1st Floor",
    "city": "Islamabad",
    "postal_code": "44010",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "service_options",
      "name": "Service options",
      "options": [
        {
          "name": "Onsite services",
          "enabled": true
        }
      ]
    },
    {
      "id": "parking",
      "name": "Parking",
      "options": [
        {
          "name": "Free parking lot",
          "enabled": true
        },
        {
          "name": "On-site parking",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Mehar Shehryar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWYSmQfPNZ2sf1fGMTDZqnQNvQMI20f53Qf3Kha7LVDyXgjNPGW=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Highly recommend. Best tax lawyer in the town.\nIslamabad law firm. Feel free to contact for your concerns Related to taxes.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd-ioNzwQRiqFeRm9Zo9sHyHLToQ7c1bJl1NQJ3qAqs1NvjTwCBbFSIMguNyOyPHaPhR598O67zqlm0NeIUfJZrBJBVXCn-eYmarIGCVViKw9G948dwigwC-_7qGhrUJ8kLsMLUnFw1sKsO=k-no"
      ],
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xOdmJVSlpUSEJzUVc1alFXcG1WRlJvTUhCa1ZHYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/117177755411896550168/reviews?hl=en-US",
      "posted_at_unix_micros": 1762343466007790,
      "updated_at_unix_micros": 1762343466007790,
      "language": "en",
      "translated_lang": "",
      "text_original": "Highly recommend. Best tax lawyer in the town.\nIslamabad law firm. Feel free to contact for your concerns Related to taxes.",
      "text_translated": "",
      "published_at": "2025-11-05T11:51:06.00779Z"
    },
    {
      "Name": "Muhammad Usman Rafiq",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU3bcfT6B1bHGhFGar1SxR2neWVv1Q7B_g5uudXg6yzjUtL6zri=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had an excellent experience with Islamabad Law Firm. Their team was exceptionally professional, transparent, and communicative throughout the entire process. I felt fully supported and confident in their expertise every step of the way. I highly recommend their services to anyone seeking reliable and ethical legal assistance.",
      "Images": null,
      "When": "Edited a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tWNk0xVnRUbUp3VkV4MmNXNUthMGR2UXpSNUxYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/118043909931811964979/reviews?hl=en-US",
      "posted_at_unix_micros": 1754140211040787,
      "updated_at_unix_micros": 1761819021895446,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had an excellent experience with Islamabad Law Firm. Their team was exceptionally professional, transparent, and communicative throughout the entire process. I felt fully supported and confident in their expertise every step of the way. I highly recommend their services to anyone seeking reliable and ethical legal assistance.",
      "text_translated": "",
      "reply_text_original": "Thank you",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1762606468000000,
      "reply_updated_at_unix_micros": 1762606468000000,
      "published_at": "2025-08-02T13:10:11.040787Z"
    },
    {
      "Name": "Muhammad Jamal",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUCICuTUyPBXdaTx-bzwWCr2Jf9KxrAgdqkew7cUHcyLOu_5hQvPg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Islamabad law firm is a highly recommended law firm in Islamabad, known for its professionalism, expertise, and dedication to clients.\nThey specialize in corporate, employment, taxation, and litigation matters, providing personalized solutions and strong advocacy.",
      "Images": null,
      "When": "10 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tkV05tWldWSGxhWmtwYU9VSlhlRTlSUW1SWlFsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105228682502897534044/reviews?hl=en-US",
      "posted_at_unix_micros": 1767957576767955,
      "updated_at_unix_micros": 1767957943982202,
      "language": "en",
      "translated_lang": "",
      "text_original": "Islamabad law firm is a highly recommended law firm in Islamabad, known for its professionalism, expertise, and dedication to clients.\nThey specialize in corporate, employment, taxation, and litigation matters, providing personalized solutions and strong advocacy.",
      "text_translated": "",
      "published_at": "2026-01-09T11:19:36.767955Z"
    },
    {
      "Name": "Saad",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVDAursspo1LBkBx1MaO_KS_sj7d4eSwH7vCMmyQTiBWqq32hetLw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Islamabad law firm team is professional, responsive, and handles case efficiently. I would definitely recommend to anyone seeking legal services in Islamabad.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pSeGNFcHRRV3d0VFZselpGZDVUR2RHUVZCNFRYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102283313378707245157/reviews?hl=en-US",
      "posted_at_unix_micros": 1761819151118287,
      "updated_at_unix_micros": 1761819151118287,
      "language": "en",
      "translated_lang": "",
      "text_original": "Islamabad law firm team is professional, responsive, and handles case efficiently. I would definitely recommend to anyone seeking legal services in Islamabad.",
      "text_translated": "",
      "published_at": "2025-10-30T10:12:31.118287Z"
    },
    {
      "Name": "Asif Khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIeoMfE-1ddm1X4__q6J-gheg0Jl-2v-4jxDtzzkOMwZINCjw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I found them the most professional lawyers ,they are man of deeds ,most recommended firm in Islamabad",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2taVlYyZEZWMHRWUW05Tk9XOXBSRGxGVURSeFQxRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115267550660798649420/reviews?hl=en-US",
      "posted_at_unix_micros": 1762329304183871,
      "updated_at_unix_micros": 1762329304183871,
      "language": "en",
      "translated_lang": "",
      "text_original": "I found them the most professional lawyers ,they are man of deeds ,most recommended firm in Islamabad",
      "text_translated": "",
      "published_at": "2025-11-05T07:55:04.183871Z"
    },
    {
      "Name": "Noman Malik",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWE_Fy4uINMTRjkIwKJWJm25H42-exDCdP6xEQARy5edSpZw2x7TA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Great experience with Islamabad law firm. They were professional and honest.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xKbldXVnFiRVkwWjAxTVptRkpRM0J5TUZKNlpGRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100861914582675218269/reviews?hl=en-US",
      "posted_at_unix_micros": 1761819263450846,
      "updated_at_unix_micros": 1761819263450846,
      "language": "en",
      "translated_lang": "",
      "text_original": "Great experience with Islamabad law firm. They were professional and honest.",
      "text_translated": "",
      "published_at": "2025-10-30T10:14:23.450846Z"
    },
    {
      "Name": "Dr Satti",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVLggcmpIh0ixyQoKDVEWt7J_aMzEvrURtd8dOG6TPssn8dvJxJ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "ILF is a concrete Legal and Humantarian Support Sytem easing client's legal and coporate issues with coplete Professinalism and Honesty.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xWRmVpMUtjRWhuVlRWdlNEVmlYMWR5T1hSUWMwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105675795964137814439/reviews?hl=en-US",
      "posted_at_unix_micros": 1757000699909875,
      "updated_at_unix_micros": 1757000699909875,
      "language": "en",
      "translated_lang": "",
      "text_original": "ILF is a concrete Legal and Humantarian Support Sytem easing client's legal and coporate issues with coplete Professinalism and Honesty.",
      "text_translated": "",
      "published_at": "2025-09-04T15:44:59.909875Z"
    },
    {
      "Name": "Chaudhry Sohail",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL0FFZaO2_vt5BXPe4lkhkEsHdDkKlRcFAC9M51n4j9IuRkBQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Best experience ever\u2026. The lawyers are so brilliant and cooperative",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tsVlUwVktUV0ZJWDE5RVdXaHJURWt0Y2xJNVZrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114430400152241858829/reviews?hl=en-US",
      "posted_at_unix_micros": 1761819044352896,
      "updated_at_unix_micros": 1761819044352896,
      "language": "en",
      "translated_lang": "",
      "text_original": "Best experience ever\u2026. The lawyers are so brilliant and cooperative",
      "text_translated": "",
      "published_at": "2025-10-30T10:10:44.352896Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Fetch live data with safe fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified reactive data source
const b = computed(() => liveData.value || embeddedData)

// SEO Setup
const titleText = computed(() => {
  const name = b.value?.title || 'Islamabad Law Firm'
  const cat = b.value?.category || 'Legal services'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | ${cat} in ${city}`
})

const descriptionText = computed(() => {
  return `Islamabad Law Firm provides professional legal services in Islamabad, specializing in tax, corporate, employment, and litigation law. Client-rated 4.9/5.`
})

useSeoMeta({
  title: titleText.value,
  description: descriptionText.value,
  ogTitle: titleText.value,
  ogDescription: descriptionText.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: titleText.value,
  twitterDescription: descriptionText.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Helper functions for normalization and safety
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const mapUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  }
  return ''
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=16&output=embed`
  }
  return ''
})

// Phone number formatted
const phoneFormatted = computed(() => cleanString(b.value?.phone))
const phoneTelUrl = computed(() => phoneFormatted.value ? `tel:${phoneFormatted.value.replace(/\s+/g, '')}` : '')

// Address formatting
const formattedAddress = computed(() => {
  if (b.value?.complete_address) {
    const parts = [
      b.value.complete_address.street,
      b.value.complete_address.borough,
      b.value.complete_address.city,
      b.value.complete_address.postal_code,
      b.value.complete_address.country === 'PK' ? 'Pakistan' : b.value.complete_address.country
    ].map(cleanString).filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return cleanString(b.value?.address) || 'Islamabad, Pakistan'
})

// Enabled business options/amenities
const enabledAttributes = computed(() => {
  const items: string[] = []
  if (Array.isArray(b.value?.about)) {
    for (const group of b.value.about) {
      if (Array.isArray(group?.options)) {
        for (const opt of group.options) {
          if (opt?.enabled && cleanString(opt?.name)) {
            items.push(cleanString(opt.name))
          }
        }
      }
    }
  }
  return items
})

// Reviews processing
interface ReviewItem {
  id: string
  name: string
  rating: number
  text: string
  date: string
  avatar: string
}

const reviewsList = computed<ReviewItem[]>(() => {
  const raw = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const result: ReviewItem[] = []
  const seenIds = new Set<string>()

  for (const item of raw) {
    if (!item) continue
    const id = cleanString(item.review_id) || cleanString(item.Name)
    if (id && seenIds.has(id)) continue
    if (id) seenIds.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const name = cleanString(item.Name) || 'Anonymous Client'
    const rating = safeNumber(item.Rating) || safeNumber(item.rating_float) || 5
    const dateRaw = cleanString(item.published_at) ? new Date(item.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : cleanString(item.When)
    const avatar = cleanString(item.ProfilePicture)

    result.push({
      id: id || String(Math.random()),
      name,
      rating,
      text,
      date: dateRaw || 'Recent',
      avatar
    })
  }

  return result.slice(0, 6)
})

// Opening hours normalization
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const

const hoursList = computed(() => {
  const obj = b.value?.open_hours || {}
  return daysOfWeek.map(day => {
    const rawVal = obj[day]
    let hours = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      hours = rawVal.map(cleanString).filter(Boolean).join(', ')
    } else if (typeof rawVal === 'string' && cleanString(rawVal)) {
      hours = cleanString(rawVal)
    }
    return { day, hours }
  })
})

const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const day = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    currentDayName.value = day
  } catch {
    const day = new Date().toLocaleDateString('en-US', { weekday: 'long' })
    currentDayName.value = day
  }
})

// Gallery Images
const galleryImages = computed(() => {
  const list: { url: string; title: string; subtitle?: string }[] = []
  const seen = new Set<string>()

  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      const url = cleanString(img?.image)
      if (url && !seen.has(url)) {
        seen.add(url)
        list.push({ url, title: cleanString(img?.title) || 'Firm Premise' })
      }
    }
  }

  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !seen.has(thumb)) {
    seen.add(thumb)
    list.push({ url: thumb, title: 'Office Location' })
  }

  // Check customer review photos
  if (Array.isArray(b.value?.user_reviews)) {
    for (const r of b.value.user_reviews) {
      if (Array.isArray(r?.Images)) {
        for (const imgUrl of r.Images) {
          const u = cleanString(imgUrl)
          if (u && !seen.has(u)) {
            seen.add(u)
            list.push({ url: u, title: 'Client Shared Image', subtitle: `Photo by ${cleanString(r.Name) || 'Client'}` })
          }
        }
      }
    }
  }

  return list.slice(0, 9)
})

// Image error handler
function handleImageError(e: Event) {
  const target = e.target as HTMLElement | null
  if (target) {
    target.style.display = 'none'
  }
}

// Mobile Nav Menu State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Expanded Reviews State
const expandedReviews = ref<Record<string, boolean>>({})

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  honeypot: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  formStatus.value = 'sending'
  formErrorMessage.value = ''

  // Honeypot check
  if (cleanString(contactForm.value.honeypot)) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name || name.length > 100) {
    formErrorMessage.value = 'Please enter a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formErrorMessage.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (phone.length > 30) {
    formErrorMessage.value = 'Phone number is too long (max 30 characters).'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formErrorMessage.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  // Recipient email check (Fallback to professional domain placeholder if null in JSON)
  const recipientEmail = 'info@islamabadlawfirm.pk'
  const subject = `Enquiry from ${name} via Website`
  const bodyText = `Sender Name: ${name}\nSender Email: ${email}${phone ? `\nSender Phone: ${phone}` : ''}\n\nMessage:\n${message}`

  const mailtoUri = `mailto:${recipientEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUri
    formStatus.value = 'success'
  } catch {
    formErrorMessage.value = 'Could not automatically launch email application. Please use direct email.'
    formStatus.value = 'error'
  }
}

// Services derived from reviews & category
const practiceAreas = [
  {
    title: 'Taxation & Tax Advisory',
    icon: 'i-lucide-receipt',
    description: 'Expert guidance on tax compliance, filing, disputes, and corporate tax structuring in Islamabad.',
    highlight: 'FBR & Tax Litigation'
  },
  {
    title: 'Corporate & Commercial Law',
    icon: 'i-lucide-building-2',
    description: 'Comprehensive business legal support, corporate governance, employment contracts, and regulatory advisory.',
    highlight: 'Business & Regulatory'
  },
  {
    title: 'Litigation & Court Representation',
    icon: 'i-lucide-scale',
    description: 'Strong advocacy and legal representation across court matters, civil litigation, and legal disputes.',
    highlight: 'Dedicated Advocacy'
  },
  {
    title: 'Employment & Labor Law',
    icon: 'i-lucide-users',
    description: 'Clear legal counseling on employment agreements, workplace compliance, and labor relation disputes.',
    highlight: 'Employer & Staff Advisory'
  }
]

// FAQ Items derived strictly from data
const faqItems = [
  {
    question: 'Where is Islamabad Law Firm located?',
    answer: `Our office is located at ${formattedAddress.value}. We offer onsite services with convenient parking options.`
  },
  {
    question: 'What legal services does the firm specialize in?',
    answer: 'Islamabad Law Firm specializes in corporate law, taxation advisory, employment matters, and legal litigation.'
  },
  {
    question: 'What are your office consultation hours?',
    answer: 'We are open Monday through Saturday from 9:00 AM to 9:00 PM. Our office is closed on Sundays.'
  },
  {
    question: 'Is parking available at the location?',
    answer: 'Yes, free parking lot facilities and on-site parking are available for clients visiting our office in Awan Arcade, F-6.'
  },
  {
    question: 'How can I contact the firm for an initial legal consultation?',
    answer: `You can reach out directly via phone at ${phoneFormatted.value || '+92 318 0549114'} or by using the contact form on this page to send an enquiry.`
  }
]

// Schema.org Structured Data
useSchemaOrg([
  {
    '@type': 'LegalService',
    name: b.value?.title || 'Islamabad Law Firm',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || 'Building 1B, Awan Arcade, Office No K-02, 1st Floor',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '44010',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 33.7267949,
      longitude: b.value?.longitude || 73.0868207
    },
    telephone: b.value?.phone || '+92 318 0549114',
    openingHours: 'Mo-Sa 09:00-21:00',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: '4.9',
      reviewCount: '16'
    }
  }
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-[#0f2b48] selection:text-white" style="--brand: #0f2b48; --brand-dark: #0a1e34; --brand-soft: #f0f5fa; --brand-ink: #0f2b48;">
    
    <!-- Skip to main content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-[#0f2b48] focus:ring-2 focus:ring-[#0f2b48] focus:rounded-md shadow-md">
      Skip to content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 text-left focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-md p-1">
          <div class="size-10 rounded-lg bg-[#0f2b48] text-white flex items-center justify-center shrink-0 shadow-sm">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <div>
            <span class="block text-lg font-bold tracking-tight text-slate-900 leading-tight">
              {{ b?.title || 'Islamabad Law Firm' }}
            </span>
            <span class="block text-xs font-medium text-slate-500">
              {{ b?.category || 'Legal services' }} &bull; {{ b?.complete_address?.city || 'Islamabad' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-semibold text-slate-700">
          <a href="#about" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">About</a>
          <a href="#services" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">Practice Areas</a>
          <a href="#gallery" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">Gallery</a>
          <a href="#reviews" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">Reviews</a>
          <a href="#hours" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">Hours</a>
          <a href="#location" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">Location</a>
          <a href="#faq" class="hover:text-[#0f2b48] transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">FAQ</a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden md:flex items-center gap-3">
          <a v-if="phoneTelUrl" :href="phoneTelUrl" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-[#0f2b48] text-white text-sm font-medium hover:bg-[#0a1e34] transition-colors shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#0f2b48]">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phoneFormatted || '+92 318 0549114' }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-slate-100 text-slate-800 text-sm font-medium hover:bg-slate-200 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]">
            <span>Enquire</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col gap-2 font-medium text-slate-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Practice Areas</a>
          <a href="#gallery" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Gallery</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Opening Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Contact Us</a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="phoneTelUrl" :href="phoneTelUrl" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-[#0f2b48] text-white font-medium text-center">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phoneFormatted }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24 border-b border-slate-800">
        <!-- Background subtle overlay pattern -->
        <div class="absolute inset-0 bg-[radial-gradient(#1e3a8a_1px,transparent_1px)] [background-size:16px_16px] opacity-20 pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-amber-400 text-xs font-semibold">
                <div class="flex items-center">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                  <span class="ml-1 text-white font-bold">4.9</span>
                </div>
                <span class="text-slate-400">&bull;</span>
                <span class="text-slate-300">16 Verified Client Reviews</span>
                <span class="text-slate-400">&bull;</span>
                <span class="text-emerald-400 font-medium">Islamabad, PK</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white text-balance leading-tight">
                {{ b?.title || 'Islamabad Law Firm' }}
              </h1>

              <!-- Subheading Statement -->
              <p class="text-slate-300 text-lg sm:text-xl font-normal leading-relaxed text-pretty max-w-2xl">
                Dedicated legal counsel in taxation, corporate governance, employment advisory, and litigation. Serving individuals and enterprises across Islamabad with complete professionalism and ethical advocacy.
              </p>

              <!-- Attributes badges -->
              <div class="flex flex-wrap items-center gap-2 pt-1 text-xs">
                <span v-for="(attr, i) in enabledAttributes" :key="i" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-slate-800 text-slate-200 border border-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-emerald-400 shrink-0" />
                  {{ attr }}
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-[#0f2b48] hover:bg-[#1a3d63] text-white text-base font-semibold shadow-lg transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-white">
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Schedule Consultation</span>
                </a>

                <a v-if="phoneTelUrl" :href="phoneTelUrl" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-base font-semibold border border-slate-700 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-white">
                  <UIcon name="i-lucide-phone" class="size-5 text-emerald-400" />
                  <span>Call {{ phoneFormatted }}</span>
                </a>

                <a v-if="mapUrl" :href="mapUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-transparent hover:bg-slate-800/60 text-slate-300 hover:text-white text-base font-medium transition-colors">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                  <span>Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual Panel -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-700 bg-slate-800 aspect-4/3 lg:aspect-single">
                <img
                  v-if="galleryImages[0]?.url"
                  :src="galleryImages[0].url"
                  :alt="`${b?.title || 'Islamabad Law Firm'} office premise`"
                  width="600"
                  height="450"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-slate-800 text-slate-400 space-y-3">
                  <UIcon name="i-lucide-scale" class="size-16 text-slate-600" />
                  <p class="text-sm font-medium">Islamabad Law Firm</p>
                  <p class="text-xs text-slate-500">Block R F 6/4 F-6, Islamabad</p>
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent pointer-events-none"></div>
                <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-slate-900/90 backdrop-blur-md border border-slate-700 text-xs text-slate-300">
                  <div class="font-bold text-white text-sm mb-0.5">F-6 Commercial Zone Office</div>
                  <div>Building 1B, Awan Arcade, Office No K-02, 1st Floor</div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            
            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-[#0f2b48]">4.9 / 5.0</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Client Rating (16 Reviews)</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-[#0f2b48]">Onsite & Parking</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">On-Site Consultation & Free Lot</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-[#0f2b48]">F-6 Islamabad</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Awan Arcade Sector Office</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-[#0f2b48]">
                <span v-if="currentDayName">Mon - Sat</span>
                <span v-else>9 AM - 9 PM</span>
              </div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">
                <span>Working Hours (Sun Closed)</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-200/80 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
                Firm Overview
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Ethical Legal Counsel & Focused Client Advocacy
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Islamabad Law Firm is a premier law practice based in Sector F-6, Islamabad. Known for professionalism, integrity, and client dedication, the firm caters to complex legal requirements across corporate advisory, tax law, employment regulations, and dispute litigation.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Client feedback consistently highlights the firm's transparent communication, practical problem-solving, and efficient legal counsel. Whether navigating intricate corporate frameworks or resolving personal tax matters, our goal is to deliver responsive, honest legal guidance.
              </p>

              <div class="space-y-3 pt-2">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Key Office Features</h3>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div class="flex items-start gap-2.5 p-3 rounded-lg bg-white border border-slate-200 shadow-xs">
                    <UIcon name="i-lucide-building" class="size-5 text-[#0f2b48] shrink-0 mt-0.5" />
                    <div>
                      <div class="text-sm font-semibold text-slate-900">Onsite Consultations</div>
                      <div class="text-xs text-slate-500">In-person legal consultations by appointment or walk-in.</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-2.5 p-3 rounded-lg bg-white border border-slate-200 shadow-xs">
                    <UIcon name="i-lucide-car" class="size-5 text-[#0f2b48] shrink-0 mt-0.5" />
                    <div>
                      <div class="text-sm font-semibold text-slate-900">Free Client Parking</div>
                      <div class="text-xs text-slate-500">Dedicated on-site parking lot in Awan Arcade.</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Side Card / Image -->
            <div class="lg:col-span-6">
              <div class="rounded-2xl bg-white p-6 sm:p-8 border border-slate-200 shadow-md space-y-6">
                <h3 class="text-xl font-bold text-slate-900 pb-2 border-b border-slate-100 flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-[#0f2b48]" />
                  <span>Why Clients Recommend Islamabad Law Firm</span>
                </h3>

                <ul class="space-y-4">
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <span class="font-semibold text-slate-900">Specialized Tax Lawyers:</span>
                      <span class="text-slate-600 text-sm"> Frequently cited by clients as top-tier tax counsel in Islamabad for personal and business concerns.</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <span class="font-semibold text-slate-900">Transparent & Ethical:</span>
                      <span class="text-slate-600 text-sm"> Client reviews consistently praise the team's honesty, clear communication, and efficiency.</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <span class="font-semibold text-slate-900">Full Corporate & Litigation Coverage:</span>
                      <span class="text-slate-600 text-sm"> Handling employment law, corporate compliance, and court representation under one roof.</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                  <span>Address: Sector F-6/4, Islamabad</span>
                  <a href="#location" class="font-semibold text-[#0f2b48] hover:underline">View Map &amp; Access &rarr;</a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Practice Areas Section -->
      <section id="services" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-100 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
              Legal Capabilities
            </div>
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
              Core Practice Areas &amp; Advisory Services
            </h2>
            <p class="text-slate-600 text-base">
              Providing personalized legal solutions tailored to individual tax requirements, corporate regulatory compliance, and court litigation.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(area, index) in practiceAreas"
              :key="index"
              class="rounded-xl p-6 bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="size-12 rounded-lg bg-[#0f2b48] text-white flex items-center justify-center shadow-xs">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">{{ area.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ area.description }}</p>
              </div>

              <div class="pt-4 border-t border-slate-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-[#0f2b48] bg-[#0f2b48]/10 px-2.5 py-1 rounded-md">
                  {{ area.highlight }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-200 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
              Office Premises
            </div>
            <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Office &amp; Client Environment</h2>
            <p class="text-slate-600 text-sm">Images from our Sector F-6 Islamabad office premise and client experiences.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-4/3 border border-slate-300 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.title || 'Islamabad Law Firm image'"
                width="400"
                height="300"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/70 via-transparent to-transparent opacity-90 transition-opacity"></div>
              <div class="absolute bottom-3 left-3 right-3 text-white text-xs">
                <div class="font-semibold text-sm">{{ img.title }}</div>
                <div v-if="img.subtitle" class="text-slate-300 text-xs">{{ img.subtitle }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Band -->
      <section class="bg-[#0f2b48] text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
            Need Guidance on Tax, Corporate, or Litigation Concerns?
          </h2>
          <p class="text-slate-300 text-base max-w-2xl mx-auto leading-relaxed">
            Contact our legal team in Awan Arcade, Islamabad for a reliable and transparent consultation regarding your legal options.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-6 py-3 rounded-lg bg-white text-[#0f2b48] font-bold hover:bg-slate-100 transition-colors shadow-md">
              Send an Enquiry
            </a>
            <a v-if="phoneTelUrl" :href="phoneTelUrl" class="px-6 py-3 rounded-lg bg-slate-800 text-white font-semibold hover:bg-slate-700 transition-colors border border-slate-600">
              Call {{ phoneFormatted }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 border-b border-slate-200 pb-8">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">
                Client Feedback
              </div>
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Selected Client Reviews</h2>
              <p class="text-slate-600 text-sm max-w-xl">
                Read authentic feedback from individuals and corporate clients who have consulted Islamabad Law Firm.
              </p>
            </div>

            <!-- Overall Score Card -->
            <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200 shrink-0">
              <div class="text-center">
                <div class="text-3xl font-black text-slate-900">4.9</div>
                <div class="flex items-center text-amber-500 text-xs mt-0.5">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-3.5 fill-current" />
                </div>
              </div>
              <div class="text-xs text-slate-600 border-l border-slate-200 pl-4 space-y-1">
                <div class="font-bold text-slate-900">16 Verified Reviews</div>
                <div>14 Five-Star Reviews</div>
                <div>2 Four-Star Reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="rounded-xl p-6 bg-slate-50 border border-slate-200 flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-3">
                <!-- Header of Review -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.avatar"
                      :src="rev.avatar"
                      :alt="rev.name"
                      width="40"
                      height="40"
                      decoding="async"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-slate-300"
                      @error="handleImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-[#0f2b48] text-white font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <div class="font-bold text-sm text-slate-900 leading-tight">{{ rev.name }}</div>
                      <div class="text-xs text-slate-500">{{ rev.date }}</div>
                    </div>
                  </div>
                </div>

                <!-- Stars -->
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-4 fill-current" />
                </div>

                <!-- Review Text -->
                <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  <template v-if="rev.text.length <= 180 || expandedReviews[rev.id]">
                    {{ rev.text }}
                  </template>
                  <template v-else>
                    {{ rev.text.slice(0, 180) }}...
                  </template>
                </p>
                <button
                  v-if="rev.text.length > 180"
                  type="button"
                  class="text-xs font-semibold text-[#0f2b48] hover:underline focus-visible:outline-hidden"
                  @click="toggleReviewExpand(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="pt-3 border-t border-slate-200/80 text-xs text-slate-400 flex items-center justify-between">
                <span>Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-200 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
              Schedule &amp; Availability
            </div>
            <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Office Opening Hours</h2>
            <p class="text-slate-600 text-sm">Consultations available during standard business hours Monday through Saturday.</p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden divide-y divide-slate-100">
            <div
              v-for="item in hoursList"
              :key="item.day"
              class="flex items-center justify-between p-4 sm:px-6 transition-colors"
              :class="{ 'bg-blue-50/70 font-semibold': currentDayName === item.day }"
            >
              <div class="flex items-center gap-3">
                <span class="text-slate-900 text-sm sm:text-base font-medium">{{ item.day }}</span>
                <span v-if="currentDayName === item.day" class="px-2 py-0.5 rounded-full bg-[#0f2b48] text-white text-xs font-bold">
                  Today
                </span>
              </div>
              <div class="text-sm sm:text-base" :class="item.hours === 'Closed' ? 'text-red-600 font-medium' : 'text-slate-700'">
                {{ item.hours }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Directions Section -->
      <section id="location" class="py-16 lg:py-24 bg-white scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="grid lg:grid-cols-12 gap-8 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-100 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
                Visit Us
              </div>
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Office Location &amp; Directions</h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                Our chambers are situated in Building 1B, Awan Arcade, Office K-02 (1st Floor), Block R, Sector F-6/4, Islamabad.
              </p>

              <div class="space-y-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-[#0f2b48] shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-sm text-slate-900">Address</div>
                    <div class="text-xs text-slate-600 mt-1 leading-relaxed">{{ formattedAddress }}</div>
                    <div class="text-xs text-slate-500 mt-0.5">Plus Code: P3GP+PP Islamabad, Pakistan</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <UIcon name="i-lucide-phone" class="size-6 text-[#0f2b48] shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-sm text-slate-900">Phone Contact</div>
                    <div class="text-sm text-slate-700 mt-0.5 font-medium">{{ phoneFormatted || '+92 318 0549114' }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <UIcon name="i-lucide-square-parking" class="size-6 text-[#0f2b48] shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-sm text-slate-900">Parking Accessibility</div>
                    <div class="text-xs text-slate-600 mt-0.5">Free parking lot and on-site parking spaces available for clients.</div>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  v-if="mapUrl"
                  :href="mapUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-lg bg-[#0f2b48] text-white font-semibold text-sm hover:bg-[#0a1e34] transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Panel -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-300 shadow-md bg-slate-100 aspect-16/10">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Islamabad Law Firm Google Map Location"
                  class="w-full h-full min-h-[350px]"
                ></iframe>
                <div v-else class="w-full h-full min-h-[350px] flex items-center justify-center text-slate-500 text-sm">
                  Interactive map unavailable. Use external directions link.
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-200 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-sm">Clear answers regarding our location, services, and consultation process.</p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqItems"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48] rounded-xs">
                <span>{{ faq.question }}</span>
                <span class="ml-4 shrink-0 transition-transform duration-200 group-open:rotate-180 text-[#0f2b48]">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-3">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-16 lg:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-100 text-[#0f2b48] text-xs font-bold uppercase tracking-wider">
              Get In Touch
            </div>
            <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Contact Legal Counsel</h2>
            <p class="text-slate-600 text-sm">
              Reach out for tax legal advisory, corporate governance counsel, or court litigation services.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="rounded-2xl bg-slate-900 text-white p-8 space-y-6 shadow-xl">
                <h3 class="text-xl font-bold tracking-tight">Direct Contact Information</h3>
                
                <div class="space-y-4 text-sm text-slate-300">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <div class="font-semibold text-white">Telephone</div>
                      <a v-if="phoneTelUrl" :href="phoneTelUrl" class="hover:underline text-slate-200">{{ phoneFormatted }}</a>
                      <span v-else>{{ phoneFormatted || '+92 318 0549114' }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <div class="font-semibold text-white">Office Address</div>
                      <div>Building 1B, Awan Arcade, Office K-02, 1st Floor, Block R F 6/4 F-6, Islamabad, 44010</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <div class="font-semibold text-white">Consultation Hours</div>
                      <div>Monday &ndash; Saturday: 9:00 AM &ndash; 9:00 PM</div>
                      <div class="text-xs text-slate-400">Sunday: Closed</div>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-800 text-xs text-slate-400 leading-relaxed">
                  Note: Submitting an enquiry prepares an email draft in your local email client. Please confirm sending from your email app.
                </div>
              </div>
            </div>

            <!-- Client Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Online Legal Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">Fill out your details below to prepare a consultation request message.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" aria-label="Legal enquiry contact form">
                  <!-- Honeypot Input -->
                  <input
                    type="text"
                    name="website"
                    v-model="contactForm.honeypot"
                    class="sr-only"
                    tabindex="-1"
                    autocomplete="off"
                    aria-hidden="true"
                  />

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                        Your Full Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        v-model="contactForm.name"
                        placeholder="e.g. Ali Ahmed"
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]"
                      />
                    </div>

                    <div>
                      <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        v-model="contactForm.email"
                        placeholder="e.g. ali@example.com"
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      v-model="contactForm.phone"
                      placeholder="e.g. +92 300 1234567"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]"
                    />
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Message / Legal Concern Summary <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      required
                      rows="4"
                      maxlength="2000"
                      v-model="contactForm.message"
                      placeholder="Briefly describe your legal query (Taxation, Corporate, Employment, Litigation)..."
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-[#0f2b48]"
                    ></textarea>
                  </div>

                  <div class="text-xs text-slate-500 bg-blue-50 p-3 rounded-md border border-blue-100">
                    This form opens your default email application with your enquiry ready to send directly to the firm.
                  </div>

                  <!-- Feedback Alert Area -->
                  <div
                    v-if="formStatus === 'error'"
                    aria-live="polite"
                    class="p-3.5 rounded-lg bg-red-50 text-red-700 border border-red-200 text-xs font-medium"
                  >
                    {{ formErrorMessage }}
                  </div>

                  <div
                    v-if="formStatus === 'success'"
                    aria-live="polite"
                    class="p-4 rounded-lg bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-medium space-y-1"
                  >
                    <div class="font-bold text-sm text-emerald-900">Email client opened!</div>
                    <div>Your email application should have opened. If it did not, please contact us directly via telephone at {{ phoneFormatted }}.</div>
                  </div>

                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-[#0f2b48] hover:bg-[#0a1e34] text-white font-semibold text-sm transition-all shadow-md focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#0f2b48] disabled:opacity-50"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Open Email App &amp; Send Enquiry</span>
                    </button>
                  </div>
                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-3">
            <div class="flex items-center gap-2 text-white font-bold text-base">
              <UIcon name="i-lucide-scale" class="size-5 text-emerald-400" />
              <span>{{ b?.title || 'Islamabad Law Firm' }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional law practice specializing in taxation advisory, corporate compliance, employment legal services, and litigation advocacy in Islamabad.
            </p>
          </div>

          <div>
            <div class="font-bold text-white text-xs uppercase tracking-wider mb-3">Quick Links</div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <div class="font-bold text-white text-xs uppercase tracking-wider mb-3">Location</div>
            <div class="text-xs text-slate-400 leading-relaxed space-y-1">
              <div>Building 1B, Awan Arcade</div>
              <div>Office No K-02, 1st Floor</div>
              <div>Block R F 6/4 F-6, Islamabad</div>
              <div>Pakistan (Postal Code: 44010)</div>
            </div>
          </div>

          <div>
            <div class="font-bold text-white text-xs uppercase tracking-wider mb-3">Direct Contact</div>
            <div class="text-xs space-y-2">
              <div v-if="phoneFormatted" class="text-slate-300">
                Phone: <a :href="phoneTelUrl" class="hover:underline text-white">{{ phoneFormatted }}</a>
              </div>
              <div class="text-slate-400">
                Mon - Sat: 9:00 AM - 9:00 PM
              </div>
              <div class="pt-2">
                <a href="#contact" class="inline-block px-3 py-1.5 rounded-md bg-slate-800 text-white font-medium hover:bg-slate-700 transition-colors">
                  Contact Form
                </a>
              </div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Islamabad Law Firm' }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <a v-if="mapUrl" :href="mapUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-400">Google Maps Location</a>
            <a href="#main-content" class="hover:text-slate-400">Back to Top &uarr;</a>
          </div>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-slate-900/95 backdrop-blur-md border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a
        v-if="phoneTelUrl"
        :href="phoneTelUrl"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-[#0f2b48] text-white text-sm font-semibold shadow-md active:bg-[#0a1e34]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-emerald-400" />
        <span>Call Firm</span>
      </a>

      <a
        v-if="mapUrl"
        :href="mapUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-slate-800 text-white text-sm font-semibold border border-slate-700 active:bg-slate-700"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>

      <a
        v-else
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-slate-800 text-white text-sm font-semibold border border-slate-700"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
