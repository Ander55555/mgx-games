<script>
	const links = [
		{ name: 'SNKRFindr', url: 'https://snkrfinder.net' },
		{ name: 'BiteFindr', url: 'https://bitefindr.vercel.app' },
		{ name: 'GitHub', url: 'https://github.com/alvieg' },
		{ name: 'TVDb', url: 'https://tvdb.vercel.app' },
		{ name: 'DMCA', url: '/dmca' },
		{ name: 'Privacy Policy', url: '/privacy-policy' },
		{ name: 'Terms of Service', url: '/terms-of-service' }
	];
</script>

<footer>
	<div class="footer-container">
		<div class="footer-links">
			{#each links as link}
				<a href={link.url} target={link.url.startsWith('http') ? '_blank' : '_self'}>
					{link.name}
				</a>
			{/each}
		</div>
		<p class="copyright">© {new Date().getFullYear()} HammerHead. All rights reserved.</p>
	</div>
</footer>

<style>
	footer {
		background: rgba(26, 26, 46, 0.9);
		backdrop-filter: blur(8px);
		-webkit-backdrop-filter: blur(8px);
		padding: 2rem;
		margin-top: 4rem;
		border-top: 1px solid var(--border-light);
		box-shadow: 0 -4px 16px rgba(0, 0, 0, 0.3);
		color: var(--text-secondary);
	}

	.footer-container {
		max-width: 1100px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		text-align: center;
	}

	.footer-links {
		display: flex;
		gap: 2rem;
		flex-wrap: wrap;
		justify-content: center;
	}

	.footer-links a {
		color: var(--font-primary);
		text-decoration: none;
		font-weight: 500;
		transition: all 0.3s ease;
		border-bottom: 1px solid transparent;
	}

	.footer-links a:hover {
		color: var(--accent-blue);
		border-color: var(--accent-blue);
	}

	.copyright {
		font-size: 0.85rem;
		color: var(--text-secondary);
		margin: 0;
	}
</style>
