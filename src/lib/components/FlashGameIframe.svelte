<script>
	import { onMount } from 'svelte';
	export let game = {};

	let containerEl;
	let rufflePlayer;

	function enterFullscreen() {
		if (containerEl.requestFullscreen) {
			containerEl.requestFullscreen();
		} else if (containerEl.webkitRequestFullscreen) {
			containerEl.webkitRequestFullscreen();
		} else if (containerEl.msRequestFullscreen) {
			containerEl.msRequestFullscreen();
		}
	}

	onMount(() => {
		// Dynamically load Ruffle once
		if (!window.RufflePlayer) {
			const script = document.createElement('script');
			script.src = 'https://unpkg.com/@ruffle-rs/ruffle';
			script.onload = () => initRuffle();
			document.body.appendChild(script);
		} else {
			initRuffle();
		}
	});

	function initRuffle() {
		const ruffle = window.RufflePlayer.newest();
		rufflePlayer = ruffle.createPlayer();

		// apply config BEFORE load
		rufflePlayer.config = {
			letterbox: 'on', // add black bars, keep ratio
			scale: 'showAll' // "showAll" is safest, avoids black crash
		};

		// Clear and append player
		containerEl.innerHTML = '';
		containerEl.appendChild(rufflePlayer);

		let path = game.flashPath;
		if (path) {
			// normalize and encode filename
			path = path.replace(/^\.?\/*/, '');
			const parts = path.split('/');
			const filename = encodeURIComponent(parts.pop());
			const safePath = '/' + [...parts, filename].join('/');

			rufflePlayer.load(safePath);
		} else {
			console.warn('No flashPath provided for game:', game);
		}
	}
</script>

<div class="iframe">
	<div bind:this={containerEl} class="flash-container"></div>
	<div class="toolbar">
		<div class="info">
			<h3 class="name">{game.name}</h3>
			<p class="creator">{game.creator}</p>
		</div>
		<button class="fullscreen-btn" on:click={enterFullscreen}>⛶ Fullscreen</button>
	</div>
</div>

<style>
	.flash-container {
		flex: 1;
		width: 100%;
		min-height: 600px;
		background: black;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	/* let Ruffle size itself */
	.flash-container > * {
		min-width: 100%;
		min-height: 100%;
		width: auto !important;
		height: auto !important;
		display: block;
	}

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

	.toolbar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.75rem 1rem;
		background: var(--surface-dark);
		border-top: 1px solid var(--border-light);
	}

	.info {
		display: flex;
		flex-direction: column;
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
		color: var(--font-primary);
		text-decoration: none;
		padding: 0.75rem 1.25rem;
		border-radius: 8px;
		transition: all 0.3s ease;
		font-weight: 600;
		font-size: 0.95rem;
		background: transparent;
		border: 1px solid transparent;
		cursor: pointer;
	}

	.fullscreen-btn:hover {
		background: linear-gradient(135deg, var(--accent-blue), var(--accent-orange));
		color: white;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(78, 205, 196, 0.3);
		border-color: var(--accent-purple);
	}
</style>
