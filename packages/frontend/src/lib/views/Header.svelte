<script lang="ts">
	import { status } from '$lib/stores/status'

	function reset() {
		window.location.reload()
	}
</script>

<header>
	<a class="logo" onclick={reset} href="/">
		{#if $status?.theme_image}
			<img alt="logo" src={$status.theme_image} />
		{:else}
			<div class="brand">
				<img class="brand-icon" src="/clawfile.svg" alt="Clawfile Logo" />
			</div>
		{/if}
	</a>

	<nav class="nav">
		<a href="/" class="nav-link">
			<span class="nav-icon">+</span>
			<span>New</span>
		</a>
		<a href="/dashboard" class="nav-link">
			<span class="nav-icon">#</span>
			<span>Dashboard</span>
		</a>
	</nav>
</header>

<style>
	header {
		display: flex;
		flex-direction: column;
		align-items: center;
		margin-top: 1rem;
		margin-bottom: 2rem;
	}

	a.logo {
		border: none;
		text-align: center;
	}

	/* Brand styling */
	.brand {
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.brand-icon {
		width: 200px;
		height: auto;
		max-height: 120px;
		object-fit: contain;
		filter: drop-shadow(0 0 20px rgba(232, 121, 58, 0.3));
		transition: all var(--transition-base);
	}

	.brand:hover .brand-icon {
		filter: drop-shadow(0 0 30px rgba(232, 121, 58, 0.5));
		transform: scale(1.02);
	}

	img {
		object-fit: contain;
	}

	header img:not(.brand-icon) {
		max-width: 18rem;
		max-height: 18rem;
		height: auto;
		width: auto;
		filter: drop-shadow(0 0 20px rgba(232, 121, 58, 0.5))
		        drop-shadow(0 0 40px rgba(232, 121, 58, 0.3))
		        brightness(1.1)
		        contrast(1.1);
		transition: filter var(--transition-base);
	}

	header img:not(.brand-icon):hover {
		filter: drop-shadow(0 0 30px rgba(232, 121, 58, 0.7))
		        drop-shadow(0 0 50px rgba(232, 121, 58, 0.4))
		        brightness(1.2)
		        contrast(1.15);
	}

	nav.nav {
		display: flex;
		gap: 1rem;
		margin-top: 1.5rem;
		justify-content: center;
	}

	.nav-link {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1.5rem;
		border: 1px solid var(--color-border);
		background: var(--color-surface-raised);
		color: var(--color-text-primary);
		text-decoration: none;
		border-radius: var(--radius-md);
		font-family: var(--font-mono);
		font-weight: var(--font-medium);
		font-size: 0.95rem;
		transition: all var(--transition-base);
	}

	.nav-link:hover {
		border-color: var(--color-accent);
		background: var(--color-accent);
		color: var(--color-surface);
		box-shadow: var(--shadow-glow);
		transform: translateY(-2px);
	}

	.nav-link:active {
		transform: scale(0.98);
	}

	.nav-icon {
		font-size: 1.25rem;
		font-weight: 700;
		color: var(--color-accent);
	}

	.nav-link:hover .nav-icon {
		color: var(--color-surface);
	}

	@media (max-width: 640px) {
		nav.nav {
			flex-direction: column;
			gap: 0.75rem;
			width: 100%;
			padding: 0 1rem;
		}

		.nav-link {
			justify-content: center;
		}

		.brand-icon {
			width: 160px;
		}
	}
</style>
