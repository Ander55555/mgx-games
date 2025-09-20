<script>
	export let game = {};
</script>

<a href={`/play/flash/${game.slug}`} class="card-link">
	<div class="card" title={game.name}>
		<div class="info">
			<h4 class="gameTitle">{game.name}</h4>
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
		height: 80px; /* shorter */
		background: linear-gradient(135deg, var(--surface-dark) 0%, var(--surface-light) 100%);
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 4px 16px var(--shadow-dark);
		border: 1px solid var(--border-light);
		display: flex;
		flex-direction: column;
		cursor: pointer;
		transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
	}

	.card:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 32px var(--shadow-dark);
		border-color: var(--accent-blue);
	}

	.info {
		flex: 1;
		display: flex;
		align-items: center;
		justify-content: center;
		text-align: center;
		padding: 0 0.75rem;
	}

	.gameTitle {
		font-weight: bold;
		color: var(--font-primary);
		font-size: 1rem;
		margin: 0;
	}
</style>
