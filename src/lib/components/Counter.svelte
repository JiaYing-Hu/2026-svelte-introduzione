<script>
    let count = $state(2);
    let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
  Clicks: {count}
</button>

<span> doubled is {doubled} </span>