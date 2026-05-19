<script>
	import QuickLinks from './quicklinks.svelte';
	import SpaceSm from './space_sm.svelte';
</script>

<div class="container">
	<h1 class="title">hi, i'm <span style="color:var(--color-accent)">potato</span></h1>
	<h2 class="subtitle">welcome to my website</h2>
	<p>choose an option below...</p>
	<SpaceSm />
	<QuickLinks class="quicklinks" />
</div>

<style>
	.title {
		font-size: var(--fs-giant);
	}

	.subtitle {
		font-size: var(--fs-xl);
	}

	.container {
		display: flex;
		flex-direction: column;
		justify-content: left;
		align-items: left;
		height: 100vh;
		padding: 10vh 10vw 0 10vw;
	}
</style>
