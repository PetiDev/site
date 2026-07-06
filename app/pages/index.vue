<template>
  <div id="app">
    <NuxtRouteAnnouncer />
    <main>
      <div id="me">
        <Name />
        <Studies />
        <Pins />
        <NuxtImg id="bird" src="/img/Sitebird.svg" />

      </div>
      <div id="badge">
        Hi
      </div>
    </main>
    <AppFooter id="footer" />
  </div>
</template>

<style>

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Tahoma;

  color: #f1ead7;
}

a>*:hover,
a:focus>* {
  color: #b3303b;
}

body {
  background-color: #f1ead7;

}
@media (prefers-color-scheme: dark) {
  body {
    background-color: #1b1b1b;
  }
}
</style>

<style scoped>
#app {
  display: grid;
  min-height: 100vh;
  width: 100%;
  padding: 5% 5% 0 5%;
  gap: 10%;
  grid-template-rows: 1fr min-content;
  grid-template-areas:
    "main"
    "footer";
}

main {
  background-color: #4c713e;
  grid-area: main;
  padding: 3rem;
  gap: 3rem;
  width: 100%;
  height: 100%;
  border-radius: 20px;
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas:
    "me" "bird" "badge";
}

#me {
  grid-area: me;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1rem;
  position: relative;
}

#me::after {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  top: 100%;
  width: 100%;
  height: 1px;
  background-color: #f1ead7;

}

#badge {
  grid-area: badge;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-around;
}

#footer {
  background-color: #4c713e;
  grid-area: footer;
  width: 100%;
  height: 100%;
  padding: 1rem;
  border-top-left-radius: 20px;
  border-top-right-radius: 20px;
}

#bird {
  aspect-ratio: 19/9;
  max-width: 20rem;
  width: 100%;
  place-self: center;
  position: relative;
}

@media (min-width: 550px) {
  main {
    grid-template-areas: "me badge" "bird badge";
    grid-template-columns: 1.3fr .7fr;
  }

  #me::after {
    top: 0;
    left: 100%;
    width: 1px;
    height: 100%;
  }
}
</style>