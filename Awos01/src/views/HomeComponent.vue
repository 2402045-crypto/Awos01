<!-- Estructura SFC (3 partes: HTML, JS Y CSS)-->
 <script setup >
//1. importacion de componentes, servicio, composables
import {ref, computed, onMounted} from 'vue'
import {useWeatherStore} from '@/stores/weatherStore'

//2. Estados locales-- solo datos que este componente necesita
const extra = ref(false)

//3. Estado global - desde el store de Pinia
const store = useWeatherStore()

//4. Valores computados - derivadas del estado de datos en nuestro store 
const iconClima = computed(()=> store.temperatura < 25?'-':'+')

//5. Ciclo de vida 
onMounted(()=>console.log("Componente listo"))
</script>
<template>
    <div class="weather card">
        <span> {{ iconClima }} </span>
        <p> {{ store.temperatura }} </p>
        <button class="masinfo" @click="extra = !extra">
            {{ extra? 'Ver menos...':'Ver mas...' }}
        </button>
    </div>
</template>

<style scoped> 
/* estilos locales a este componente exclusivo de ese componenete */
.weather-card{
    padding: 24px;
    border-radius: 8px;
}
</style>



