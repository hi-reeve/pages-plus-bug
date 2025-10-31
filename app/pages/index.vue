<script setup lang='ts'>

</script>

<template>
	<div>index</div>
	<plus-modal-link to="/create">
		Create
	</plus-modal-link>
	<!-- error if using object -->
	<plus-modal-link :to="{ name: 'create' }">
		create 2
	</plus-modal-link>
	<plus-modal-page name="create" />
</template>
