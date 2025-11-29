<template>
	<div>
		<h1>Product dynamic page</h1>
		<p>You are viewing: {{ route.params.id }}</p>
		<NuxtLink to="/products">Products</NuxtLink>
	</div>
</template>

<script setup>
	const route = useRoute();

	console.log("Dynamic route id:", route.params.id);
</script>