<script>
	export let game = {};
</script>

<a href={`/play/html/${game.slug}`} class="card-link">
	<div class="card" title={game.name}>
		<div class="image-wrapper">
			<img src={game.image} alt={game.name} />
		</div>
		<div class="info">
			<h4 class="gameTitle">{game.name}</h4>
			<p class="gameCreator">{game.creator}</p>
		</div>
	</div>
</a>

<style>
	.card-link {
		text-decoration: none; /* remove default link styling */
	}

	.card {
		width: 220px;
		height: 280px;
		background: linear-gradient(135deg, var(--surface-dark) 0%, var(--surface-light) 100%);
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 4px 16px var(--shadow-dark);
		border: 1px solid var(--border-light);
		display: flex;
		flex-direction: column;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.card:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 32px var(--shadow-dark);
		border-color: var(--accent-blue);
	}

	.image-wrapper {
		flex: 0 0 160px;
		display: flex;
		align-items: center;
		justify-content: center;
		overflow: hidden;
		background: var(--bg-primary);
	}

	.image-wrapper img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.info {
		flex: 1;
		padding: 0.75rem 1rem;
		display: flex;
		flex-direction: column;
		justify-content: center;
		text-align: center;
	}

	.gameTitle {
		font-weight: bold;
		color: var(--font-primary);
		margin-bottom: 0.25rem;
		font-size: 1rem;
	}

	.gameCreator {
		color: var(--text-secondary);
		font-size: 0.875rem;
	}
</style>
