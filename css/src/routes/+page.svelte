<script lang="ts">
	import Dialog from '$lib/components/dialog/Dialog.svelte';
	import ToggleTip from '$lib/components/toggle-tip/ToggleTip.svelte';
</script>

<h1>You Ain't Gonna Need JavaScript</h1>

<ToggleTip id="info" label="Show tooltip"
	>Lorem ipsum dolor sit amet consectetur adipisicing elit. Nemo quibusdam minima a autem nesciunt,
	incidunt fugit praesentium nam eaque laboriosam ut corporis rem repellat magni laborum veritatis
	quisquam repudiandae tenetur?</ToggleTip
>

<Dialog id="dialog" title="This is a test" trigger="Open dialog">
	<p>
		Lorem ipsum dolor sit amet, consectetur adipisicing elit. Earum eos beatae, consectetur dicta
		soluta assumenda voluptatem, pariatur voluptate praesentium architecto nihil labore aliquid
		reiciendis vero eius dolores, id facilis vitae!
	</p>
</Dialog>
