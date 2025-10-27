<template>
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-md-6">
        <div class="card">
          <div class="card-body">
            <h1 class="card-title text-center mb-4">Conversor de Temperatura</h1>
            
            <div class="mb-3">
              <label for="celsiusInput" class="form-label">Ingrese Temperatura °C</label>
              <input 
                type="number" 
                class="form-control" 
                id="celsiusInput"
                v-model.number="celsius"
                placeholder="Ingrese temperatura en Celsius"
              >
            </div>
            
            <div class="mb-2">
              <p class="mb-1">Conv Temperatura °F: <span v-if="celsius !== ''" :class="getTemperatureColor()" class="fw-bold">{{ fahrenheit.toFixed(2) }}</span></p>
            </div>
            
            <div class="mb-2">
              <p class="mb-1">Conv Temperatura °K: <span v-if="celsius !== ''" :class="getTemperatureColor()" class="fw-bold">{{ kelvin.toFixed(2) }}</span></p>
            </div>
            
            <hr class="my-4">
            <p class="text-muted small">Respuestas: 1: c - 2: c - 3: a</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      celsius: ''
    }
  },
  computed: {
    fahrenheit() {
      if (this.celsius === '') {
        return 0
      }
      return (this.celsius * 9/5) + 32
    },
    kelvin() {
      if (this.celsius === '') {
        return 0
      }
      return this.celsius + 273.15
    }
  },
  methods: {
    getTemperatureColor() {
      if (this.celsius === '') {
        return ''
      }
      if (this.celsius <= 0) {
        return 'text-primary'
      } else if (this.celsius < 15) {
        return 'text-magenta'
      } else {
        return 'text-danger'
      }
    }
  }
}
</script>

<style scoped>
.text-danger {
  color: #dc3545;
}

.text-primary {
  color: #0d6efd;
}

.text-magenta {
  color: #d63384;
}
</style>
