<script setup lang="ts">
/**
 * Link to regex101 with the regex / test string / substitution pre-filled.
 *
 * Usage in slides.md (keep it on its own line, surrounded by blank lines):
 *   <R101 regex="\d+" test="line one\nline 2" flags="gm" />
 *
 * - `test`: a literal "\n" (backslash + n) is turned into a real newline.
 * - `subst`: optional substitution (opens the Substitution panel).
 * - `flavor`: pcre2 (default), javascript, python, java, dotnet, golang, rust.
 * - `show-test`: also display the test data as a code block above the link.
 */
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  regex?: string
  test?: string
  flags?: string
  flavor?: string
  subst?: string
  label?: string
  showTest?: boolean
}>(), {
  regex: '',
  test: '',
  flags: 'gm',
  flavor: 'pcre2',
  subst: undefined,
  label: '',
  showTest: false,
})

const testString = computed(() => props.test.replace(/\\n/g, '\n'))

const href = computed(() => {
  const enc = encodeURIComponent
  const parts = [
    `regex=${enc(props.regex)}`,
    `flags=${enc(props.flags)}`,
    `flavor=${enc(props.flavor)}`,
  ]
  if (props.test)
    parts.push(`testString=${enc(testString.value)}`)
  if (props.subst !== undefined)
    parts.push(`subst=${enc(props.subst)}`)
  return `https://regex101.com/?${parts.join('&')}`
})

const text = computed(() => props.label || (props.regex ? 'Open in regex101' : 'Try it on regex101'))
</script>

<template>
  <div v-if="showTest && test" class="r101-block">
    <pre class="r101-test"><code>{{ testString }}</code></pre>
    <a :href="href" target="_blank" rel="noopener" class="r101">↗ {{ text }}</a>
  </div>
  <a v-else :href="href" target="_blank" rel="noopener" class="r101">↗ {{ text }}</a>
</template>

<style scoped>
.r101-test {
  margin: 0.4rem 0 0.3rem;
  padding: var(--slidev-code-padding, 8px);
  border-radius: var(--slidev-code-radius, 4px);
  background: var(--slidev-code-background, #f8f8f8);
  font-family: var(--slidev-code-font-family, monospace);
  font-size: var(--slidev-code-font-size, 12px);
  line-height: var(--slidev-code-line-height, 18px);
  white-space: pre-wrap;
  font-variant-ligatures: none;
}
.r101-test code {
  background: none;
  padding: 0;
  font-size: inherit;
}
.r101 {
  display: inline-block;
  padding: 0.15rem 0.7rem;
  margin: 0.2rem 0;
  border-radius: 999px;
  border: 1px solid #2563eb;
  color: #2563eb !important;
  font-size: 0.8em;
  font-weight: 600;
  text-decoration: none !important;
  border-bottom: 1px solid #2563eb !important;
}
.r101:hover {
  background: #2563eb;
  color: white !important;
}
</style>
