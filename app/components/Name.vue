<template>
    <h1 ref="nameRef">Pety</h1>
</template>

<style scoped>
h1 {
    width: fit-content;
    font-size: 3.5rem;
}
@media (min-width: 550px) {
    h1 {
        font-size: 5rem;
    }
}
</style>

<script setup>
const nameRef = ref(null)
const nameAnimation = [
    {value: "|", delay: 150},
    {value: "P|", delay: 150},
    {value: "P|", delay: 250},
    {value: "Pe", delay: 150},
    {value: "Pet", delay: 150},
    {value: "Peter ", delay: 250},
    {value: "Peter| ", delay: 150},
    {value: "Peter |", delay: 150},
    {value: "Peter H|", delay: 150},
    {value: "Peter Ho|", delay: 150},
    {value: "Peter Hor", delay: 150},
    {value: "Peter Horv", delay: 150},
    {value: "Peter Horva", delay: 150},
    {value: "Peter Horvat", delay: 150},
    {value: "Peter Horvath|", delay: 400},
    {value: "Peter Horvath", delay: -1},
]

function animateName(i  = 0) {
    nameRef.value.innerText = nameAnimation[i].value;

if (nameAnimation[i].delay !== -1) {
        setTimeout(() => {
                animateName(i+1);
        }, nameAnimation[i].delay)
    }
}

onMounted(() => {
    animateName()
})
</script>