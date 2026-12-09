<script lang="ts">
	import { page } from '$app/state';
	import favicon from '$lib/assets/favicon.svg';
	import SiteNav from '$lib/components/SiteNav.svelte';
	import './layout.css';

	let { children } = $props();
	const isHome = $derived(page.url.pathname === '/');
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Amiteye Favour Ofeoritse</title>
</svelte:head>

<a href="#main" class="skip-link">Skip to content</a>

{#if !isHome}
	<SiteNav />
{/if}

<main id="main">
	{@render children()}
</main>
