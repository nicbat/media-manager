<script lang="ts">
	import * as Dialog from '$lib/components/ui/dialog/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { FileText, ExternalLink, ArrowUpRight } from 'lucide-svelte';
	import { apiBlobUrl } from '$lib/api/files.js';
	import { hasAllowedImageExtension, isPdfFilename } from '$lib/core/images.js';
	import PdfEmbed from './PdfEmbed.svelte';

	/**
	 * Shared full-size blob preview for file fields and the file editor. Navigation opens a separate
	 * tab so inspecting a reference keeps the originating editor and its draft alive.
	 * @param id - Workspace manifest id; previewing never changes membership or field values.
	 * @param filename - Real basename, used for image detection and the accessible dialog title.
	 * @param open - Controlled dialog visibility, including Escape and focus restoration.
	 * @param showNavigation - Offer the Files hub link when previewing a reference.
	 * Concerns / future improvements: PDFs embed the browser's viewer; other non-image files open
	 * through their original blob URL. Video playback and PDF thumbnails remain separate roadmap items.
	 */
	let {
		id,
		filename,
		open = $bindable(false),
		showNavigation = true
	}: {
		id: string;
		filename: string;
		open?: boolean;
		showNavigation?: boolean;
	} = $props();
</script>

<Dialog.Root bind:open>
	<Dialog.Content class="w-[calc(100%-2rem)] sm:max-w-4xl">
		<Dialog.Title class="min-w-0 break-all pr-6">{filename || 'File preview'}</Dialog.Title>
		<Dialog.Description class="sr-only">Full-size file preview and file actions.</Dialog.Description
		>
		{#if hasAllowedImageExtension(filename)}
			<img src={apiBlobUrl(id)} alt={filename} class="max-h-[70vh] w-full rounded object-contain" />
		{:else if isPdfFilename(filename)}
			<PdfEmbed {id} {filename} class="h-[70vh]" />
		{:else}
			<div class="flex min-h-40 items-center justify-center rounded bg-muted text-muted-foreground">
				<FileText class="size-14" />
			</div>
		{/if}
		<div class="flex flex-wrap justify-end gap-2">
			<Button variant="outline" href={apiBlobUrl(id)} target="_blank" rel="noopener noreferrer">
				<ExternalLink class="size-4" /> Open original
			</Button>
			{#if showNavigation}
				<Button
					href={`/files?file=${encodeURIComponent(id)}`}
					target="_blank"
					rel="noopener noreferrer"
				>
					<ArrowUpRight class="size-4" /> Go to file
				</Button>
			{/if}
		</div>
	</Dialog.Content>
</Dialog.Root>
