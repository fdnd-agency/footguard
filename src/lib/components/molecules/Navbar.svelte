<script>
  import {
    CollapseMenuIcon,
    DashboardIcon,
    GradingIcon,
    LogoutIcon,
    NotificationIcon,
    ProfileIcon,
    ResultsIcon,
    IwgdfLogo,
    IwgdfLogoCollapsed
  } from '$lib'
  import { resolve } from '$app/paths'
  import { isCollapsed } from '$lib/stores/sidebar.js'
  import { page } from '$app/state'

  let { user } = $props()
  const isGuest = user?.role?.toLowerCase() === 'guest'

  const toggleCollapse = () => {
    isCollapsed.update((value) => !value)
  }
</script>

<nav class:collapsed={$isCollapsed}>
  <div class="logo">
    {#if $isCollapsed}
      <IwgdfLogoCollapsed />
    {:else}
      <IwgdfLogo />
    {/if}
    <button
      type="button"
      class="collapse-btn"
      onclick={toggleCollapse}
      aria-label="Toggle sidebar"
      aria-expanded={!$isCollapsed}
    >
      <CollapseMenuIcon />
    </button>
  </div>

  <ul>
    {#if isGuest}
      <li>
        <a href={resolve('/grading')} class:active={page.url.pathname === '/grading'}>
          <span class="icon"><GradingIcon /></span>
          <span class="label">Grading</span>
        </a>
      </li>
    {:else}
      <li>
        <a href={resolve('/')} class:active={page.url.pathname === '/'}>
          <span class="icon"><DashboardIcon /></span>
          <span class="label">Dashboard</span>
        </a>
      </li>
      <li>
        <a href={resolve('/profile')} class:active={page.url.pathname === '/profile'}>
          <span class="icon"><ProfileIcon /></span>
          <span class="label">Profile</span>
        </a>
      </li>
      <li>
        <a href={resolve('/grading')} class:active={page.url.pathname === '/grading'}>
          <span class="icon"><GradingIcon /></span>
          <span class="label">Grading</span>
        </a>
      </li>
      <li>
        <a href={resolve('/results')} class:active={page.url.pathname === '/results'}>
          <span class="icon"><ResultsIcon /></span>
          <span class="label">Results</span>
        </a>
      </li>
      <li>
        <a href={resolve('/notifications')} class:active={page.url.pathname === '/notifications'}>
          <span class="icon"><NotificationIcon /></span>
          <span class="label">Notifications</span>
        </a>
      </li>
    {/if}
  </ul>
  {#if user}
    <div class="logout">
      <a
        href={resolve('/logout')}
        class:active={page.url.pathname === '/logout'}
        class="logout-link"
      >
        <span class="icon"><LogoutIcon /></span>
        <span class="label">Log out</span>
      </a>
    </div>
  {/if}
</nav>

<style>
  nav {
    z-index: 9999;
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: 240px;
    display: flex;
    flex-direction: column;
    gap: 25px;
    background: var(--background-color-primary);
    padding: 1.5em 0.5em;
    transition: width 0.2s ease;
    border-right: 1px solid var(--grey-200);
  }

  nav.collapsed {
    width: 80px;
  }

  nav.collapsed .logo {
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }

  .logo {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 25px;
  }

  .collapse-btn {
    border: none;
    background: transparent;
    cursor: pointer;
    padding: 4px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.25s ease;
  }

  nav.collapsed .collapse-btn {
    transform: rotate(180deg);
  }

  ul {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  flex: 1;

  li {
    list-style-type: none; /* no background: it would hide the highlight */
  }

  a {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    color: var(--main-svg-icon-color);
    font-weight: 500;
    padding: 10px 25px;
    border-radius: 100px;
  }

  /* Fallback for browsers without anchor positioning */
  a:hover,
  a.active {
    background: var(--blue-200);
    color: var(--blue-800);
  }

  @supports (position-anchor: --link) and (inset: anchor(inside)) and
    (anchor-name: --link) {
    &::after {
      content: '';
      position: absolute;
      position-anchor: --link;
      inset: anchor(inside);
      z-index: -1;
      background: var(--blue-200);
      border-radius: var(--radius-full);
      pointer-events: none;

      @media (prefers-reduced-motion: no-preference) {
        transition: inset 0.25s ease;
      }
    }

    /* The highlight sits on the active link, unless another is hovered or focused */
    &:not(:has(a:hover, a:focus-visible)) a.active {
      anchor-name: --link;
    }

    a:hover,
    a:focus-visible {
      anchor-name: --link;
    }

    /* The sliding highlight replaces the link's own background */
    a:hover,
    a.active {
      background: transparent;
    }
  }
}

  .logout-link {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    color: var(--main-svg-icon-color);
    font-weight: 500;
    padding: 10px 25px;
    border-radius: var(--radius-full);

    &:hover {
      background: var(--red-100, #fee2e2);
      color: var(--red-600, #dc2626);
    }
  }

  .logout {
    margin-top: auto;
    padding: 0 0 0.5em 0;
  }

  .icon {
    display: inline-flex;
  }

  .label {
    white-space: nowrap;
  }

  nav.collapsed .label {
    display: none;
  }

  nav.collapsed ul li a {
    justify-content: center;
  }
</style>
