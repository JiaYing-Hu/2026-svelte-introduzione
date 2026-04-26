<script>
    let {initialCount: count = $bindable(0) } = $props();

    let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
  Clicks: {count}
</button>

<span> doubled is {doubled} </span>