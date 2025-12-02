<script>
import fitness from './components/fitness.vue'

export default {
  components: {
    fitness
  }
}
</script>

<template>
  <div class="page">

    <header class="main-header">
      <h1>FlexZone Fitness</h1>
    </header>

    <nav class="main-nav">
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contacts.html">Contacts</a></li>
      </ul>
    </nav>

    <div class="page-content">
      <fitness />
    </div>

  </div>
</template>

<style>

.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: black;
  color: white;
  display: flex;
  justify-content: center;
  padding: 15px 0;
  z-index: 1000;
}


.main-nav {
  position: fixed;
  top: 70px;                     
  left: 0;
  width: 100%;
  background: #333;
  padding: 12px 0;
  display: flex;
  justify-content: center;
  z-index: 999;
}

.main-nav ul {
  display: flex;
  gap: 40px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.main-nav ul li a {
  color: rgb(255, 30, 0);
  text-decoration: none;
  font-weight: bold;
}

.page-content {
  margin-top: 140px;   
}
.card {
  padding-top:100px;
  justify-content: space-evenly;
 gap: 20px;
}

</style>

