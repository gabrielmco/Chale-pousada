<script lang="ts">
	import { onMount } from "svelte";
	import { loadPagePromise } from "$lib/store";
	import { letterSlideIn, maskSlideIn } from "$lib/animations";
	import { onScrolledIntoView } from "$lib/utils";
	import { scrollAnchorState } from "$lib/state.svelte";

	let feedbacksContainer: HTMLElement = $state()!;
	let contentBlock: HTMLElement = $state()!;

	let visibleResolve: (value?: any) => void;
	let visiblePromise = new Promise((resolve) => visibleResolve = resolve);

	const feedbacks = [
		{
			text: "Uma experiência inigualável de silêncio e conexão. Dormir sob a clarboia no Quarto de Vidro e ver o amanhecer sobre a névoa do vale de dentro da banheira de basaltos foi mágico. Voltaremos com certeza.",
			author: "Mariana & Felipe",
			meta: "São Paulo, SP — Outubro 2025",
			avatarHtml: `<svg class="avatar-svg" viewBox="0 0 100 100">
				<defs>
					<linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="100%">
						<stop offset="0%" stop-color="#dfba73"/>
						<stop offset="100%" stop-color="#b58e45"/>
					</linearGradient>
				</defs>
				<circle cx="50" cy="50" r="48" fill="url(#grad1)"/>
				<path d="M35,75 Q42,50 50,45 T65,30 M45,78 Q53,55 60,50 T73,38" fill="none" stroke="#ffffff" stroke-width="2.5" stroke-linecap="round" opacity="0.95"/>
			</svg>`
		},
		{
			text: "O cuidado com cada detalhe, desde o enxoval de linho puro até o serviço do nosso concierge, é espetacular. O Abrigo da Névoa redefine com maestria o conceito de luxo rústico e sustentável.",
			author: "Roberto Assis",
			meta: "Porto Alegre, RS — Julho 2025",
			avatarHtml: `<svg class="avatar-svg" viewBox="0 0 100 100">
				<defs>
					<linearGradient id="grad2" x1="0%" y1="0%" x2="100%" y2="100%">
						<stop offset="0%" stop-color="#4f5259"/>
						<stop offset="100%" stop-color="#2a2c30"/>
					</linearGradient>
				</defs>
				<circle cx="50" cy="50" r="48" fill="url(#grad2)"/>
				<path d="M40,75 Q45,65 48,55 L48,45 L54,43 L54,49 Q56,53 62,55" fill="none" stroke="#ffffff" stroke-width="2.5" stroke-linecap="round" opacity="0.9"/>
				<circle cx="50" cy="35" r="8" fill="none" stroke="#ffffff" stroke-width="2"/>
			</svg>`
		},
		{
			text: "O ofurô aquecido a lenha no deck externo enquanto a temperatura caía no bosque de araucárias foi maravilhoso. Um santuário de paz inesquecível e extremamente reservado.",
			author: "Clara Mendez",
			meta: "Buenos Aires, ARG — Março 2025",
			avatarHtml: `<svg class="avatar-svg" viewBox="0 0 100 100">
				<defs>
					<linearGradient id="grad3" x1="0%" y1="0%" x2="100%" y2="100%">
						<stop offset="0%" stop-color="#d4a390"/>
						<stop offset="100%" stop-color="#b07d6a"/>
					</linearGradient>
				</defs>
				<circle cx="50" cy="50" r="48" fill="url(#grad3)"/>
				<path d="M35,75 Q40,55 52,48 Q62,42 60,30" fill="none" stroke="#ffffff" stroke-width="2.5" stroke-linecap="round" opacity="0.95"/>
				<path d="M52,38 C48,25 65,22 58,16" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/>
			</svg>`
		}
	];

	onMount(async () => {
		await loadPagePromise;
		scrollAnchorState.feedbacks = feedbacksContainer;

		onScrolledIntoView(feedbacksContainer, () => visibleResolve(true));
	});

	function titleIn(node: HTMLElement) {
		const anim = letterSlideIn(node, { delay: 15 });
		anim.anime();
	}
</script>

<div id="content-container" class="feedbacks" bind:this={feedbacksContainer}>
	{#await visiblePromise then _}
		<div class="content-wrapper" bind:this={contentBlock}>
			<h1 class="title" use:titleIn>
				o que dizem <br>nossos hóspedes
			</h1>
			<div in:maskSlideIn={{ duration: 1200, reverse: true, delay: 150 }}>
				<p class="paragraph">
					Relatos de momentos vividos no silêncio do vale. Histórias de paz, design e conexão profunda com a natureza selvagem.
				</p>
			</div>
		</div>

		<div class="feedbacks-marquee-wrapper" in:maskSlideIn={{ delay: 400, reverse: true }}>
			<div class="feedbacks-marquee">
				<!-- First copy of feedbacks -->
				{#each feedbacks as feedback}
					<div class="feedback-card">
						<span class="quote-mark">“</span>
						<p class="feedback-text">{feedback.text}</p>
						<div class="feedback-author-row">
							<div class="avatar-wrapper">
								{@html feedback.avatarHtml}
							</div>
							<div class="feedback-author">
								<span class="author-name">{feedback.author}</span>
								<span class="author-meta">{feedback.meta}</span>
							</div>
						</div>
					</div>
				{/each}
				<!-- Second duplicate copy of feedbacks for seamless looping -->
				{#each feedbacks as feedback}
					<div class="feedback-card">
						<span class="quote-mark">“</span>
						<p class="feedback-text">{feedback.text}</p>
						<div class="feedback-author-row">
							<div class="avatar-wrapper">
								{@html feedback.avatarHtml}
							</div>
							<div class="feedback-author">
								<span class="author-name">{feedback.author}</span>
								<span class="author-meta">{feedback.meta}</span>
							</div>
						</div>
					</div>
				{/each}
				<!-- Third duplicate copy of feedbacks for absolute smoothness on ultra-wide screens -->
				{#each feedbacks as feedback}
					<div class="feedback-card">
						<span class="quote-mark">“</span>
						<p class="feedback-text">{feedback.text}</p>
						<div class="feedback-author-row">
							<div class="avatar-wrapper">
								{@html feedback.avatarHtml}
							</div>
							<div class="feedback-author">
								<span class="author-name">{feedback.author}</span>
								<span class="author-meta">{feedback.meta}</span>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>
	{/await}
</div>

<style lang="sass">
@use "../consts.sass" as consts

@include consts.textStyles()

#content-container.feedbacks
	display: flex
	flex-direction: column
	align-items: center
	justify-content: flex-start
	box-sizing: border-box
	padding: 15vh 0vw 4vh 0vw
	margin-top: 25vh
	position: relative
	width: 100vw
	min-height: 85vh
	overflow: hidden

	@media only screen and (max-width: 1250px)
		padding: 10vh 0vw 4vh 0vw
		row-gap: 8vh

	.content-wrapper
		box-sizing: border-box
		width: 100%
		max-width: 800px
		display: flex
		flex-direction: column
		align-items: center
		justify-content: flex-start
		text-align: center
		padding: 0 5vw
		margin-bottom: 8vh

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
			width: 85%
			margin: 0 auto

			@media only screen and (max-width: 1250px)
				width: 100%

	.feedbacks-marquee-wrapper
		width: 100vw
		overflow: hidden
		position: relative
		box-sizing: border-box
		padding: 4vh 0
		mask-image: linear-gradient(to right, transparent, black 15%, black 85%, transparent)
		-webkit-mask-image: linear-gradient(to right, transparent, black 15%, black 85%, transparent)

		.feedbacks-marquee
			display: flex
			flex-direction: row
			column-gap: 4vw
			animation: scrollHorizontal 42s linear infinite
			width: max-content
			padding: 2vh 2vw

			&:hover
				animation-play-state: paused

			.feedback-card
				display: flex
				flex-direction: column
				justify-content: space-between
				border-left: 1px solid rgba(255, 255, 255, 0.15)
				padding-left: 2vw
				position: relative
				text-align: left
				box-sizing: border-box
				width: 32vw
				min-width: 420px
				height: 28vh
				min-height: 250px

				@media only screen and (max-width: 1250px)
					width: 75vw
					min-width: 320px
					height: 32vh

				.quote-mark
					font-family: consts.$titleFont
					font-size: 8vh
					line-height: 100%
					height: 4vh
					color: rgba(255, 255, 255, 0.12)
					position: absolute
					top: -1vh
					left: 0.5vw

					@media only screen and (max-width: 1250px)
						font-size: 6vh

				.feedback-text
					font-family: consts.$font
					font-size: 1.8vh
					line-height: 165%
					color: rgba(255, 255, 255, 0.75)
					margin-bottom: 2vh
					z-index: 2
					position: relative

				.feedback-author-row
					display: flex
					flex-direction: row
					align-items: center
					column-gap: 1vw

					@media only screen and (max-width: 1250px)
						column-gap: 3vw

					.avatar-wrapper
						width: 5vh
						height: 5vh
						border-radius: 50%
						overflow: hidden
						box-shadow: 0 4px 8px rgba(0,0,0,0.2)
						display: flex
						align-items: center
						justify-content: center
						flex-shrink: 0

						.avatar-svg
							width: 100%
							height: 100%

					.feedback-author
						display: flex
						flex-direction: column
						row-gap: 0.3vh

						.author-name
							font-family: consts.$font
							font-weight: bold
							font-size: 1.6vh
							text-transform: uppercase
							letter-spacing: 0.1vh
							color: white

						.author-meta
							font-family: consts.$font
							font-size: 1.4vh
							color: rgba(255, 255, 255, 0.4)

@keyframes scrollHorizontal
	0%
		transform: translateX(0)
	100%
		transform: translateX(-33.33%)
</style>
