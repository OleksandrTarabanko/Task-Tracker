<script>
import Button from './Button.vue';

export default {
    name: "Header",
    props: {
        title: String,
        showAddTask: Boolean,
    },
    components: {
        Button,
    }
}
</script>


<template>
    <header>
        <h1>{{ title }}</h1>
        <Button @btn-click="$emit('toggle-add-task')" :text="showAddTask ? 'Close' : 'Add Task'"
            :color="showAddTask ? 'darkred' : 'green'" />
    </header>
</template>


<style scoped>
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 50px;
    margin-bottom: 20px;
}

header button {
    cursor: pointer;
}
</style>