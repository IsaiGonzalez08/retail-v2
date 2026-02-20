<script>
	import { steps } from '$lib';
	import Stepper from '$lib/components/Stepper.svelte';

	let { children } = $props();
</script>

<div class="h-dvh w-full flex flex-col">
	<div class="flex flex-row justify-center py-4 shadow-xl">
		<img class="w-52" src="/icons/dark-logo.svg" alt="logo" />
	</div>

	<div class="flex flex-col px-3 py-6 flex-1">
		<div class="flex flex-row justify-between gap-3">
			{#each steps as step, index}
				<Stepper title={step.title} active={step.active} showLine={index !== 0} />
			{/each}
		</div>

		<div class="flex-1 flex mt-6">
			{@render children()}
		</div>
	</div>
</div>
