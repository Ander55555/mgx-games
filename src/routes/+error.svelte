<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';

	export let error;
	export let status;

	let countdown = 10; // seconds

	onMount(() => {
		const timer = setInterval(() => {
			countdown -= 1;
			if (countdown <= 0) {
				clearInterval(timer);
				goto('/'); // redirect home
			}
		}, 1000);
	});

	let title;
	let message;

	if (status === 404) {
		title = 'Page Not Found';
		message = 'Oops! The page you are looking for does not exist.';
	} else if (status === 500) {
		title = 'Server Error';
		message = 'Oops! Something went wrong on our end. Try again later.';
	} else {
		title = `Error ${status}`;
		message = error?.message || 'An unexpected error occurred.';
	}
</script>

<svelte:head>
	<title>{title}</title>
</svelte:head>

<main>
	<div class="error-card">
		<h1>{status}</h1>
		<h2>{title}</h2>
		<p>{message}</p>
		<p class="redirect">
			Redirecting to <a href="/">home</a> in {countdown} seconds...
		</p>
	</div>
</main>

<style>
	main {
		display: flex;
		justify-content: center;
		align-items: center;
		height: 100vh;
		text-align: center;
		background: linear-gradient(135deg, var(--surface-light), var(--surface-dark));
		padding: 2rem;
		box-sizing: border-box;
	}

	.error-card {
		background: var(--bg-primary);
		padding: 2rem 3rem;
		border-radius: 16px;
		box-shadow: 0 8px 32px var(--shadow-dark);
		max-width: 500px;
		width: 100%;
	}

	h1 {
		font-size: 4rem;
		margin: 0;
		color: var(--accent-primary);
	}

	h2 {
		font-size: 1.5rem;
		margin: 0.5rem 0 1rem;
		color: var(--font-primary);
	}

	p {
		font-size: 1rem;
		color: var(--text-secondary);
		margin: 0.5rem 0;
	}

	.redirect a {
		color: var(--accent-blue);
		text-decoration: underline;
	}

	.redirect a:hover {
		color: var(--accent-purple);
	}
</style>
