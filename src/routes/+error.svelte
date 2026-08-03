<script lang="ts">
	const { data } = $props();
</script>

<svelte:head>
	<title>404エラー | {data.serviceName}</title>
</svelte:head>

<section class="container mx-auto flex flex-col">
	<div class="mt-25">
		<p class="text-4xl">404 Not Found</p>
		<hr class="m-hr" />
		<p class="text-3xl">お探しのページは見つかりませんでした。</p>
	</div>
	<a href="/" class="mt-10 bg-gray-200 w-fit p-2 rounded-4xl transition-all border hover:bg-gray-300">
		<div class="link-main-underline">
			<i class="fa-solid fa-arrow-right-long"></i>
			<span>トップページに戻る</span>
		</div>
	</a>
</section>
