<script setup>
import { ref, computed } from "vue";
let counter = ref(0); 
const increment = () => {
  counter.value++;
};
const decrement = () => {
  counter.value--;
};
const reset = () => {
  counter.value = 0;
};

const classCounter = computed(() => {
  if (counter.value == 0) {
    return "blue";
  } else if (counter.value < 0) {
    return "red";
  } else {
    return "green";
  }
});
const arrayNumbers = ref([]);
const AddNumber = () => {
  arrayNumbers.value.push(counter.value);
};
</script>  
<template>
  <div class="container-md py-4">
    <div class="row g-4">
      <div class="col-12 col-md-5">
        <div class="card shadow-sm">
          <div class="card-body text-center">
            <h1 v-bind:class="classCounter" class="display-4 mb-3">{{ counter }}</h1>
            <div class="d-flex flex-column flex-justify-content-center gap-2 mb-3">
              <button @click="increment" class="btn btn-success">Aumentar</button>
              <button @click="decrement" class="btn btn-danger">Disminuir</button>
              <button @click="reset" class="btn btn-primary">Resetear</button>
            </div>
            <button class="btn btn-info" :disabled="arrayNumbers.includes(counter)" @click="AddNumber">Añadir a la lista</button>
            <p class="mt-2 text-muted small">El botón se desactiva si el número ya está en la lista.</p>
          </div>
        </div>
      </div>

      <div class="col-12 col-md-7">
        <div class="card shadow-sm">
          <div class="card-header">Números añadidos</div>
          <div class="card-body p-0">
            <div class="p-2 overflow-auto" style="max-height: 220px;">
              <ul class="list-group mb-0">
                <li class="list-group-item d-flex justify-content-between align-items-center"
                    v-for="(number, idx) in arrayNumbers"
                    :key="number + '-' + idx">
                  <span>{{ number }}</span>
                  <span class="badge bg-secondary rounded-pill">#{{ idx + 1 }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<style>
.red {
  color: red;
}
.green {
  color: green;
}
.blue {
  color: blue;
}
</style>