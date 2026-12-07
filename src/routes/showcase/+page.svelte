<script lang="ts">
    import Navbar from "$lib/Navbar.svelte";
    import Copyright from "$lib/Copyright.svelte";
    import ShowcaseCard from "$lib/ShowcaseCard.svelte";
    import { showcases } from "$lib/showcases";
    import {page} from "$app/state";
    import {goto} from "$app/navigation";

    let selected = $derived(page.url.searchParams.get('selected'));
    let showcase = $derived(showcases.find(s => s.name === selected));
    let ActiveComponent = $derived(showcase?.component);


    let isToggled: boolean = $derived(selected !== null);

    function toggle(name: string) {
        if (showcases.find(s => s.name === name) === undefined) return;
        goto(`?selected=${encodeURIComponent(name)}`)
        isToggled = !isToggled;
    }
</script>


<Navbar/>

<div style="grid-area: content; width: 100%; height: 100%;">
    <div class="container">
        <div class="card-container">
            <div class="card">
                <!-- Content of the selected showcase -->
                <div class="card-back">
                    <div class="card-back-content">
                        {#if showcase}
                            <ActiveComponent />
                        {/if}
                    </div>
                </div>

                <!-- Showcase Browse -->
                <div class:slide-up={isToggled} class="card-forward">
                    <div class="content">
                        <div class="top">
                            <div class="left">
                                <h1>Showcase Browser</h1>
                            </div>
                            <div class="right">
                                <p>Select a showcase to begin exploring!</p>
                            </div>
                        </div>

                        <div class="showcases-container">
                            <div class="showcases-list">
                                <div class="showcases">
                                    {#each showcases as showcase}
                                        <ShowcaseCard
                                                name={showcase.name}
                                                description={showcase.description}
                                                onToggle={() => toggle(showcase.name)}
                                        />
                                    {/each}
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </div>
</div>


<Copyright/>

<style>

    .container{
        width: 100%;
        height: 80vh;
        display: flex;
        align-items: center;
        justify-content: center;

        flex-direction: column;

    }

    .card-container {
        position: relative;

        width: var(--card-width);
        height: var(--card-height);

        display: flex;
        justify-content: center;
        align-items: center;

        margin: 0;
        padding: 0;
    }

    .card {
        position: relative;
        width: 100%;
        height: 100%;
        background-color: var(--card-background-subtle);
        border-radius: var(--card-border-radius);
        box-shadow: var(--card-box-shadow);
        transition: ease-in-out 0.3s;
        overflow: auto;
        overflow-x: hidden;
        scrollbar-width: auto;
        scrollbar-color: var(--border-color) var(--page-background);
    }

    .card-forward {
        position: relative;
        width: 100%;
        height: 100%;

        display: flex;

        overflow: hidden;

        background-color: var(--card-background);
        transition:  height 0.5s cubic-bezier(0.4, 0, 0.2, 1);

        &.slide-up {
            height: 0;
        }
    }

    .card-forward .content {
        width: 100%;
        height: 100%;
        display: grid;
        grid-template-rows: 25% 80%;

       .top {
           display: grid;
           grid-template-columns: 40% auto;
           padding: 1rem;
           width: 100%;
           height: fit-content;
           border-bottom: 3px solid var(--border-color);

           .left {
               width: inherit;
               display: flex;
               justify-content: center;
               align-items: center;
               border-right: 1px solid var(--border-color);
           }

           .right {
               width: inherit;
               display: flex;
               justify-content: center;
               align-items: center;
               color: var(--subtle-text-color);
               font-size: larger;

           }

       }
    }

    .showcases-container {
        width: 100%;
        height: 100%;

        display: flex;

        align-items: center;
        justify-content: center;

        .showcases-list {
            width: 90%;
            height: 70%;
            padding: 1.5rem;

            display: flex;

            background-color: var(--card-background-subtle);
            border-radius: 0.5vw;
            box-shadow: var(--card-box-shadow);

            scrollbar-width: thin;
            scrollbar-color: var(--color-border-subtle) var(--color-bg-page);

        }

        .showcases {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 110%;

            display: grid;
            grid-template-columns: repeat(3, 2fr);
            grid-auto-rows: 80%;
            gap: 1rem;


            overflow-x: hidden;
            overflow-y: auto;
        }
    }




    .card-back {
        position: absolute;
        top: 0; right: 0; bottom: 0; left: 0;
        width: 100%;

    }

    .card-back-content {
        margin: 1rem;
        width: 100%;
        height: 95%;
        overflow: scroll;
        overflow-x: hidden;
        overflow-y: auto;
        scrollbar-width: thin;
        scrollbar-color: var(--color-border) var(--color-bg-page);
    }


    /* ====== Mobile Support ====== */

    @media (max-width: 900px) {
        .container {
            width: 100%;
            height: 88vh;
            display: flex;
            align-items: center;
            justify-content: center;

            flex-direction: column;

        }

        .card-container {
            position: relative;

            width: 90%;
            height: 85%;

            display: flex;
            justify-content: center;
            align-items: center;

            margin: 0;
            padding: 0;
        }

        .card {
            position: relative;
            width: 100%;
            height: 100%;
            background-color: var(--card-background-subtle);
            border-radius: var(--card-border-radius);
            box-shadow: var(--card-box-shadow);
            transition: ease-in-out 0.3s;
            overflow: auto;
            overflow-x: hidden;
            scrollbar-width: auto;
            scrollbar-color: var(--border-color) var(--page-background);
        }

        .card-forward {
            position: relative;
            width: 100%;
            height: 100%;

            display: flex;

            overflow: hidden;

            background-color: var(--card-background);
            transition: height 0.5s cubic-bezier(0.4, 0, 0.2, 1);

            &.slide-up {
                height: 0;
            }
        }

        .card-forward .content {
            width: 100%;
            height: 100%;
            display: grid;
            grid-template-rows: 25% 80%;

            .top {
                display: grid;
                grid-template-columns: 40% auto;
                padding: 1rem;
                width: 100%;
                height: fit-content;
                border-bottom: 3px solid var(--border-color);

                .left {
                    width: inherit;
                    display: flex;
                    justify-content: center;
                    align-items: center;
                    font-size: 0.8rem;
                    border-right: 1px solid var(--border-color);
                }

                .right {
                    width: inherit;
                    display: flex;
                    justify-content: center;
                    align-items: center;
                    color: var(--subtle-text-color);
                    font-size: 0.8rem;
                    text-align: center;

                }

            }
        }

        .showcases-container {
            width: 100%;
            height: 100%;

            display: flex;
            align-items: center;
            justify-content: center;

            .showcases-list {
                width: 90%;
                height: 100%;
                padding: 1.5rem;

                display: flex;
                justify-content: center;

                background-color: var(--card-background-subtle);
                border-radius: 0.5vw;
                box-shadow: var(--card-box-shadow);

                scrollbar-width: thin;
                scrollbar-color: var(--color-border-subtle) var(--color-bg-page);

            }

            .showcases {
                margin: 0;
                padding: 0;
                width: 100%;
                height: 100%;

                display: grid;
                grid-template-columns: repeat(1, 2fr);
                grid-auto-rows: 60%;
                grid-auto-columns: 80%;
                gap: 1rem;
                justify-items: center;


                overflow-x: hidden;
                overflow-y: auto;
            }
        }


        .card-back {
            position: absolute;
            top: 0;
            right: 0;
            bottom: 0;
            left: 0;
            width: 100%;

        }

        .card-back-content {
            margin: 1rem;
            width: 100%;
            height: 95%;
            overflow: scroll;
            overflow-x: hidden;
            overflow-y: auto;
            scrollbar-width: thin;
            scrollbar-color: var(--color-border) var(--color-bg-page);
        }
    }

    /* ====== Mobile Support ====== */


</style>