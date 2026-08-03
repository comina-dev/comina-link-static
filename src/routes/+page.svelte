<script lang="ts">
	const { data } = $props();
	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';
</script>

<section class="min-h-screen bg-gray-300">
	<div class="flex pt-25">
		<img src="{data.poweredbylogo}" alt="Powered by {data.developedby}" class="mx-auto w-20 mt-25" />
	</div>
</section>
