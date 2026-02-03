<script lang="ts">
	import type { HTMLButtonAttributes } from 'svelte/elements'

	interface Props {
		children?: import('svelte').Snippet
	}

	let { children, ...rest }: HTMLButtonAttributes & Props = $props()
</script>

<button {...rest}>{@render children?.()}</button>

<style>
	button {
		width: auto;
		display: inline-block;
		padding: 0.75rem 1.5rem;
		border: none;
		background: var(--color-accent);
		color: var(--color-surface);
		outline: none;
		cursor: pointer;
		height: auto;
		min-height: 2.5rem;
		font-family: var(--font-mono);
		font-weight: var(--font-semibold);
		border-radius: var(--radius-md);
		transition: all 0.2s ease;
	}

	button:hover {
		background: var(--color-accent-dim);
		box-shadow: var(--shadow-glow);
		transform: translateY(-1px);
	}

	button:active {
		transform: scale(0.98);
	}

	button:disabled {
		opacity: 0.5;
		cursor: not-allowed;
		transform: none;
	}
</style>
