<script>
	import { goto } from '$app/navigation';
	import Heading from '$lib/components/Heading.svelte';
	import SecondaryButton from '$lib/components/SecondaryButton.svelte';
	import { items } from '$lib';
	import ItemCard from '$lib/components/ItemCard.svelte';
	import { getContext } from 'svelte';

	const cancelDialog = getContext('cancelDialog');
</script>

<style>
	.scrollbar-hide::-webkit-scrollbar {
		display: none;
	}
	.scrollbar-hide {
		-ms-overflow-style: none;
		scrollbar-width: none;
	}
</style>

<div class="flex flex-col h-full relative">
	<div class="shrink-0">
		<Heading title="Select your items" />
		<p class="font-manrope mt-2">
			You may select the items from this order that you'd like to return.
		</p>
	</div>
	
	<div class="overflow-y-auto scrollbar-hide mt-4" style="max-height: calc(100vh - 450px);">
		{#each items as item}
			<ItemCard {item} />
		{/each}
	</div>

	<div class="absolute bottom-0 left-0 right-0 w-full bg-white py-6">
		<div class="flex flex-row items-center justify-between">
			<h2 class="text-2xl font-bold">Total Balance:</h2>
			<h2 class="font-manrope text-2xl font-medium">$0.00</h2>
		</div>
		<div class="mt-8 flex flex-col items-center">
			<SecondaryButton
				label="Continue"
				onClick={() => {
					goto('/order/select-items');
				}}
			/>
			<button
				class="font-manrope mt-5 text-center font-bold text-black underline"
				onclick={cancelDialog.open}>Cancel</button
			>
		</div>
	</div>
</div>
