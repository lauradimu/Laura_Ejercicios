<script setup>
    
import { ref, computed } from 'vue'

const nuevoNombre = ref('')
const invitados = ref(['10', '15', '12'])
const dobles = computed(()=>invitados.value.map(n => n * 1.21 + "€"))

function anadirInvitado() {
  const nombreLimpio = nuevoNombre.value.trim()
  if (nombreLimpio !== '') {
    invitados.value.push(nombreLimpio)
    nuevoNombre.value = ''
  }
}

function eliminarInvitado(indice) {
  invitados.value.splice(indice, 1)
}

</script>

<template>
  <div class="card shadow-sm">
    <div class="card-body">
      <h5 class="card-title text-primary mb-3">Lista de Asistencia</h5>

      <div class="input-group mb-3">
        <input 
          v-model="nuevoNombre" 
          type="text"
          class="form-control"
          placeholder="Nombre del invitado..." 
          @keyup.enter="anadirInvitado"
        />
        <button class="btn btn-primary" @click="anadirInvitado">
          Añadir
        </button>
      </div>

      <ul class="list-group">
        <li 
          v-for="(invitado, index) in invitados" 
          :key="index"
          class="list-group-item d-flex justify-content-between align-items-center">
          <span>{{ invitado }}</span>
          <button 
            class="btn btn-outline-danger btn-sm" 
            @click="eliminarInvitado(index)">
            Eliminar
          </button>
        </li>
      </ul>

      <p>DOBLES:</p>

      <ul class="list-group">
        <li 
          v-for="(invitado, index) in dobles" 
          :key="index"
          class="list-group-item d-flex justify-content-between align-items-center">
          <span>{{ invitado }}</span>
          <button 
            class="btn btn-outline-danger btn-sm" 
            @click="eliminarInvitado(index)">
            Eliminar
          </button>
        </li>
      </ul>

      <p v-if="invitados.length === 0" class="text-muted fst-italic mt-3 mb-0">
        No hay invitados registrados en la lista.
      </p>
    </div>
  </div>
</template>