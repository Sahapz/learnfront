<script setup>
import axios from 'axios';
import { computed, onMounted, ref } from 'vue';
import AddressCard from '../components/AddressCard.vue';

const Addresses = ref([]);
const loading = ref(false);
const error = ref('');
const searchTerm = ref('');
const url = 'https://addressmock.com/api/addresses?count=60';

const filteredAddresses = computed(() => {
    const search = searchTerm.value.trim().toLowerCase();
    return Addresses.value.filter(address =>
        [
            address.unit,
            address.street,
            address.zipCode,
            address.city,
            address.firstName,
            address.lastName,
            address.gender,
            address.phone,
        ].some(value => String(value ?? '').toLowerCase().includes(search))
    );
});

async function getAddresses() {
    loading.value = true;
    error.value = '';
    try {
        const res = await axios.get(url);
        Addresses.value = res.data.results;
    } catch {
        error.value = 'Aadresside laadimine ebaõnnestus. Palun proovi uuesti.';
    } finally {
        loading.value = false;
    }
}

onMounted(getAddresses);
</script>
<template>
    <div class="field is-grouped">
        <p class="control is-expanded">
            <input
                v-model="searchTerm"
                class="input"
                type="search"
                placeholder="Otsi aadressi, nime või telefoni järgi"
                aria-label="Otsi aadresse"
            />
        </p>
        <p class="control">
            <button
                class="button is-primary"
                :class="{ 'is-loading': loading }"
                :disabled="loading"
                @click="getAddresses"
            >
                Laadi uuesti
            </button>
        </p>
    </div>

    <div v-if="error" class="notification is-danger" role="alert">
        {{ error }}
    </div>
    <div v-if="loading" class="notification is-info" role="status">
        Laen aadresse...
    </div>
    <div v-if="!loading && !error && filteredAddresses.length === 0" class="notification is-info">
        Otsingule vastavaid aadresse ei leitud.
    </div>

    <table v-if="Addresses.length > 0" class="table is-fullwidth is-striped">
        <thead>
            <tr>
                <th>Unit</th>
                <th>Street</th>
                <th>Zip Code</th>
                <th>City</th>
                <th>Name</th>
                <th>Gender</th>
                <th>Phone</th>
            </tr>
        </thead>
        <tbody>
            <AddressCard
                v-for="address in filteredAddresses"
                :key="address.id"
                :address="address"
            />
        </tbody>
    </table>
</template>

