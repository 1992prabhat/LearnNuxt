<template>
	<div>
		<input v-model="newTask" type="text" placeholder="Add new task" />
		<button :disabled="newTask.trim() === ''" @click="addTask">Add Task</button>
		<p v-if="tasks.length === 0">No Taks Yet</p>
		<ul v-else>
			<li v-for="(task, index) in tasks" :key="index">{{index + 1 }}. {{ task }}</li>
		</ul>
	</div>
</template>

<script setup>
	import { ref } from "vue";

	const newTask = ref("");
	const tasks = ref([]);
	const addTask = () => {
		if (newTask.value.trim() !== "") {
			tasks.value.push(newTask.value.trim());
			newTask.value = "";
		}
	};
</script>