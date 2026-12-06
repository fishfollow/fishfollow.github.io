<script lang="ts">
	import { onMount } from 'svelte';
	import fish from '../assets/images/fish.png';

	let mouseX = $state(0);
	let mouseY = $state(0);

	let fishX = $state(0);
	let fishY = $state(0);

	function onmousemove(event: MouseEvent) {
		mouseX = event.x;
		mouseY = event.y;
	}

	let rotation = $state(0);
	let flipY = $state(false);

	let transform = $derived.by(() => {
		let result = 'translateY(-50%)';
		result += ` rotate(${rotation}rad)`;
		if (flipY) result += ' scaleY(-1)';
		return result;
	});

	function follow() {
		const fishSpeed = 8;
		const dx = mouseX - fishX;
		const dy = mouseY - fishY;
		const distance = Math.hypot(dx, dy);

		if (distance > 0.1) {
			rotation = Math.atan2(dy, dx);
			flipY = dx < 0;

			// If close enough, snap to mouse to prevent jittering/spazzing out
			if (distance < fishSpeed) {
				fishX = mouseX;
				fishY = mouseY;
			} else {
				fishX += Math.cos(rotation) * fishSpeed;
				fishY += Math.sin(rotation) * fishSpeed;
			}
		}

		setTimeout(follow, 16);
	}

	onMount(() => {
		follow();
	});
</script>

<svelte:document {onmousemove} />

<img src={fish} alt="fish" style:top="{fishY}px" style:left="{fishX}px" style:transform />

<style>
	img {
		position: fixed;
		width: 5rem;
		transform: translateY(-50%);
	}
</style>
