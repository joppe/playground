<script lang="ts">
	import Close from '@lucide/svelte/icons/x';
	import Trigger from './Trigger.svelte';
	import type { Snippet } from 'svelte';

	type Props = {
		id: string;
		trigger: string;
		title: string;
		children: Snippet;
	};

	let { id, title, trigger, children }: Props = $props();

	function handleClick(e) {
		if (e.target.id === id) {
			e.currentTarget.close();
		}
	}
</script>

<Trigger {id}>{trigger}</Trigger>

<dialog {id} onclick={handleClick}>
	<header>
		<button commandFor={id} command="close" type="button" aria-label="Close dialog">
			<Close aria-hidden="true" />
		</button>
		<h1>{title}</h1>
	</header>
	<div>
		{@render children()}
	</div>
</dialog>
