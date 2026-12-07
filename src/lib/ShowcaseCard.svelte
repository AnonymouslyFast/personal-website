<script>
    let {name = "Undefinded", description = "A simple, yet weird description.", onToggle} = $props();
</script>

<div class="container">
    <div class="content">
        <h4>{name}</h4>
        <p>{description}</p>
        <div class="button-container">
            <button onclick={() => onToggle(name)}>
                Explore
            </button>
        </div>
    </div>
</div>


<style>
    .container {
        width: auto;
        height: auto;
        background-color: var(--card-background);
        border-radius: 1vh;
        box-shadow: var(--showcase-card-boxshadow);
        flex-shrink: 0;

        display: flex;
        flex-direction: column;
        overflow: hidden;
    }

    .container .content {
        width: 100%;
        height: 100%;
        display: grid;
        grid-template-rows: auto 0.8fr 0.4fr;

        h4 {
            padding: 1rem;
            margin: 0;
            border-bottom: 1px solid var(--border-color-light);
            display: flex;
            align-items: center;
        }

        p {
            margin: 0;
            box-shadow: var(--card-box-shadow);
            overflow-y: auto;
            overflow-x: hidden;
            padding: 0.2rem 0 0.5rem 0.6rem;
            overflow-wrap: break-word;
            font-size: 1rem;
        }
    }

    .button-container {
        width: 100%;
        height: 100%;
        border-top: 1px solid var(--border-color-light);

        display: flex;
        justify-content: center;
        align-items: center;

        button {
            width: 45%;
            height: 70%;
            background-color: var(--button-background-color);
            border-radius: 0.5vw;
            box-shadow: var(--button-boxshadow);
            color: var(--btn-ghost-text);
        }

        button:hover {
            background-color: var(--button-background-hover);
            box-shadow: var(--button-boxshadow-hover);
            transition: ease-in-out 0.2s;
            cursor: pointer;
        }

        button:active {
            background-color: var(--button-background-active);
            box-shadow: var(--button-boxshadow-active);
            transition: ease-in-out 0.2s;
        }
    }

    @media (max-width: 900px) {
        .container {
            width: 100%;
            height: 100%;
        }

        .container .content {
            width: 100%;
            height: 100%;
            display: grid;
            grid-template-rows: auto 0.8fr 0.4fr;

            h4 {
                padding: 1rem;
                margin: 0;
                border-bottom: 1px solid var(--border-color-light);
                display: flex;
                align-items: center;
                justify-content: center;
                text-align: center;
                font-size: 1.5rem;
            }

            p {
                margin: 0;
                box-shadow: var(--card-box-shadow);
                overflow-y: auto;
                overflow-x: hidden;
                padding: 0.2rem 0 0.5rem 0.6rem;
                overflow-wrap: break-word;
                font-size: 1.3rem;
            }
        }

        .button-container {
            width: 100%;
            height: 100%;
            border-top: 1px solid var(--border-color-light);

            display: flex;
            justify-content: center;
            align-items: center;

            button {
                width: 45%;
                height: 50%;
                background-color: var(--button-background-color);
                border-radius: 0.5vw;
                box-shadow: var(--button-boxshadow);
                color: var(--btn-ghost-text);
            }

            button:hover {
                background-color: var(--button-background-hover);
                box-shadow: var(--button-boxshadow-hover);
                transition: ease-in-out 0.2s;
                cursor: pointer;
            }

            button:active {
                background-color: var(--button-background-active);
                box-shadow: var(--button-boxshadow-active);
                transition: ease-in-out 0.2s;
            }
        }
    }
</style>