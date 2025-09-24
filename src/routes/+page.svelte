<script>
	import { HtmlGames, HtmlGameCard, FlashGameCard, FlashGames, MainAd } from '$lib';
</script>

<main>
	<h1 class="title">Hammerhead <span class="metal">GX</span></h1>

	<section class="game-section">
		<h2 class="sect-title">Featured Games</h2>
		<div class="cards-container">
			{#each HtmlGames as game (game.name)}
				{#if game.visible}
					<div class="card-wrapper">
						<HtmlGameCard {game} />
					</div>
				{/if}
			{/each}
		</div>
	</section>

	<div class="ad">
		<script
			async
			src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5746094822252420"
			crossorigin="anonymous"
		></script>
		<!-- main game grid ad -->
		<ins
			class="adsbygoogle"
			style="display:block"
			data-ad-client="ca-pub-5746094822252420"
			data-ad-slot="1458452987"
			data-ad-format="auto"
			data-full-width-responsive="true"
		></ins>
		<script>
			(adsbygoogle = window.adsbygoogle || []).push({});
		</script>
	</div>

	<section class="game-section">
		<h2 class="sect-title">Classic Games</h2>
		<div class="cards-container">
			{#each FlashGames as game (game.name)}
				<div class="card-wrapper">
					<FlashGameCard {game} />
				</div>
			{/each}
		</div>
	</section>

	<div class="ad">
		<script
			async
			src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5746094822252420"
			crossorigin="anonymous"
		></script>
		<!-- main game grid ad -->
		<ins
			class="adsbygoogle"
			style="display:block"
			data-ad-client="ca-pub-5746094822252420"
			data-ad-slot="1458452987"
			data-ad-format="auto"
			data-full-width-responsive="true"
		></ins>
		<script>
			(adsbygoogle = window.adsbygoogle || []).push({});
		</script>
	</div>
</main>

<style>
	@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400..900&display=swap');
	main {
		padding: 3rem 2rem;
		max-width: 1400px;
		margin: 0 auto;
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		gap: 3rem;
		text-align: center;
	}

	.title {
		font-size: 2rem;
		color: var(--accent-primary);
		margin-bottom: 0rem;
		letter-spacing: 0.05em;
		margin-bottom: 0rem;
		font-family: 'Orbitron';
	}

	.metal {
		background: linear-gradient(135deg, #a0a0a0, #5f6a7d, #a0a0a0);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		text-shadow:
			0 1px 1px rgba(255, 255, 255, 0.1),
			0 -1px 1px rgba(0, 0, 0, 0.4),
			1px 0 1px rgba(0, 0, 0, 0.2),
			-1px 0 1px rgba(255, 255, 255, 0.05);
		letter-spacing: 0.05em;
		margin-bottom: 0rem;
		font-family: 'Orbitron';
	}

	.game-section {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.sect-title {
		font-size: 1.5rem;
		font-weight: 600;
		color: var(--font-primary);
		margin-bottom: 1rem;
	}

	.cards-container {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
		gap: 1.5rem;
	}

	.ad {
		width: fit-content;
		height: fit-content;
		background-color: var(--surface-light);
		margin: 0;
		border-radius: 5px;
		display: block;
	}
</style>
