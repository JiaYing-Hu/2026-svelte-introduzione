<script>
    let props = $props();
    let count = $state(props.initialCount);
    let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
  Clicks: {count}
</button>

<span> doubled is {doubled} </span>