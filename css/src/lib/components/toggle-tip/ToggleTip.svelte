<script lang="ts">
	import Trigger from './Trigger.svelte';
	import type { Snippet } from 'svelte';

	type Props = {
		id: string;
		label: string;
		children: Snippet;
	};

	let { id, label, children }: Props = $props();

	function handleClick(event: MouseEvent) {
		const { target, currentTarget } = event;

		if (currentTarget === null || target === null) {
			return;
		}

		if ((target as HTMLButtonElement).id === id) {
			(currentTarget as HTMLDialogElement).close();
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
