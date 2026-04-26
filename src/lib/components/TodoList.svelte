<script>
    let todos = $state([
        { title: "assignment 1", done: false },
        { title: "assignment 2", done: false },
        { title: "assignment 3", done: false }
    ]);
</script>

<h3>Todo List</h3>

<ul>
    {#each todos as todo}
        <li>{todo.title}</li>
    {/each}
</ul>