<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { data, children } = $props();
	import { page } from '$app/stores';
</script>

<svelte:head>
	<link rel="stylesheet" href="https://cdn.atserver186.jp/libs/fontawesome/css/all.min.css" />
	<link rel="icon" href={favicon} />
	<!--s: SEO-->
	<title>Comina Link</title>
	<meta name="description" content="Comina Linkの説明" />
	<meta name="keywords" content="test,テスト" />
	<meta property="og:site_name" content={data.serviceName} />
	<meta property="og:type" content="website" />
	<!--<meta property="og:image" content="https://atserver186.jp/ogp.png" />-->
	<meta property="og:title" content={data.serviceName} />
	<link rel="canonical" href={$page.url.href} />
	<meta property="og:url" content={$page.url.href} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:site" content="@ATSERVER186" />
	<!--e: SEO-->
</svelte:head>

<header
	class="fixed top-4 left-1/2 z-20 w-[90%] -translate-x-1/2 rounded-4xl border border-black/10 bg-white/80 backdrop-blur-md transition-all duration-500 md:w-[80%] lg:w-[60%]"
>
	<div class="flex p-2">
		<a href="/" class="flex transition">
			<img src={data.serviceIconUrlShort} alt={data.serviceName} class="h-12 w-auto rounded-4xl" />
			<p class="m-auto ml-2 hidden font-bold md:block">{data.serviceName}</p>
		</a>
		<nav class="ml-auto flex list-none items-center gap-5 whitespace-nowrap transition">
			<!--s: search-b-pc-->
			<li>
				<button
					/*onclick={() => openModal('a')}*/
					type="button"
					class="header-search-btn ml-3 hidden cursor-pointer text-sm tracking-wider transition xl:flex"
					><i class="fa-solid fa-magnifying-glass my-auto mr-1"></i><kbd>Ctrl&nbsp;K</kbd></button
				>
			</li>
			<!--e: search-b-pc-->
			<!---->
			<!--s: search-b-sp-->
			<li>
				<button
					/*onclick={() => openModal('a')}*/
					type="button"
					class="text-xs tracking-wider transition xl:hidden"
					title="Search"><i class="fa-solid fa-magnifying-glass"></i></button
				>
			</li>
			<!--e: search-b-sp-->
			<li><a href="/" class="ml-1 text-sm tracking-wider transition">Home</a></li>
			<li>
				<a href="/about" class="ml-3 text-sm tracking-wider transition">About</a>
			</li>
			<li>
				<a href="/blog" class="ml-3 text-sm tracking-wider transition">Blog</a>
			</li>
			<li>
				<a href={data.docslink} class="ml-3 text-sm tracking-wider transition" target="_blank"
					>Docs<i class="fa-solid fa-arrow-up-right-from-square ml-1"></i></a
				>
			</li>
			<!--s: souce-c-link-pc-->
			<li class="hidden md:flex">
				<span>|</span>
			</li>
			<li class="hidden md:flex">
				<a
					href={data.github_repolink}
					class="text-sm tracking-wider transition"
					target="_blank"
					title="Github"><i class="fa-brands fa-github"></i></a
				>
			</li>
			<li class="hidden md:flex">
				<a
					href={data.gitlab_repolink}
					class="mr-4 text-sm tracking-wider transition"
					target="_blank"
					title="Gitlab"><i class="fa-brands fa-gitlab"></i></a
				>
			</li>
			<!--e: souce-c-link-pc-->
			<!---->
			<!--s: souce-c-link-sp-->
			<li class="flex md:hidden">
				<a href="/" class="mr-4 text-xs tracking-wider transition" title="Souce"
					><i class="fa-solid fa-code"></i></a
				>
			</li>
			<!--e: souce-c-link-sp-->
		</nav>
	</div>
</header>

<main class="min-h-screen">
	{@render children()}
</main>

<footer class="bg-black py-8">
	<div class="container mx-auto grid grid-cols-4 gap-4">
		<div class="flex flex-col">
			<a href="/"><img src={data.serviceIconUrlShort} alt={data.serviceName} class="h-15" /></a>
			<a href="/" class="mt-4 text-xl font-bold text-white">{data.serviceName}</a>
		</div>
		<div class="">
			<ul>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
			</ul>
		</div>
		<div class="">
			<ul>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
			</ul>
		</div>
		<div class="">
			<ul>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
				<li class="text-white">test</li>
			</ul>
		</div>
	</div>
	<!---->
	<!--s: footer最下部-->
	<hr class="s-hr container mx-auto" />
	<div class="container mx-auto flex">
		<a href="/terms" class="text-white">利用規約</a>
	</div>
</footer>

<style>
	.header-search-btn {
		background-color: var(--main-bg-color);
		padding: 2px 4px;
		border-radius: 4px;
		border: 1px solid #e2e2e2;
	}
</style>
