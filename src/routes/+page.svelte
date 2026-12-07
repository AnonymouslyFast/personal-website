<script>
    import Navbar from "$lib/Navbar.svelte";
    import Copyright from "$lib/Copyright.svelte";
</script>

<div>
    <Navbar/>
    <div class="card-container">
        <div class="card">
            <div class="card-content">
                <div class="card-photo">
                    <img
                            src="https://avatars.githubusercontent.com/u/102996231?s=400&u=1d1c2eefe7a091e728f956826218fdea7b7eeb4e&v=4"
                            alt="formal shot of my dog Cooper!"
                            id="title-image"
                    />
                </div>
                <div class="card-text">
                    <h1>Hello, I'm AnonymouslyFast</h1>
                    <p>I'm a 19 year old computer science student, and an aspiring game developer, with multiple years of experience in minecraft plugin development.</p>

                    <div class="connections-container">
                        <a href="https://github.com/AnonymouslyFast" target="_blank" class="connections-item">
                        <span class="connections-item-content">
                            <img src="github-mark.svg" alt="Github logo">
                            Github
                        </span>
                        </a>
                        <a href="https://www.youtube.com/@AnonymouslyFast" target="_blank" class="connections-item">
                        <span class="connections-item-content">
                            <img src="youtube-icon.svg" alt="YouTube" />
                            Youtube
                        </span>
                        </a>
                        <a href="mailto:public@anonymouslyfast.com" target="_blank" class="connections-item">
                        <span class="connections-item-content">
                            <img src="new-email-icon.svg" alt="Email" />
                            Email
                        </span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <Copyright />
</div>


<style>
    /* ====== Card Set Up ====== */
    .card-container {
        width: 100vw;
        height: 80vh;
        display: flex;
        justify-content: center;
        align-items: center;
        grid-area: content;
    }

    .card {
        position: relative;
        width: var(--card-width);
        height: var(--card-height);
        background-color: var(--card-background );
        border-radius: var(--card-border-radius);
        box-shadow: var(--card-box-shadow);
        transition: ease-in-out 0.3s;
    }

    .card-content {
        height: 100%;
        display: flex;
        flex-direction: row;
        gap: 1rem;
        flex-wrap: wrap;
        justify-content: center;
        align-items: center;
    }
    /* ====== Card Set Up ====== */

    /* ====== Card Content ====== */
    .card-photo {
        position: relative;
        width: 18vw;
        display: flex;
        justify-content: center;

        img {
            width: 100%;
            border-radius: 1vw;
            border: 1px solid var(--border-color-light);
        }
    }

    .card-text {
        width: 50%;
        padding-left: 0.5rem;
        h1{
            text-align: left;
            border-bottom: 2px solid var(--border-color-light);
            padding-bottom: 0.5rem;
            width: 100%;
            font-size: 1.6vw;
            font-weight: bold;
        }

        p {
            width: 100%;
            margin-top: 0;
            padding-bottom: 0.8rem;
            text-align: left;
            font-size: 1.2vw;
            font-weight: normal;
        }
    }

    .connections-container {
        margin-top: 1rem;
        width: 100%;
        position: relative;
        display: flex;
        flex-direction: row;
        flex-wrap: wrap;
        justify-content: space-evenly;
        gap: 1rem;

        .connections-item {
            border-radius: 1vw;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: center;
            background: var(--button-background-color);
            width: 28%;
            text-decoration: none;
            color: var(--main-text);
            font-family: inherit;
            font-size: 1rem;
            box-shadow: var(--button-boxshadow);

            span {
                padding: 0.5rem;
                width: 100%;
                display: flex;
                align-items: center;
                justify-content: center;
                gap: 10%;

                img {
                    width: 30%;
                }

            }
        }

        .connections-item:hover {
            background-color:var(--button-boxshadow-hover);
            background: var(--button-background-hover);
            transition: ease-in-out 0.3s;

        }

        .connections-item:active {
            box-shadow: var(--button-boxshadow-active);
            background: var(--button-background-active);
            transition: ease-in-out 0.3s;
        }
    }


    /* ====== Card Content ====== */

    /* ====== Mobile Support ====== */

    @media (max-width: 900px) {
        .card-container {
            width: 100vw;
            height: 88vh;
            display: flex;
            justify-content: center;
            align-items: center;
            grid-area: content;
        }

        .card {
            width: 90%;
            height: 85%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .card-content {
            width: 90%;
            height: 100%;
            display: flex;
            flex-direction: row;
            gap: unset;
            justify-content: center;
            align-items: center;
            align-self: center;
            justify-self: center;

        }
        /* ====== Card Set Up ====== */

        /* ====== Card Content ====== */
        .card-photo {
            position: relative;
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-top: 1rem;

            img {
                width: 50%;
                border-radius: 5vw;
            }
        }

        .card-text {
            width: 100%;
            height: 50%;

            h1{
                text-align: center;
                padding-bottom: 0.5rem;
                width: 100%;
                font-size: large;
                font-weight: bold;
            }

            p {
                margin-top: 1rem;
                text-align: center;
                font-size: medium;
                font-weight: normal;
            }
        }

        .connections-container {
            margin-top: 2rem;
            width: 100%;
            display: flex;
            flex-direction: row;
            flex-wrap: wrap;
            justify-content: space-evenly;
            align-content: center;
            gap: 1rem;

            .connections-item {
                padding: 0.1rem;
                border-radius: 1vw;
                display: flex;
                flex-direction: row;
                align-items: center;
                justify-content: center;
                width: 25%;
                text-decoration: none;
                font-family: inherit;
                font-weight: lighter;

                span {
                    padding: 1rem;
                    width: 100%;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    gap: 10%;
                    font-size: small    ;

                    img {
                        width: 33%;
                    }

                }
            }
        }

    }

    /* ====== Mobile Support ====== */

</style>