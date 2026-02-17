<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head
	><title>Retail</title>
	<link rel="icon" href={favicon} />
</svelte:head>
<main class="font-zodiak mx-auto flex min-h-svh max-w-lg justify-center">
	{@render children()}
</main>
