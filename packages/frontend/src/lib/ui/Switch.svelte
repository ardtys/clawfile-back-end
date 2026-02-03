<script lang="ts">
	interface Props {
		label?: string
		value: boolean
		color?: boolean
		[key: string]: any
	}

	let { label = '', value = $bindable(), color = true, ...rest }: Props = $props()
</script>

<label {...rest}>
	<small>{label}</small>
	<input type="checkbox" bind:checked={value} />
	<span class:color class="slider"></span>
</label>

<style>
	label {
		position: relative;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	label input {
		display: none;
	}

	small {
		color: var(--color-text-secondary);
		font-size: var(--text-sm);
		white-space: nowrap;
	}

	.slider {
		display: block;
		width: 4rem;
		height: 2.5rem;
		position: relative;
		cursor: pointer;
		border: 1px solid var(--color-border);
		background-color: var(--color-surface-raised);
		border-radius: var(--radius-md);
		transition: all var(--transition-base);
	}

	.slider:hover {
		border-color: var(--color-border-hover);
		background-color: var(--color-surface-overlay);
	}

	.slider:before {
		position: absolute;
		content: '';
		height: 2rem;
		width: 1.25rem;
		left: 0.125rem;
		bottom: 0.125rem;
		background-color: var(--color-text-tertiary);
		border-radius: var(--radius-sm);
		transition: all var(--transition-base);
	}

	input:checked + .slider {
		border-color: var(--color-accent);
		background-color: var(--color-accent-glow);
	}

	input:checked + .slider.color:before {
		background-color: var(--color-accent);
		box-shadow: var(--shadow-glow);
	}

	input:checked + .slider:before {
		transform: translateX(calc(2.25rem - 1px));
	}
</style>
