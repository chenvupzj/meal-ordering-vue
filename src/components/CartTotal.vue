<script setup>
defineProps({
    total: {
        type: Number,
        required: true,
    },
    label: {
        type: String,
        required: true,
    },
})
</script>

<template>
    <p>{{ label }}:NT${{ total }}</p>
</template>