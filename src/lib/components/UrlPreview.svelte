<script lang="ts">
	import { Button } from '$lib/components/ui/button/index.js';
	import { Globe, ExternalLink } from 'lucide-svelte';

	/** Local URL summary shared by all field editors; never fetches third-party page metadata.
	 * @param value - Typed URL or bare hostname; displayed without changing the stored value.
	 * @param label - Optional user-authored display name.
	 * Concerns / future improvements: only web/mail links are navigable; embedded remote previews
	 * would require a separate privacy and loading policy.
	 */
	let { value, label = '' }: { value: string; label?: string } = $props();
	const target = $derived.by(() => {
		const raw = value.trim();
		if (!raw) return null;
		try {
			const url = new URL(
				raw.startsWith('//')
					? `https:${raw}`
					: /^[a-zA-Z][\w+.-]*:/.test(raw)
						? raw
						: `https://${raw}`
			);
			if (!['https:', 'http:', 'mailto:'].includes(url.protocol)) return null;
			return { href: url.href, host: url.hostname || url.pathname };
		} catch {
			return null;
		}
	});
</script>

{#if target}
	<Button
		variant="ghost"
		href={target.href}
		target="_blank"
		rel="noopener noreferrer"
		class="h-auto w-full min-w-0 justify-start gap-2 px-2 py-2 text-left font-normal"
		aria-label={`Open ${label || target.host}`}
	>
		<Globe class="size-4 shrink-0 text-muted-foreground" />
		<span class="min-w-0 flex-1">
			<span class="block truncate text-sm">{label || target.host}</span>
			<span class="block truncate text-xs text-muted-foreground">{label ? target.host : value}</span
			>
		</span>
		<ExternalLink class="size-3.5 shrink-0 text-muted-foreground" />
	</Button>
{/if}
