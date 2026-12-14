<script lang="ts">
	import { page } from '$app/state';
	import favicon from '$lib/assets/favicon.svg';
	import SiteNav from '$lib/components/SiteNav.svelte';
	import './layout.css';

	let { children } = $props();
	const isHome = $derived(page.url.pathname === '/');
	const shareTitle = 'Fez | Amiteye Favour Ofeoritse';
	const shareDescription =
		'Fez, Amiteye Favour Ofeoritse. Frontend and full-stack engineer building product UI, realtime systems, and payment-ready web apps.';
	const shareUrl = $derived(page.url.origin + page.url.pathname);
	const shareImage = $derived(`${page.url.origin}/og.png`);
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Amiteye Favour Ofeoritse</title>
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Fez" />
	<meta property="og:title" content={shareTitle} />
	<meta property="og:description" content={shareDescription} />
	<meta property="og:url" content={shareUrl} />
	<meta property="og:image" content={shareImage} />
	<meta property="og:image:secure_url" content={shareImage} />
	<meta property="og:image:type" content="image/png" />
	<meta property="og:image:width" content="1024" />
	<meta property="og:image:height" content="513" />
	<meta property="og:image:alt" content="Fez portfolio. Amiteye Favour Ofeoritse, with the line Where ideas come to life." />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={shareTitle} />
	<meta name="twitter:description" content={shareDescription} />
	<meta name="twitter:image" content={shareImage} />
	<meta name="twitter:image:alt" content="Fez portfolio. Amiteye Favour Ofeoritse, with the line Where ideas come to life." />
</svelte:head>

<a href="#main" class="skip-link">Skip to content</a>

{#if !isHome}
	<SiteNav />
{/if}

<main id="main">
	{@render children()}
</main>
