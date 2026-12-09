
<template>
    <div :class="classes">
        <SlidesMarp v-if="engine === 'Marp'" :content="markdownContent" :trackEnd="hasConcurrent"
            :refreshFlag="refreshFlag" @reached-end="reachedEnd = true" />
        <SlidesReveal v-else :content="markdownContent" :trackEnd="hasConcurrent"
            :refreshFlag="refreshFlag" @reached-end="reachedEnd = true" />
        <div v-if="reachedEnd" :class="'items-center pt-[1vh]'">
            <Waiting2 v-if="status === 'confirmingVisualization' " />
            <button v-else  v-on:click="confirmContentVisualization"
                :class="[button_classes, { 'cursor-pointer': 'pointer' }]">
                Mark as Seen
            </button>
        </div>
    </div>
</template>

<script>
// O campo "Slides Engine" escolhe o motor: Marp, ou Revealjs (default, também quando vazio)
import SlidesReveal from './SlidesReveal.vue';
import SlidesMarp from './SlidesMarp.vue';
import axios from 'axios';
import Waiting2 from './shared/Waiting2.vue';
const concurrent_dir = "/integrationm/concurrent/"
const loading_message = "# Loading Content" // igual no SlidesReveal e no SlidesMarp

export default {
    props: {
        component: Object,
        refreshFlag: Number
    },
    data: () => ({
        reachedEnd: false,
        status: "loading_component",
    }),
    computed: {
        options() { return this.component['SlidesCustomize'][0]; },
        classes() { return this.options['SlidesClasses'] || ""; },
        engine() { return this.options['Slides Engine'] === "Marp" ? "Marp" : "Revealjs"; },
        button_classes() {
            return `transition ease-in-out duration-300 
            rounded-md border border-green-600 border-2 border-gray-600 
            shadow-sm transform hover:translate-x-0.5 p-2 bg-emerald-300 hover:bg-emerald-500`;
        },
        // To use a single direct content
        markdownContent: {
            get() {
                return this.component["Content"] || loading_message;
            },
            set(newValue) {
                this.component['Content'] = newValue;
            }
        },
        concurrentScript() { return this.component["SlidesCustomize"][0]["ConcurrentScript"]; },
        concurrentArgs() { return this.component['SlidesCustomize'][0]['SlidesArg'] || {}; },
        hasConcurrent() { return !!(this.concurrentScript && this.concurrentScript.trim() !== ""); }
    },
    methods: {        
        closeModal() {
            this.$emit('show-modal', undefined);
        },
        callConcurrentScript() {
            this.status = "confirmingVisualization";
            let args = {};
            args['myArguments'] = this.concurrentArgs.map(myArg => {
                return myArg['SlidesArg'];
            });
            axios.post(concurrent_dir + this.concurrentScript, args).then(res => {
                this.markdownContent = loading_message;
                setTimeout(() => {
                    this.$emit('refresh');
                    this.closeModal();
                }, 1500);
            }).catch(e => {
                throw (e);
            });
        },
        // Confirm content visualization
        confirmContentVisualization() {
            this.callConcurrentScript()
        },
    },
    watch: {
        markdownContent(newContent, oldContent) {
            if (oldContent != newContent && newContent.trim() != "" && newContent != loading_message) {
                this.status = "loaded";
                this.reachedEnd = false;
            }
        },
        refreshFlag() {
            this.status = "loaded";
            this.reachedEnd = false;
        }
    },
    components: { Waiting2, SlidesReveal, SlidesMarp }
}
</script>
