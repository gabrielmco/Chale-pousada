<script lang="ts">

	import { onMount } from "svelte";
	import { loadPagePromise } from "$lib/store";
	import { letterSlideIn, maskSlideIn } from "$lib/animations";
	import { onScrolledIntoView } from "$lib/utils";
    import { scrollAnchorState, viewPortState } from "$lib/state.svelte";

	let aboutContainer: HTMLElement = $state()!;
	let profilePicContainer: HTMLElement = $state()!;

	let visibleResolve: (value?: any) => void;
	let visiblePromise = new Promise((resolve) => visibleResolve = resolve);

	// Premium animation states
	let revealed = $state(false);

	// 3D Tilt hover states
	let rotateX = $state(0);
	let rotateY = $state(0);

	onMount(async () => {
		// Wait for page to load completely
		await loadPagePromise;
		
		// Set navbar about link's scroll location to top of aboutContainer
		scrollAnchorState.about = aboutContainer;

		// Add standard slickscroll offset to the container
		if (viewPortState.slickscrollInstance && profilePicContainer) {
			viewPortState.slickscrollInstance.addOffset({
				element: profilePicContainer,
				speedY: 0.18 // Standard premium vertical parallax speed
			});
		}

		// Trigger entrance animations when scrolled into view
		onScrolledIntoView(aboutContainer, () => {
			visibleResolve(true);
			revealed = true;
		});
	});

	function handleMouseMove(e: MouseEvent) {
		if (!profilePicContainer) return;
		const rect = profilePicContainer.getBoundingClientRect();
		// Compute cursor position relative to the element center (-0.5 to 0.5)
		const x = (e.clientX - rect.left) / rect.width - 0.5;
		const y = (e.clientY - rect.top) / rect.height - 0.5;
		
		// Soft limit tilt rotation to 12 degrees max for elegance
		rotateY = x * 12;
		rotateX = -y * 12;
	}

	function handleMouseLeave() {
		// Reset rotations smoothly
		rotateX = 0;
		rotateY = 0;
	}

	function titleIn(node: HTMLElement) {
		const anim = letterSlideIn(node, { delay: 15 });
		anim.anime();
	}

</script>



<div id="content-container" class="about" bind:this={aboutContainer}>
	<div class="profile-image" 
		 onmousemove={handleMouseMove} 
		 onmouseleave={handleMouseLeave}
		 bind:this={profilePicContainer}>
		
		<div class="profile-pic-tilt" 
			 style="transform: scale(1.08) perspective(1000px) rotateX({rotateX}deg) rotateY({rotateY}deg);">
			
			<img src="assets/imgs/profile-photo.webp" 
				 style="transform: scale(1.12);" 
				 alt="Cabin Interior" class="profile-pic" loading="eager" decoding="sync" draggable="false">
		</div>

		<!-- Staggered Mask strips (CSS opacity/visibility transition to prevent Svelte DOM-destroy flicks) -->
		<div class="mask-container" class:revealed={revealed}>
			<div class="mask-strip strip-0" class:reveal={revealed}></div>
			<div class="mask-strip strip-1" class:reveal={revealed}></div>
			<div class="mask-strip strip-2" class:reveal={revealed}></div>
			<div class="mask-strip strip-3" class:reveal={revealed}></div>
		</div>
	</div>

	{#await visiblePromise then _}
		<div class="content-wrapper">
			<h1 class="title" use:titleIn>
				Arquitetura <br>e Natureza
			</h1>
			<div in:maskSlideIn={{ duration: 1200, reverse: true, delay: 150 }}>
				<p class="paragraph">
					Acreditamos na beleza da simplicidade. O Abrigo da Névoa nasceu com o propósito de reconectar a sofisticação da arquitetura escandinava com o silêncio e a imponência de florestas de araucárias preservadas.<br><br>Nosso chalé exclusivo foi desenhado para oferecer isolamento completo e conforto absoluto integrado à paisagem selvagem. Acha que merece viver essa experiência inesquecível? Garanta sua reserva com o nosso concierge.
				</p>
			</div>
			<div class="social-button-wrapper">
				<div in:maskSlideIn={{ delay: 400, reverse: true }}>
					<span class="button">
						<a href="#booking" 
						   onclick={(e) => {
							   e.preventDefault();
							   const scrollFrame = document.getElementById("scroll-frame");
							   if (scrollFrame && scrollAnchorState.booking) {
								   scrollFrame.scrollTo({
									   top: scrollAnchorState.booking.offsetTop - (window.innerHeight / 5),
									   behavior: "smooth"
								   });
							   }
						   }} 
						   class="clickable sublink link">
							Solicitar Reserva
						</a>
					</span>
				</div>
			</div>
		</div>
	{/await}
</div>

<div class="horizontal-flex">
	{#await visiblePromise then _}
		<ul class="list first">
			<li class="list-title">
				<div in:letterSlideIn={{ initDelay: 400 }}>
					Diferenciais Premium
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 550 }}>
					Design Autoral e Minimalista
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 650 }}>
					Sauna e Ofurô de Água Termal
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 750 }}>
					Tecnologia Off-Grid Solar e Ecofriendly
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 850 }}>
					Serviço de Concierge e Chefe Privado
				</div>
			</li>
		</ul>
		<ul class="list">
			<li class="list-title">
				<div in:letterSlideIn={{ initDelay: 400 }}>
					Sustentabilidade
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 550 }}>
					Certificação Green Building
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 650 }}>
					Pegada de Carbono Totalmente Neutra
				</div>
			</li>
			<li>
				<div in:letterSlideIn={{ initDelay: 750 }}>
					Reflorestamento de Espécies Nativas
				</div>
			</li>
		</ul>
	{/await}
</div>



<style lang="sass">

@use "../consts.sass" as consts

@include consts.textStyles()

#content-container.about
	display: flex
	flex-direction: row
	justify-content: space-between
	padding: 0 5vw
	margin-top: 25vh
	position: relative
	padding-bottom: 5vh
	min-height: 80vh

	@media only screen and (max-width: 950px)
		flex-direction: column
		margin-top: 15vh
		padding: 0 8vw
		min-height: auto

	.profile-image
		width: 55%
		height: 80vh
		overflow: hidden
		margin-top: 0
		position: relative
		box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4)
		perspective: 1000px

		@media only screen and (max-width: 950px)
			width: 100%
			height: 50vh
			margin-top: 6vh

		.profile-pic-tilt
			height: 100%
			width: 100%
			transition: transform 0.8s cubic-bezier(0.075, 0.82, 0.165, 1)
			transform-style: preserve-3d

		img
			height: 100%
			width: 100%
			border-radius: 0.5vh
			object-fit: cover

		.mask-container
			position: absolute
			top: 0
			left: 0
			width: 100%
			height: 100%
			display: flex
			pointer-events: none
			z-index: 5
			transition: opacity 0.5s ease, visibility 0.5s ease
			transition-delay: 1.8s

			&.revealed
				opacity: 0
				visibility: hidden

			.mask-strip
				flex: 1
				height: 100%
				background-color: #222224
				transition: transform 1.4s cubic-bezier(0.85, 0, 0.15, 1)

				&.strip-0
					transform-origin: top
					transition-delay: 0.05s
					&.reveal
						transform: scaleY(0)

				&.strip-1
					transform-origin: bottom
					transition-delay: 0.15s
					&.reveal
						transform: scaleY(0)

				&.strip-2
					transform-origin: top
					transition-delay: 0.25s
					&.reveal
						transform: scaleY(0)

				&.strip-3
					transform-origin: bottom
					transition-delay: 0.35s
					&.reveal
						transform: scaleY(0)

	.content-wrapper
		box-sizing: border-box
		width: 50%
		height: 100%
		margin: 0 2vw
		padding-left: 4vw
		display: flex
		flex-direction: column
		justify-content: flex-start
		margin-top: 0
		z-index: 2

		@media only screen and (max-width: 950px)
			width: 100%
			margin: 0
			padding-left: 0

			h1
				font-size: 8vh !important

		h1
			font-size: 20vh
			font-weight: 400

		.paragraph
			margin-top: 10vh
			margin-left: 0
			position: relative
			width: 75%
			line-height: 1.5rem

			@media only screen and (max-width: 750px)
				width: 100%
				margin-left: 0
				margin-top: 4vh

				&::before
					display: none

			&::before
				content: ""
				position: absolute
				height: 1px
				width: 3vw
				right: 105%
				top: 15%
				background-color: white

		.social-button-wrapper
			font-size: 3vh
			margin-left: 0
			margin-top: 4vh
			display: inline-block

			& :global(*:not(:last-child))
				margin-right: 2vw

			@media only screen and (max-width: 750px)
				margin-left: 0
				margin-top: 3vh

.horizontal-flex
	display: flex
	flex-direction: row
	justify-content: space-between
	padding: 0 13vw
	margin-top: 12vh
	width: 100%
	box-sizing: border-box
	min-height: 250px

	@media only screen and (max-width: 1080px)
		flex-direction: column
		padding: 0 8vw
		min-height: auto

	.list
		list-style-type: none
		text-align: left

		@media only screen and (max-width: 1080px)
			margin-top: 10vh

		li.list-title
			letter-spacing: 0.6vh
			font-size: 1.3vh
			font-weight: bold

		li
			font-family: consts.$font
			text-transform: uppercase
			font-size: 2vh
			letter-spacing: 0.5vh
			padding: 2vh 0
			border-bottom: 1px solid #444
			display: flex
			flex-wrap: wrap
			flex-direction: row
			justify-content: space-between
			align-items: center
			column-gap: 10vw
			row-gap: 3vh

			img
				height: 2.3vh

</style>