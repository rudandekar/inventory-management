<template>
  <aside
    :class="['sidebar', { 'is-collapsed': collapsed }]"
    role="navigation"
    aria-label="Primary navigation"
  >
    <div class="sidebar-brand">
      <div class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M21 8v13H3V8"/>
          <path d="M1 3h22v5H1z"/>
          <path d="M10 12h4"/>
        </svg>
      </div>
      <div class="brand-text">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-sub">{{ t('nav.subtitle') }}</span>
      </div>
      <button
        class="collapse-toggle"
        type="button"
        @click="$emit('update:collapsed', !collapsed)"
        :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
      >
        <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="12 5 6 10 12 15"/>
        </svg>
      </button>
    </div>

    <nav class="sidebar-nav">
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        :class="['nav-item', { 'is-active': $route.path === item.path }]"
        :title="item.label"
      >
        <span class="nav-icon" v-html="item.icon" aria-hidden="true"></span>
        <span class="nav-label">{{ item.label }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <slot name="user" />
    </div>
  </aside>
</template>

<script>
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'

// Lucide-style icons; 20×20 at render time via .nav-icon rule.
const ICONS = {
  grid: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>',
  package: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16.5 9.4 7.55 4.24"/><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><path d="M3.27 6.96 12 12.01l8.73-5.05"/><path d="M12 22.08V12"/></svg>',
  refresh: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 0 0-15-6.7L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 15 6.7l3-2.7"/><path d="M16 16h5v5"/></svg>',
  receipt: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 2v20l3-2 3 2 3-2 3 2 3-2 3 2V2l-3 2-3-2-3 2-3-2-3 2-3-2z"/><path d="M8 7h8"/><path d="M8 11h8"/><path d="M8 15h5"/></svg>',
  wallet: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 12V8H6a2 2 0 0 1-2-2c0-1.1.9-2 2-2h12v4"/><path d="M4 6v12c0 1.1.9 2 2 2h14v-4"/><path d="M18 12a2 2 0 0 0-2 2c0 1.1.9 2 2 2h4v-4h-4z"/></svg>',
  trending: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/><polyline points="16 7 22 7 22 13"/></svg>',
  report: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="13" y2="17"/></svg>',
}

export default {
  name: 'AppSidebar',
  props: {
    collapsed: { type: Boolean, default: false },
  },
  emits: ['update:collapsed'],
  setup() {
    const { t } = useI18n()

    // Mirror the router table. Keeping this derived from t() so the nav
    // re-renders when the locale changes — using a computed list, not a
    // module-level constant.
    const navItems = computed(() => [
      { path: '/',           label: t('nav.overview'),        icon: ICONS.grid },
      { path: '/inventory',  label: t('nav.inventory'),       icon: ICONS.package },
      { path: '/restocking', label: t('nav.restocking'),      icon: ICONS.refresh },
      { path: '/orders',     label: t('nav.orders'),          icon: ICONS.receipt },
      { path: '/spending',   label: t('nav.finance'),         icon: ICONS.wallet },
      { path: '/demand',     label: t('nav.demandForecast'),  icon: ICONS.trending },
      { path: '/reports',    label: 'Reports',                icon: ICONS.report },
    ])

    return { t, navItems }
  }
}
</script>

<style scoped>
.sidebar {
  display: flex;
  flex-direction: column;
  background: var(--color-surface-sidebar);
  border-right: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  height: 100vh;
  padding: var(--space-5) var(--space-3);
  gap: var(--space-4);
  width: var(--sidebar-width);
  transition: width var(--duration-base) var(--ease-out);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-1) var(--space-2) var(--space-4);
  border-bottom: 1px solid var(--color-border-subtle);
}

.brand-mark {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-md);
  background: linear-gradient(135deg, var(--color-brand-500), var(--color-brand-700));
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.brand-mark :deep(svg) { width: 20px; height: 20px; }

.brand-text { display: flex; flex-direction: column; min-width: 0; flex: 1; }
.brand-name {
  font-weight: var(--weight-bold);
  color: var(--color-text-primary);
  font-size: var(--text-md);
  letter-spacing: -0.01em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.brand-sub {
  font-size: var(--text-xs);
  color: var(--color-text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.collapse-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-text-secondary);
  border: 1px solid transparent;
  cursor: pointer;
  flex-shrink: 0;
  transition: background var(--duration-fast) var(--ease-out),
              color var(--duration-fast) var(--ease-out);
}
.collapse-toggle:hover {
  background: var(--color-surface-muted);
  color: var(--color-text-primary);
}
.collapse-toggle:focus-visible {
  outline: none;
  box-shadow: 0 0 0 3px var(--color-focus-ring);
}
.collapse-toggle svg {
  width: 16px;
  height: 16px;
  transition: transform var(--duration-base) var(--ease-out);
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
  overflow-y: auto;
  padding: var(--space-1) 0;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  text-decoration: none;
  font-weight: var(--weight-medium);
  font-size: var(--text-sm);
  transition: background var(--duration-fast) var(--ease-out),
              color var(--duration-fast) var(--ease-out);
  position: relative;
}
.nav-item:hover {
  background: var(--color-surface-muted);
  color: var(--color-text-primary);
}
.nav-item:focus-visible {
  outline: none;
  box-shadow: 0 0 0 3px var(--color-focus-ring);
}
.nav-item.is-active {
  background: var(--color-accent-soft);
  color: var(--color-accent);
}
.nav-item.is-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 20%;
  bottom: 20%;
  width: 3px;
  background: var(--color-accent);
  border-radius: var(--radius-full);
}

.nav-icon {
  width: 20px;
  height: 20px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.nav-icon :deep(svg) { width: 20px; height: 20px; }

.sidebar-footer {
  padding-top: var(--space-3);
  border-top: 1px solid var(--color-border-subtle);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

/* ---------- Collapsed state (explicit toggle) ---------- */
.sidebar.is-collapsed {
  width: var(--sidebar-width-collapsed);
  padding: var(--space-5) var(--space-2);
}
.sidebar.is-collapsed .brand-text { display: none; }
.sidebar.is-collapsed .nav-label { display: none; }
.sidebar.is-collapsed .nav-item {
  justify-content: center;
  padding: var(--space-2);
}
.sidebar.is-collapsed .sidebar-brand {
  flex-direction: column;
  gap: var(--space-2);
  border-bottom: none;
  padding-bottom: var(--space-2);
}
.sidebar.is-collapsed .collapse-toggle svg {
  transform: rotate(180deg);
}
/* Hide the inline labels inside slotted user components when collapsed.
   We reach into slotted scope via :deep to avoid pushing new props into
   LanguageSwitcher / ProfileMenu. */
.sidebar.is-collapsed :deep(.language-label),
.sidebar.is-collapsed :deep(.chevron),
.sidebar.is-collapsed :deep(.profile-name) {
  display: none;
}
.sidebar.is-collapsed :deep(.language-button),
.sidebar.is-collapsed :deep(.profile-button) {
  justify-content: center;
  padding: var(--space-2);
}

/* ---------- Responsive fallback: auto-collapse on narrow viewports ---------- */
@media (max-width: 900px) {
  .sidebar {
    width: var(--sidebar-width-collapsed);
    padding: var(--space-4) var(--space-2);
  }
  .brand-text, .nav-label { display: none; }
  .nav-item { justify-content: center; padding: var(--space-2); }
  .sidebar-brand { flex-direction: column; gap: var(--space-2); border-bottom: none; padding-bottom: var(--space-2); }
  .collapse-toggle { display: none; }
}
</style>
