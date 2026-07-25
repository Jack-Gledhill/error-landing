<script lang="ts">
    import '../app.css';

	import favicon from '$lib/assets/favicon.svg';
    import wordmark from '$lib/assets/wordmark.svg';
    import { page } from '$app/state';

	let { children } = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
    <link rel="apple-touch-icon" href={favicon} />
    <title>{page.data.code} {page.data.description}</title>
</svelte:head>

<div class="min-h-screen bg-slate-900 text-slate-200 font-roboto flex flex-col">
    <div class="bg-slate-800 p-8 xl:px-156 flex flex-row justify-between gap-8">
        <img class="h-16" src={wordmark} alt="Jack Gledhill logo" />
    </div>

    <main class="p-16 xl:px-156 grow">
        {@render children()}
    </main>

    <div class="bg-slate-950 p-8 xl:px-156 text-sm flex flex-row justify-between gap-8">
        <div>Copyright &copy; {new Date().getFullYear()} Jack Gledhill</div>
    </div>
</div>