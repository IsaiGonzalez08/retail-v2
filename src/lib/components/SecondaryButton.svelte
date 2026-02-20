<script lang="ts">
	let { label, className = '', onClick, disabled = false } = $props();
</script>

<button
	class="{className} {disabled
		? 'opacity-50'
		: ''} cursor-pointer font-manrope flex w-full items-center justify-center rounded-md bg-black py-3 text-lg font-semibold text-white"
	onclick={onClick}
	{disabled}
>
	{label}
</button>
