<template>
	<div>
		<h1>Reactive State</h1>

		<input type="text" v-model="name" placeholder="Type something..." />
		<p>Your name is: {{ name }}</p>
		<p>Cart Item: {{ cart.items.length }} Total ($ {{ cart.total }})</p>
		<button @click="addItem">Add Item</button>
		<p v-if="isCartBig">Wow! You have a big Cart</p>
	</div>
</template>

<script setup>
	import { ref, reactive, computed, watch} from "vue";

	const name = ref("");

	const cart = reactive({
		items: [],
		total: 0,
	});

	const isCartBig = computed(() => {
		return cart.items.length >= 3;
	});

	watch(name, (newVal, oldVal) => {
		console.log(`Name changed from "${oldVal}" to "${newVal}"`);
	});

	const addItem = () => {
		const newItem = {
			id: cart.items.length + 1,
			price: Math.floor(Math.random() * 100) + 1,
		};
		cart.items.push(newItem);
		cart.total += newItem.price;
	};

</script>