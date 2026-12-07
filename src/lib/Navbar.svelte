<script>
    import { page } from '$app/state';
    import { base } from '$app/paths';
</script>

<div id="container">
    <div id="navbar">
        <a class="nav-item" class:active={page.url.pathname === base + '/'} href='{base}/'><p>Home</p></a>
        <a class="nav-item" class:active={page.url.pathname === base + '/showcase'} href='{base}/showcase'><p>Showcase</p></a>
        <a class="nav-item" class:active={page.url.pathname === base + '/contact'} href='{base}/contact'><p>Contact</p></a>
    </div>
</div>

<style>

    #container {
        width: 100vw;
        height: fit-content;
        display: flex;
        justify-content: center;
        margin: 0;
        padding: 0;
        z-index: 0;
    }

     #navbar {
         margin-top: 2vh;
         width: 60vw;
         height: fit-content;
         display: inline-flex;
         gap: 1rem;
         justify-content: space-evenly;
         grid-area: nav;
     }

    .nav-item {
        font-size: 1.4vw;
        width: 25%;
        background: var(--button-background-color);
        box-shadow: var(--button-boxshadow);
        border-radius: var(--card-border-radius);
        text-align: center;
    }

    a {
        text-decoration: none;
        color: inherit;
    }

     .nav-item.active  {
         background-color: var(--button-background-active);
         box-shadow: var(--button-boxshadow-active);
     }

     .nav-item:active {
         background-color: var(--button-background-active);
         box-shadow: var(--button-boxshadow-active);
     }

     .nav-item:hover {
         transition: ease-in 0.2s;
         background-color: var(--button-background-hover);
     }


    @media (max-width: 900px) {
        #navbar {
            width: 90%;
        }

        .nav-item {
            width: 25%;
            font-size: medium;
        }
    }

</style>



