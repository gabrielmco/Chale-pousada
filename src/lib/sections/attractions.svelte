<script lang="ts">
	import { onMount } from "svelte";
	import { fade, fly } from "svelte/transition";
	import { quintOut } from "svelte/easing";
	import { loadPagePromise } from "$lib/store";
	import { letterSlideIn, maskSlideIn } from "$lib/animations";
	import { onScrolledIntoView } from "$lib/utils";
	import { scrollAnchorState } from "$lib/state.svelte";

	let attractionsContainer: HTMLElement = $state()!;
	let visibleResolve: (value?: any) => void;
	let visiblePromise = new Promise((resolve) => visibleResolve = resolve);

	let activeIdx = $state(0);

	const attractions = [
		{
			name: "Cachoeira do Salto",
			distance: "15 min de carro",
			description: "Uma imponente queda d'água de 80 metros cercada por paredões de basalto e vegetação de mata atlântica. Um cenário intocado perfeito para contemplação."
		},
		{
			name: "Cânion das Sombras",
			distance: "30 min de carro",
			description: "Fenda geológica profunda com paredões escarpados que se erguem acima de rios cristalinos. Trilhas cenográficas acompanham as bordas do abismo."
		},
		{
			name: "Lago Negro",
			distance: "10 min de carro",
			description: "Lago alpino sereno cercado por pinheiros da floresta negra alemã e hortênsias. Lindo passeio para caiaque no início da manhã com a névoa flutuando."
		},
		{
			name: "Mirante das Nuvens",
			distance: "20 min de trilha",
			description: "O ponto mais alto da região serrana local, ideal para observar o nascer do sol acima do mar de névoa e desfrutar de vistas panorâmicas incomparáveis."
		},
		{
			name: "Trilha dos Gigantes",
			distance: "Saída direta do chalé",
			description: "Trilha que se inicia no próprio chalé e atravessa uma floresta nativa protegida com araucárias monumentais de mais de 300 anos."
		},
		{
			name: "Caverna de Quartzo",
			distance: "25 min de carro",
			description: "Uma espetacular gruta natural de quartzito. Em dias ensolarados, os feixes de luz que penetram as fendas revelam cristais brilhantes nas paredes."
		},
		{
			name: "Poço das Esmeraldas",
			distance: "15 min de trilha",
			description: "Uma piscina natural esculpida em rocha basáltica, alimentada por águas puras de nascente. Suas águas têm um tom esmeralda transparente incrível."
		},
		{
			name: "Vale do Silêncio",
			distance: "18 min de carro",
			description: "Um vale isolado e cercado por montanhas imponentes que barram as correntes de vento, criando uma atmosfera de calma absoluta e silêncio terapêutico."
		},
		{
			name: "Caminho das Hortênsias",
			distance: "8 min de bicicleta",
			description: "Uma antiga e charmosa estrada cercada por milhares de flores azuis e brancas, perfeita para caminhadas matinais ou passeios de bicicleta sem pressa."
		},
		{
			name: "Termas de Basalto",
			distance: "12 min de carro",
			description: "Fontes termais naturais aquecidas pelo gradiente geotérmico da rocha vulcânica regional. Águas ricas em minerais que relaxam a mente e o corpo."
		}
	];

	onMount(async () => {
		await loadPagePromise;
		scrollAnchorState.attractions = attractionsContainer;

		onScrolledIntoView(attractionsContainer, () => visibleResolve(true));
	});

	function titleIn(node: HTMLElement) {
		const anim = letterSlideIn(node, { delay: 15 });
		anim.anime();
	}

	function slideReveal(node: HTMLElement, { duration = 800, delay = 0, reverse = false }) {
		return {
			duration,
			delay,
			css: (t: number) => {
				const eased = quintOut(t);
				const clip = (100 - (eased * 100)).toFixed(2);
				const translate = (30 - (eased * 30)).toFixed(2);
				if (reverse) {
					return `
						clip-path: inset(0 0 0 ${clip}%);
						transform: translate3d(${-translate}px, 0px, 0px);
					`;
				} else {
					return `
						clip-path: inset(0 ${clip}% 0 0);
						transform: translate3d(${translate}px, 0px, 0px);
					`;
				}
			}
		};
	}
</script>

<div id="content-container" class="attractions" bind:this={attractionsContainer}>
	{#await visiblePromise then _}
		<div class="content-wrapper">
			<h1 class="title" use:titleIn>
				guia local <br>e explorações
			</h1>
			<div in:maskSlideIn={{ duration: 1200, reverse: true, delay: 150 }}>
				<p class="paragraph">
					Descubra as riquezas naturais ocultas na Serra Gaúcha. Mapeamos as melhores rotas de aventura e contemplação nos arredores do nosso refúgio.
				</p>
			</div>

			<ul class="attractions-list" in:maskSlideIn={{ delay: 300, reverse: true }}>
				{#each attractions as attraction, i}
					<li class:active={activeIdx === i}>
						<button onclick={() => activeIdx = i} class="interactive clickable">
							<span class="num">{(i + 1).toString().padStart(2, '0')}</span>
							<span class="name">{attraction.name}</span>
						</button>
					</li>
				{/each}
			</ul>
		</div>

		<div class="right-column">
			<div class="detail-pane" in:maskSlideIn={{ delay: 500, reverse: true }}>
				<div class="img-wrapper">
					{#key activeIdx}
						<div class="img-reveal-wrapper" in:slideReveal={{ duration: 800, reverse: true }} out:fade={{ duration: 200 }} style="width: 100%; height: 100%; position: absolute; top: 0; left: 0;">
							<img 
								src="assets/imgs/attractions/spot-{activeIdx + 1}.webp" 
								alt={attractions[activeIdx].name} 
								class="attraction-img"
							/>
						</div>
					{/key}
				</div>

				<div class="info-block">
					{#key activeIdx}
						<div class="info-wrapper" in:slideReveal={{ duration: 700, reverse: true }} out:fade={{ duration: 150 }}>
							<span class="distance-badge">{attractions[activeIdx].distance}</span>
							<h2 class="spot-title">{attractions[activeIdx].name}</h2>
							<p class="spot-description">{attractions[activeIdx].description}</p>
						</div>
					{/key}
				</div>
			</div>
		</div>
	{/await}
</div>

<style lang="sass">
@use "../consts.sass" as consts

@include consts.textStyles()

#content-container.attractions
	display: flex
	flex-direction: row
	justify-content: space-between
	align-items: stretch
	box-sizing: border-box
	padding: 15vh 13vw
	margin-top: 25vh
	position: relative
	width: 100vw
	min-height: 90vh
	overflow: hidden

	@media only screen and (max-width: 1250px)
		flex-direction: column
		align-items: stretch
		padding: 10vh 8vw
		row-gap: 8vh

	.content-wrapper
		box-sizing: border-box
		width: 36%
		flex: 0 0 36%
		display: flex
		flex-direction: column
		justify-content: flex-start

		@media only screen and (max-width: 1250px)
			width: 100%
			flex: none

		h1
			font-size: 8vh
			line-height: 110%
			font-weight: 400
			margin-bottom: 4vh
			text-transform: lowercase

		.paragraph
			font-size: 1.8vh
			line-height: 160%
			color: rgba(255, 255, 255, 0.7)
			width: 90%
			margin-bottom: 6vh

			@media only screen and (max-width: 1250px)
				width: 100%
				margin-bottom: 4vh

		.attractions-list
			list-style-type: none
			display: flex
			flex-direction: column
			row-gap: 1.5vh

			li
				border-bottom: 1px solid rgba(255, 255, 255, 0.1)
				padding-bottom: 1.2vh
				transition: border-color 0.4s ease

				&.active
					border-color: white

					button
						opacity: 1

						.name
							font-weight: bold
							transform: translateX(1vh)

				button
					background: transparent
					border: none
					cursor: pointer
					display: flex
					flex-direction: row
					align-items: center
					column-gap: 2vw
					width: 100%
					color: white
					opacity: 0.4
					transition: opacity 0.4s ease
					text-align: left

					&:hover
						opacity: 0.8

					.num
						font-family: consts.$font
						font-size: 1.5vh
						letter-spacing: 0.1vh
						color: rgba(255,255,255,0.7)

					.name
						font-family: consts.$font
						font-size: 1.8vh
						text-transform: uppercase
						letter-spacing: 0.15vh
						transition: transform 0.4s cubic-bezier(0.25, 1, 0.5, 1)

	.right-column
		width: 58%
		flex: 0 0 58%
		display: flex
		flex-direction: column
		align-items: stretch

		@media only screen and (max-width: 1250px)
			width: 100%
			flex: none

		:global(.a-mask)
			flex: 1
			display: flex !important
			flex-direction: column
			width: 100%

		.detail-pane
			flex: 1
			width: 100%
			display: flex
			flex-direction: column
			justify-content: flex-start
			box-sizing: border-box

		.img-wrapper
			width: 100%
			flex: 1
			border-radius: 1vh
			overflow: hidden
			position: relative
			box-shadow: 3px 9px 18px rgba(0, 0, 0, 0.3)
			margin-bottom: 1.5vh

			:global(.a-mask)
				width: 100%
				height: 100%
				display: block !important

			@media only screen and (max-width: 1250px)
				aspect-ratio: 16 / 9
				height: auto
				flex: none

			.attraction-img
				width: 100%
				height: 100%
				object-fit: cover
				position: absolute
				top: 0
				left: 0

		.info-block
			text-align: left

			.distance-badge
				display: inline-block
				font-family: consts.$font
				font-size: 1.3vh
				text-transform: uppercase
				letter-spacing: 0.15vh
				border: 1px solid rgba(255, 255, 255, 0.4)
				border-radius: 20px
				padding: 0.6vh 1.8vh
				color: rgba(255, 255, 255, 0.8)
				margin-bottom: 2vh

			.spot-title
				font-family: consts.$font
				font-size: 3vh
				font-weight: normal
				letter-spacing: 0.1vh
				margin-bottom: 1.5vh
				text-transform: uppercase

			.spot-description
				font-size: 1.7vh
				line-height: 160%
				color: rgba(255, 255, 255, 0.5)
				margin: 0

</style>
