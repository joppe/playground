<script lang="ts">
	import Trigger from './Trigger.svelte';
	import type { Snippet } from 'svelte';

	type Props = {
		id: string;
		label: string;
		children: Snippet;
	};

	let { id, label, children }: Props = $props();

	function handleClick(e) {
		if (e.target.id === id) {
			e.currentTarget.close();
		}
	}
</script>

<Trigger {id} {label} />

<div {id} role="tooltip" popover onclick={handleClick}>
	{@render children()}
</div>

<style>
	div {
		position-anchor: --tooltip-button;
		position: fixed;
		left: anchor(right);
		top: anchor(top);
		margin-left: 10px;
		padding: 0.5rem;
		max-width: 20rem;
	}
</style>
