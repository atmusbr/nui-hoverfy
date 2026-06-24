<script setup>
import { ref, onMounted } from "vue";
import registerTheme from "@utils/registerTheme";
import { theme } from "@stores/theme";
import { useNuiEvent } from "@composables/useNuiEvent";

const keyName = ref("");
const title = ref("");
const legend = ref("");
const display = ref(false);

useNuiEvent("Show", (payload) => {
  keyName.value = payload.Key;
  title.value = payload.Title;
  legend.value = payload.Legend;
  display.value = true;
});

useNuiEvent("Hide", () => {
  display.value = false;
});

onMounted(() => {
  registerTheme({
    main: { rgb: true, fromTo: true, grayscaleCheck: true, default: "#5865f2" },
    mainText: { rgb: true, default: "#ffffff" },
  });
});
</script>

<template>
  <div class="size-full flex items-center justify-center">
    <Transition name="fade-down">
      <div
        v-if="display"
        class="absolute bottom-16 left-1/2 -translate-x-1/2 py-3.5 px-6 rounded-lg ring-1 ring-white/20 text-center overflow-hidden flex items-center gap-3 bg-default"
      >
        <div
          class="absolute z-0 top-0 left-0 size-full bg-default pointer-events-none opacity-50"
        >
          <div
            :class="[
              'absolute -top-28 -left-24 w-48 h-48 opacity-40',
              theme.grayscale
                ? 'bg-shadow-circle-grayscale'
                : 'bg-shadow-circle',
            ]"
          ></div>
          <div
            :class="[
              'absolute -top-14 -left-12 w-48 h-48 opacity-20',
              theme.grayscale
                ? 'bg-shadow-circle-grayscale'
                : 'bg-shadow-circle',
            ]"
          ></div>
          <div
            :class="[
              'absolute -bottom-12 -right-7 w-44 h-44 opacity-25',
              theme.grayscale
                ? 'bg-shadow-circle-grayscale'
                : 'bg-shadow-circle',
            ]"
          ></div>
          <div
            :class="[
              'absolute -bottom-16 -right-14 w-48 h-48 opacity-15',
              theme.grayscale
                ? 'bg-shadow-circle-grayscale'
                : 'bg-shadow-circle',
            ]"
          ></div>
        </div>
        <p class="relative text-white/50">{{ title }}</p>
        <div
          :class="[
            'relative font-semibold text-lg w-9 h-9 min-w-9 min-h-9 rounded-md flex items-center justify-center z-10',
            theme.grayscale ? 'bg-white text-from' : 'bg-main text-mainText',
          ]"
        >
          {{ keyName }}
        </div>
        <p class="relative text-white/50">{{ legend }}</p>
      </div>
    </Transition>
  </div>
</template>
