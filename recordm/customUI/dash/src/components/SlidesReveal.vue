<template>
    <div class="reveal aspect-video rounded-md" :id="slide_id">
        <div class="slides">
            <section data-markdown>
                <textarea data-template data-separator="---" data-separator-vertical="^--">
                {{ content }}
            </textarea>
            </section>
        </div>
    </div>
</template>

<script>
// Motor reveal.js do componente Slides. Só mostra o markdown; o "Mark as Seen" e o concurrent são
// do Slides. Com trackEnd, emite 'reached-end' ao chegar ao último slide.
import Reveal from 'reveal.js';
import Markdown from 'reveal.js/plugin/markdown/markdown.esm.js';
const LOADING_CONTENT = "# Loading Content" // igual no Slides, SlidesReveal e SlidesMarp

export default {
    props: {
        content: String,
        trackEnd: Boolean,
        refreshFlag: Number
    },
    data: () => ({
        myDeck: undefined,
        // permite várias apresentações na mesma página
        slide_id: "slidesId-" + Date.now().toString() + (Math.random() + 1).toString(36).substring(7),
    }),
    methods: {
        destroyReveal() {
            try {
                if (this.myDeck) {
                    this.myDeck.destroy();
                }
            } catch(e) {
                this.myDeck = undefined
            }
        },
        prepareReveal() {
            this.destroyReveal()
            // Reveal does DOM manipulation, so we need to "recreate" the original
            // DOM structure so that Reveal can find it, and re-parse and create
            // the presentation with the actual markdown content
            const markdownContainer = document.getElementById(this.slide_id);
            markdownContainer.innerHTML = `<div class="slides">
                <section data-markdown>
                    <textarea data-template data-separator="---" data-separator-vertical="^--">
                        ${this.content}
                    </textarea>
                </section>`;
            this.myDeck = new Reveal(markdownContainer, {
                plugins: [Markdown],
            });
            if (this.trackEnd) {
                this.myDeck.on('slidetransitionend', () => {
                    if (this.myDeck.getProgress() == 1 && this.content !== LOADING_CONTENT) {
                        this.$emit('reached-end');
                    }
                });
            }
            this.myDeck.initialize({
                embedded: true,
                slideNumber: 'h/v',
                keyboardCondition: 'focused'
            });
        },
    },
    watch: {
        content(newContent, oldContent) {
            if (oldContent != newContent && newContent.trim() != "" && newContent != LOADING_CONTENT) {
                this.prepareReveal();
            }
        },
        refreshFlag() {
            this.prepareReveal();
        }
    },
    mounted() {
        this.prepareReveal();
    },
    beforeDestroy() {
        this.destroyReveal()
    }
}
</script>

<style>
@import url('~reveal.js/dist/reveal.css');
@import url('~reveal.js/dist/theme/moon.css');

.slide-number {
    z-index: 2;
}

.controls {
    z-index: 2;
}
</style>
