<script lang="ts">
	import type { Snippet } from 'svelte';

	type Props = {
		id: string;
		children: Snippet;
	};

	let { id, children }: Props = $props();
</script>

<button type="button" commandFor={id} command="show-modal">
	{@render children()}
</button>
