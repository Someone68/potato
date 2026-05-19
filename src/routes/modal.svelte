<script>
	let { open = $bindable(false), onClose = () => {}, children, buttons = [] } = $props();
</script>

{#if open}
	<div
		class="overlay"
		onclick={onClose}
		onkeydown={(e) => e.key === 'Escape' && onClose()}
		role="button"
		tabindex="-1"
	>
		<div
			class="modal"
			onclick={(e) => e.stopPropagation()}
			onkeydown={(e) => e.stopPropagation()}
			role="dialog"
			tabindex="-1"
		>
			{@render children?.()}
			<div class="actions">
				{#each buttons as btn (btn.label)}
					<button class={btn.variant} onclick={btn.onClick}>{btn.label}</button>
				{/each}
			</div>
		</div>
	</div>
{/if}

<style>
	.overlay {
		background: rgba(0, 0, 0, 0.5);
	}

	.overlay {
		position: fixed;
		inset: 0;
		background: rgba(11, 14, 20, 0.85);
		display: grid;
		place-items: center;
		z-index: 50;
		padding: var(--space-med);
	}

	.actions {
		display: flex;
		gap: var(--space-tiny);
		justify-content: flex-end;
		margin-top: var(--space-med);
	}

	.modal {
		background: var(--color-surface);
		border: 1px solid var(--color-fg-muted);
		color: var(--color-fg);
		padding: var(--space-med);
		min-width: 320px;
		max-width: 600px;
		width: 100%;
		position: relative;
		box-shadow:
			0 0 0 1px var(--color-bg),
			4px 4px 0 var(--color-overlay);
	}

	.modal::before {
		content: '[ modal ]';
		position: absolute;
		top: -1px;
		left: var(--space-sm);
		transform: translateY(-50%);
		background: var(--color-bg);
		color: var(--color-accent);
		padding: 0 var(--space-tiny);
		font-size: var(--fs-tiny);
		letter-spacing: 0.1em;
	}

	.modal button {
		background: transparent;
		color: var(--color-fg);
		border: 1px solid var(--color-fg-muted);
		padding: var(--space-tiny) var(--space-sm);
		cursor: pointer;
		margin-top: var(--space-med);
		font-size: var(--fs-tiny);
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.modal button:hover {
		border-color: var(--color-accent);
		color: var(--color-accent);
	}

	.modal button:focus-visible {
		outline: 1px solid var(--color-accent);
		outline-offset: 2px;
	}

	.modal button.danger:hover {
		border-color: var(--color-red);
		color: var(--color-red);
	}
	.modal button.primary:hover {
		border-color: var(--color-accent);
		color: var(--color-accent);
	}
	.modal button.success:hover {
		border-color: var(--color-green);
		color: var(--color-green);
	}
</style>
