<script>
	import Project from './project.svelte';
</script>

<div class="container">
	<Project label="slate" url="https://slate.p0tato.dev">
		<h1>slate</h1>
		so this is an app i made with friends that helps you stop procrasting. it works by setting self-deadlines
		and has a simple gamified system. its currently still in development however. available for web, ios,
		android, windows, and macOS. sorry no linux support as the firebase flutter plugin does not support
		it.
	</Project>
	<a href="/">go back</a>
</div>

<style>
	.container {
		padding: var(--space-lg);

		h1 {
			color: var(--color-secondary);
			font-size: var(--fs-h2);
			margin-bottom: var(--space-sm);
		}

		a {
			font-size: var(--fs-h2);
		}
	}
</style>
