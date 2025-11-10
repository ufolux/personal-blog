<script lang="ts">
	interface Props {
		size?: string;
	}
	const { size = '4px' }: Props = $props();
</script>

<div class="square" style="--size: {size};"></div>

<style>
	.square {
		width: var(--size);
		height: var(--size);
		background: #cccccc;
		border-color: #cccccc;
		border-width: 1px;
		border-style: solid;
		transform: rotate(45deg);
		display: inline-block;
	}
</style>
