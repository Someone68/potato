<script>
	import Modal from './modal.svelte';
	let showFileModal = $state(false);
</script>

<div class="container">
	<a href="./#" onclick={(showFileModal = !showFileModal)}>file storage</a>
	<a href="./projects">projects</a>
	<a href="./contact">contact</a>
</div>

<Modal
	open={showFileModal}
	onClose={() => (showFileModal = false)}
	buttons={[
		{
			label: 'private storage',
			variant: 'danger',
			onClick: () => window.open('https://files.p0tato.dev', '_blank')
		},
		{
			label: 'public storage',
			variant: 'success',
			onClick: () => window.open('https://share.p0tato.dev', '_blank')
		}
	]}
>
	<p>please select which storage you would like to access</p>
</Modal>

<style>
	.container {
		padding: var(--space-sm) var(--space-md);
		display: flex;
		flex-direction: row;
		gap: var(--space-sm);

		a {
			font-size: var(--fs-h3);

			&:nth-child(1) {
				color: var(--color-gold);
			}
			&:nth-child(2) {
				color: var(--color-purple);
			}
			&:nth-child(3) {
				color: var(--color-cyan);
			}

			&::before,
			&::after {
				opacity: 0;
			}

			&::before {
				content: '> ';
			}

			&::after {
				content: ' <';
			}

			&:hover::before,
			&:hover::after {
				opacity: 1;
			}

			&:hover {
				text-decoration: none;
			}
		}
	}
</style>
