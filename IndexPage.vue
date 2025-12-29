<template>
  <q-page class="q-pa-md">

    <!--Toolbar-->
    <q-toolbar class="bg-primary text-white">
      <q-toolbar-title>Student App</q-toolbar-title>
    </q-toolbar>
  
    <!--Card-->
    <q-card class="q-mt-md">
      <q-card-section>
        <div class="text-h6 q-mb-sm">Add Student</div>
        <q-input v-model="newStudent" label="Student Name" filled />
        <div class="q-mt-md">
        <q-btn
         label="Add Student"
         icon="person_add"
         color="positive"
         class="q-mt-md"
         @click="addStudent"/>

         <q-btn
          label="Remove Last"
          icon="delete"
          color="negative"
          @click="removeStudent"/>
          </div>
      </q-card-section>
    </q-card>

    <!--Separator-->
    <q-separator class="q-my-md" />

    <!--Badge-->
    <div class="text-subtitle1">
      Total Students:
      <q-badge color="badgeColor">{{ totalStudents }}</q-badge>
    </div>

    <!--Empty Message-->
    <p v-if="students.length === 0" class="text-grey q-mt-md">
      No students found
    </p>

    <!--List-->
    <ul v-else class="q-mt-md">
      <li v-for="(student, index) in students" :key="index">
        {{ student }}
      </li>
    </ul>
  </q-page>
  </template>

  <script>
    export default {
      name: 'IndexPage',

      data () {
        return {
          newStudent: '',
          students: []
        }
      },

      computed: {
        totalStudents () {
          return this.students.length
        },
      badgeColor () {
        return this.totalStudents === 0 ? 'grey' : 'primary'
      }
    },
    

      methods: {
        addStudent () {
          if (this.newStudent !== '') {
            this.students.push(this.newStudent)
            this.newStudent = ''
          }
        },

        removeStudent () {
          if (this.students.length > 0) {
            this.students.pop()
          }
        }
      }
    }
  </script>
