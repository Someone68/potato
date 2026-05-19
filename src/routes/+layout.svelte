<script>
	import favicon from '$lib/assets/favicon.svg';

	import { Neko } from '@yuna0x0/svelte-neko';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>potato</title>
</svelte:head>

<Neko nekoImage="oneko.gif" />

{@render children()}

<style>
	@font-face {
		font-family: 'Departure Mono';
		src: url('/fonts/DepartureMono-Regular.woff2') format('woff2');
		font-weight: 400;
		font-style: normal;
	}

	:global {
		/*---------------*/
		/* CSS Variables */
		/*---------------*/
		:root {
			/* Color scheme */
			--color-bg: #0b0e14;
			--color-surface: #0f131a;
			--color-overlay: #1a1f29;
			--color-fg: #bfbdb6;
			--color-fg-muted: #565b66;
			--color-fg-subtle: #6c6c6c;
			--color-red: #f07178;
			--color-orange: #ff8f40;
			--color-yellow: #ffb454;
			--color-gold: #e6b450;
			--color-yellow-green: #c2d94c;
			--color-green: #7fd962;
			--color-mint: #95e6cb;
			--color-cyan: #39bae6;
			--color-cyan-bright: #59c2ff;
			--color-purple: #d2a6ff;
			--color-accent: var(--color-gold);
			--color-secondary: var(--color-mint);

			/*spacing*/
			--space-tiny: 8px;
			--space-sm: 16px;
			--space-med: 24px;
			--space-lg: 32px;
			--space-xl: 48px;
			--space-xxl: 64px;
			--space-xxxl: 96px;
			--space-xxxxl: 128px;

			/*font size (increments of 11px)*/
			--fs-tiny: 11px;
			--fs-h3: 22px;
			--fs-h2: 33px;
			--fs-h1: 44px;
			--fs-xl: 55px;
			--fs-xxl: 66px;
			--fs-huge: 77px;
			--fs-huger: 88px;
			--fs-giant: 99px;
		}

		html {
			scroll-behavior: smooth;
		}

		* {
			margin: 0;
			padding: 0;
			box-sizing: border-box;
			border: 0;
			font-size: 100%;
			font: inherit;
			vertical-align: baseline;
			font-family: 'Departure Mono', 'Courier New', Courier, monospace;
			font-weight: 400;
		}

		article,
		aside,
		details,
		figcaption,
		figure,
		footer,
		header,
		hgroup,
		menu,
		nav,
		section {
			display: block;
		}

		ol,
		ul {
			list-style: none;
		}

		blockquote,
		q {
			quotes: none;
		}

		blockquote:before,
		blockquote:after,
		q:before,
		q:after {
			content: '';
			content: none;
		}

		table {
			border-collapse: collapse;
			border-spacing: 0;
		}

		html,
		body {
			width: 100%;
			height: 100vh;
		}

		body {
			background: var(--color-bg);
			color: var(--color-fg);
			overflow-x: hidden;
		}

		a {
			text-decoration: none;
			color: inherit;

			font-size: var(--fs-h3);
			color: var(--color-accent);
			&:hover {
				text-decoration: underline;
			}
		}

		button {
			cursor: pointer;
		}

		h1 {
			font-size: var(--fs-h1);
		}

		h2 {
			font-size: var(--fs-h2);
		}

		h3 {
			font-size: var(--fs-h3);
		}

		p {
			font-size: var(--fs-h3);
			line-height: 1.5;
		}

		img {
			max-width: 100%;
			display: block;
		}

		button {
			background: transparent;
			color: var(--color-fg);
			border: 1px solid var(--color-fg-muted);
			padding: var(--space-tiny) var(--space-sm);
			cursor: pointer;
			font-size: var(--fs-tiny);
			letter-spacing: 0.1em;
			text-transform: uppercase;
		}

		button:hover {
			border-color: var(--color-accent);
			color: var(--color-accent);
		}

		button:focus-visible {
			outline: 1px solid var(--color-accent);
			outline-offset: 2px;
		}

		button.danger:hover {
			border-color: var(--color-red);
			color: var(--color-red);
		}
		button.primary:hover {
			border-color: var(--color-accent);
			color: var(--color-accent);
		}
		button.success:hover {
			border-color: var(--color-green);
			color: var(--color-green);
		}
		button[disabled] {
			opacity: 0.5;
			cursor: not-allowed;
		}
	}
</style>
