<script>
	import { goto } from '$app/navigation';
	import PrimaryButton from '$lib/components/PrimaryButton.svelte';

	let random = Math.floor(Math.random() * 4) + 1;
</script>

<div
	class="flex w-full flex-col px-6 py-20"
	style="background-image: url('/retail-bg-{random}.jpg'); background-size: cover;"
>
	<div class="flex h-1/2 flex-col items-center justify-start">
		<img class="w-72" src="/icons/retail-icon.svg" alt="retail" />
	</div>
	<div class="flex h-1/2 flex-col">
		<div class="flex flex-1 flex-col">
			<span class="text-6xl font-bold text-white"> Welcome </span>
			<span class="text-3xl font-normal text-white">to our returns process</span>
			<p class="font-manrope mt-2 font-semibold text-white">
				Tap 'Get Started' and we'll swiftly guide you through
			</p>
		</div>
		<PrimaryButton label="Get Started" onClick={() => goto('/order')} />
	</div>
</div>
