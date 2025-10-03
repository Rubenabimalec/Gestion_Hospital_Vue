<script setup>
defineProps({
    doctores:Array
})

</script>
<template>
    <lu>
	<li v-for="(doctores, index) in doctores">
		{{ doctores.id }} - {{doctores.nombre}} 
        {{doctores.especialidad}} -{{doctores.disponible ? "dissponible" : "ocupado"}} - {{doctores.experiencia}} años
	</li>
</lu>
</template>