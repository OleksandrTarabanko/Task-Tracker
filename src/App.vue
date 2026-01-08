<script>
import Header from './components/Header.vue';
import Tasks from './components/Tasks.vue';

export default {
  components: {
    Header,
    Tasks
  },
  data() {
    return {
      tasks: []
    }
  },
  created() {
    this.tasks = [
      {
        id: 1,
        text: "Doctors Appointment",
        day: "March 1st at 2:30pm",
        reminder: true,
      },
      {
        id: 2,
        text: "Meeting at School",
        day: "March 3st at 1:30pm",
        reminder: true,
      },
      {
        id: 3,
        text: "Groceries",
        day: "March 3st at 11:00am",
        reminder: false,
      },
    ]
  }
}

</script>

<template>
  <Header title="Task Tracker" />
  <Tasks :tasks="tasks" />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
