<script setup>
    const props = defineProps(['numero1', 'numero2', 'operador', 'atualizaNumero1', 'atualizaNumero2', 'atualizaOperador']);
</script>

<template>
    <form class="row align-items-center">
        <div class="col">
            <input :value="props.numero1" @input="props.atualizaNumero1" type="number" placeholder="0" class="form-control">
        </div>
        <div class="col-md-1">
            <select :value="props.operador" @change="props.atualizaOperador" class="form-control">
                <option value="adicao">+</option>
                <option value="subtracao">-</option>
                <option value="multiplicacao">*</option>
                <option value="divisao">/</option>
            </select>
        </div>
        <div class="col">
            <input :value="props.numero2" @input="props.atualizaNumero2" type="number" placeholder="0" class="form-control">
        </div>
    </form>
</template>