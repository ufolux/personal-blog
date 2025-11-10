<script lang="ts">
	import HatchedBg from './HatchedBg.svelte';
	import RotatedSquare from './RotatedSquare.svelte';

	interface Props {
		style?: string;
	}

	const { style }: Props = $props();
</script>

<div {style}>
	<span style="position: absolute; left: -2px; top: -2px;">
		<RotatedSquare />
	</span>
	<span style="position: absolute; left: -2px; bottom: 2px;">
		<RotatedSquare />
	</span>
	<HatchedBg />
	<span style="position: absolute; right: -2px; top: -2px;">
		<RotatedSquare />
	</span>
	<span style="position: absolute; right: -2px; bottom: 2px;">
		<RotatedSquare />
	</span>
</div>

<style>
</style>
