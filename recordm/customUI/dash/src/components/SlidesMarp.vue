<template>
    <div ref="deck" class="marp-deck rounded-md" :class="{ 'marp-overview': overview }" tabindex="0"
        @keydown="onKey" @click="focusDeck">
        <div ref="slides" class="marp-slides" v-html="rendered.html"></div>
        <div v-if="!overview && total > 0" class="marp-controls">
            <button :disabled="current === 0" @click.stop="go(current - 1)" aria-label="Slide anterior">&#8249;</button>
            <span class="marp-counter">{{ current + 1 }} / {{ total }}</span>
            <button :disabled="current >= total - 1" @click.stop="go(current + 1)" aria-label="Slide seguinte">&#8250;</button>
        </div>
    </div>
</template>

<script>
// Motor Marp (https://marp.app) do componente Slides.
// O "Mark as Seen" e o concurrent ficam no Slides. Aqui só se avisa com 'reached-end'.
// Um tema próprio vem de /recordm/localresource/css/marp/<nome>.css.
// Não se importa no customizations.css: o tema estiliza section, h1, table... e estragaria o RecordM.
import { Marp } from '@marp-team/marp-core';
import marpBrowser from '@marp-team/marp-core/browser';
import axios from 'axios';
const LOADING_CONTENT = "# Loading Content" // igual ao loading_message do Slides
const THEMES_URL = "/recordm/localresource/css/marp/"

// O bloco entre as duas primeiras linhas "---" no início do markdown.
const FRONT_MATTER = /^---\n([\s\S]*?)\n---/
const THEME_LINE = /^theme:(.*)$/m

// O Handlebars escapa o markdown como HTML (&lt;, &quot;...). O Marp precisa do texto original.
function decodeEntities(text) {
    const el = document.createElement('textarea');
    el.innerHTML = text;
    return el.value;
}

// O Marp ignora um tema que não conhece. Por isso lemos o nome antes de renderizar.
function readThemeName(markdown) {
    const frontMatter = FRONT_MATTER.exec(markdown.trim())
    if (!frontMatter) return null
    const themeLine = THEME_LINE.exec(frontMatter[1])
    if (!themeLine) return null
    return themeLine[1].trim().replace(/["']/g, "")
}

// Partilhado por todos os slides da página: cada tema é pedido uma só vez.
const themeRequests = {}

function fetchThemeCss(name) {
    if (!themeRequests[name]) {
        themeRequests[name] = axios.get(THEMES_URL + name + ".css", { responseType: "text" })
            .then(response => response.data)
            .catch(() => {
                console.warn(`SlidesMarp: o tema "${name}" não existe em ${THEMES_URL}`)
                return null
            })
    }
    return themeRequests[name]
}

// Sem tema próprio, o Marp usa o default.
async function createMarp(markdown) {
    // script:false porque o marpBrowser é aplicado à mão, sem <script> inline.
    const marp = new Marp({ script: false })
    const theme = readThemeName(markdown)
    if (theme && !marp.themeSet.has(theme)) {
        const css = await fetchThemeCss(theme)
        try {
            if (css) marp.themeSet.add(css)
        } catch (e) {
            console.warn(`SlidesMarp: o tema "${theme}" tem de começar por /* @theme ${theme} */`)
        }
    }
    return marp
}

export default {
    props: {
        content: String,
        trackEnd: Boolean,
        refreshFlag: Number
    },
    data: () => ({
        current: 0,
        total: 0,
        overview: false,
        browserHelper: undefined,
        styleEl: undefined,
        rendered: { html: "", css: "" },
        renderSeq: 0,
    }),
    methods: {
        slideEls() {
            return this.$refs.slides ? Array.from(this.$refs.slides.querySelectorAll('svg[data-marpit-svg]')) : [];
        },
        applyStyle() {
            if (!this.styleEl) {
                this.styleEl = document.createElement('style');
                document.head.appendChild(this.styleEl);
            }
            this.styleEl.textContent = this.rendered.css;
        },
        async prepare() {
            const markdown = decodeEntities(this.content || LOADING_CONTENT);
            const renderId = ++this.renderSeq;
            const marp = await createMarp(markdown);
            // Enquanto o tema carregava, pode ter chegado outro conteúdo.
            if (renderId !== this.renderSeq) return;
            this.rendered = marp.render(markdown);
            this.applyStyle();
            this.$nextTick(() => {
                if (this.browserHelper) this.browserHelper.update();
                else if (this.$refs.slides) this.browserHelper = marpBrowser(this.$refs.slides);
                this.total = this.slideEls().length;
                this.overview = false;
                this.go(0);
            });
        },
        go(index) {
            if (this.total === 0) return;
            this.current = Math.max(0, Math.min(index, this.total - 1));
            this.slideEls().forEach((el, i) => el.classList.toggle('marp-active', i === this.current));
            if (this.trackEnd && this.current === this.total - 1 && this.content !== LOADING_CONTENT) {
                this.$emit('reached-end');
            }
        },
        focusDeck(e) {
            if (this.overview) {
                const svg = e.target.closest && e.target.closest('svg[data-marpit-svg]');
                const index = this.slideEls().indexOf(svg);
                if (index >= 0) {
                    this.overview = false;
                    this.go(index);
                }
            }
            this.$refs.deck.focus();
        },
        toggleFullscreen() {
            if (document.fullscreenElement) document.exitFullscreen();
            else if (this.$refs.deck.requestFullscreen) this.$refs.deck.requestFullscreen();
        },
        onKey(e) {
            switch (e.key) {
                case 'ArrowRight': case 'ArrowDown': case 'PageDown': case ' ':
                    this.go(this.current + 1); break;
                case 'ArrowLeft': case 'ArrowUp': case 'PageUp':
                    this.go(this.current - 1); break;
                case 'Home': this.go(0); break;
                case 'End': this.go(this.total - 1); break;
                case 'f': case 'F': this.toggleFullscreen(); break;
                case 'o': case 'O': this.overview = !this.overview; break;
                case 'Escape': this.overview = false; return; // o browser trata a saída do ecrã inteiro
                default: return;
            }
            e.preventDefault();
            e.stopPropagation();
        },
    },
    watch: {
        content(newContent, oldContent) {
            if (oldContent != newContent && newContent.trim() != "" && newContent != LOADING_CONTENT) {
                this.prepare();
            }
        },
        refreshFlag() {
            this.prepare();
        }
    },
    mounted() {
        this.prepare();
    },
    beforeDestroy() {
        if (this.browserHelper) this.browserHelper.cleanup();
        if (this.styleEl) this.styleEl.remove();
    }
}
</script>

<style>
.marp-deck {
    position: relative;
    outline: none;
    background: #000;
    overflow: hidden;
}
.marp-deck svg[data-marpit-svg] {
    display: none;
    width: 100%;
    height: auto;
}
.marp-deck svg[data-marpit-svg].marp-active {
    display: block;
}
.marp-deck:fullscreen {
    display: flex;
    align-items: center;
    justify-content: center;
}
.marp-deck:fullscreen .marp-slides {
    width: min(100vw, calc(100vh * 16 / 9));
}
.marp-overview {
    background: #e5e7eb;
    max-height: 80vh;
    overflow-y: auto;
}
.marp-overview .marp-slides > .marpit {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 0.75rem;
    padding: 0.75rem;
}
.marp-overview svg[data-marpit-svg] {
    display: block;
    cursor: pointer;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
}
.marp-overview svg[data-marpit-svg].marp-active {
    outline: 3px solid #10b981;
}
.marp-controls {
    position: absolute;
    right: 0.75rem;
    bottom: 0.5rem;
    z-index: 2;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: #fff;
    font-size: 0.875rem;
    text-shadow: 0 0 3px rgba(0, 0, 0, 0.8);
}
.marp-controls button {
    font-size: 1.5rem;
    line-height: 1;
    padding: 0 0.4rem;
    cursor: pointer;
}
.marp-controls button:disabled {
    opacity: 0.3;
    cursor: default;
}
</style>
