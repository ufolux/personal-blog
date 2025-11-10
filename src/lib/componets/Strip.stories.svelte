<script module>
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import Strip from './Strip.svelte';

	const { Story } = defineMeta({
		title: 'Example/Strip',
		component: Strip,
		tags: ['autodocs']
	});
</script>

<Story name="Strip 1" args={{ style: 'width: 100px; height: 40px; position: relative' }} />
<Story name="Strip 2" />
