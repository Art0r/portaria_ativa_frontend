<script lang="ts">
	let count = $state(0);
	let isLoading = $state(false);

	function increment() {
		isLoading = true;
		setTimeout(() => {
			count++;
			isLoading = false;
		}, 2000);
	}
</script>

<svelte:body
	onmouseenter={() => {
		console.log('Entrou');
	}}
	onmouseleave={() => {
		console.log('Saiu');
	}}
/>

<div class="divonica">
	<button class={`pure-button button ${isLoading && 'pure-button-disabled'}`} onclick={increment}
		>Increment</button
	>
	<p>{count}</p>
</div>

<style>
	.divonica {
		display: flex;
		width: 100%;
		height: 100%;
		justify-content: center;
		justify-items: center;
		align-items: center;
	}

	.button {
		background-color: cadetblue;
		border-radius: 5px;
		border: 1px solid black;
	}
</style>
