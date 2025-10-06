<script setup lang='ts'>

</script>

<template>
	<div class="background" />
	<div class="modal">

		<div>supposedly not showing because this is a modal page on /create
		</div>
	</div>
</template>

<style lang="css">
.background {
	background-color: rgba(0, 0, 0, 0.5);
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
}

.modal {
	padding: 1rem;
	border-radius: 1rem;
	width: 500px;
	height: 500px;
	position: fixed;
	top: 50%;
	left: 50%;
	transform: translate(-50%, -50%);
	z-index: 1;
	background-color: white;
}
</style>
