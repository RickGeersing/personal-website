<script lang="ts">
	import { onMount } from 'svelte';

	// Ordered from sparse to dense: the height of the water picks the character.
	const RAMP = '.,:-~=+*oxX#%@';
	const FONT_FAMILY = 'ui-monospace, Menlo, Consolas, "DejaVu Sans Mono", monospace';
	const FONT_SIZE = 14;
	const LINE_HEIGHT = 16;
	const COLOR = '#c4c4c4';
	const FRAME_INTERVAL = 1000 / 30;

	let canvas: HTMLCanvasElement;

	/** Height of the water at a point in pixels and a time in seconds, between 0 and 1. */
	function tide(px: number, py: number, time: number) {
		const x = px / 130;
		const y = py / 130;

		// Bend the coordinates so the waves meander instead of forming straight bands.
		const bentX = x + 0.9 * Math.sin(y * 0.8 + time * 0.35);
		const bentY = y + 0.7 * Math.sin(x * 0.6 - time * 0.28);

		const swell = Math.sin(bentX * 0.55 + bentY * 0.9 - time * 0.9);
		const waves = Math.sin(bentX * 1.5 - bentY * 0.7 - time * 0.7);
		const ripples = Math.sin(bentY * 2.6 + bentX * 0.9 + time * 0.5);

		return (swell * 0.55 + waves * 0.3 + ripples * 0.15 + 1) / 2;
	}

	onMount(() => {
		const ctx = canvas.getContext('2d');
		if (!ctx) return;

		const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
		let width = 0;
		let height = 0;
		let charWidth = 0;
		let frame = 0;
		let lastDraw = 0;

		function draw(now: number) {
			const time = now / 1000;
			ctx!.clearRect(0, 0, width, height);

			// The font is monospaced, so a whole row can be drawn as a single string.
			for (let y = 0; y < height; y += LINE_HEIGHT) {
				let row = '';
				for (let x = 0; x < width; x += charWidth) {
					row += RAMP[Math.min(RAMP.length - 1, Math.floor(tide(x, y, time) * RAMP.length))];
				}
				ctx!.fillText(row, 0, y);
			}
		}

		function loop(now: number) {
			frame = requestAnimationFrame(loop);
			if (now - lastDraw < FRAME_INTERVAL - 1) return;
			lastDraw = now;
			draw(now);
		}

		function start() {
			cancelAnimationFrame(frame);
			if (reducedMotion.matches) draw(0);
			else frame = requestAnimationFrame(loop);
		}

		function resize() {
			const ratio = window.devicePixelRatio || 1;
			width = canvas.clientWidth;
			height = canvas.clientHeight;
			canvas.width = Math.round(width * ratio);
			canvas.height = Math.round(height * ratio);

			// Resizing a canvas resets its state, so set everything up again.
			ctx!.setTransform(ratio, 0, 0, ratio, 0, 0);
			ctx!.font = `${FONT_SIZE}px ${FONT_FAMILY}`;
			ctx!.textBaseline = 'top';
			ctx!.fillStyle = COLOR;
			charWidth = ctx!.measureText('M').width;
			draw(reducedMotion.matches ? 0 : performance.now());
		}

		resize();
		start();
		window.addEventListener('resize', resize);
		reducedMotion.addEventListener('change', start);

		return () => {
			cancelAnimationFrame(frame);
			window.removeEventListener('resize', resize);
			reducedMotion.removeEventListener('change', start);
		};
	});
</script>

<canvas bind:this={canvas} aria-hidden="true"></canvas>

<style lang="scss">
	canvas {
		position: fixed;
		inset: 0;
		width: 100%;
		height: 100%;
		background-color: #fff;
	}
</style>
