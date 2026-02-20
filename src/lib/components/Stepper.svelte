<script lang="ts">
	let { title, active = false, showLine = true } = $props();
</script>

<div class="flex flex-row justify-center items-center gap-2">
	{#if showLine}
		<div class="h-px w-10 {active ? 'bg-primary' : 'bg-secondary'}"></div>
	{/if}
	<div class="flex flex-col">
		<div class="flex flex-row items-center justify-center">
			<div class="rounded-full border-2 p-2 {active ? 'border-primary' : 'border-secondary'}">
				<div class="h-2 w-2 rounded-full {active ? 'bg-primary' : 'bg-white'}"></div>
			</div>
		</div>
		<p class="font-manrope text-[8px] font-medium {active ? 'text-primary' : 'text-secondary'}">
			{title}
		</p>
	</div>
</div>
