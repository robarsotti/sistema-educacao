<template>
  <v-app theme="dark">
    <v-navigation-drawer v-model="isDrawerOpen">
      <v-list>
        <v-list-subheader>Menu</v-list-subheader>
        <v-list-item prepend-icon="mdi-account-school">Alunos</v-list-item>
        <v-list-item prepend-icon="mdi-book-open-page-variant"
          >Cursos</v-list-item
        >
      </v-list>
    </v-navigation-drawer>
    <v-app-bar flat class="border-b">
      <v-app-bar-nav-icon
        @click="isDrawerOpen = !isDrawerOpen"
      ></v-app-bar-nav-icon>
      <v-app-bar-title> Alunos </v-app-bar-title>
      <template #append>
        <v-avatar>
          <v-img src="https://cdn.vuetifyjs.com/images/john.jpg" />
        </v-avatar>
      </template>
    </v-app-bar>
    <v-main>
      <v-container>
        <h1>Dashboard de Alunos</h1>
        <v-card flat class="border mt-4">
          <div class="d-flex justify-space-between">
            <v-card-title>Lista de Alunos</v-card-title>
            <v-card-title>
              <v-dialog width="600px">
                <template #activator="{ props }">
                  <v-btn v-bind="props" variant="tonal" size="small"
                    >Cadastrar alunos</v-btn
                  >
                </template>
                <v-card>
                  <v-card-title>Cadastrar Aluno</v-card-title>
                  <v-card-text>
                    <v-row class="mb-4">
                      <v-col>
                        <v-text-field label="Nome" variant="outlined" />
                      </v-col>
                    </v-row>
                    <v-row class="mb-4">
                      <v-col>
                        <v-text-field label="Email" variant="outlined" />
                      </v-col>
                      <v-col>
                        <v-text-field label="RA" variant="outlined" />
                      </v-col>
                      <v-col>
                        <v-text-field label="CPF" variant="outlined" />
                      </v-col>
                    </v-row>
                  </v-card-text>
                  <v-card-actions>
                    <v-spacer></v-spacer>
                    <v-btn variant="text" color="error">Cancelar</v-btn>
                    <v-btn variant="text" color="success">Salvar</v-btn>
                  </v-card-actions>
                </v-card>
              </v-dialog>
            </v-card-title>
          </div>
          <v-table>
            <thead>
              <tr>
                <th class="text-left">Nome</th>
                <th class="text-left">E-mail</th>
                <th class="text-left">RA</th>
                <th class="text-left">CPF</th>
                <th class="text-left">Ações</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Rodrigo</td>
                <td>r.barsotti@outlook.com</td>
                <td>SP3000000</td>
                <td>12345</td>
                <td>
                  <v-btn icon="mdi-account-edit-outline" class="me-2"></v-btn>
                  <v-btn icon="mdi-trash-can-outline"></v-btn>
                </td>
              </tr>
            </tbody>
          </v-table>
        </v-card>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from "vue";

const isDrawerOpen = ref(false);
</script>
