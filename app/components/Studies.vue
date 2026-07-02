<template>
    <div id="studies">
        <div>
            <h1>Computer Science Engineering (BSc) Student</h1>
            <h4> <NuxtLink to="https://vik.bme.hu/">BME - VIK</NuxtLink></h4>
        </div>
        <div>
            <h1>Software Developer and Tester (EQF Level 5)</h1>
            <h4><NuxtLink to="https://taszi.hu/">BSZC Trefort</NuxtLink></h4>
        </div>
    </div>
</template>
<style scoped>
h1 {
    width: fit-content;
}
h4 > a {
    color: #a5a094;
}
h4 > a:hover, h4 > a:focus {
    color: #9d2932;
}
#studies {
    
    width: fit-content;
}
#studies > div {
    display: none
}
#studies > div:nth-child(1) {
    display: block
}
</style>
<script setup>
function animateStudies() {
    const studies = document.querySelectorAll("#studies > div");
    let i = 0;
    setInterval(() => {
        studies[i].style.display = "none";
        i = (i + 1) % studies.length;
        studies[i].style.display = "block";
    }, 5000);
}

onMounted(() => {
    animateStudies();
})
</script>