<template>
    <div class="home-page">
  
      <section class="hero">
        <div class="hero-content">
          <h1>Manage Students Effortlessly</h1>
          <p>
            Keep track of students, view their details, and manage your student data efficiently.
            This app demonstrates Vue.js concepts like components, state, and routing.
          </p>
          <router-link to="/students" class="btn-hero">Go to Students</router-link>
        </div>

      </section>
  
      <section class="stats">
        <div class="stat-card">
          <h3>{{ totalStudents }}</h3>
          <p>Total Students</p>
        </div>
      </section>
  
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        totalStudents: 0
      }
    },
    methods: {
      loadStats() {
        const students = JSON.parse(localStorage.getItem('students')) || []
        this.totalStudents = students.length
      }
    },
    mounted() {
      this.loadStats()
    }
  }
  </script>
  
  <style scoped>
  .home-page { max-width: 1000px; margin: auto; padding: 20px; font-family: Arial; }
  
  /* Hero Section */
  .hero { display: flex; flex-wrap: wrap; align-items: center; margin-bottom: 40px; background: #f4f6f8; border-radius: 10px; overflow: hidden; }
  .hero-content { flex: 1 1 400px; padding: 30px; }
  .hero-content h1 { font-size: 2.2rem; margin-bottom: 15px; color: #2c3e50; }
  .hero-content p { font-size: 1rem; line-height: 1.6; margin-bottom: 20px; color: #555; }
  .btn-hero { display: inline-block; padding: 10px 20px; background: #42b883; color: white; border-radius: 5px; text-decoration: none; font-weight: bold; }
  .btn-hero:hover { background: #369f6b; }
  .hero-image { flex: 1 1 300px; text-align: center; padding: 20px; }
  .hero-image img { width: 100%; max-width: 400px; border-radius: 10px; }
  
  /* Stats Section */
  .stats { display: flex; justify-content: center; margin-bottom: 40px; flex-wrap: wrap; gap: 20px; }
  .stat-card { flex: 1 1 150px; background: #42b883; color: white; text-align: center; padding: 20px; border-radius: 8px; }
  .stat-card h3 { font-size: 2rem; margin-bottom: 5px; }
  </style>
  