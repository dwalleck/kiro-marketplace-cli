<script lang="ts">
  // The Tools section composes the auto-allowed picker, native-tool
  // catalog, and external MCP tools. AgentEditor owns the draft; this
  // panel applies pure reducers and emits the complete updated slice.
  //
  // Disabling any tool routes through toggleTool so visibility,
  // auto-allow, and alias state are scrubbed together. Native tools
  // absent from the static catalog remain visible in an Unknown group,
  // allowing agents written by newer Kiro versions to be edited safely.

  import AllowedToolsList from "./AllowedToolsList.svelte";
  import {
    type AddExternalReason,
    type AddExternalResult,
    addAllowed,
    addExternalTool,
    partitionTools,
    removeAllowed,
    setAlias,
    toggleTool,
    type ToolsDraft,
  } from "$lib/tool-state";
  import {
    buildToolGroups,
    TOOLS_CATALOG,
  } from "$lib/tools-catalog";

  type Props = {
    draft: ToolsDraft;
    onChange: (next: ToolsDraft) => void;
  };

  let { draft, onChange }: Props = $props();

  // External-MCP form local state. Lives here (not in tool-state.ts)
  // because it's transient UI state, not part of the draft.
  let externalDraft = $state("");
  let externalError = $state<string | null>(null);

  let partitionedTools = $derived(partitionTools(draft.tools));
  let externalTools = $derived(partitionedTools.external);
  let toolGroups = $derived(buildToolGroups(partitionedTools.native));

  // The by-category grid renders TOOLS_CATALOG, not draft.tools — so
  // a user can see and check on a tool they haven't enabled yet. The
  // enabled status comes from draft.tools membership.
  function isEnabled(name: string): boolean {
    return draft.tools.includes(name);
  }

  function isAllowed(name: string): boolean {
    return draft.allowedTools.includes(name);
  }

  function handleToggleTool(name: string): void {
    onChange(toggleTool(draft, name));
  }

  function handleAddAllowed(name: string): void {
    onChange(addAllowed(draft, name));
  }

  function handleRemoveAllowed(name: string): void {
    onChange(removeAllowed(draft, name));
  }

  // Removing an external tool has the same cascade semantics as
  // disabling a native tool.
  function handleRemoveExternal(name: string): void {
    onChange(toggleTool(draft, name));
  }

  function handleAddExternal(): void {
    const result: AddExternalResult = addExternalTool(draft, externalDraft);
    if (!result.ok) {
      externalError = formatExternalError(result.reason);
      return;
    }
    onChange(result.draft);
    externalDraft = "";
    externalError = null;
  }

  // Keep user-facing failures exhaustive when the reducer grows a
  // new reason.
  function formatExternalError(reason: AddExternalReason): string {
    switch (reason) {
      case "empty":
        return "Enter an MCP tool name.";
      case "not-mcp":
        return 'External tool names must start with "@" (e.g. "@server/tool" or "@server").';
      case "duplicate":
        return "That tool is already in the list.";
      default: {
        const _exhaustive: never = reason;
        throw new Error(`unhandled add-external reason: ${JSON.stringify(_exhaustive)}`);
      }
    }
  }

  function handleSetAlias(name: string, value: string): void {
    onChange(setAlias(draft, name, value));
  }
</script>

<div class="flex flex-col gap-5">
  <header class="flex flex-col gap-1">
    <h2 class="text-base font-semibold text-kiro-text">Tools</h2>
    <p class="text-xs text-kiro-subtle">
      Tools this agent can see. Use "@server/tool" or "@server" syntax to
      include MCP tools.
    </p>
  </header>

  <!-- Sub-region 1: AllowedToolsList -->
  <AllowedToolsList
    allowed={draft.allowedTools}
    enabled={draft.tools}
    catalog={TOOLS_CATALOG}
    onAdd={handleAddAllowed}
    onRemove={handleRemoveAllowed}
  />

  <!-- Sub-region 2: by-category grid -->
  <section class="flex flex-col gap-3">
    <div class="flex flex-col gap-1">
      <h4 class="text-sm font-semibold text-kiro-text">Available tools</h4>
      <p class="text-xs text-kiro-subtle">
        Toggle to expose the tool to this agent. Tools that aren't visible
        can never be called.
      </p>
    </div>

    {#each toolGroups as group (group.label)}
      {#if group.tools.length > 0}
        <section
          class="flex flex-col gap-2"
          aria-label={`${group.label} tools`}
        >
          <div
            class="text-[10px] font-semibold uppercase tracking-wide text-kiro-subtle"
          >
            {group.label}
          </div>
          <div class="grid grid-cols-1 gap-2 sm:grid-cols-2">
            {#each group.tools as t (t.name)}
              {@const on = isEnabled(t.name)}
              {@const allowed = isAllowed(t.name)}
              {@const aliasVal = draft.toolAliases[t.name] ?? ""}
              <div
                class="flex flex-col gap-2 rounded-md border border-kiro-muted bg-kiro-base p-3"
                class:bg-kiro-surface={on}
              >
                <button
                  type="button"
                  class="flex items-start gap-2 text-left"
                  onclick={() => handleToggleTool(t.name)}
                >
                  <span
                    class="mt-0.5 flex h-4 w-4 flex-shrink-0 items-center justify-center rounded-sm border border-kiro-muted"
                    class:border-kiro-accent-500={on}
                    class:bg-kiro-accent-500={on}
                  >
                    {#if on}
                      <span class="text-[10px] font-bold leading-none text-kiro-base">✓</span>
                    {/if}
                  </span>
                  <div class="flex min-w-0 flex-1 flex-col gap-0.5">
                    <div class="flex items-center gap-2">
                      <code class="font-mono text-xs text-kiro-text">{t.name}</code>
                      {#if allowed}
                        <span
                          class="rounded-sm bg-kiro-accent-500/20 px-1.5 py-0.5 text-[9px] font-semibold uppercase tracking-wide text-kiro-accent-500"
                        >
                          auto-allow
                        </span>
                      {/if}
                    </div>
                    <div class="text-xs text-kiro-subtle">{t.summary}</div>
                  </div>
                </button>
                {#if on}
                  <label class="flex items-center gap-2 pl-6">
                    <span class="text-[10px] font-medium uppercase tracking-wide text-kiro-subtle">
                      Alias
                    </span>
                    <input
                      type="text"
                      class="flex-1 rounded-sm border border-kiro-muted bg-kiro-base px-2 py-1 font-mono text-xs text-kiro-text focus:border-kiro-accent-500 focus:outline-none"
                      placeholder="(none)"
                      value={aliasVal}
                      oninput={(e) => handleSetAlias(t.name, e.currentTarget.value)}
                    />
                  </label>
                {/if}
              </div>
            {/each}
          </div>
        </section>
      {/if}
    {/each}
  </section>

  <!-- Sub-region 3: External (MCP) -->
  <section class="flex flex-col gap-3">
    <div
      class="text-[10px] font-semibold uppercase tracking-wide text-kiro-subtle"
    >
      External (MCP)
    </div>
    <form
      class="flex items-start gap-2"
      onsubmit={(e) => {
        e.preventDefault();
        handleAddExternal();
      }}
    >
      <input
        type="text"
        class="flex-1 rounded-sm border border-kiro-muted bg-kiro-base px-2 py-1 font-mono text-xs text-kiro-text focus:border-kiro-accent-500 focus:outline-none"
        placeholder="e.g. @terraform-mcp/plan or @terraform-mcp"
        bind:value={externalDraft}
        oninput={() => (externalError = null)}
      />
      <button
        type="submit"
        class="rounded-sm border border-kiro-muted bg-kiro-base px-3 py-1 text-xs font-medium text-kiro-text hover:bg-kiro-overlay disabled:opacity-50"
        disabled={!externalDraft.trim().startsWith("@")}
      >
        Add
      </button>
    </form>
    {#if externalError}
      <div class="text-xs text-kiro-error">{externalError}</div>
    {/if}
    {#if externalTools.length === 0}
      <div class="text-xs text-kiro-subtle">No external tools added.</div>
    {:else}
      <div class="flex flex-col gap-1">
        {#each externalTools as name (name)}
          <div
            class="flex items-center gap-2 rounded-sm border border-kiro-muted bg-kiro-base px-2 py-1.5"
          >
            <code class="flex-1 font-mono text-xs text-kiro-text">{name}</code>
            <button
              type="button"
              class="rounded-sm px-1.5 py-0.5 text-xs text-kiro-subtle hover:bg-kiro-overlay hover:text-kiro-error"
              title="Remove"
              onclick={() => handleRemoveExternal(name)}
            >
              ✕
            </button>
          </div>
        {/each}
      </div>
    {/if}
  </section>
</div>
