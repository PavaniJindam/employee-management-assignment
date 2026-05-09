<template>
  <div class="container mt-5">

    <h2 class="text-center mb-4">
      Employee Management System
    </h2>

    <!-- Employee Form -->
    <div class="card p-4 mb-4">

      <div class="row">

        <div class="col-md-2 mb-2">
          <input
            v-model="employee.employeeId"
            type="text"
            class="form-control"
            placeholder="Employee ID"
          />
        </div>

        <div class="col-md-2 mb-2">
          <input
            v-model="employee.name"
            type="text"
            class="form-control"
            placeholder="Name"
          />
        </div>

        <div class="col-md-2 mb-2">
          <input
            v-model="employee.designation"
            type="text"
            class="form-control"
            placeholder="Designation"
          />
        </div>

        <div class="col-md-2 mb-2">
          <input
            v-model="employee.department"
            type="text"
            class="form-control"
            placeholder="Department"
          />
        </div>

        <div class="col-md-2 mb-2">
          <input
            v-model="employee.salary"
            type="number"
            class="form-control"
            placeholder="Salary"
          />
        </div>

        <div class="col-md-2 mb-2">

          <button
            v-if="editMode"
            @click="updateEmployee"
            class="btn btn-warning w-100"
          >
            Update
          </button>

          <button
            v-else
            @click="addEmployee"
            class="btn btn-primary w-100"
          >
            Add
          </button>

        </div>

      </div>

    </div>

    <!-- Employee Table -->
    <table class="table table-bordered table-striped">

      <thead class="table-dark">

        <tr>
          <th>Employee ID</th>
          <th>Name</th>
          <th>Designation</th>
          <th>Department</th>
          <th>Salary</th>
          <th>Actions</th>
        </tr>

      </thead>

      <tbody>

        <tr
          v-for="emp in employees"
          :key="emp.id"
        >

          <td>{{ emp.employeeId }}</td>
          <td>{{ emp.name }}</td>
          <td>{{ emp.designation }}</td>
          <td>{{ emp.department }}</td>
          <td>{{ emp.salary }}</td>

          <td>

            <button
              class="btn btn-success btn-sm me-2"
              @click="editEmployee(emp)"
            >
              Edit
            </button>

            <button
              class="btn btn-danger btn-sm"
              @click="deleteEmployee(emp.id)"
            >
              Delete
            </button>

          </td>

        </tr>

      </tbody>

    </table>

  </div>
</template>

<script>
import axios from 'axios'

export default {

  data() {

    return {

      apiUrl: 'https://69f9fb5ac509a40d3aa3ae02.mockapi.io/api/v1/employee',

      employees: [],

      employee: {
        employeeId: '',
        name: '',
        designation: '',
        department: '',
        salary: ''
      },

      editMode: false,

      editId: null

    }

  },

  methods: {

    async fetchEmployees() {

      const response = await axios.get(this.apiUrl)

      this.employees = response.data

    },

    async addEmployee() {

      await axios.post(this.apiUrl, this.employee)

      this.fetchEmployees()

      this.resetForm()

    },

    editEmployee(emp) {

      this.employee = { ...emp }

      this.editId = emp.id

      this.editMode = true

    },

    async updateEmployee() {

      await axios.put(
        `${this.apiUrl}/${this.editId}`,
        this.employee
      )

      this.fetchEmployees()

      this.resetForm()

    },

    async deleteEmployee(id) {

      await axios.delete(`${this.apiUrl}/${id}`)

      this.fetchEmployees()

    },

    resetForm() {

      this.employee = {

        employeeId: '',
        name: '',
        designation: '',
        department: '',
        salary: ''

      }

      this.editMode = false

      this.editId = null

    }

  },

  mounted() {

    this.fetchEmployees()

  }

}
</script>