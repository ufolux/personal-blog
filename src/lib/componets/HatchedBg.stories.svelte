<script module>
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import HatchedBg from './HatchedBg.svelte';

	// More on how to set up stories at: https://storybook.js.org/docs/writing-stories
	const { Story } = defineMeta({
		title: 'Example/HatchedBg',
		component: HatchedBg,
		tags: ['autodocs']
	});
</script>

<Story name="Height 10px" args={{ width: '100%', height: '10px' }} />

<Story name="Height 50px" args={{ width: '100%', height: '50px' }} />

<Story name="Height 100px" args={{ width: '100%', height: '100px' }} />

<Story name="Height 50%" args={{ width: '100%', height: '50%' }} />
