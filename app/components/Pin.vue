<template>
    <NuxtLink id="pin" :to="props.to">
        <Icon :name="props.icon" size="40"/>
    </NuxtLink>
</template>
<script setup>
const props = defineProps({
    to: {
        type: String,
        required: true
    },
    icon: {
        type: String,
        required: true
    }
})
</script>
<style scoped>
#pin {
    display: flex;
    justify-content: center;
    align-items: center;
    width: min-content;
}
</style>    