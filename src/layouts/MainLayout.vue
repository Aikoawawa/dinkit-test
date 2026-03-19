<template>
  <!-- list -->
  <q-list bordered style="max-width: 500px; margin: 0 auto">
    <q-item>
      <q-item-section>
        <q-item-label style="font-size: 20px">Players</q-item-label>
      </q-item-section>

      <q-item-section side>
        <q-btn label="Add Player" style="font-size: 12px" @click="addUserPrompt = true" />
      </q-item-section>
    </q-item>

    <q-item v-for="(user, index) in data" :key="index">
      <!-- user & user info -->
      <q-item-section>
        <q-item-label>{{ user.name }}</q-item-label>
        <q-item-label caption>{{ user.age }}</q-item-label>
      </q-item-section>
      <!--Side Buttons-->
      <q-item-section side>
        <div class="q-gutter-xs">
          <q-btn size="12px" label="Add" />
          <q-btn size="12px" label="Delete" @click="deleteUser(index)" />
        </div>
      </q-item-section>
    </q-item>
  </q-list>

  <!-- dialog -->
  <q-dialog v-model="addUserPrompt">
    <q-card style="min-width: 500px">
      <q-card-section>
        <div class="text-h6">Add Player</div>
      </q-card-section>

      <q-card-section>
        <q-input
          rounded
          filled
          v-model="newName"
          style="max-width: 350px; margin-bottom: 16px"
          label="Enter Name"
        />
        <q-input
          rounded
          filled
          v-model.number="newAge"
          type="number"
          style="max-width: 100px"
          label="Enter Age"
        />
      </q-card-section>

      <q-card-actions align="right">
        <q-btn label="Cancel" @click="addUserPrompt = false" />
        <q-btn label="Add" @click="addUser" />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script setup>
import { User } from 'src/scripts/User'
import { ref } from 'vue'

const addUserPrompt = ref(false)

const data = ref([])

const newName = ref('')
const newAge = ref()

function addUser() {
  const user = new User(newName.value, newAge.value)
  data.value.push(user)
  newName.value = ''
  newAge.value = null
  addUserPrompt.value = false
}

function deleteUser(index) {
  data.value.splice(index, 1)
}
</script>
<style scoped></style>
