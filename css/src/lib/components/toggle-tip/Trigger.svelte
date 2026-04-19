<script lang="ts">
	import Info from '@lucide/svelte/icons/info';

	type Props = {
		id: string;
		label: string;
	};

	let { id, label }: Props = $props();
</script>

<button type="button" commandFor={id} command="toggle-popover" aria-label={label}>
	<Info />
</button>

<style>
	button {
		anchor-name: --tooltip-button;
	}
</style>
