<script setup lang="ts">
import { ref } from 'vue';
import DoctorList from './components/DoctorList.vue';
import PacienteList from './components/PacienteList.vue';
import ListDate from './components/ListDate.vue';
import Asignacion from './components/Asignacion.vue';
//import Report from './components/Report.vue';


const doctores = ref([
{id: 1, nombre: "Dr. Pérez", especialidad: "Cardiología", disponible: true, experiencia: 15},
{id: 2, nombre: "Dra. González", especialidad: "Pediatría", disponible: true, experiencia: 8},
{id: 3, nombre: "Dr. Martínez", especialidad: "Cardiología", disponible: false, experiencia: 20},
{id: 4, nombre: "Dra. López", especialidad: "Neurología", disponible: true, experiencia: 12},
{id: 5, nombre: "Dr. Ruiz", especialidad: "Pediatría", disponible: true, experiencia: 6} ]);

const pacientes = ref ([
{id: 1, nombre: "Juan Pérez", edad: 45, especialidad: "Cardiología", prioridad: "alta"},
{id: 2, nombre: "María García", edad: 8, especialidad: "Pediatría", prioridad: "media"},
{id: 3, nombre: "Carlos Ruiz", edad: 62, especialidad: "Neurología", prioridad: "alta"},
{id: 4, nombre: "Ana López", edad: 35, especialidad: "Cardiología", prioridad: "baja"},
{id: 5, nombre: "Pedro Martín", edad: 12, especialidad: "Pediatría", prioridad: "alta"}
]);

const citas = ref([
{id: 1, pacienteId: 1, doctorId: 1, fecha: "2025-09-15", hora: "10:00", estado: "confirmada"},
{id: 2, pacienteId: 2, doctorId: 2, fecha: "2025-09-15", hora: "11:00", estado: "pendiente"}
]);

</script>

<template>
<!---
<div >
<DoctorList :doctores="doctores"/>
</div >
<div>
<PacienteList :pacientes="pacientes"/>
</div> -->

<!---<ListDate :citas="citas"/>--> 


<div>
    <Asignacion :doctores="doctores" :pacientes="pacientes"  />
</div>

</template>
<style>
div{
    margin: 4%;
}

</style>
