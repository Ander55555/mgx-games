<script>
	export let game = {};
</script>

<a href={`/play/html/${game.slug}`} class="card-link">
	<div class="card" title={game.name}>
		<div class="image-wrapper">
			<img src={game.image} alt={game.name} loading="lazy" />
		</div>
		<div class="info">
			<h4 class="gameTitle">{game.name}</h4>
			<p class="gameCreator">
				{game.creator && game.creator.includes('Team') ? 'Unknown' : game.creator || 'Unknown'}
			</p>
		</div>
	</div>
</a>

<style>
	.card-link {
		text-decoration: none;
		display: inline-block;
	}

	.card {
		width: 220px;
		height: 220px;
		background: linear-gradient(135deg, var(--surface-dark) 0%, var(--surface-light) 100%);
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 4px 16px var(--shadow-dark);
		border: 1px solid var(--border-light);
		cursor: pointer;
		display: flex;
		flex-direction: column;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}

	.card:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 32px var(--shadow-dark);
		border-color: var(--accent-blue);
	}

	.image-wrapper {
		flex: 1;
		overflow: hidden;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: transform 0.3s ease;
	}

	.image-wrapper img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		transition: transform 0.3s ease;
	}

	.card:hover .image-wrapper img {
		transform: scale(1); /* shrink proportionally on hover */
		border-radius: 0;
	}

	.info {
		text-align: center;
		max-height: 0; /* hide initially */
		opacity: 0;
		overflow: hidden;
		transition:
			max-height 0.3s ease,
			opacity 0.3s ease;
		padding: 0 0.5rem;
		box-sizing: border-box;
	}

	.card:hover .info {
		max-height: 60px; /* enough for title + creator */
		opacity: 1;
	}

	.gameTitle {
		font-weight: bold;
		color: var(--font-primary);
		margin-top: 5px !important;
		margin: 0.25rem 0 0;
		font-size: 1rem;
	}

	.gameCreator {
		color: var(--text-secondary);
		font-size: 0.875rem;
		margin: 0;
		margin-bottom: 5px;
	}
</style>
