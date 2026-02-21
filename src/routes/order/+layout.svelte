<script lang="ts">
	import { steps } from '$lib';
	import Stepper from '$lib/components/Stepper.svelte';
	import { page } from '$app/stores';
	import * as Dialog from '$lib/components/ui/dialog/index';
	import PrimaryButton from '$lib/components/PrimaryButton.svelte';
	import { goto } from '$app/navigation';
	import { setContext } from 'svelte';

	let { children } = $props();

	let openDialog = $state(false);

	const handleOpenDialog = () => {
		openDialog = !openDialog;
	};

	// Exponer la función para que las vistas hijas puedan abrir el dialog
	setContext('cancelDialog', {
		open: handleOpenDialog
	});

	// Mapeo de rutas a IDs de pasos
	const routeToStepId: Record<string, number> = {
		'/order': 1,
		'/order/select-items': 2,
		'/order/return-reason': 3,
		'/order/refund': 4,
		'/order/review': 5
	};

	// Función para determinar si un paso está activo
	function isStepActive(stepId: number, currentPath: string): boolean {
		const currentStepId = routeToStepId[currentPath] || 1;
		return stepId <= currentStepId;
	}
</script>

<div class="h-dvh w-full flex flex-col">
	<div class="flex flex-row justify-center py-4 shadow-xl">
		<img class="w-52" src="/icons/dark-logo.svg" alt="logo" />
	</div>

	<div class="flex flex-col flex-1 max-w-lg mx-auto w-full px-4 sm:px-6">
		<div class="flex flex-row justify-between mt-5">
			{#each steps as step, index}
				<Stepper title={step.title} active={isStepActive(step.id, $page.url.pathname)} showLine={index !== 0} />
			{/each}
		</div>

		<div class="flex-1 flex mt-6">
			{@render children()}
		</div>
	</div>
</div>

{#if openDialog}
	<Dialog.Root bind:open={openDialog}>
		<Dialog.Content>
			<Dialog.Header>
				<div class="flex items-center justify-end">
					<button class="cursor-pointer" onclick={handleOpenDialog}>
						<img src="/icons/close.svg" alt="close" />
					</button>
				</div>
				<Dialog.Title>Are you sure you want to cancel?</Dialog.Title>
				<Dialog.Description>
					If you cancel, you will lose all your progress and the return will not be applied.
				</Dialog.Description>
			</Dialog.Header>
			<Dialog.Footer>
				<Dialog.Close class="w-full">
					<PrimaryButton className="mt-5" label="Yes, cancel" onClick={() => goto('/')} />
				</Dialog.Close>
			</Dialog.Footer>
		</Dialog.Content>
	</Dialog.Root>
{/if}
