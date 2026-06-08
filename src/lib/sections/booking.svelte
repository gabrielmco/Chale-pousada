<script lang="ts">
	import { onMount } from "svelte";
	import { loadPagePromise } from "$lib/store";
	import { letterSlideIn, maskSlideIn } from "$lib/animations";
	import { onScrolledIntoView } from "$lib/utils";
	import { scrollAnchorState } from "$lib/state.svelte";

	let bookingContainer: HTMLElement = $state()!;

	let visibleResolve: (value?: any) => void;
	let visiblePromise = new Promise((resolve) => visibleResolve = resolve);

	// Form values
	let checkin = $state("");
	let checkout = $state("");
	let chalet = $state("chalet-aframe");
	let guests = $state("2");
	let name = $state("");
	let email = $state("");
	let success = $state(false);

	onMount(async () => {
		await loadPagePromise;
		scrollAnchorState.booking = bookingContainer;

		onScrolledIntoView(bookingContainer, () => visibleResolve(true));
	});

	function handleSubmit(e: Event) {
		e.preventDefault();
		// In a real project this sends data to a server. We will show a premium success state!
		success = true;
	}

	function titleIn(node: HTMLElement) {
		const anim = letterSlideIn(node, { delay: 15 });
		anim.anime();
	}
</script>

<div id="content-container" class="booking" bind:this={bookingContainer}>
	{#await visiblePromise then _}
		<div class="booking-content-stacked">
			<div class="content-wrapper">
				<h1 class="title" use:titleIn>
					solicitar<br>estadia
				</h1>
				<div in:maskSlideIn={{ duration: 1200, reverse: true, delay: 150 }}>
					<p class="paragraph">
						Planeje seu refúgio off-grid. Preencha os detalhes e nossa equipe de concierge entrará em contato em até 24 horas para personalizar sua experiência.
					</p>
				</div>
			</div>

			<div class="form-container" in:maskSlideIn={{ delay: 350, reverse: true }}>
				{#if success}
					<div class="success-message">
						<h2>Solicitação Enviada</h2>
						<p>Obrigado, {name}. Seu pedido de reserva para o **{chalet.replace("-", " ").toUpperCase()}** foi recebido. Entraremos em contato em breve.</p>
						<button class="button interactive reset-btn" onclick={() => success = false}>Nova Solicitação</button>
					</div>
				{:else}
					<form onsubmit={handleSubmit} class="booking-form">
						<div class="form-grid">
							<div class="form-group full">
								<label for="name">Nome Completo</label>
								<input type="text" id="name" bind:value={name} required placeholder="ex: Sofia Alencar" class="interactive">
							</div>

							<div class="form-group full">
								<label for="email">E-mail</label>
								<input type="email" id="email" bind:value={email} required placeholder="ex: sofia@email.com" class="interactive">
							</div>

							<div class="form-group">
								<label for="checkin">Check-in</label>
								<input type="date" id="checkin" bind:value={checkin} required class="interactive">
							</div>

							<div class="form-group">
								<label for="checkout">Check-out</label>
								<input type="date" id="checkout" bind:value={checkout} required class="interactive">
							</div>

							<div class="form-group">
								<label for="chalet">Chalé</label>
								<select id="chalet" bind:value={chalet} class="interactive">
									<option value="chalet-aframe">Chalet A-Frame</option>
									<option value="glass-cabin">Glass Cabin</option>
									<option value="forest-sanctuary">Forest Sanctuary</option>
									<option value="lake-house">Lake House</option>
								</select>
							</div>

							<div class="form-group">
								<label for="guests">Hóspedes</label>
								<select id="guests" bind:value={guests} class="interactive">
									<option value="1">1 Hóspede</option>
									<option value="2">2 Hóspedes</option>
									<option value="3">3 Hóspedes</option>
									<option value="4">4 Hóspedes</option>
								</select>
							</div>
						</div>

						<div class="submit-wrapper">
							<button type="submit" class="button submit-btn interactive">Enviar Solicitação</button>
						</div>
					</form>
				{/if}
			</div>
		</div>
	{/await}
</div>

<style lang="sass">
@use "../consts.sass" as consts

@include consts.textStyles()

#content-container.booking
	display: flex
	flex-direction: column
	align-items: center
	box-sizing: border-box
	padding: 15vh 13vw
	margin-top: 8vh
	position: relative
	width: 100vw
	min-height: 80vh
	overflow: hidden
	background-color: #131314
	border-radius: 1.5vh 1.5vh 0 0

	@media only screen and (max-width: 1250px)
		padding: 10vh 8vw

	.booking-content-stacked
		width: 100%
		max-width: 800px
		display: flex
		flex-direction: column
		align-items: stretch

	.content-wrapper
		box-sizing: border-box
		width: 100%
		display: flex
		flex-direction: column
		justify-content: flex-start
		margin-bottom: 6vh

		h1
			font-size: 8vh
			line-height: 110%
			font-weight: 400
			margin-bottom: 3vh
			text-transform: lowercase

		.paragraph
			font-size: 1.8vh
			line-height: 160%
			color: rgba(255, 255, 255, 0.7)
			width: 100%
			max-width: 600px

			@media only screen and (max-width: 1250px)
				width: 100%

	.form-container
		width: 100%
		box-sizing: border-box

		.success-message
			text-align: left
			display: flex
			flex-direction: column
			row-gap: 3vh
			padding: 4vh 0

			h2
				font-family: consts.$font
				text-transform: uppercase
				font-size: 3vh
				letter-spacing: 0.2vh

			p
				font-size: 1.8vh
				line-height: 160%
				color: rgba(255, 255, 255, 0.6)

			.reset-btn
				margin-top: 2vh
				align-self: flex-start
				text-transform: uppercase
				font-size: 1.5vh
				letter-spacing: 0.1vh

		.booking-form
			display: flex
			flex-direction: column
			row-gap: 4vh

			.form-grid
				display: grid
				grid-template-columns: 1fr 1fr
				column-gap: 3vw
				row-gap: 4vh

				@media only screen and (max-width: 650px)
					grid-template-columns: 1fr

				.form-group
					display: flex
					flex-direction: column
					row-gap: 1.5vh
					text-align: left

					&.full
						grid-column: span 2

						@media only screen and (max-width: 650px)
							grid-column: span 1

					label
						font-family: consts.$font
						font-size: 1.4vh
						letter-spacing: 0.2vh
						text-transform: uppercase
						color: rgba(255, 255, 255, 0.5)

					input, select
						background-color: transparent
						border: none
						border-bottom: 1px solid rgba(255, 255, 255, 0.2)
						color: white
						font-size: 1.8vh
						font-family: consts.$font
						padding: 1.5vh 0
						box-sizing: border-box
						outline: none
						transition: border-color 0.4s ease

						&:focus
							border-color: white

						&::placeholder
							color: rgba(255, 255, 255, 0.25)

					select option
						background-color: #131314
						color: white

					// Remove standard calendar icons to keep it ultra-minimal
					input[type="date"]::-webkit-calendar-picker-indicator
						filter: invert(1)
						opacity: 0.5
						cursor: pointer

			.submit-wrapper
				display: flex
				justify-content: center
				margin-top: 4vh

				.submit-btn
					text-transform: uppercase
					font-size: 1.6vh
					letter-spacing: 0.2vh
					padding: 1.8vh 6vw

</style>
