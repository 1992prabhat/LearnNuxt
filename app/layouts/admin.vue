<template>
	<div>
		<h1>Admin Dashboard</h1>

		<nav>
			<NuxtLink to="/admin">Home</NuxtLink><br />
			<NuxtLink to="/">Dashboard</NuxtLink>
		</nav>

		<main style="padding: 10px;">
			<slot />
		</main>

		
	</div>
</template>