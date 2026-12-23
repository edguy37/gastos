<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { supabase } from './supabase'

const session = ref(null)
const email = ref('')
const password = ref('')
const authError = ref('')
const loadingAuth = ref(false)

const gastos = ref([])
const totalGastos = computed(() => {
  return gastos.value.reduce((total, gasto) => {
    return total + Number(gasto.monto)
  }, 0)
})
const descripcion = ref('')
const monto = ref('')
const categoria = ref('Comida')

let authListener = null

async function iniciarSesion() {
  authError.value = ''
  loadingAuth.value = true

  const { error } = await supabase.auth.signInWithPassword({
    email: email.value,
    password: password.value
  })

  loadingAuth.value = false
  if (error) {
    authError.value = 'Correo o contraseña incorrectos.'
  }
}

async function cerrarSesion() {
  await supabase.auth.signOut()
  gastos.value = []
}

async function cargarGastos() {
  if (!session.value) {
    gastos.value = []
    return
  }

  const { data, error } = await supabase
    .from('gastos')
    .select('*')
    .order('fecha', { ascending: false })

  if (!error) gastos.value = data
}

async function agregarGasto() {
  if (!descripcion.value || !monto.value || !session.value) return

  const { error } = await supabase
    .from('gastos')
    .insert([
      {
        descripcion: descripcion.value,
        monto: parseFloat(monto.value),
        categoria: categoria.value
      }
    ])

  if (!error) {
    descripcion.value = ''
    monto.value = ''
    cargarGastos()
  }
}

onMounted(async () => {
  const { data } = await supabase.auth.getSession()
  session.value = data.session
  if (session.value) cargarGastos()

  const { data: listener } = supabase.auth.onAuthStateChange((_event, newSession) => {
    session.value = newSession
    cargarGastos()
  })
  authListener = listener.subscription
})

onUnmounted(() => {
  authListener?.unsubscribe()
})
</script>

<template>
  <main style="max-width: 500px; margin: 2rem auto; font-family: sans-serif;">
    <!-- Vista de Login si no hay sesión -->
    <section v-if="!session">
      <h1>Iniciar sesión</h1>
      <form @submit.prevent="iniciarSesion" style="display: grid; gap: 0.6rem;">
        <input v-model="email" type="email" placeholder="Tu correo" required />
        <input v-model="password" type="password" placeholder="Tu contraseña" required />
        <button type="submit" :disabled="loadingAuth">
          {{ loadingAuth ? 'Entrando...' : 'Entrar' }}
        </button>
      </form>
      <p v-if="authError" style="color: crimson;">{{ authError }}</p>
    </section>

    <!-- Vista de Gastos cuando ya iniciaste sesión -->
    <section v-else>
      <div style="display: flex; justify-content: space-between; align-items: center;">
        <h1>Mis Gastos</h1>
        <button @click="cerrarSesion">Cerrar sesión</button>
      </div>
      <p style="font-size: 0.9rem; color: #555;">Sesión: {{ session.user.email }}</p>

      <form @submit.prevent="agregarGasto" style="display: grid; gap: 0.5rem; margin-bottom: 1.5rem;">
        <input v-model="descripcion" placeholder="Descripción (ej. Café)" required />
        <input v-model="monto" type="number" step="0.01" placeholder="Monto" required />
        <select v-model="categoria">
          <option>Comida</option>
          <option>Transporte</option>
          <option>Servicios</option>
          <option>Otros</option>
        </select>
        <button type="submit">Agregar gasto</button>
      </form>

      <div>
        <h2>Total de gastos: ${{ totalGastos.toFixed(2) }}</h2>

        <ul>
          <li v-for="gasto in gastos" :key="gasto.id">
            <strong>{{ gasto.descripcion }}</strong>
            — ${{ gasto.monto }} ({{ gasto.categoria }})
          </li>
        </ul>
      </div>
    </section>
  </main>
</template>