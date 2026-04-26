<script>
    import { untrack } from "svelte";
    let size = $state(50);
    let color = $state('#ff3e00');

    let canvas 

    $effect(() => {
        const context = canvas.getContext('2d'); 
        context.clearRect(0, 0, canvas.width, canvas.height);

        context.fillStyle = untrack(() => color);
        context.fillRect(10, 10, size, size);
    });
</script>


<h3> Canvas</h3>

<article>
    <canvas bind:this={canvas} width="100" height="100"></canvas>

    <nav>
        <label>
            size: <input type="range" bind:value={size} >
        </label>

        <label>
            color: <input type="color" bind:value={color} >
        </label>
    </nav>
</article>

<style>
    article {
        display: flex;
        gap: 1em;
        align-items: end;
    }

    canvas {
        border: 1px solid black;
    }

    nav {
        display: flex;
        flex-direction: column;
        gap: 1em;
    }

    label {
        display: flex;
        gap: 0.5em;
        align-items: center;
    }
</style>
