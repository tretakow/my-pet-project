<template>
  <header>
    <nav>
      <ul>
        <AppHeaderLinkToMain />
        <li>
          <AppHeaderHamburgerAndCancelButton />
        </li>
        <AppHeaderNavigationLinks />
      </ul>
      <AppHeaderMobileNavBar />
    </nav>
  </header>
</template>

<style scoped>
  header {
    background-color: var(--bg-secondary-color);
    position: sticky;
    top: 0;
    padding-inline: var(--inline-container);
    padding-block: var(--em-medium);
    box-shadow:
      0 0 1.25rem 0.25rem color-mix(in srgb, var(--bg-secondary-color) 50%, transparent 50%),
      0 0 1em 0.25em color-mix(in srgb, var(--White) 45%, transparent 55%) inset
    ;

    & > nav {
      & > ul {
        list-style-type: none;
        display: flex;
        justify-content: space-around;
        align-items: center;
      }
    }
  }
</style>