<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
    import { page } from '$app/state';

	let { children } = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
    <link rel="apple-touch-icon" href={favicon} />
    <title>{page.data.code} {page.data.description}</title>
</svelte:head>

<div class="min-h-screen bg-slate-900 text-slate-200 p-8 lg:px-48 text-center flex flex-col justify-center">
    {@render children()}
</div>