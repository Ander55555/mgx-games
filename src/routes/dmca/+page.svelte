<script>
	const email = 'hammerhead.contact2025@gmail.com'; // replace with your real contact email
</script>

<svelte:head>
	<title>DMCA Takedown Policy | HammerHead Games</title>
	<meta
		name="description"
		content="Read HammerHead Games' DMCA Takedown Policy. Learn how to submit copyright infringement notices and how we handle them."
	/>

	<meta name="viewport" content="width=device-width, initial-scale=1.0" />
	<meta name="theme-color" content="#1a1a2e" />

	<!-- Open Graph -->
	<meta property="og:title" content="DMCA Takedown Policy | HammerHead Games" />
	<meta property="og:description" content="Read HammerHead Games' DMCA Takedown Policy." />
	<meta property="og:type" content="website" />
	<meta property="og:image" content="/favicon.png" />

	<!-- Twitter -->
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:title" content="DMCA Takedown Policy | HammerHead Games" />
	<meta name="twitter:description" content="Learn about HammerHead Games' DMCA process." />
	<meta name="twitter:image" content="/favicon.png" />
</svelte:head>

<main class="dmca">
	<h1>DMCA Takedown Policy</h1>

	<p>
		At <strong>HammerHead Games</strong>, we respect the intellectual property rights of others and
		comply with the Digital Millennium Copyright Act (DMCA). If you believe that your copyrighted
		material has been used on our website without authorization, you may submit a takedown request.
	</p>

	<h2>How to File a DMCA Takedown Notice</h2>
	<p>To file a valid DMCA notice, please provide the following information in writing:</p>
	<ol>
		<li>Your full legal name, mailing address, phone number, and email address.</li>
		<li>A clear description of the copyrighted work you claim has been infringed.</li>
		<li>The exact URL(s) of the infringing material on our site.</li>
		<li>
			A statement that you have a good faith belief that the disputed use is not authorized by you,
			your agent, or the law.
		</li>
		<li>
			A statement, under penalty of perjury, that the information in your notice is accurate and
			that you are the copyright owner or authorized to act on behalf of the copyright owner.
		</li>
		<li>Your physical or electronic signature.</li>
	</ol>

	<h2>Submit Your Notice</h2>
	<p>Please send your DMCA notice to:</p>
	<p>
		📧 <a href="mailto:{email}">{email}</a>
	</p>

	<h2>Counter-Notice</h2>
	<p>
		If you believe your content was removed in error, you may submit a counter-notice with similar
		information to the address above. Upon receipt of a valid counter-notice, we may restore the
		content unless the original complainant files a legal action within 10 business days.
	</p>

	<h2>Important</h2>
	<p>
		Filing a false DMCA notice may result in legal liability. Please ensure you are the rightful
		owner of the content or have authorization before filing.
	</p>
</main>

<style>
	.dmca {
		max-width: 800px;
		margin: 0 auto;
		padding: 2rem;
		line-height: 1.6;
		color: var(--font-primary);
	}

	h1,
	h2 {
		color: var(--accent-blue);
		margin-bottom: 1rem;
	}

	p,
	li {
		margin-bottom: 1rem;
	}

	a {
		color: var(--accent-purple);
		text-decoration: underline;
	}
</style>
