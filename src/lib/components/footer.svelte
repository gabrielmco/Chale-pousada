<script lang="ts">

    import { onMount } from "svelte";
    import { letterSlideIn, maskSlideIn } from "$lib/animations";
    import { loadPagePromise } from "$lib/store";
    import { onScrolledIntoView } from "$lib/utils";
    import { dataState } from "$lib/state.svelte";

    let footerContainerElement: HTMLElement = $state()!
    let logoElement: HTMLElement = $state()!; 
    let creditsElement: HTMLElement = $state()!; 
    let statusElement: HTMLElement = $state()!; 
    let fullEmailLinkElement: HTMLElement = $state()!;

    let rightIconElement: HTMLElement = $state()!; 

    const currentYear = new Date().getFullYear();
    
    function introAnimations() {

        // Scroll activated animations powered by anime instead of svelte transitions
        const logoAnimate = maskSlideIn(logoElement, {});
        const fullEmailLinkAnimate = letterSlideIn(fullEmailLinkElement, { delay: 6, initDelay: 150 });
        const creditsAnimate = maskSlideIn(creditsElement, { delay: 150 });
        const statusAnimate = letterSlideIn(statusElement, { delay: 6, initDelay: 100 });

        // Intersection observer to run animations when footer is in scroll view
        onScrolledIntoView(footerContainerElement, () => {
            logoAnimate.anime();
            creditsAnimate.anime();
            fullEmailLinkAnimate.anime();
            statusAnimate.anime();

            // Right logo icon fade-scale reveal animation
            rightIconElement.animate([
                { opacity: 0, transform: 'scale(0.8) rotate(-10deg)' },
                { opacity: 1, transform: 'scale(1) rotate(0deg)' }
            ], {
                duration: 1200,
                easing: 'cubic-bezier(0.165, 0.84, 0.44, 1)',
                fill: 'forwards'
            });
        });
    }

    onMount(async () => {
        await loadPagePromise;
        introAnimations();
    });

</script>



<div class="footer-wrapper" bind:this={footerContainerElement}>
    <!-- Left side -->
    <div class="flex-wrapper">
        <div class="logo-wrapper">
            <div class="inline-flex" bind:this={logoElement}>
                <img src="assets/imgs/ai-logo.webp" alt="Abrigo da Névoa logo" class="logo">
                <span class="footer-brand-name">ABRIGO DA NÉVOA</span>
            </div>
        </div>

        <div class="status-wrapper">
            {#if dataState.siteData}
                {#if dataState.siteData!.availablity_date === ""}
                    <p class="large-text" bind:this={statusElement}>
                        estamos disponíveis para reservas durante todo o ano, <br>entre em contato com nosso concierge.
                    </p>
                {:else}
                    <p class="large-text" bind:this={statusElement}>
                        estamos disponíveis para reservas durante todo o ano, <br>entre em contato com nosso concierge.
                    </p>
                {/if}
            {/if}
            <a class="button large-text" bind:this={fullEmailLinkElement} href="mailto:concierge@abrigodanevoa.com.br">concierge@abrigodanevoa.com.br</a>
        </div>
        
        <div class="credits-wrapper" bind:this={creditsElement}>
            <p class="year">© {currentYear}</p>
            <p class="credits">
                © {currentYear} Abrigo da Névoa. Todos os direitos reservados.<br>
                chalé exclusivo e experiências arquitetônicas na mata selvagem.
            </p>
        </div>
    </div>

    <!-- Right side -->
	<div class="flex-wrapper decor">
        <div class="footer-icon-wrapper" bind:this={rightIconElement}>
            <img src="assets/imgs/ai-logo.webp" alt="Abrigo da Névoa" class="footer-icon">
        </div>
    </div>
</div>



<style lang="sass">

@use "../consts.sass" as consts

@include consts.textStyles()

.footer-wrapper
    width: 100vw
    background-color: #131314
    display: flex
    flex-direction: row
    justify-content: space-between
    padding: 15vh 13vw
    margin-top: 0
    box-sizing: border-box

    @media only screen and (max-width: 950px)
        .flex-wrapper.decor
            display: none !important

    @media only screen and (max-width: 950px)
        flex-direction: column-reverse

        .flex-wrapper:not(:first-child)
            margin-bottom: 15vh

    .inline-flex
        flex-grow: 1
        display: flex
        flex-direction: row
        align-items: center

    .logo-wrapper
        margin-bottom: 5vh

        .logo
            display: inline-block
            height: 6vh

        .footer-brand-name
            margin-left: 2vh
            font-family: consts.$font
            font-size: 2.2vh
            font-weight: bold
            letter-spacing: 0.3vh
            text-transform: uppercase
            color: white

    .status-wrapper
        .button.large-text
            margin-top: 2vh

    .credits-wrapper
        margin-top: 5vh
        color: rgba(255,255,255,0.3)

        p.year
            margin-bottom: 1vh
            font-family: consts.$font
            font-size: 1.8vh
            font-weight: normal
            color: rgba(255,255,255,0.3)

        .credits
            font-size: 1.5vh
            line-height: 125%
            white-space: nowrap
            color: rgba(255,255,255,0.3)

            .button
                color: rgba(255,255,255,0.3)

    .large-text
        font-size: 2.5vh

        @media only screen and (max-width: 950px)
            br
                display: none

    .flex-wrapper.decor
        display: flex
        flex-direction: column
        justify-content: center

        .footer-icon-wrapper
            display: flex
            justify-content: center
            align-items: center

            .footer-icon
                width: 15vh
                height: 15vh
                opacity: 0

</style>