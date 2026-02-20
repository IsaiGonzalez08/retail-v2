<script lang="ts">
	let { item } = $props();
</script>

<div class="flex flex-row items-start gap-5 py-3">
	<div class="flex flex-row items-center gap-5">
		<input type="checkbox" />
		<img class="w-16" src={item.img} alt="item" />
	</div>

	<div class="flex flex-col flex-1 justify-between">
		<div class="flex flex-row justify-between items-center flex-1">
			<h2 class="text-lg font-bold">{item.name}</h2>
			<h2 class="text-sm font-bold">{item.price}</h2>
		</div>
		<div class="flex flex-col">
			<div class="flex flex-row gap-2">
				<h3 class="font-manrope text-sm font-medium">Size</h3>
				<h3 class="font-manrope text-sm font-light">{item.size}</h3>
			</div>
			<div class="flex flex-row gap-2">
				<h3 class="font-manrope text-sm font-medium">Quantity</h3>
				<h3 class="font-manrope text-sm font-light">{item.quantity}</h3>
			</div>
		</div>
	</div>
</div>
