<script setup>
const links = [
  {
    path: '/minor',
    label: 'Не главная страница',
  },
  {
    path: '/tertiary',
    label: 'Ещё страница',
  }
]
</script>

<template> 
  <li
    v-for="link in links"
    :key="link.path"
  >
    <RouterLink
      :to="link.path"
      class="Navlink"
      active-class="Navlink-active"
    >
      {{ link.label }}
    </RouterLink>
  </li>
</template>

<style scoped>
  li {
    & > a {
      text-decoration: none;
      color: var(--link-main-color);
      transition-duration: 0.3s;
      transition-property:
        color,
        text-shadow
      ;
      font-weight: 700;
      font-size: var(--NavLink-fs);
    }
  }
  
  .Navlink-active {
    color: var(--link-active-color);
    text-shadow: 0 0 0.15em var(--link-shadow-color);
  }

  @media (hover:hover) {
    .Navlink:hover {
      text-shadow: 0 0 0.25em var(--link-shadow-main-color);

      &:not(.Navlink-active) {
        color: var(--link-hover-color);
      }
    }
  }
</style>