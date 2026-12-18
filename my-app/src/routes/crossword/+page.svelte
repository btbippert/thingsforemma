<link rel="stylesheet" href="/thingsforemma/shared.css" />



<h1>crosswords for emma</h1>

<ul>
	{#each data.summaries as { slug, title }}
		<li><a href="crossword/{slug}">{title}</a></li>
	{/each}
</ul>

<script>
    import { onMount } from 'svelte';


	onMount(() => {
		if (document.getElementById("full-container-id")) {
			document.getElementById("full-container-id")?.remove();
		}
	});


	let { data } = $props();
</script>