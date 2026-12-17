<script setup lang="ts">
/**
 * Live regex tester running in the browser (JavaScript flavor).
 *
 *   <RegexPlayground pattern="\d+" flags="g" text="a 12 b 345\nnext line 6" />
 *
 * A literal "\n" in `text` becomes a newline.
 */
import { computed, ref } from 'vue'

const props = withDefaults(defineProps<{
  pattern?: string
  flags?: string
  text?: string
}>(), { pattern: '', flags: 'g', text: '' })

const pattern = ref(props.pattern)
const flags = ref(props.flags)
const text = ref(props.text.replace(/\\n/g, '\n'))

interface Segment { t: string, m: boolean, zw?: boolean }

const result = computed(() => {
  const plain = { error: '', segments: [{ t: text.value, m: false }] as Segment[], matches: [] as RegExpMatchArray[] }
  if (!pattern.value)
    return plain
  let re: RegExp
  try {
    const f = flags.value.includes('g') ? flags.value : `${flags.value}g`
    re = new RegExp(pattern.value, f)
  }
  catch (e: any) {
    return { ...plain, error: e.message as string }
  }
  const global = flags.value.includes('g')
  const segments: Segment[] = []
  const matches: RegExpMatchArray[] = []
  let last = 0
  for (const m of text.value.matchAll(re)) {
    const start = m.index ?? 0
    segments.push({ t: text.value.slice(last, start), m: false })
    if (m[0] === '')
      segments.push({ t: '', m: true, zw: true })
    else
      segments.push({ t: m[0], m: true })
    matches.push(m)
    last = start + m[0].length
    if (!global || matches.length >= 500)
      break
  }
  segments.push({ t: text.value.slice(last), m: false })
  return { error: '', segments, matches }
})

function show(v: string | undefined) {
  return v === undefined ? '∅' : JSON.stringify(v)
}
</script>

<template>
  <div class="rp">
    <div class="rp-bar">
      <span class="rp-slash">/</span>
      <input v-model="pattern" class="rp-pattern" spellcheck="false" placeholder="pattern">
      <span class="rp-slash">/</span>
      <input v-model="flags" class="rp-flags" spellcheck="false" placeholder="flags">
      <span class="rp-count" :class="{ err: result.error }">
        {{ result.error ? result.error : `${result.matches.length} match${result.matches.length === 1 ? '' : 'es'}` }}
      </span>
    </div>
    <div class="rp-body">
      <textarea v-model="text" class="rp-text" spellcheck="false" />
      <pre class="rp-out"><template v-for="(s, i) in result.segments" :key="i"><mark v-if="s.m" :class="{ zw: s.zw }">{{ s.t }}</mark><template v-else>{{ s.t }}</template></template></pre>
    </div>
    <div v-if="result.matches.length && result.matches[0].length > 1" class="rp-groups">
      <div v-for="(m, i) in result.matches.slice(0, 4)" :key="i">
        <b>#{{ i + 1 }}</b>
        <span v-for="(g, j) in m.slice(1)" :key="j" class="rp-g">${{ j + 1 }}={{ show(g) }}</span>
        <span v-for="(v, k) in (m.groups || {})" :key="k" class="rp-g named">{{ k }}={{ show(v) }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.rp { font-family: var(--slidev-code-font-family, monospace); font-size: 0.8rem; }
.rp-bar { display: flex; align-items: center; gap: 0.3rem; margin-bottom: 0.4rem; }
.rp-slash { color: #888; font-size: 1.1rem; }
.rp-pattern { flex: 1; }
.rp-flags { width: 4rem; }
.rp input, .rp textarea {
  font-family: inherit; font-size: inherit;
  border: 1px solid #8884; border-radius: 4px; padding: 0.25rem 0.4rem;
  background: #8881; color: inherit;
}
.rp-count { min-width: 7rem; text-align: right; color: #16a34a; }
.rp-count.err { color: #dc2626; }
.rp-body { display: grid; grid-template-columns: 1fr 1fr; gap: 0.5rem; }
.rp-text, .rp-out { height: 6.5rem; margin: 0; overflow: auto; white-space: pre-wrap; word-break: break-word; }
.rp-out { border: 1px dashed #8886; border-radius: 4px; padding: 0.25rem 0.4rem; line-height: 1.5; }
.rp-text { resize: none; line-height: 1.5; }
mark { background: #fde68a; color: #000; border-radius: 2px; outline: 1px solid #f59e0b; }
mark + mark { margin-left: 1px; }
mark.zw { display: inline-block; width: 2px; height: 1em; background: #dc2626; outline: none; vertical-align: middle; }
.rp-groups { margin-top: 0.4rem; max-height: 5rem; overflow: auto; }
.rp-g { margin-left: 0.6rem; color: #2563eb; }
.rp-g.named { color: #9333ea; }
</style>
