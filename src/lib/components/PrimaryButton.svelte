<script lang="ts">
	let { label, className = '' } = $props();
</script>

<button
	class="{className} font-manrope flex w-full items-center justify-center rounded-md bg-primary py-3 text-lg font-semibold text-white"
>
	{label}
</button>
