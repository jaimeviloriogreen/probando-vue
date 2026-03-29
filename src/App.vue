<script setup>
  import MainTitle from "./components/MainTitle.vue";
  import Button from "./components/Button.vue";
  import { ref } from "vue";

  const friends = ref([
    { fname: "Juan", lname: "Santana", age: 18 },
    { fname: "Pablo", lname: "Rodríguez", age: 39 },
    { fname: "Omar", lname: "Durán", age: 44 },
  ]);

  const fname = ref("");
  const lname = ref("");
  const age = ref("");

  function handleForm() {
    friends.value.push({
      fname: fname.value,
      lname: lname.value,
      age: age.value,
    });

    fname.value = "";
    lname.value = "";
    age.value = "";
  }
</script>

<template>
  <!-- HTML -->
  <MainTitle />
  <!-- <Button /> -->

  <!-- Formulario -->
  <form @submit.prevent="handleForm">
    <input type="text" placeholder="First Name" v-model="fname" />
    <input type="text" placeholder="Last Name" v-model="lname" />
    <input type="text" placeholder="Age" v-model="age" />
    <button type="submit">Get friend</button>
  </form>

  <!-- Lista de amigos -->
  <ul>
    <table>
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Apellido</th>
          <th>Edad</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="{ fname, lname, age } in friends">
          <td>{{ fname }}</td>
          <td>{{ lname }}</td>
          <td>{{ age }}</td>
        </tr>
      </tbody>
    </table>
  </ul>
</template>
