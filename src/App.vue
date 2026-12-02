<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useRoute } from 'vue-router'

const currentRoute = useRoute()
const slideDirection = ref<'right' | 'left' | 'down' | 'up' | 'vertical'>('vertical')

watch(
  () => currentRoute.path,
  (to, from) => {
    if (
      (from === '/' && to === '/3d-modelling') ||
      (from === '/graphic-design' && to === '/')
    ) {
      slideDirection.value = 'right'
    } else if (
      (from === '/' && to === '/graphic-design') ||
      (from === '/3d-modelling' && to === '/')
    ) {
      slideDirection.value = 'left'
    } else if (from === '/' && to === '/about-me') {
      slideDirection.value = 'down'
    } else if (from === '/about-me' && to === '/') {
      slideDirection.value = 'up'
    } else {
      slideDirection.value = 'vertical'
    }
  },
  { flush: 'sync' },
)

const slideClasses = computed(() => {
  const useLongerSlide =
    slideDirection.value === 'right' ||
    (slideDirection.value === 'left' && currentRoute.path === '/graphic-design')

  return [
    'transition-transform ease-in-out motion-reduce:transition-none',
    useLongerSlide ? 'duration-[850ms]' : 'duration-700',
  ].join(' ')
})
</script>

<template>
  <div class="grid overflow-clip">
    <RouterView v-slot="{ Component, route }">
      <Transition
        :enter-active-class="slideClasses"
        :leave-active-class="slideClasses"
        :enter-from-class="
          slideDirection === 'right'
            ? '-translate-x-full'
            : slideDirection === 'left'
              ? 'translate-x-full'
              : slideDirection === 'down' ||
                  (slideDirection === 'vertical' && route.path === '/')
                ? '-translate-y-[100dvh]'
                : 'translate-y-[100dvh]'
        "
        :leave-to-class="
          slideDirection === 'right'
            ? 'translate-x-full'
            : slideDirection === 'left'
              ? '-translate-x-full'
              : slideDirection === 'down' ||
                  (slideDirection === 'vertical' && route.path === '/')
                ? 'translate-y-[100dvh]'
                : '-translate-y-[100dvh]'
        "
      >
        <div :key="route.path" class="col-start-1 row-start-1 min-w-0">
          <component :is="Component" />
        </div>
      </Transition>
    </RouterView>
  </div>
</template>