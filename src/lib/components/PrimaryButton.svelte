<script lang="ts">
	let { label, className = '', onClick } = $props();
</script>

<button
	class="{className} cursor-pointer font-manrope flex w-full items-center justify-center rounded-md bg-primary py-3 text-lg font-semibold text-white"
	onclick={onClick}
>
	{label}
</button>
