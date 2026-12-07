<script>
    import {goto} from "$app/navigation";
</script>

<div class="container">
    <button onclick={() => goto('?')}>
        Go Back
    </button>
</div>


<style>
    .container{
        width: 100%;
        display: flex;
        flex-direction: row;
        justify-content: center;
        align-items: center;
        flex-shrink: 0;
        padding-top: 2rem;
        padding-bottom: 1rem;

        button {
            width: 20%;
            height: fit-content;
            background-color: var(--button-background-color);
            border-radius: 0.5vw;
            padding: 0.5rem;
            box-shadow: var(--button-boxshadow);
            color: var(--main-text-color);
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
</style>
