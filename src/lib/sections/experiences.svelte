<script lang="ts">
	import { onMount } from "svelte";
	import { loadPagePromise } from "$lib/store";
	import { letterSlideIn, maskSlideIn } from "$lib/animations";
	import { onScrolledIntoView } from "$lib/utils";
	import { scrollAnchorState } from "$lib/state.svelte";

	let experiencesContainer: HTMLElement = $state()!;
	let contentBlock: HTMLElement = $state()!;

	let visibleResolve: (value?: any) => void;
	let visiblePromise = new Promise((resolve) => visibleResolve = resolve);

	onMount(async () => {
		await loadPagePromise;
		scrollAnchorState.experiences = experiencesContainer;

		onScrolledIntoView(experiencesContainer, () => visibleResolve(true));
	});

	function titleIn(node: HTMLElement) {
		const anim = letterSlideIn(node, { delay: 15 });
		anim.anime();
	}
</script>

<div id="content-container" class="experiences" bind:this={experiencesContainer}>
	{#await visiblePromise then _}
		<div class="content-wrapper" bind:this={contentBlock}>
			<h1 class="title" use:titleIn>
				vivências <br>exclusivas
			</h1>
			<div in:maskSlideIn={{ duration: 1200, reverse: true, delay: 150 }}>
				<p class="paragraph">
					Desacelere e mergulhe em momentos desenhados para despertar os sentidos. Oferecemos experiências sob medida integradas à atmosfera selvagem do vale.
				</p>
			</div>
		</div>

		<div class="experiences-grid">
			<div class="experience-card" in:maskSlideIn={{ delay: 300, reverse: true }}>
				<span class="card-num">01</span>
				<h3 class="card-title">Sauna Nórdica</h3>
				<p class="card-desc">Sinta o calor regenerativo da sauna a lenha, seguido por um mergulho refrescante na piscina natural.</p>
			</div>
			<div class="experience-card" in:maskSlideIn={{ delay: 500, reverse: true }}>
				<span class="card-num">02</span>
				<h3 class="card-title">Chefe na Cabana</h3>
				<p class="card-desc">Um menu degustação autoral de cinco etapas preparado exclusivamente no conforto do seu chalé.</p>
			</div>
			<div class="experience-card" in:maskSlideIn={{ delay: 700, reverse: true }}>
				<span class="card-num">03</span>
				<h3 class="card-title">Fogo de Chão</h3>
				<p class="card-desc">Noites aconchegantes ao redor da fogueira externa com uma seleção premium de vinhos orgânicos.</p>
			</div>
			<div class="experience-card" in:maskSlideIn={{ delay: 900, reverse: true }}>
				<span class="card-num">04</span>
				<h3 class="card-title">Trilhas de Névoa</h3>
				<p class="card-desc">Explore caminhos intocados pela mata com mapas de orientação exclusivos e piquenique de montanha.</p>
			</div>
		</div>
	{/await}
</div>

<style lang="sass">
@use "../consts.sass" as consts

@include consts.textStyles()

#content-container.experiences
	display: flex
	flex-direction: row
	justify-content: space-between
	align-items: flex-start
	box-sizing: border-box
	padding: 15vh 13vw
	margin-top: 25vh
	position: relative
	width: 100vw
	min-height: 80vh
	overflow: hidden

	@media only screen and (max-width: 1250px)
		flex-direction: column
		padding: 10vh 8vw
		row-gap: 8vh

	.content-wrapper
		box-sizing: border-box
		width: 40%
		display: flex
		flex-direction: column
		justify-content: flex-start

		@media only screen and (max-width: 1250px)
			width: 100%

		h1
			font-size: 8vh
			line-height: 110%
			font-weight: 400
			margin-bottom: 5vh
			text-transform: lowercase

		.paragraph
			font-size: 1.8vh
			line-height: 160%
			color: rgba(255, 255, 255, 0.7)
			width: 90%

			@media only screen and (max-width: 1250px)
				width: 100%

	.experiences-grid
		width: 50%
		display: grid
		grid-template-columns: 1fr 1fr
		column-gap: 4vw
		row-gap: 6vh

		@media only screen and (max-width: 1250px)
			width: 100%
		
		@media only screen and (max-width: 650px)
			grid-template-columns: 1fr

		.experience-card
			display: flex
			flex-direction: column
			border-top: 1px solid rgba(255, 255, 255, 0.15)
			padding-top: 3vh
			text-align: left

			.card-num
				font-family: consts.$font
				font-size: 1.5vh
				color: rgba(255, 255, 255, 0.4)
				letter-spacing: 0.2vh
				margin-bottom: 2vh

			.card-title
				font-family: consts.$font
				font-size: 2.4vh
				font-weight: normal
				letter-spacing: 0.1vh
				margin-bottom: 2vh
				text-transform: uppercase

			.card-desc
				font-size: 1.5vh
				line-height: 150%
				color: rgba(255, 255, 255, 0.5)

</style>
