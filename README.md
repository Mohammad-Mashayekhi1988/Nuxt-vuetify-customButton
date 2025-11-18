# CustomButton Component

یک کامپوننت دکمه قابل استفاده مجدد برای **Nuxt 3 / Vue 3** با Vuetify.  
امکان شخصی‌سازی رنگ، آیکن، حاشیه، اندازه و رویداد کلیک دارد.

---

## 📦 نحوه استفاده

کامپوننت را در فایل خود import کنید:

```vue
<script setup lang="ts">
import CustomButton from "./CustomButton.vue";

function handleClick(event: MouseEvent, data: string) {
  console.log("Button clicked:", data);
}
</script>

<template>
  <CustomButton
    text=" button"
    color="primary"
    :btnBorder="true"
    iconPosition="top"
    mdiIcon="mdi-motorbike"
    iconColor="#00ACC1"
    textColor="#fff"
    :iconSize="24"
    :fullWidth="false"
    @onBTNCLICK="handleClick"
  />
</template>
