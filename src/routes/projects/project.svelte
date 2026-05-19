<script>
	let { label = '', url = '', disabled = false, children } = $props();
</script>

<section class="section">
	{#if label}
		<span class="label">[ {label} ]</span>
	{/if}
	<div class="content">
		{@render children?.()}
		<br />
		<button class="success" {disabled} onclick={() => window.open(url, '_blank')}
			>check it out</button
		>
	</div>
</section>

<style>
	.section {
		position: relative;
		background: var(--color-surface);
		border: 1px solid var(--color-fg-muted);
		color: var(--color-fg);
		padding: var(--space-med);
		margin: var(--space-med) 0;
	}

	.label {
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

	.content {
		font-size: var(--fs-h3);
	}

	button {
		margin-top: var(--space-sm);
	}
</style>
