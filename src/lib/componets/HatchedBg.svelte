<script lang="ts">
	interface Props {
		width?: string;
		height?: string;
	}
	const { width = '100%', height = '100%' }: Props = $props();
</script>

<svg {width} {height} xmlns="http://www.w3.org/2000/svg">
	<defs>
		<pattern
			id="diagonalStripes"
			patternUnits="userSpaceOnUse"
			width="3"
			height="2"
			patternTransform="rotate(45)"
		>
			<rect width="1" height="3" fill="#cccccc" />
		</pattern>
	</defs>
	<rect width="100%" height="100%" fill="url(#diagonalStripes)" />
</svg>

<style>
	svg {
		display: block;
	}
</style>
