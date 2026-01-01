<script lang="ts">
	import { spring } from 'svelte/motion';
	import { onMount } from 'svelte';
	import Fireworks from '$lib/components/Fireworks.svelte';
	import { Toaster } from 'svelte-sonner';

	// position en X du chevron (en pixels)
	const chevronX = spring(0, {
		stiffness: 0.1,
		damping: 0.6
	});

	function triggerBoop() {
		chevronX.set(5);
		setTimeout(() => {
			chevronX.set(0);
		}, 250);
	}

	const buttonScale = spring(1, {
		stiffness: 0.25,
		damping: 0.5
	});

	function pressDown() {
		buttonScale.set(0.98);
	}

	function release() {
		buttonScale.set(1);
	}

	// 👇 sert à savoir si le focus vient d'un clic souris/touch
	let pointerIsDown = false;

	function handlePointerDown() {
		pointerIsDown = true;
		pressDown();
		if (clickDownSound) {
			clickDownSound.currentTime = 0;
			clickDownSound.play();
		}
	}

	function handlePointerUp() {
		pointerIsDown = false;
		release();
		if (clickUpSound) {
			clickUpSound.currentTime = 0;
			clickUpSound.play();
		}
	}

	function handlePointerLeave() {
		pointerIsDown = false;
		release();
	}

	function handleFocus() {
		// si le focus vient d'un clic (pointerdown juste avant) → on ne rejoue pas le boop
		if (pointerIsDown) return;
		triggerBoop();
	}

	// Audio pour le bouton
	const clickDownVolume = 0.15; // volume pour click_1 (0.0 à 1.0)
	const clickUpVolume = 0.15; // volume pour click_2 (0.0 à 1.0)

	let clickDownSound: HTMLAudioElement;
	let clickUpSound: HTMLAudioElement;
	if (typeof window !== 'undefined') {
		clickDownSound = new Audio('/click_1.mp3');
		clickDownSound.volume = clickDownVolume;
		clickUpSound = new Audio('/click_2.mp3');
		clickUpSound.volume = clickUpVolume;
	}

	let showFireworks = $state(false);

	function launchFireworks() {
		showFireworks = true;
		// Stop fireworks after 10 seconds
		setTimeout(() => {
			showFireworks = false;
		}, 10000);
	}

	let visible = $state(false);

	onMount(() => {
		visible = true;
	});
</script>

<!-- Background stars decoration -->
<img
	src="/stars_bg.png"
	alt="background stars"
	class="absolute top-0 left-1/2 -translate-x-1/2 pointer-events-none transition-opacity duration-1000 z-0"
	style="opacity: 1"
	aria-hidden="true"
/>

<div class="pt-[60px] flex flex-col gap-0 relative z-10 px-4 mt-30">
	<h1
		class="text-[36px] md:text-[72px] leading-tight text-center font-bold bg-gradient-to-b from-white from-50% to-[#838383] bg-clip-text text-transparent
               transition-all duration-1000 ease-[cubic-bezier(0.23,1,0.32,1)]"
		class:translate-y-5={!visible}
		class:opacity-0={!visible}
		class:translate-y-0={visible}
		class:opacity-100={visible}
		style="transition-delay: 100ms"
	>
		Happy new year
	</h1>
	<h1
		class="text-[36px] md:text-[72px] leading-tight text-center font-bold bg-gradient-to-b from-white from-50% to-[#838383] bg-clip-text text-transparent
               transition-all duration-1000 ease-[cubic-bezier(0.23,1,0.32,1)]"
		class:translate-y-5={!visible}
		class:opacity-0={!visible}
		class:translate-y-0={visible}
		class:opacity-100={visible}
		style="transition-delay: 100ms"
	>
		2026!
	</h1>
</div>

<div
	class="flex justify-center mt-16 md:mt-32 relative z-10
           transition-all duration-1000 ease-[cubic-bezier(0.23,1,0.32,1)]"
	class:translate-y-5={!visible}
	class:opacity-0={!visible}
	class:translate-y-0={visible}
	class:opacity-100={visible}
	style="transition-delay: 300ms"
>
	<button
		type="button"
		onclick={launchFireworks}
		class="h-[48px] md:h-[52px] w-[140px] md:w-[160px] font-medium text-[14px] md:text-[16px] rounded-[14px] px-2 md:px-3
           flex items-center justify-center gap-1 transition-all duration-500 cursor-pointer hover:bg-[#9316F3] bg-[#A136F3] text-white"
		style={`transform: scale(${$buttonScale});`}
		onpointerenter={triggerBoop}
		onfocus={handleFocus}
		onpointerdown={handlePointerDown}
		onpointerup={handlePointerUp}
		onpointerleave={handlePointerLeave}
		ontouchstart={handlePointerDown}
		ontouchend={handlePointerUp}
		ontouchcancel={handlePointerLeave}
	>
		<span>Celebrate</span>
	</button>
</div>

<!-- Fireworks animation -->
<Fireworks bind:active={showFireworks} />

<!-- Toast notifications -->
<Toaster theme="dark" position="bottom-center" />
