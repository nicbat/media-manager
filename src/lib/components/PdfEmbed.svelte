<script lang="ts">
	import { Button } from '$lib/components/ui/button/index.js';
	import { ExternalLink } from 'lucide-svelte';
	import { apiBlobUrl } from '$lib/api/files.js';

	/**
	 * Inline PDF viewer backed by the browser's own renderer, so it adds no dependency. Shared by the
	 * Files editor panel and {@link FilePreviewDialog}.
	 * @param id - Workspace manifest id of the PDF blob.
	 * @param filename - Real basename, used as the accessible name.
	 * @param compact - Hide the viewer's toolbar and fit to width, for the narrow side panel. These are
	 *   PDF open parameters: Chromium honours them, other browsers may ignore them.
	 * @param class - Sizing classes; the embed has no intrinsic height.
	 * Concerns / future improvements: browsers without an embedded viewer (most mobile ones) render the
	 * fallback link inside `<object>`. Grid thumbnails need a real PDF renderer (Item 21).
	 */
	let {
		id,
		filename,
		compact = false,
		class: className = ''
	}: { id: string; filename: string; compact?: boolean; class?: string } = $props();

	const src = $derived(apiBlobUrl(id));
</script>

<!-- Keyed: some browsers keep showing the previous document when only `data` changes. -->
{#key id}
	<object
		data={compact ? `${src}#toolbar=0&navpanes=0&view=FitH` : src}
		type="application/pdf"
		aria-label={`PDF preview: ${filename}`}
		class="block w-full rounded border bg-muted {className}"
	>
		<div class="flex h-full flex-col items-center justify-center gap-2 p-4 text-center">
			<p class="text-sm text-muted-foreground">This browser can't show PDFs inline.</p>
			<Button variant="outline" size="sm" href={src} target="_blank" rel="noopener noreferrer">
				<ExternalLink class="size-4" /> Open PDF
			</Button>
		</div>
	</object>
{/key}
