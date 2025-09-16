<script>
	import { NavBar, Footer, Favicon } from '$lib';
	import '../app.css'
</script>

<svelte:head>
	<title>HammerHead Games</title>
	<link rel="shortcut icon" href={Favicon} type="image/x-icon" />

	<!-- Primary Meta Tags -->
	<meta
		name="description"
		content="Play free browser games instantly at HammerHead Games. No downloads, no hassle, just fun."
	/>
	<meta
		name="keywords"
		content="browser games, online games, free games, web games, instant play, HammerHead Games"
	/>
	<meta name="author" content="HammerHead Games" />
	<meta name="robots" content="index, follow" />
	<meta name="language" content="en" />

	<!-- Responsive -->
	<meta name="viewport" content="width=device-width, initial-scale=1.0" />
	<meta name="theme-color" content="#1a1a2e" />

	<!-- Canonical URL -->
	<link rel="canonical" href="https://hammerhead-games.vercel.app/" />

	<!-- Open Graph / Facebook -->
	<meta property="og:title" content="HammerHead Games" />
	<meta
		property="og:description"
		content="Play free browser games instantly at HammerHead Games."
	/>
	<meta property="og:image" content="/social-preview.png" />
	<meta property="og:url" content="https://hammerhead-games.vercel.app/" />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="HammerHead Games" />

	<!-- Twitter -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="HammerHead Games" />
	<meta
		name="twitter:description"
		content="Play free browser games instantly. No downloads, no hassle, just fun."
	/>
	<meta name="twitter:image" content="/favicon.png" />
	<meta name="twitter:site" content="@HammerHeadGames" />
</svelte:head>

<NavBar />
<slot />
<Footer />
