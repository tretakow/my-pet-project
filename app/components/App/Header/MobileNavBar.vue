<template>
  <nav id="MobileNavBar" popover>
    <ul>
      <AppHeaderNavigationLinks />
    </ul>
  </nav>
</template>

<style scoped>
  #MobileNavBar {
    min-width: 100vw;
    min-height: calc(100vh - 4rem);
    margin-top: 4rem;
    background-color: var(--bg-tertiary-color);
    background-image: linear-gradient(
      -55deg,
      var(--bg-tertiary-color) 33%,
      color-mix(
        in srgb,
        var(--bg-tertiary-color) 50%,
        color-mix(
          in srgb,
          var(--White) 30%,
          transparent 70%
        ) 50%
      ) 67%
    );
    display: flex;
    justify-content: center;
    box-shadow: 0 0 5rem 0.8rem color-mix(
      in srgb,
      var(--bg-tertiary-color) 65%,
      var(--Black) 35%) inset
    ;

    & > ul {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
    }
  }
</style>