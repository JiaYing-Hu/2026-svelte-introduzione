<script>
    import { website } from '$lib/state.svelte.js';
    import Canvas from '$lib/components/Canvas.svelte';
    import Counter from  '$lib/components/Counter.svelte';
    import TodoList from '$lib/components/TodoList.svelte'; 
    import TitleEditor from '$lib/components/TitleEditor.svelte';

    let count = $state(5);

    $inspect ("count is", count);

    
</script>

<h1>{website.title}</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

<TitleEditor />


<Counter 
bind:initialCount={count} 
willIncrement={(count) => console.log('Will Count was:', count)} 
didIncrement={(count) => console.log('Did Count is:', count)} />


{#if count > 10 && count < 20}
    <p>count from parent is {count}</p>
{:else if count >= 30}
    <p>wow! it's a lot of clicks!</p>
{/if}

<Canvas />

<TodoList />


<style>
  h1 {
    color: purple;
  }
 
</style>