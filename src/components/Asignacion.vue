<script setup>


const props = defineProps({
    doctores:Array,
    pacientes:Array
})
function asignarDoctor(paciente,doctores){
    console.log("paciente", paciente )
    console.log("doctores", doctores)
    //filtrar doctores de la misma especialidad
    let candidatos= doctores.filter(d => d.especialidad === paciente.especialidad)

    //2.filtrar los que esten disponibles 
    candidatos= candidatos.filter(d=> d.disponible)

    //3. ordenar por experiencia de mayot a menor
    candidatos= candidatos.sort((a,b)=>b.experiencia - a.experiencia)

    //4.devolver el candidato mas experimentado o "no disponible"
    return candidatos.length > 0 ? candidatos[0] : null
}


</script>
<template>
    <div>
        <h3>
            Asignacion Automatica
        </h3>
        <ul>
            <!--Recorremos pacientes-->
            <li v-for="paciente in pacientes" :key="paciente.id">
                {{ paciente.nombre }} -- "{{ paciente.especialidad }}" -- ({{ paciente.prioridad }}) 
                ---->
                <!-- si hay doctor, mostramos el nombre; si no, mostramos "candidato no disponible" -->
                 {{ asignarDoctor(paciente,doctores)?.nombre || "candidato no disponible"}}
            </li>
        </ul>
    </div>
</template>