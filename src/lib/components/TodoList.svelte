<script>
    let todos = $state([
        { title: "assignment 1", done: false },
        { title: "assignment 2", done: true },
        { title: "assignment 3", done: false }
    ]);

    let groceries = $state([
        { title: "apple", done: false },
        { title: "bread", done: false},
        { title: "water", done: false }
    ]);
</script>

<h3>Todo List</h3>

<ul>
    {#each todos as todo}
        <li>
            <label>
                <input type="checkbox" bind:checked={todo.done} />
                {todo.title}
            </label>
        </li>
    {/each}
</ul>

<h3>Groceries</h3>

<ul>
    {#each groceries as grocery}
        <li>
            <label>
                <input type="checkbox" bind:checked={grocery.done} />
                {grocery.title}
            </label>
        </li>
    {/each}
</ul>