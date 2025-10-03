<script setup>
defineProps({
    pacientes:Array })
</script>
<template>
    <lu>
        <li v-for="(paciente,index) in pacientes">{{ paciente.id }} - {{ paciente.nombre }} - {{ paciente.edad }} - {{ paciente.especialidad }}</li>
    </lu>
</template>