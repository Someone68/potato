<script>
	import SpaceTiny from '../space_tiny.svelte';
	import { resolve } from '$app/paths';
</script>

<div class="container">
	<h1>work in progress</h1>
	<p>i lowk dont want random people dming me...</p>
	<SpaceTiny />
	<a href={resolve('/')}>go back</a>
</div>

<style>
	.container {
		padding: var(--space-lg);

		h1 {
			font-size: var(--fs-xxl);
		}

		a {
			font-size: var(--fs-h2);
		}
	}
</style>
