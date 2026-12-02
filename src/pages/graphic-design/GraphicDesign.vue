<script setup lang="ts">
import { ref } from 'vue'

type Artwork = { file: string; alt: string; caption: string }

const artworkDialog = ref<HTMLDialogElement | null>(null)
const selectedArtwork = ref<Artwork | null>(null)

function openArtwork(event: MouseEvent, image: Artwork) {
  if (
    event.ctrlKey || event.metaKey || event.shiftKey || event.altKey ||
    !artworkDialog.value
  ) return

  event.preventDefault()
  selectedArtwork.value = image
  artworkDialog.value.showModal()
}
const assets = `${import.meta.env.BASE_URL}projects/graphic-design/`

const infographic = [
  {
    file: 'suolo-fronte.png',
    alt: 'Sustainable Soil Management infographic',
    caption: '01 — Main Infographic',
  },
  {
    file: 'suolo-retro.png',
    alt: 'Foldable brochure layout',
    caption: '02 — Foldable Brochure',
  },
]

const carousel = [
  {
    file: 'suolo-slide-2.png',
    alt: 'Soil degradation',
    caption: '01 — Soil Degradation',
  },
  {
    file: 'suolo-slide-1.png',
    alt: 'Sustainable solutions',
    caption: '02 — Sustainable Solutions',
  },
]

function goToSection(id: string) {
  const section = document.getElementById(id)
  if (!section) return

  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

  section.focus({ preventScroll: true })
  section.scrollIntoView({ behavior: reduceMotion ? 'instant' : 'smooth' })
}
const artworks = [...infographic, ...carousel]

function stepArtwork(direction: number) {
  if (!selectedArtwork.value) return

  const index = artworks.indexOf(selectedArtwork.value)
  selectedArtwork.value =
    artworks[(index + direction + artworks.length) % artworks.length] ?? null
}
</script>

<template>
  <main class="graphic-design min-h-screen text-warm-white">
   <header class="graphic-design-header pt-8 md:pt-10">

  
      <div class="px-[6%]">
        <RouterLink to="/" class="text-sm font-medium hover:underline">
          ← Back to portfolio
        </RouterLink>

        <h1 class="mt-8 text-[clamp(2.4rem,8vw,9rem)] font-bold leading-[0.94] tracking-tight md:mt-12">
          GRAPHIC DESIGN
        </h1>
      </div>

      <div class="graphic-hero mt-4">
        <div class="graphic-hero__line" aria-hidden="true">
          <svg
            viewBox="0 0 160 440"
            preserveAspectRatio="none"
            class="block h-full w-full overflow-visible"
          >
            <defs>
              <path
                id="graphic-design-stepped-arc"
                d="M 0 440 C 88 440 160 342 160 220 C 160 98 88 0 0 0"
                pathLength="100"
                fill="none"
                stroke="currentColor"
                stroke-linecap="butt"
                vector-effect="non-scaling-stroke"
              />
            </defs>

           <use href="#graphic-design-stepped-arc" stroke-width="1" />
<use href="#graphic-design-stepped-arc" stroke-width="9" stroke-dasharray="82 1000" />
<use href="#graphic-design-stepped-arc" stroke-width="17" stroke-dasharray="67 1000" />
<use href="#graphic-design-stepped-arc" stroke-width="26" stroke-dasharray="52 1000" />
<use href="#graphic-design-stepped-arc" stroke-width="35" stroke-dasharray="37 1000" />
<use href="#graphic-design-stepped-arc" stroke-width="44" stroke-dasharray="22 1000" />
          </svg>
        </div>

        <div class="graphic-hero__content grid items-center gap-8 border-t py-8 md:items-end md:py-10">
          <div>
            <h2 class="max-w-[16ch] text-[clamp(1.65rem,3vw,3.8rem)] font-bold leading-tight">
              Sustainable Soil Management
            </h2>
            <p class="mt-4 max-w-[38ch] text-sm leading-relaxed md:text-base">
              A visual communication project exploring soil degradation and sustainable
              land management through infographics, illustrations and social media content.
            </p>
          </div>

         <div class="graphic-preview">
  <a
    :href="assets + infographic[1].file"	@click="openArtwork($event, infographic[1])"
    target="_blank"
    rel="noopener"
    class="graphic-preview__back"
  >
    <img
      :src="assets + infographic[1].file"
      alt="Open the foldable brochure in a new tab"
      class="block h-auto w-full"
    />
  </a>

  <a
    :href="assets + infographic[0].file"	@click="openArtwork($event, infographic[0])"
    target="_blank"
    rel="noopener"
    class="graphic-preview__front"
  >
    <img
      :src="assets + infographic[0].file"	
      alt="Open the full Sustainable Soil Management infographic in a new tab"
      class="block max-h-[22rem] max-w-full object-contain md:max-h-[min(49vh,33rem)]"
    />
  </a>
</div>
        </div>

        <nav
          aria-label="Graphic Design projects"
          class="graphic-hero__nav grid grid-cols-2 text-warm-white"
        >
          <button
            type="button"
            class="min-h-11 cursor-pointer px-2 text-center text-xs font-semibold focus-visible:outline-2 focus-visible:-outline-offset-4 md:text-sm"
            @click="goToSection('soil-infographic')"
          >
            01 — Infographic
          </button>

          <button
            type="button"
            class="min-h-11 cursor-pointer border-l border-warm-white/30 px-2 text-center text-xs font-semibold focus-visible:outline-2 focus-visible:-outline-offset-4 md:text-sm"
            @click="goToSection('instagram-carousel')"
          >
            02 — Instagram Carousel
          </button>
        </nav>
      </div>
    </header>

    <div class="mx-auto max-w-7xl px-6 pb-16 md:px-12">
      <section
        id="soil-infographic"
        aria-labelledby="infographic-title"
        tabindex="-1"
        class="mt-12 scroll-mt-6 md:mt-20"
      >
        <h2 id="infographic-title" class="text-3xl font-bold md:text-4xl">
          Infographic &amp; Brochure
        </h2>

        <div class="mt-8 grid items-start gap-8 md:grid-cols-3">
          <figure
            v-for="(image, index) in infographic"
            :key="image.file"
            :class="{ 'md:col-span-2': index === 0 }"
          >
            <a :href="assets + image.file" target="_blank" rel="noopener" class="block" @click="openArtwork($event, image)">
              <img
                :src="assets + image.file"
                :alt="image.alt"
                class="h-auto w-full"
                loading="lazy"
              />
            </a>
            <figcaption class="mt-3 border-b border-warm-white/30 pb-2 text-sm">
              {{ image.caption }}
            </figcaption>
          </figure>
        </div>
      </section>

      <section
        id="instagram-carousel"
        aria-labelledby="carousel-title"
        tabindex="-1"
        class="mt-16 grid scroll-mt-6 items-start gap-8 border-t border-warm-white/30 pt-8 md:mt-20 md:grid-cols-3"
      >
        <div>
          <h2 id="carousel-title" class="text-3xl font-bold md:text-4xl">
            Instagram Carousel
          </h2>
          <p class="mt-4 max-w-xs leading-relaxed">
            A visual narrative showing the contrast between degraded environments
            and sustainable practices, adapted for digital communication.
          </p>
        </div>

        <div class="grid grid-cols-2 gap-3 md:col-span-2 md:gap-6">
          <figure v-for="image in carousel" :key="image.file">
            <a :href="assets + image.file" target="_blank" rel="noopener" class="block">
              <img
                :src="assets + image.file"
                :alt="image.alt"
                class="h-auto w-full"
                loading="lazy"
              />
            </a>
            <figcaption class="mt-3 text-xs md:text-sm">
              {{ image.caption }}
            </figcaption>
          </figure>
        </div>
      </section>
    </div>
  <dialog
  ref="artworkDialog"
  class="artwork-dialog"
  aria-label="Artwork preview"
  @keydown.left.prevent="stepArtwork(-1)"
@keydown.right.prevent="stepArtwork(1)"
>
  <div v-if="selectedArtwork">
    <div class="mb-3 flex items-center justify-between gap-4 text-sm">
      <a
        :href="assets + selectedArtwork.file"
        target="_blank"
        rel="noopener"
        class="underline underline-offset-4"
      >
        Open original ↗
      </a>

      <form method="dialog">
        <button type="submit" class="cursor-pointer px-3 py-2" autofocus>
          Close ×
        </button>
      </form>
    </div>

    <img
      :src="assets + selectedArtwork.file"
      :alt="selectedArtwork.alt"
      class="mx-auto block max-h-[78dvh] max-w-full object-contain"
    />
    <div class="mt-4 grid grid-cols-[auto_minmax(0,1fr)_auto] items-center gap-3 border-t border-warm-white/30 pt-3">
  <button
    type="button"
    aria-label="Previous artwork"
    class="grid min-h-11 min-w-11 cursor-pointer place-items-center border border-warm-white/40 hover:bg-soft-olive focus-visible:bg-soft-olive"
    @click="stepArtwork(-1)"
  >
    ←
  </button>

  <p class="text-center text-xs md:text-sm" aria-live="polite">
    <span class="block">{{ selectedArtwork.caption.split(' — ')[1] }}</span>
    <span class="mt-1 block tabular-nums text-warm-white/70">
      {{ String(artworks.indexOf(selectedArtwork) + 1).padStart(2, '0') }}
      /
      {{ String(artworks.length).padStart(2, '0') }}
    </span>
  </p>

  <button
    type="button"
    aria-label="Next artwork"
    class="grid min-h-11 min-w-11 cursor-pointer place-items-center border border-warm-white/40 hover:bg-soft-olive focus-visible:bg-soft-olive"
    @click="stepArtwork(1)"
  >
    →
  </button>
</div>
  </div>
</dialog>
  </main>
</template>

<style scoped>
.graphic-design {
  --graphic-wine: #98463c;
  background-color: #211613;
}

.graphic-hero {
  --band-height: 44px;
  position: relative;
}

.graphic-hero__content {
  padding-inline: 6%;
  border-top-color: var(--graphic-wine);
}

.graphic-hero__nav {
  min-height: var(--band-height);
  background-color: var(--graphic-wine);
}

.graphic-hero__nav button:hover,
.graphic-hero__nav button:focus-visible {
  background-color: var(--color-soft-olive, #5d5130);
}

.graphic-hero__line {
  display: none;
  color: var(--graphic-wine);
}

@media (min-width: 48rem) {
  .graphic-hero {
    --arc-start: 78%;
    --arc-width: 17%;
  }

  .graphic-hero__content {
    width: var(--arc-start);
    grid-template-columns: minmax(0, 4fr) minmax(0, 6fr);
  }

  .graphic-hero__nav {
    width: calc(var(--arc-start) + 1px);
  }

  .graphic-hero__line {
    display: block;
    position: absolute;
    top: 0.5px;
    bottom: calc(var(--band-height) / 2);
    left: var(--arc-start);
    width: var(--arc-width);
    pointer-events: none;
  }
}
.graphic-preview {
  display: grid;
  min-width: 0;
  justify-items: center;
}

.graphic-preview__front {
  display: block;
  max-width: 100%;
}

.graphic-preview__back {
  display: none;
}

@media (min-width: 64rem) {
  .graphic-preview {
    position: relative;
    isolation: isolate;
    justify-items: start;
    padding-top: 1.75rem;
    padding-right: 14%;
  }

  .graphic-preview__back {
    position: absolute;
    top: 0;
    right: 0;
    z-index: 1;
    display: block;
    width: 48%;
    transform: rotate(4deg);
    box-shadow: 0 0.75rem 2rem #0005;
  }

  .graphic-preview__front {
    position: relative;
    z-index: 2;
    box-shadow: 0 1rem 2.5rem #0005;
  }

  .graphic-preview__back:hover,
  .graphic-preview__back:focus-visible {
    z-index: 3;
  }
}

.graphic-preview a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 4px;
}
.artwork-dialog {
  position: fixed;
  inset: 0;
  margin: auto;
  width: max-content;
  max-width: calc(100vw - 2rem);
  max-height: calc(100dvh - 2rem);
  overflow: auto;
  border: 1px solid var(--graphic-wine, #98463c);
  padding: 1rem;
  background: #211613;
  color: #f1eee9;
}

.artwork-dialog::backdrop {
  background: rgb(18 12 10 / 88%);
}
@media (min-width: 48rem) {
  .graphic-design-header {
    --seam-y: 72px;
    --arc-start: 78%;
    --arc-width: 17%;
    position: relative;
  }

  .graphic-design-header::before {
    content: '';
    position: absolute;
    top: var(--seam-y);
    left: 0;
    width: calc(var(--arc-start) + 1px);
    height: 1px;
    background-color: var(--graphic-wine);
    pointer-events: none;
  }

  .graphic-design-header .graphic-hero {
    position: static;
  }

  .graphic-design-header .graphic-hero__content {
    border-top-color: transparent;
  }

  .graphic-design-header .graphic-hero__line {
    top: calc(var(--seam-y) + 0.5px);
  }
}
</style>
