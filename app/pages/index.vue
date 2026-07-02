<template>
  <div id="app">
    <NuxtRouteAnnouncer />
    <AppHeader id="header"/>
    <main>
      <div id="me">
        <Name />
        <Studies />
        <Pins />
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

a>*:hover, a:focus>* {
  color: #9d2932;
}

body{
  background-color: #f1ead7;
  
}
</style>

<style scoped>

#app {
  display: grid;
  min-height: 100vh;
  width: 100%;
  padding: 0 2rem;
  gap: 10%;
  grid-template-rows: min-content 1fr min-content;
  grid-template-areas:
    "header"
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
  grid-template-columns: 1.3fr .7fr;
  grid-template-areas:
    "me badge";
}
#me {
  grid-area: me;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  position: relative;
}
#me::after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  left: 100%;
  width: 1px;
  height: 100%;
  background-color: #f1ead7;
  
}


#header {
  background-color: #4c713e;

  grid-area: header;
  width: 100%;
  height: 100%;
}
#footer {
  background-color: #4c713e;
  grid-area: footer;
  width: 100%;
  height: 100%;
}

</style>