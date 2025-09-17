<script>
	export let game = {};

	let iframeEl;

	function enterFullscreen() {
		if (iframeEl.requestFullscreen) {
			iframeEl.requestFullscreen();
		} else if (iframeEl.webkitRequestFullscreen) {
			/* Safari */
			iframeEl.webkitRequestFullscreen();
		} else if (iframeEl.msRequestFullscreen) {
			/* IE11 */
			iframeEl.msRequestFullscreen();
		}
	}
</script>

<div class="iframe">
	<iframe bind:this={iframeEl} src={game.iframePath + "/index.html"} frameborder="0"></iframe>
	<div class="toolbar">
		<img class="thumbnail" src={game.image} alt={game.name} />
		<div class="info">
			<h3 class="name">{game.name}</h3>
			<p class="creator">{game.creator}</p>
		</div>
		<button class="fullscreen-btn" on:click={enterFullscreen}>⛶ Fullscreen</button>
	</div>
</div>

<style>
	.iframe {
		display: flex;
		flex-direction: column;
		background: linear-gradient(135deg, var(--surface-dark) 0%, var(--surface-light) 100%);
		border-radius: 12px;
		overflow: hidden;
		box-shadow: 0 4px 16px var(--shadow-dark);
		border: 1px solid var(--border-light);
		width: 100%;
		max-width: 1000px;
		margin: 0 auto;
	}

	iframe {
		flex: 1;
		min-height: 600px;
		border: none;
		background: var(--bg-primary);
	}

	.toolbar {
		display: flex;
		align-items: center;
		padding: 0.75rem 1rem;
		background: var(--surface-dark);
		border-top: 1px solid var(--border-light);
		gap: 1rem;
	}

	.thumbnail {
		width: 48px;
		height: 48px;
		border-radius: 8px;
		object-fit: cover;
	}

	.info {
		display: flex;
		flex-direction: column;
		flex: 1;
	}

	.name {
		font-size: 1rem;
		font-weight: bold;
		color: var(--font-primary);
		margin: 0;
	}

	.creator {
		font-size: 0.85rem;
		color: var(--text-secondary);
		margin: 0.25rem 0 0;
	}

	.fullscreen-btn {
		display: flex;
		gap: 2rem;
		align-items: center;
	}

	.fullscreen-btn {
		color: var(--font-primary);
		text-decoration: none;
		padding: 0.75rem 1.25rem;
		border-radius: 8px;
		transition: all 0.3s ease;
		font-weight: 600;
		font-size: 0.95rem;
		position: relative;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		background: transparent;
		border: 1px solid transparent;
	}

	.fullscreen-btn:hover {
		background: linear-gradient(135deg, var(--accent-blue), var(--accent-purple));
		color: white;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(78, 205, 196, 0.3);
		border-color: var(--accent-blue);
	}

	.fullscreen-btn::before {
		content: '';
		position: absolute;
		bottom: 0;
		left: 50%;
		width: 0;
		height: 2px;
		background: linear-gradient(135deg, var(--accent-blue), var(--accent-purple));
		transition: all 0.3s ease;
		transform: translateX(-50%);
	}

	.fullscreen-btn:hover::before {
		width: 80%;
	}
</style>
