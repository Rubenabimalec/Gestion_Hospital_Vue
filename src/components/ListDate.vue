<script setup>
defineProps({
    citas:Array,
})
</script>
<template>

    <lu>
        <li v-for="(cita, index) in citas">
            {{ cita.id}} - id_Paciente: {{ cita.pacienteId }} - DoctorID: {{ cita.doctorId }} - Fecha: {{ cita.fecha }} - Hora: {{ cita.hora }} - Estado: {{ cita.estado }}

        </li>
    </lu>
</template>