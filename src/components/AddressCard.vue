<script setup>
defineProps(['address']);
</script>

<template>
    <tr>
        <th>{{ address.unit }}</th>
        <td>{{ address.street }}</td>
        <td>{{ address.zipCode }}</td>
        <td>{{ address.city }}</td>
        <td>{{ address.firstName }} {{ address.lastName }}</td>
        <td>{{ address.gender }}</td>
        <td>{{ address.phone }}</td>
    </tr>
</template>
