<script setup>
const props = defineProps({
  itemObj: Object,
});

const emit = defineEmits(["delete-item", "toggle-item"]);
</script>

<template>
  <li>
    <input
      type="checkbox"
      :checked="itemObj.packed"
      @change="emit('toggle-item', itemObj.id)"
    />

    <span :style="itemObj.packed ? { textDecoration: 'line-through' } : {}">
      {{ itemObj.quantity }} {{ itemObj.description }}
    </span>

    <button @click="emit('delete-item', itemObj.id)">❌</button>
  </li>
</template>
