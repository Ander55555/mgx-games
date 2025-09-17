<script>
	import { HtmlGames, HtmlGameCard, FlashGameCard, FlashGames } from '$lib';
</script>

<main>
	<h1 class="title">Hammerhead Games</h1>
	<div class="cards-container">
		{#each HtmlGames as game (game.name)}
			{#if game.visible}
				<div class="card-wrapper">
					<HtmlGameCard {game} />
				</div>
			{/if}
		{/each}
	</div>
	<h1 class="title">Classic Games</h1>
	<div class="cards-container">
		{#each FlashGames as game (game.name)}
			<div class="card-wrapper">
				<FlashGameCard {game} />
			</div>
		{/each}
	</div>
</main>

<style>
	main {
		padding: 2rem;
		max-width: 1400px;
		margin: 0 auto;
		min-height: 100vh;
		gap: 2rem;
	}

	.title {
		text-align: center;
		font-size: 2rem;
		margin-bottom: 2rem;
		color: var(--accent-primary);
		font-family: 'Inter', sans-serif;
	}

	.cards-container {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
		gap: 1.5rem;
		background: linear-gradient(135deg, var(--surface-dark) 0%, var(--surface-light) 100%);
		border-radius: 16px;
		padding: 2rem;
		box-shadow: 0 8px 32px var(--shadow-dark);
		border: 1px solid var(--border-light);
	}
</style>
