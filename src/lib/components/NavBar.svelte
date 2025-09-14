<script>
	import { Favicon } from '$lib';
</script>

<nav>
	<a href="/">
		<img src={Favicon} alt="logo" class="navlogo" />
	</a>
</nav>

<style>
	nav {
		background-color: rgba(26, 26, 46, 0.9);
		backdrop-filter: blur(15px);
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
	}

	.navlogo {
		width: 40px;
		height: 40px;
		border-radius: 8px;
	}
</style>
