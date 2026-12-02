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
  src="/images/blender-wireframe-olive.png"
  alt=""
  class="pointer-events-none absolute inset-0 h-full w-full object-cover object-[72%_center] md:object-center"
/>
<!-- Geometrie della copertina -->
<svg
  viewBox="0 0 660 444"
  preserveAspectRatio="none"
  class="pointer-events-none absolute inset-0 hidden h-full w-full text-warm-white md:block"
  aria-hidden="true"
>
  <g fill="none" stroke="currentColor">
    <path
      d="M 380 -20 V 464 M 580 -20 V 464"
      stroke-width="12"
      vector-effect="non-scaling-stroke"
      opacity=".55"
    />
    <path
      d="M 680 190 H 365 A 100 115 0 0 0 365 420 H 680"
      stroke-width="1"
      vector-effect="non-scaling-stroke"
      opacity=".7"
    />
    <path
  d="M 680 216 H 365 A 74 89 0 0 0 365 394 H 680"
  stroke-width="1"
  vector-effect="non-scaling-stroke"
  opacity=".7"
/>
    <path
      d="M 65 464 V 444 A 110 100 0 0 1 175 344 H 680"
      class="text-warm-white"
      stroke-width="22"
      vector-effect="non-scaling-stroke"
    />
  </g>
</svg>
<h1
  class="relative z-10 ml-[6%] mt-32 flex flex-col gap-1 font-bold leading-none text-warm-white md:absolute md:right-[3%] md:bottom-[57.207%] md:m-0 md:block md:whitespace-nowrap md:text-[9vw]"
>
  <span class="text-[clamp(2.5rem,15vw,4.5rem)] md:text-[9vw]">3D</span>
<span class="text-[clamp(2.5rem,15vw,4.5rem)] md:text-[9vw]">MODELLING</span>
</h1>

     <!-- Back to portfolio -->
<div class="absolute right-0 top-0 z-20 h-16 w-64 md:h-24 md:w-[42.424%]">
  <svg
    viewBox="0 0 400 96"
    preserveAspectRatio="none"
    class="pointer-events-none absolute inset-0 h-full w-full text-warm-white md:overflow-visible"
    aria-hidden="true"
  >
    <path
      d="M 28 -80 V 12 A 56 56 0 0 0 84 68 H 400"
      class="md:hidden"
      fill="none"
      stroke="currentColor"
      stroke-width="26"
      vector-effect="non-scaling-stroke"
    />

    <path
      d="M 0 -12 C 0 34 58 68 128 68 H 400"
      class="hidden md:block"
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
  class="relative z-20 mt-auto grid w-full grid-cols-1 divide-y divide-deep-brown/30 bg-warm-white md:absolute md:right-0 md:top-[77.477%] md:left-[26.515%] md:mt-0 md:h-[22px] md:w-auto md:-translate-y-1/2 md:grid-cols-2 md:divide-x md:divide-y-0 md:bg-transparent"
>
  <RouterLink
    to="/3d-modelling/blender"
    class="flex h-12 items-center justify-center font-medium text-black transition-colors hover:bg-soft-olive hover:text-white focus-visible:bg-soft-olive focus-visible:text-white md:h-full md:text-sm md:leading-none"
  >
    01 — Blender
  </RouterLink>

  <RouterLink
    to="/3d-modelling/sketchup"
    class="flex h-12 items-center justify-center font-medium text-black transition-colors hover:bg-soft-olive hover:text-white focus-visible:bg-soft-olive focus-visible:text-white md:h-full md:text-sm md:leading-none"
  >
    02 — SketchUp
  </RouterLink>
</nav>

    </section>

    <!-- Sottopagine Blender e SketchUp -->
    <section
  v-else
  class="relative isolate overflow-hidden px-[5%] pb-12 pt-8"
  :class="{ 'min-h-dvh bg-[#101108]': route.path === '/3d-modelling/blender' }"
>
<div
  v-if="route.path === '/3d-modelling/blender' || route.path === '/3d-modelling/sketchup'"
  class="pointer-events-none fixed inset-0 -z-10"
  aria-hidden="true"
>
  <img
    :src="route.path === '/3d-modelling/sketchup'
      ? '/images/sketchup-wireframe-olive.png'
      : '/images/blender-wireframe-olive.png'"
    alt=""
    class="h-full w-full object-cover md:object-center"
    :class="route.path === '/3d-modelling/sketchup'
      ? 'object-[62%_center]'
      : 'object-[72%_center]'"
      
  />
  <div
  v-if="route.path === '/3d-modelling/blender'"
  class="absolute inset-0 bg-black/35 md:hidden"
></div>
  <div
  v-if="route.path === '/3d-modelling/sketchup'"
 
  class="absolute inset-0 bg-black/60"
></div>
</div>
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