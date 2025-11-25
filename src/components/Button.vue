<script>
export default {
    name: "Button",
    props: {
        text: String,
        color: String,
    },
    methods: {
        onClick() {
            console.log("qweqweqwe")
        }
    }
}
</script>

<template>
    <button @click="onClick" :style="{ background: color }">{{ text }}</button>
</template>

<style scoped>
button {
    width: 200px;
    height: 70px;
    color: white;
    border: 2px black solid;
}
</style>