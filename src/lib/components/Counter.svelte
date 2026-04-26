<script>
    let {initialCount: count} = $props();

    let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
  Clicks: {count}
</button>

<span> doubled is {doubled} </span>