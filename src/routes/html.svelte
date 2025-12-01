<script>
    import HtmlEditor from "@/components/management/editors/HtmlEditor.svelte";

    let content = $state("");
</script>

<HtmlEditor bind:content={content} />

{content}