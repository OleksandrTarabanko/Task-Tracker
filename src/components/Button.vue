<script>
export default {
    name: "Button",
    props: {
        text: String,
        color: String,
    },
    methods: {
        onClick() {
            this.$emit('btn-click')
        }
    }
}
</script>

<template>
    <button @click="onClick" :style="{ background: color }">{{ text }}</button>
</template>

<style scoped>
button {
    padding: 25px 50px;
    color: white;
    border: 2px black solid;
}
</style>