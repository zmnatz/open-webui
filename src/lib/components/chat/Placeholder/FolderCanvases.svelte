<script lang="ts">
	import { getContext } from 'svelte';
	import { goto } from '$app/navigation';
	import { toast } from 'svelte-sonner';
	import type { AppLayoutContext } from '$lib/types';
	import dayjs from '$lib/dayjs';
	import { user } from '$lib/stores';
	import { closePageTabs } from '$lib/stores/chatViewStates';
	import { createCanvas, deleteCanvasById, type Canvas } from '$lib/apis/canvases';
	import { capitalizeFirstLetter, formatDateDetails, formatShortDate } from '$lib/utils';
	import { groupNotes } from '$lib/components/notes/utils';
	import DeleteConfirmDialog from '$lib/components/common/ConfirmDialog.svelte';
	import Dropdown from '$lib/components/common/Dropdown.svelte';
	import DropdownMenu from '$lib/components/common/DropdownMenu.svelte';
	import Loader from '$lib/components/common/Loader.svelte';
	import Spinner from '$lib/components/common/Spinner.svelte';
	import Tooltip from '$lib/components/common/Tooltip.svelte';
	import ProfileImage from '$lib/components/chat/Messages/ProfileImage.svelte';
	import CanvasIcon from '$lib/components/icons/Canvas.svelte';
	import EllipsisHorizontal from '$lib/components/icons/EllipsisHorizontal.svelte';
	import GarbageBin from '$lib/components/icons/GarbageBin.svelte';

	const i18n = getContext<typeof import('$lib/i18n').default>('i18n');
	const appLayout = getContext<AppLayoutContext | undefined>('appLayout');

	/** The folder's canvases as a list; they open as their own page, in a tab beside the folder. */
	export let folderId: string;
	export let canvases: Canvas[] = [];
	export let total = 0;
	export let loading = false;
	export let canCreate = false;
	// The server already searched by this; it only changes the empty state.
	export let query = '';
	export let onReload: () => Promise<void>;
	export let onMore: () => Promise<void>;

	let deleting: Canvas | null = null;
	let showDelete = false;

	function open(href: string, label = '') {
		if (appLayout?.openPageTab) appLayout.openPageTab({ href, label });
		else void goto(href);
	}

	export async function startNew() {
		const title = $i18n.t('Untitled canvas');
		const canvas = await createCanvas(localStorage.token, title, folderId).catch((error) => {
			toast.error(`${error}`);
			return null;
		});
		if (!canvas) return;
		open(`/canvases/${canvas.id}`, canvas.title);
		await onReload();
	}

	async function remove(canvas: Canvas) {
		const ok = await deleteCanvasById(localStorage.token, canvas.id).catch((error) => {
			toast.error(`${error}`);
			return false;
		});
		if (!ok) return;
		closePageTabs(`/canvases/${canvas.id}`);
		await onReload();
	}
</script>

<DeleteConfirmDialog
	bind:show={showDelete}
	title={$i18n.t('Delete canvas?')}
	on:confirm={() => deleting && remove(deleting)}
>
	<div class="truncate text-sm text-base-500">
		{$i18n.t('This will delete')} <span class="font-normal">{deleting?.title}</span>.
	</div>
</DeleteConfirmDialog>

{#if loading && !canvases.length}
	<div class="flex h-full items-center justify-center"><Spinner className="size-4" /></div>
{:else if query.trim() && !canvases.length}
	<div
		class="flex h-full items-center justify-center px-6 pb-16 text-sm text-base-500 dark:text-base-400"
	>
		{$i18n.t('No results found')}
	</div>
{:else if !canvases.length}
	<div class="flex h-full flex-col items-center justify-center gap-1 px-6 pb-16 text-center">
		<div class="text-sm text-base-800 dark:text-base-100">{$i18n.t('No canvases yet')}</div>
		<div class="text-xs text-base-500 dark:text-base-400">
			{$i18n.t('Canvases in this folder will show up here.')}
		</div>
		{#if canCreate}
			<button
				type="button"
				class="mt-2 text-xs text-base-400 transition-colors hover:text-base-600 dark:text-base-500 dark:hover:text-base-300"
				on:click={startNew}>{$i18n.t('New canvas')}</button
			>
		{/if}
	</div>
{:else}
	{@const groups = groupNotes(canvases)}
	<div class="scrollbar-hidden h-full overflow-y-auto px-3 pt-1.5 pb-6 @container">
		{#each groups as [timeRange, group], idx (timeRange)}
			<div class="w-full px-2 pb-1 text-xs text-base-500 dark:text-base-500">
				{$i18n.t(timeRange)}
			</div>
			<ul
				class="{groups.length - 1 !== idx ? 'mb-3' : ''} flex flex-col gap-y-0.5"
				aria-label={$i18n.t(timeRange)}
			>
				{#each group as canvas (canvas.id)}
					<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
					<li
						data-canvas-item
						class="group flex min-h-8 w-full cursor-pointer items-center gap-2 rounded-xl px-2 py-[0.375rem] text-start transition hover:bg-base-50 focus-within:bg-base-50 dark:hover:bg-base-900 dark:focus-within:bg-base-900"
						on:click={(event) => {
							if (event.target instanceof Element && event.target.closest('a, button, [role="menu"]'))
								return;
							open(`/canvases/${canvas.id}`, canvas.title);
						}}
					>
						<div class="flex min-w-0 flex-1 items-center gap-2">
							<CanvasIcon className="size-3.5 shrink-0 text-base-400" strokeWidth="1.5" />
							<Tooltip content={canvas.title} className="min-w-0" placement="top-start">
								<a
									href={`/canvases/${canvas.id}`}
									dir="auto"
									class="focus-ring block h-[1.25rem] truncate rounded text-[0.8125rem] leading-5 text-base-800 group-hover:underline focus-visible:underline dark:text-base-200"
									on:click|preventDefault={() => open(`/canvases/${canvas.id}`, canvas.title)}
									>{canvas.title}</a
								>
							</Tooltip>
						</div>

						<div class="ms-2 flex shrink-0 items-center justify-end gap-3">
							<div
								class="hidden max-w-44 shrink-0 truncate text-end text-[0.6875rem] leading-5 text-base-500 md:block"
							>
								<span class="flex min-w-0 max-w-44 items-center gap-1.75">
									<ProfileImage
										src={canvas.user?.id
											? `/api/v1/users/${canvas.user.id}/profile/image`
											: '/user.png'}
										className="size-4 shrink-0 rounded-full!"
									/>
									<span class="min-w-0 max-w-24 truncate">
										{capitalizeFirstLetter(canvas.user?.name ?? $i18n.t('Deleted User'))}
									</span>
								</span>
							</div>

							<!-- The menu takes the date's place on hover, so nothing shifts. -->
							<div class="date-slot relative flex w-14 shrink-0 items-center justify-end">
								<Tooltip
									as="span"
									className="row-date flex shrink-0"
									placement="top-end"
									content={formatDateDetails(canvas.updated_at / 1000000000, $i18n.language)}
								>
									<time
										class="w-14 text-end text-[0.6875rem] whitespace-nowrap tabular-nums text-base-400 dark:text-base-500"
										datetime={dayjs(canvas.updated_at / 1000000).toISOString()}
										>{formatShortDate(canvas.updated_at / 1000000000, $i18n.language)}</time
									>
								</Tooltip>
								{#if canvas.user_id === $user?.id || $user?.role === 'admin'}
									<div class="row-menu absolute inset-y-0 end-0 flex items-center">
										<Dropdown align="end" closeOnSelect>
											<button
												class="flex size-5 shrink-0 items-center justify-center rounded-lg text-base-400 transition hover:text-base-700 dark:text-base-500 dark:hover:text-base-200"
												type="button"
												aria-label={$i18n.t('More')}
											>
												<EllipsisHorizontal className="size-3.5" />
											</button>
											<DropdownMenu slot="content" className="w-40">
												<button
													type="button"
													on:click={() => {
														deleting = canvas;
														showDelete = true;
													}}
												>
													<GarbageBin className="size-3.5" />
													<span class="flex-1 text-start">{$i18n.t('Delete')}</span>
												</button>
											</DropdownMenu>
										</Dropdown>
									</div>
								{/if}
							</div>
						</div>
					</li>
				{/each}
			</ul>
		{/each}
		{#if canvases.length < total}
			<Loader on:visible={onMore}>
				<div class="flex h-10 items-center justify-center"><Spinner className="size-3.5" /></div>
			</Loader>
		{/if}
	</div>
{/if}

<style>
	/* As in the canvas list: the menu replaces the date on hover or focus; touch shows the menu. */
	@media (hover: hover) {
		.date-slot .row-menu {
			opacity: 0;
			pointer-events: none;
		}
		:global([data-canvas-item]:hover) .date-slot .row-menu,
		:global([data-canvas-item]:focus-within) .date-slot .row-menu {
			opacity: 1;
			pointer-events: auto;
		}
		:global([data-canvas-item]:hover) .date-slot :global(.row-date),
		:global([data-canvas-item]:focus-within) .date-slot :global(.row-date) {
			opacity: 0;
		}
	}
</style>
