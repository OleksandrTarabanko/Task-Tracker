<script>
export default {
    name: "Task",
    props: {
        task: Object
    },
    methods: {
    }
}
</script>
<template>
    <div @dblclick="$emit('toggle-reminder', task.id)" :class="[task.reminder ? 'reminder' : '']">
        <h3>
            <p class="task-description">{{ task.text }}</p>
            <svg @click="$emit('delete-task', task.id)" xmlns="http://www.w3.org/2000/svg"
                xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" width="25" height="25" viewBox="0 0 256 256"
                xml:space="preserve">
                <g style="stroke: none; stroke-width: 0; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill: none; fill-rule: nonzero; opacity: 1;"
                    transform="translate(1.4065934065934016 1.4065934065934016) scale(2.81 2.81)">
                    <path
                        d="M 45 0 C 20.187 0 0 20.187 0 45 c 0 24.813 20.187 45 45 45 c 24.813 0 45 -20.187 45 -45 C 90 20.187 69.813 0 45 0 z M 66.897 61.241 c 1.563 1.562 1.563 4.095 0 5.656 c -0.78 0.781 -1.805 1.172 -2.828 1.172 s -2.048 -0.391 -2.828 -1.172 L 45 50.656 L 28.759 66.897 c -0.781 0.781 -1.805 1.172 -2.829 1.172 c -1.024 0 -2.047 -0.391 -2.829 -1.172 c -1.562 -1.562 -1.562 -4.095 0 -5.656 L 39.343 45 L 23.102 28.759 c -1.562 -1.563 -1.562 -4.095 0 -5.657 c 1.563 -1.562 4.095 -1.562 5.657 0 L 45 39.343 l 16.241 -16.241 c 1.561 -1.562 4.094 -1.562 5.656 0 c 1.563 1.562 1.563 4.095 0 5.657 L 50.656 45 L 66.897 61.241 z"
                        style="stroke: none; stroke-width: 1; stroke-dasharray: none; stroke-linecap: butt; stroke-linejoin: miter; stroke-miterlimit: 10; fill-rule: nonzero; opacity: 1;"
                        transform=" matrix(1 0 0 1 0 0) " stroke-linecap="round" />
                </g>
            </svg>
        </h3>
        <p class="day">{{ task.day }}</p>
    </div>
</template>

<style scoped>
div {
    background: #f4f4f4;
    margin: 5px;
    padding: 10px 20px;
    cursor: pointer;
}

div h3 {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0;
    margin: 0;
}

.day {
    margin: 0;
    text-align: start;
}

.task-description {
    margin: 0 0 5px;
}

.reminder {
    border-left: 5px solid green;
}

svg path {
    fill: rgb(0, 0, 0);
    transition: fill 0.2s ease;
}

svg:hover path {
    fill: rgb(213, 8, 8);
}
</style>