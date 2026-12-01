<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

const isLanding = computed(() => route.path === '/3d-modelling')
</script>

<template>
 <main
  class="relative min-h-dvh text-warm-white"
  :class="isLanding ? 'bg-deep-brown' : 'bg-soft-olive'"
>

    <!-- Pagina principale -->
    <section
      v-if="isLanding"
      class="relative flex min-h-dvh flex-col overflow-hidden"
    >

      <!-- Sfondo realizzato su Figma -->
      <img
        src="/images/3d-modelling-background.png"
        alt="3D Modelling — Scenographic Set"
        class="absolute inset-0 h-full w-full object-cover md:object-fill"
      />

      <!-- Titolo accessibile -->
      <h1 class="sr-only">3D Modelling</h1>

      <!-- Back to portfolio -->
      <div class="absolute right-0 top-0 z-20 h-16 w-64 md:h-24 md:w-[36%]">

        <svg
          viewBox="0 0 400 96"
          preserveAspectRatio="none"
          class="pointer-events-none absolute inset-0 h-full w-full text-warm-white"
          aria-hidden="true"
        >
          <path
            d="M 28 -80 V 12 A 56 56 0 0 0 84 68 H 400"
            fill="none"
            stroke="currentColor"
            stroke-width="26"
            vector-effect="non-scaling-stroke"
          />
        </svg>

        <RouterLink
          to="/"
          class="absolute right-6 top-[71%] -translate-y-1/2 text-sm font-medium text-deep-brown hover:underline md:right-16 md:text-lg"
        >
          ← BACK TO PORTFOLIO
        </RouterLink>

      </div>

      <!-- Barra inferiore -->
      <nav
        aria-label="3D modelling projects"
        class="relative z-20 mt-auto grid w-full grid-cols-1 divide-y divide-warm-white/30 border-t border-warm-white bg-soft-olive text-warm-white md:grid-cols-2 md:divide-x md:divide-y-0"
      >

        <RouterLink
          to="/3d-modelling/blender"
          class="flex h-12 items-center justify-center font-medium transition-colors hover:bg-deep-brown hover:text-warm-white md:text-xl"
        >
          01 — Blender
        </RouterLink>

        <RouterLink
          to="/3d-modelling/sketchup"
          class="flex h-12 items-center justify-center font-medium transition-colors hover:bg-deep-brown  hover:text-warm-white md:text-xl"
        >
          02 — SketchUp
        </RouterLink>

      </nav>

    </section>

    <!-- Sottopagine Blender e SketchUp -->
    <section v-else class="px-[5%] pb-12 pt-8">

      <div class="flex flex-wrap items-center justify-between gap-4">

        <RouterLink
          to="/3d-modelling"
          class="text-sm hover:underline"
        >
          ← BACK TO 3D MODELLING
        </RouterLink>

        <RouterLink
          to="/"
          class="text-sm hover:underline"
        >
          BACK TO PORTFOLIO
        </RouterLink>

      </div>

      <h1 class="mt-10 text-[10vw] font-bold leading-none md:text-[5vw]">
        3D MODELLING
      </h1>

      <nav class="my-8 flex gap-8 border-b border-warm-white pb-4">

        <RouterLink
          to="/3d-modelling/blender"
          class="hover:underline"
          exact-active-class="font-bold underline"
        >
          01 — Blender
        </RouterLink>

        <RouterLink
          to="/3d-modelling/sketchup"
          class="hover:underline"
          exact-active-class="font-bold underline"
        >
          02 — SketchUp
        </RouterLink>

      </nav>

      <RouterView />

    </section>

  </main>
</template>