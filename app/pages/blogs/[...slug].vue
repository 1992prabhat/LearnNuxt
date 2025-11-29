<template>
	<h1> Oops page not found!</h1>
	<p>You tried to access: <strong>{{ route.params.slug.join('/') }}</strong></p>
	<p> Go back to <NuxtLink to="/blogs">Blogs Page</NuxtLink></p>
</template>

<script setup>
const route = useRoute();
</script>