<script>
export default {
    name: "AddTask",
    data() {
        return {
            text: "",
            day: "",
            reminder: false,
        }
    },
    methods: {
        onSubmit(e) {
            e.preventDefault()
            if (!this.text) {
                alert("Please add a task")
                return
            }

            const newTask = {
                id: Math.floor(Math.random() * 100000),
                text: this.text,
                day: this.day,
                reminder: this.reminder
            }

            this.$emit('add-task', newTask)

            this.text = ""
            this.day = ""
            this.reminder = false
        }
    }
}
</script>

<template>
    <form @submit="onSubmit" class="add-form">
        <div class="form-control">
            <label>Task</label>
            <input v-model="text" type="text" name="text" placeholder="Add Task">
        </div>
        <div class="form-control">
            <label>Day & Time</label>
            <input v-model="day" type="text" name="day" placeholder="Add Day & Time">
        </div>
        <div class="form-control form-control-check">
            <label>Set Reminder</label>
            <input v-model="reminder" type="checkbox" name="reminder">
        </div>

        <input type="submit" value="Save Task" class="btn btn-block">
    </form>
</template>

<style scoped>
.add-form {
    margin-bottom: 40px;
}

.form-control {
    margin: 20px 0;
}

.form-control label {
    display: block;
    text-align: start;
}

.form-control input {
    width: 100%;
    height: 40px;
    margin: 5px 0;
    padding: 3px 7px;
    font-size: 17px;
}

.form-control-check {
    display: flex;
    margin: 15px 0;
    align-items: center;
    justify-content: flex-start;
}

.form-control-check label {
    min-width: auto;
}

.form-control-check input {
    max-width: 50px;
    height: 20px;
}

.btn {
    display: block;
    margin: 0 auto;
    padding: 20px 80px;
    font-size: 18px;
    background-color: black;
    color: white;
    border-color: transparent;
    border-radius: 5px;
}
</style>