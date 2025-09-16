<script>
	import { Favicon } from '$lib';
</script>

<nav>
	<a href="/">
		<img src={Favicon} alt="logo" class="navlogo" />
	</a>
	<div class="navlinks">
		<a href="/">
			<span class="icon">🏡</span> Home
		</a>
		<a href="/dmca">
			<span class="icon">⚖️</span> DMCA
		</a>
	</div>
</nav>

<style>
	nav {
		background-color: rgba(26, 26, 46, 0.9);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(15px);
		padding: 1rem 2rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
		box-shadow:
			0 8px 32px rgba(0, 0, 0, 0.4),
			0 0 0 1px rgba(255, 255, 255, 0.1);
		position: fixed;
		top: 20px;
		left: 20px;
		right: 20px;
		z-index: 1000;
		border-radius: 16px;
		border: 1px solid var(--border-light);
		transition: all 0.3s ease;
	}

	nav:hover {
		transform: translateY(-2px);
		box-shadow: 0 8px 32px var(--shadow-dark);
		border-color: var(--accent-blue);
	}

	.navlogo {
		width: 55px;
		height: 55px;
		display: flex;
		align-self: center;
		border-radius: 8px;
	}

	.navlinks {
		display: flex;
		gap: 2rem;
		align-items: center;
	}

	.navlinks a {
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

	.navlinks a:hover {
		background: linear-gradient(135deg, var(--accent-blue), var(--accent-purple));
		color: white;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(78, 205, 196, 0.3);
		border-color: var(--accent-blue);
	}

	.navlinks a::before {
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

	.navlinks a:hover::before {
		width: 80%;
	}

	.icon {
		font-size: 1.1rem;
	}
</style>
