<script>
    let {initialCount} = $props();
    
    let doubled = $derived(initialCount * 2);
</script>

<button onclick={() => initialCount++}>
  Clicks: {initialCount}
</button>

<span> doubled is {doubled} </span>