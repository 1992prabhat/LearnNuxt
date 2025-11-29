<template>
	<div>
		<header style="background-color: lightblue; padding: 18px;">
			<h1 style="margin: 0; font-size: 24px;">My Application Header</h1>
			<NuxtLink to="/" style="text-decoration: none; color: darkblue; font-size: 18px;">Home</NuxtLink>
			<NuxtLink to="/admin" style="text-decoration: none; color: darkblue; font-size: 18px;">Admin</NuxtLink>
		</header>

		<main style="padding: 10px;">
			<slot />
		</main>

		<footer style="margin-top: 20px;">
			<p style="text-align: center; padding: 10px; background-color: lightgray; margin: 0;">
				&copy; 2024 My Application. All rights reserved.
			</p>
		</footer>
	</div>
</template>