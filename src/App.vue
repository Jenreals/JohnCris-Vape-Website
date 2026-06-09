<script setup>
const products = [
  {
    name: 'V2 Burst Pod',
    flavor: 'Mango Lush',
    color: '#ff5a4f',
    description: 'Tropical mango rush with a smooth, rounded finish.',
    price: 'PHP 380',
    tag: 'Best seller',
  },
  {
    name: 'V2 Chill Pod',
    flavor: 'Mint Blast',
    color: '#38d3b4',
    description: 'Clean menthol hit for customers who want a cool draw.',
    price: 'PHP 350',
    tag: '',
  },
  {
    name: 'V2 Blush Pod',
    flavor: 'Strawberry Milk',
    color: '#f472b6',
    description: 'Creamy berry profile with a soft dessert-style note.',
    price: 'PHP 370',
    tag: 'New',
  },
  {
    name: 'V2 Arctic Pod',
    flavor: 'Blueberry Ice',
    color: '#60a5fa',
    description: 'Bright blueberry flavor with a crisp icy exhale.',
    price: 'PHP 360',
    tag: '',
  },
]

const flavors = [
  ['Mango Lush', '#ff5a4f', 'Sweet tropical'],
  ['Mint Blast', '#38d3b4', 'Icy menthol'],
  ['Strawberry Milk', '#f472b6', 'Creamy berry'],
  ['Blueberry Ice', '#60a5fa', 'Cool berry'],
  ['Grape Ice', '#a78bfa', 'Smooth grape'],
  ['Lemon Squeeze', '#facc15', 'Bright citrus'],
]

const trustItems = [
  ['Verified stock', 'Authentic V2 pods sourced for the Philippine market.'],
  ['Same-day dispatch', 'Fast Metro Manila fulfillment for confirmed orders.'],
  ['COD available', 'Cash on delivery accepted for eligible locations.'],
]

const reviews = [
  {
    quote: "The page looks legit and the products are easy to compare. Mango Lush became my daily pod.",
    name: 'Juan D.',
    place: 'Manila',
  },
  {
    quote: 'Quick replies, clean packaging, and the flavor list makes ordering simple.',
    name: 'Marie T.',
    place: 'Quezon City',
  },
  {
    quote: 'Fast delivery and clear pricing. The Strawberry Milk pod is smooth all day.',
    name: 'Carlo R.',
    place: 'BGC',
  },
]
</script>

<template>
  <div class="min-h-screen bg-[#111217] text-[#f4f1ea]">
    <header class="fixed inset-x-0 top-0 z-50 border-b border-white/8 bg-[#111217]/85 backdrop-blur-xl">
      <nav class="mx-auto flex h-20 max-w-7xl items-center justify-between px-5 sm:px-8">
        <a href="#" class="text-2xl font-black tracking-[0.2em] text-white">
          VAPCris<span class="text-[#ff5148]">V2</span>
        </a>

        <div class="hidden items-center rounded-full border border-white/8 bg-white/[0.04] px-2 py-2 text-xs font-black uppercase tracking-[0.16em] text-[#aaa6a0] md:flex">
          <a href="#products" class="rounded-full px-5 py-2 transition hover:bg-white/8 hover:text-white">Products</a>
          <a href="#flavors" class="rounded-full px-5 py-2 transition hover:bg-white/8 hover:text-white">Flavors</a>
          <a href="#about" class="rounded-full px-5 py-2 transition hover:bg-white/8 hover:text-white">Why V2</a>
          <a href="#reviews" class="rounded-full px-5 py-2 transition hover:bg-white/8 hover:text-white">Reviews</a>
        </div>

        <a
          href="#products"
          class="rounded-lg bg-[#ff5148] px-5 py-3 text-xs font-black uppercase tracking-[0.15em] text-white shadow-[0_14px_34px_rgba(255,81,72,0.22)] transition hover:bg-[#ff736c]"
        >
          Shop now
        </a>
      </nav>
    </header>

    <main>
      <section class="relative overflow-hidden px-5 pb-16 pt-28 sm:px-8 lg:pb-24">
        <div class="absolute inset-x-0 top-20 h-px bg-gradient-to-r from-transparent via-white/10 to-transparent"></div>

        <div class="mx-auto grid max-w-7xl items-center gap-12 lg:min-h-[760px] lg:grid-cols-[1fr_0.95fr]">
          <div>
            <p class="mb-6 inline-flex rounded-full border border-[#ff5148]/20 bg-[#ff5148]/10 px-4 py-2 text-xs font-black uppercase tracking-[0.22em] text-[#ffb2ad]">
              Premium pods for adult customers
            </p>
            <h1 class="max-w-4xl text-6xl font-black leading-[0.92] tracking-normal text-white sm:text-7xl lg:text-8xl">
              Smooth pod flavor, without the loud website.
            </h1>
            <p class="mt-7 max-w-2xl text-lg font-semibold leading-8 text-[#aaa6a0]">
              A modern VapeCris storefront with softer dark mode, clear product choices, and the trust cues customers need before ordering.
            </p>

            <div class="mt-9 flex flex-col gap-3 sm:flex-row">
              <a href="#products" class="rounded-lg bg-[#ff5148] px-7 py-4 text-center text-sm font-black uppercase tracking-[0.14em] text-white transition hover:bg-[#ff736c]">
                Browse bestsellers
              </a>
              <a href="#about" class="rounded-lg border border-white/10 bg-white/[0.04] px-7 py-4 text-center text-sm font-black uppercase tracking-[0.14em] text-[#efeae2] transition hover:bg-white/10">
                Why customers trust us
              </a>
            </div>

            <div class="mt-10 grid max-w-2xl gap-3 sm:grid-cols-3">
              <div v-for="item in trustItems" :key="item[0]" class="rounded-lg border border-white/8 bg-white/[0.035] p-4">
                <p class="text-sm font-black text-white">{{ item[0] }}</p>
                <p class="mt-2 text-sm font-semibold leading-6 text-[#89847d]">{{ item[1] }}</p>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="rounded-lg border border-white/10 bg-[#181a20] p-4 shadow-2xl shadow-black/25">
              <div class="rounded-lg bg-[radial-gradient(circle_at_50%_18%,rgba(255,81,72,0.22),transparent_36%),linear-gradient(145deg,#23262d,#14161b)] p-8 sm:p-10">
                <div class="flex items-center justify-between gap-4">
                  <div>
                    <p class="text-xs font-black uppercase tracking-[0.22em] text-[#ffb2ad]">Featured set</p>
                    <h2 class="mt-3 text-3xl font-black text-white sm:text-4xl">Daily Driver Bundle</h2>
                  </div>
                  <p class="rounded-full bg-white/10 px-4 py-2 text-xs font-black uppercase tracking-[0.14em] text-white">Save 8%</p>
                </div>

                <div class="relative mt-14 flex min-h-[330px] items-end justify-center">
                  <div class="absolute bottom-6 h-28 w-72 rounded-full bg-[#ff5148]/20 blur-3xl"></div>
                  <div class="pod-display pod-tall" style="--pod: #ff5148; --delay: 0s">
                    <span>Burst</span>
                  </div>
                  <div class="pod-display pod-short -ml-5" style="--pod: #38d3b4; --delay: .12s">
                    <span>Chill</span>
                  </div>
                  <div class="pod-display pod-mid -ml-5" style="--pod: #f472b6; --delay: .24s">
                    <span>Blush</span>
                  </div>
                </div>

                <div class="mt-10 grid gap-3 rounded-lg border border-white/8 bg-[#111217]/70 p-4 sm:grid-cols-3">
                  <div>
                    <p class="text-xs font-black uppercase tracking-[0.18em] text-[#89847d]">Includes</p>
                    <p class="mt-2 font-black text-white">3 pods</p>
                  </div>
                  <div>
                    <p class="text-xs font-black uppercase tracking-[0.18em] text-[#89847d]">Delivery</p>
                    <p class="mt-2 font-black text-white">Same day</p>
                  </div>
                  <div>
                    <p class="text-xs font-black uppercase tracking-[0.18em] text-[#89847d]">Starts at</p>
                    <p class="mt-2 font-black text-white">PHP 999</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="products" class="px-5 py-16 sm:px-8">
        <div class="mx-auto max-w-7xl">
          <div class="mb-9 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
            <div>
              <p class="mb-3 text-xs font-black uppercase tracking-[0.25em] text-[#ff8d86]">Curated pods</p>
              <h2 class="text-4xl font-black text-white sm:text-5xl">Bestsellers that scan fast.</h2>
            </div>
            <a href="#flavors" class="text-sm font-black uppercase tracking-[0.14em] text-[#c8c0b6] transition hover:text-white">View flavors</a>
          </div>

          <div class="grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
            <article
              v-for="product in products"
              :key="product.name"
              class="group rounded-lg border border-white/8 bg-[#181a20] p-5 transition hover:-translate-y-1 hover:border-white/16 hover:bg-[#1d2027]"
            >
              <div class="relative flex h-56 items-center justify-center rounded-lg bg-[#121419]">
                <p
                  v-if="product.tag"
                  class="absolute left-4 top-4 rounded-full px-3 py-1.5 text-[0.68rem] font-black uppercase tracking-[0.14em]"
                  :class="product.tag === 'New' ? 'bg-[#2d2430] text-[#f9a8d4]' : 'bg-[#33201f] text-[#ffb2ad]'"
                >
                  {{ product.tag }}
                </p>
                <div class="mini-pod transition duration-300 group-hover:-translate-y-2" :style="{ '--pod': product.color }"></div>
              </div>

              <div class="mt-5 flex items-center gap-3">
                <span class="h-2.5 w-2.5 rounded-full" :style="{ backgroundColor: product.color }"></span>
                <p class="text-xs font-black uppercase tracking-[0.18em] text-[#89847d]">{{ product.flavor }}</p>
              </div>
              <h3 class="mt-3 text-xl font-black text-white">{{ product.name }}</h3>
              <p class="mt-3 min-h-14 text-sm font-semibold leading-6 text-[#aaa6a0]">{{ product.description }}</p>
              <div class="mt-6 flex items-center justify-between gap-4">
                <p class="text-xl font-black text-white">{{ product.price }}</p>
                <button class="rounded-lg border border-white/10 bg-white/[0.04] px-4 py-3 text-xs font-black uppercase tracking-[0.12em] text-[#efeae2] transition hover:border-[#ff5148]/50 hover:bg-[#ff5148] hover:text-white">
                  Add
                </button>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="flavors" class="px-5 py-16 sm:px-8">
        <div class="mx-auto grid max-w-7xl gap-8 rounded-lg border border-white/8 bg-[#181a20] p-6 sm:p-8 lg:grid-cols-[0.85fr_1.15fr]">
          <div>
            <p class="mb-3 text-xs font-black uppercase tracking-[0.25em] text-[#ff8d86]">Flavor finder</p>
            <h2 class="text-4xl font-black text-white">Make choosing easy.</h2>
            <p class="mt-5 max-w-lg text-base font-semibold leading-7 text-[#aaa6a0]">
              Customers can quickly understand the taste profile before messaging, checkout, or visiting your shop.
            </p>
          </div>
          <div class="grid gap-3 sm:grid-cols-2">
            <div v-for="flavor in flavors" :key="flavor[0]" class="flex items-center justify-between rounded-lg border border-white/8 bg-[#111217]/80 p-4">
              <div class="flex items-center gap-3">
                <span class="h-3 w-3 rounded-full" :style="{ backgroundColor: flavor[1] }"></span>
                <div>
                  <p class="font-black text-white">{{ flavor[0] }}</p>
                  <p class="mt-1 text-sm font-semibold text-[#89847d]">{{ flavor[2] }}</p>
                </div>
              </div>
              <span class="text-[#89847d]">+</span>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="px-5 py-16 sm:px-8">
        <div class="mx-auto grid max-w-7xl gap-6 lg:grid-cols-3">
          <div class="rounded-lg border border-white/8 bg-[#181a20] p-7 lg:col-span-1">
            <p class="mb-3 text-xs font-black uppercase tracking-[0.25em] text-[#ff8d86]">Why VAPCris</p>
            <h2 class="text-4xl font-black leading-tight text-white">Retail-ready trust, not just style.</h2>
          </div>
          <div class="grid gap-4 sm:grid-cols-3 lg:col-span-2">
            <div v-for="item in trustItems" :key="`about-${item[0]}`" class="rounded-lg border border-white/8 bg-[#181a20] p-6">
              <div class="mb-5 flex h-10 w-10 items-center justify-center rounded-lg bg-[#ff5148]/12 text-[#ff8d86]">
                <span class="h-2.5 w-2.5 rounded-full bg-current"></span>
              </div>
              <h3 class="text-lg font-black text-white">{{ item[0] }}</h3>
              <p class="mt-3 text-sm font-semibold leading-6 text-[#aaa6a0]">{{ item[1] }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="px-5 py-16 sm:px-8">
        <div class="mx-auto max-w-7xl">
          <div class="mb-9">
            <p class="mb-3 text-xs font-black uppercase tracking-[0.25em] text-[#ff8d86]">Social proof</p>
            <h2 class="text-4xl font-black text-white sm:text-5xl">Feels reliable before checkout.</h2>
          </div>

          <div class="grid gap-4 lg:grid-cols-3">
            <article v-for="review in reviews" :key="review.name" class="rounded-lg border border-white/8 bg-[#181a20] p-6">
              <p class="text-sm font-black tracking-[0.2em] text-[#ff8d86]">5.0 RATING</p>
              <p class="mt-5 text-base font-semibold italic leading-7 text-[#c8c0b6]">"{{ review.quote }}"</p>
              <p class="mt-6 text-xs font-black uppercase tracking-[0.18em] text-[#89847d]">{{ review.name }} / {{ review.place }}</p>
            </article>
          </div>
        </div>
      </section>

      <section class="px-5 py-8 sm:px-8">
        <div class="mx-auto flex max-w-7xl flex-col gap-5 rounded-lg border border-[#ff5148]/20 bg-[#2a1818] p-6 sm:flex-row sm:items-center sm:justify-between sm:p-8">
          <div>
            <h2 class="text-3xl font-black text-white">Free Metro Manila delivery from PHP 700</h2>
            <p class="mt-2 font-semibold text-[#ffcbc7]">Cash on delivery available. Same-day dispatch for confirmed orders.</p>
          </div>
          <a href="#products" class="rounded-lg bg-[#ff5148] px-7 py-4 text-center text-sm font-black uppercase tracking-[0.14em] text-white transition hover:bg-[#ff736c]">
            Order now
          </a>
        </div>
      </section>
    </main>

    <footer class="mx-auto grid max-w-7xl gap-10 px-5 py-14 text-[#89847d] sm:px-8 md:grid-cols-[1.2fr_1fr_1fr_1fr]">
      <div>
        <p class="text-2xl font-black tracking-[0.2em] text-white">VAPCris<span class="text-[#ff5148]">V2</span></p>
        <p class="mt-4 max-w-xs font-semibold leading-7">Premium V2 pod systems with a modern storefront built for product clarity.</p>
      </div>
      <div>
        <p class="mb-4 text-xs font-black uppercase tracking-[0.22em] text-[#c8c0b6]">Shop</p>
        <p>All Pods</p>
        <p>New Arrivals</p>
        <p>Bestsellers</p>
      </div>
      <div>
        <p class="mb-4 text-xs font-black uppercase tracking-[0.22em] text-[#c8c0b6]">Support</p>
        <p>Verify Product</p>
        <p>Delivery Info</p>
        <p>Contact</p>
      </div>
      <div>
        <p class="mb-4 text-xs font-black uppercase tracking-[0.22em] text-[#c8c0b6]">Follow</p>
        <p>Facebook</p>
        <p>Instagram</p>
        <p>TikTok</p>
      </div>
      <p class="border-t border-white/8 pt-8 text-sm font-semibold md:col-span-4">
        Copyright 2026 VAPCris PH. For adults 18+ only. Nicotine is addictive.
      </p>
    </footer>
  </div>
</template>

<style scoped>
.pod-display,
.mini-pod {
  --pod: #ff5148;
  position: relative;
  width: 82px;
  height: 236px;
  border: 1px solid rgba(255, 255, 255, 0.13);
  border-radius: 8px;
  background: linear-gradient(180deg, #252832, #12141a);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.03), 0 28px 60px rgba(0,0,0,0.28);
}

.pod-display {
  animation: pod-rise 0.7s ease both;
  animation-delay: var(--delay);
}

.pod-display::before,
.mini-pod::before {
  content: "";
  position: absolute;
  left: 50%;
  top: -82px;
  width: 54px;
  height: 80px;
  transform: translateX(-50%);
  border: 1px solid rgba(255,255,255,0.13);
  border-radius: 8px 8px 4px 4px;
  background: linear-gradient(180deg, #282b34, #171920);
}

.pod-display::after,
.mini-pod::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 32px;
  width: 28px;
  height: 28px;
  transform: translateX(-50%);
  border-radius: 999px;
  background: var(--pod);
  box-shadow: 0 0 32px color-mix(in srgb, var(--pod), transparent 45%);
}

.pod-display span {
  position: absolute;
  bottom: -32px;
  left: 50%;
  transform: translateX(-50%);
  color: rgba(244, 241, 234, 0.38);
  font-size: 0.68rem;
  font-weight: 900;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.pod-tall {
  height: 264px;
}

.pod-short {
  height: 214px;
}

.pod-mid {
  height: 244px;
}

.mini-pod {
  width: 60px;
  height: 154px;
}

.mini-pod::before {
  top: -66px;
  width: 42px;
  height: 64px;
}

.mini-pod::after {
  top: 22px;
  width: 23px;
  height: 23px;
}

@keyframes pod-rise {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 640px) {
  .pod-display {
    width: 62px;
    height: 198px;
  }

  .pod-display::before {
    width: 42px;
    height: 66px;
    top: -68px;
  }
}
</style>
