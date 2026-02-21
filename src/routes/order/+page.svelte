<script lang="ts">
	import * as Drawer from '$lib/components/ui/drawer/index';
	import Heading from '$lib/components/Heading.svelte';
	import SecondaryButton from '$lib/components/SecondaryButton.svelte';
	import { goto } from '$app/navigation';
	import { getContext } from 'svelte';

	let email = $state('');
	let order = $state('');
	let disabled = $derived(email.length === 0 || order.length === 0);
	let showDrawer = $state(false);

	const cancelDialog = getContext<{ open: () => void }>('cancelDialog');

	const handleShowDrawer = () => {
		showDrawer = !showDrawer;
	};
</script>

<div class="flex flex-1 flex-col">
	<div class="flex-1">
		<Heading title="Look up order" />
		<p class="font-manrope mt-2">
			Please enter the email address associated with your purchase and the 8-digit order number you
			received.
		</p>

		<div class="mt-8 flex items-center gap-2">
			<img src="/icons/email.svg" alt="email" />
			<label class="font-manrope" for="">Email</label>
		</div>

		<input
			type="text"
			class="font-manrope mt-2 w-full border-b border-black px-3 py-4"
			placeholder="email@example.com"
			bind:value={email}
		/>

		<div class="mt-8 flex items-center gap-2">
			<img src="/icons/order.svg" alt="order" />
			<label class="font-manrope" for="">Order confirmation</label>
			<button class="pl-3" onclick={handleShowDrawer}>
				<img class="h-5 w-5" src="/icons/help.svg" alt="help" />
			</button>
		</div>

		<input
			type="number"
			class="font-manrope mt-2 w-full border-b border-black px-3 py-4"
			placeholder="8-digit number"
			bind:value={order}
		/>
	</div>
	<div class="flex flex-col pb-5">
		<SecondaryButton
			label="Look up order"
			onClick={() => {
				goto('/order/select-items');
			}}
			{disabled}
		/>
		<button
			class="font-manrope mt-5 text-center font-bold text-black underline"
			onclick={cancelDialog.open}>Cancel</button
		>
	</div>
</div>

{#if showDrawer}
	<Drawer.Root bind:open={showDrawer}>
		<Drawer.Content>
			<Drawer.Header class="text-start">
				<div class="flex items-center justify-end">
					<button onclick={handleShowDrawer}>
						<img src="/icons/close.svg" alt="close" />
					</button>
				</div>
				<Drawer.Title>Where to find your order confirmation number</Drawer.Title>
				<Drawer.Description>
					Please enter the email confirmation you received and copy the 8-digit order number.
				</Drawer.Description>
			</Drawer.Header>
			<Drawer.Footer class="pt-2">
				<img src="/ticket.png" alt="ticket" />
			</Drawer.Footer>
		</Drawer.Content>
	</Drawer.Root>
{/if}
