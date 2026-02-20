<script>
	import * as Dialog from '$lib/components/ui/dialog/index';
	import { goto } from '$app/navigation';
	import Heading from '$lib/components/Heading.svelte';
	import SecondaryButton from '$lib/components/SecondaryButton.svelte';
	import PrimaryButton from '$lib/components/PrimaryButton.svelte';
	import { items } from '$lib';
	import ItemCard from '$lib/components/ItemCard.svelte';

	let openDialog = $state(false);

	const handleOpenDialog = () => {
		openDialog = !openDialog;
	};
</script>

<div class="flex flex-1 flex-col">
	<div class="flex-1">
		<Heading title="Select your items" />
		<p class="font-manrope mt-2">
			You may select the items from this order that you’d like to return.
		</p>
		<div class="flex flex-col mt-4">
			{#each items as item}
				<ItemCard {item} />
			{/each}
		</div>
	</div>
	<div class="absolute right-0 bottom-0 left-0 w-full bg-white px-7 py-6">
		<div class="flex flex-row items-center justify-between">
			<h2 class="text-2xl font-bold">Total Balance:</h2>
			<h2 class="font-manrope text-2xl font-medium">$0.00</h2>
		</div>
		<div class="mt-8 flex flex-col items-center">
			<SecondaryButton
				label="Look up order"
				onClick={() => {
					goto('/order/select-items');
				}}
			/>
			<button
				class="font-manrope mt-5 text-center font-bold text-black underline"
				onclick={handleOpenDialog}>Cancel</button
			>
		</div>
	</div>
</div>

{#if openDialog}
	<Dialog.Root bind:open={openDialog}>
		<Dialog.Content>
			<Dialog.Header>
				<div class="flex items-center justify-end">
					<button onclick={handleOpenDialog}>
						<img src="/icons/close.svg" alt="close" />
					</button>
				</div>
				<Dialog.Title>Are you sure you want to cancel?</Dialog.Title>
				<Dialog.Description>
					If you cancel, you will lose all your progress and the return will not be applied.
				</Dialog.Description>
			</Dialog.Header>
			<Dialog.Footer>
				<Dialog.Close>
					<PrimaryButton className="mt-10" label="Yes, cancel" onClick={() => goto('/')} />
				</Dialog.Close>
			</Dialog.Footer>
		</Dialog.Content>
	</Dialog.Root>
{/if}
