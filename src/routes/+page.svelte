<script lang="ts">
	import CinemaHome from '$lib/components/CinemaHome.svelte';
	import { profile } from '$lib/data/portfolio';
</script>

<svelte:head>
	<title>Fez | {profile.name}</title>
	<meta
		name="description"
		content="Fez, Amiteye Favour Ofeoritse. Frontend and full-stack engineer shipping product UI, realtime systems, and payments."
	/>
</svelte:head>

<CinemaHome />
