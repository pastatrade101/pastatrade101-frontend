<script lang="ts">
  // Brand mark: the Pastory Joseph "P" coin (Dec 2026). The P inherits its color
  // from the parent (use text-strong, so it follows the dark and light themes);
  // the lower arc is always the brand orange. Pure inline SVG, crisp at any size.
  let { class: cls = 'h-5 w-5' }: { class?: string } = $props();
</script>

<svg viewBox="0 0 100 100" fill="none" class={cls} aria-hidden="true">
  <path fill="currentColor" d="M50 0A50 50 0 0 1 100 50L86 50A36 36 0 0 0 50 14Z" />
  <path fill="currentColor" d="M43 .493A50 50 0 0 1 57 .493V43H99.507A50 50 0 0 1 99.507 57H57V56.454L43 70.454Z" />
  <path fill="#F7931A" d="M50 100A50 50 0 0 1 0 50L14 50A36 36 0 0 0 50 86Z" />
  <path fill="#F7931A" d="M57 61.546L43 75.546V99.507A50 50 0 0 0 57 99.507Z" />
</svg>
