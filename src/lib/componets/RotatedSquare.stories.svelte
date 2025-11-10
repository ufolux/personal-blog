<script module>
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import RotatedSquare from './RotatedSquare.svelte';

	// More on how to set up stories at: https://storybook.js.org/docs/writing-stories
	const { Story } = defineMeta({
		title: 'Example/RotatedSquare',
		component: RotatedSquare,
		tags: ['autodocs']
	});
</script>

<Story name="RotatedSquare 4px" args={{ size: '4px' }} />
