<script lang="ts">
	let { title, active = false, showLine = true } = $props();
</script>

<div class="flex flex-row items-center shrink-0">
	<div class="flex flex-col items-center gap-1">
		<div class="rounded-full border-2 p-2 {active ? 'border-primary' : 'border-gray-300'}">
			<div class="h-3 w-3 rounded-full {active ? 'bg-primary' : 'bg-transparent'}"></div>
		</div>
		<p class="font-manrope text-xs font-medium text-center {active ? 'text-primary' : 'text-gray-400'}">
			{title}
		</p>
	</div>
</div>
