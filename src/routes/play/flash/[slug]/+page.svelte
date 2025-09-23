<script>
	import { FlashGames, FlashGameIframe } from '$lib';
	import { page } from '$app/stores';

	let currentGame = null;

	// Reactively update currentGame whenever the URL changes
	$: {
		const slug = $page.url.pathname.split('/play/flash/')[1];
		currentGame = FlashGames.find((g) => g.slug === slug);
	}
</script>

<svelte:head>
	{#if currentGame}
		<title>{currentGame.name} | HammerHead Games</title>
		<meta
			name="description"
			content="Play {currentGame.name} by {currentGame.creator} free on HammerHead Games. No downloads, just fun."
		/>

		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<meta name="theme-color" content="#1a1a2e" />

		<!-- Open Graph -->
		<meta property="og:title" content="{currentGame.name} | HammerHead Games" />
		<meta property="og:description" content="Play {currentGame.name} free in your browser." />
		<meta property="og:image" content={currentGame.image} />
		<meta property="og:type" content="website" />

		<!-- Twitter -->
		<meta name="twitter:card" content="summary_large_image" />
		<meta name="twitter:title" content="{currentGame.name} | HammerHead Games" />
		<meta name="twitter:description" content="Play {currentGame.name} free on HammerHead Games." />
		<meta name="twitter:image" content={currentGame.image} />
	{/if}
</svelte:head>

<main>
	{#if currentGame}
		<FlashGameIframe game={currentGame} />
	{:else}
		<p class="loading">Loading game...</p>
	{/if}
	<div class="ad">
		<script
			async
			src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5746094822252420"
			crossorigin="anonymous"
		></script>
		<!-- game page ad -->
		<ins
			class="adsbygoogle"
			style="display:block"
			data-ad-client="ca-pub-5746094822252420"
			data-ad-slot="3115591188"
			data-ad-format="auto"
			data-full-width-responsive="true"
		></ins>
		<script>
			(adsbygoogle = window.adsbygoogle || []).push({});
		</script>
	</div>
</main>

<style>
	main {
		padding: 2rem;
		max-width: 1200px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		min-height: 100vh;
	}

	.loading {
		color: var(--text-secondary);
		font-size: 1.2rem;
		margin-top: 3rem;
		text-align: center;
	}

	.ad {
		width: 12px;
		height: 10px;
		background-color: var(--surface-light);
		margin: 0;
		border-radius: 5px;
		display: block;
	}
</style>
