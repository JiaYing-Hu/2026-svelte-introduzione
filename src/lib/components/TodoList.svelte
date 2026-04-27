<script>
    let todos = $state([
        { title: "assignment 1", done: false },
        { title: "<i>assignment 2</i>", done: true },
        { title: "assignment 3", done: false }
    ]);

    let groceries = $state([
        { title: "apple", done: false },
        { title: "<b>bread</b>", done: true },
        { title: "water", done: false }
    ]);
</script>

{#snippet todoItem(todo)}
    <li>
        <label>
            <input type="checkbox" bind:checked={todo.done} />
            {@html todo.title}
        </label>
    </li>
{/snippet}

<h3>Todo List</h3>

<ul>
    {#each todos as todo}
      {@render todoItem(todo)}
    {/each}
</ul>

 

<h3>Groceries</h3>

<ul>
    {#each groceries as grocery}
        {@render todoItem(grocery)}
    {/each}
</ul>

<style>
    label :global{
        i{ color:blueviolet}
        b{ color:green}
    }
</style>
