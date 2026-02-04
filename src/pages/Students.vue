<template>
    <div class="students-page">

      <section class="hero">
        <h1>Manage Students</h1>
        <p>Add, view, and remove students.</p>
      </section>
  
      <div class="dashboard">
  
        <div class="left-panel">
            
          <section class="form-section">
            <h2>Add a New Student</h2>
            <div class="form">
              <input v-model="newStudent.name" placeholder="Name" />
              <input v-model="newStudent.course" placeholder="Course" />
              <input v-model.number="newStudent.year" placeholder="Year" type="number" />
              <button class="btn" @click="addStudent">Add Student</button>
            </div>
          </section>
  
          <!-- Hide/Show Button -->
          <section v-if="students.length" class="toggle-section">
            <button class="btn toggle-btn" @click="toggleList">
              {{ showStudents ? 'Hide Students' : 'Show Students' }}
            </button>
          </section>
  
          <!-- Student List -->
          <section v-if="showStudents && students.length" class="students-list">
            <h2>Students List</h2>
            <StudentComponent
              v-for="student in filteredStudents"
              :key="student.id"
              :id="student.id"
              :name="student.name"
              :course="student.course"
              :year="student.year"
              @delete="removeStudent"
              @view="viewStudent"
            />
            <p v-if="filteredStudents.length === 0" class="no-students">
              No students found.
            </p>
          </section>
        </div>

        <div class="right-panel">
          <section class="api-section">
            <h2>Sample Posts</h2>
            <button class="btn reload" @click="fetchPosts">Reload Posts</button>
            <p v-if="loading">Loading posts...</p>
            <p v-if="error" class="error">{{ error }}</p>
  
            <div class="posts-list" v-if="!loading && !error">
              <div class="post-card" v-for="post in posts" :key="post.id">
                <h4>Post #{{ post.id }}: {{ post.title }}</h4>
                <p>{{ post.body }}</p>
              </div>
            </div>
          </section>
        </div>
  
      </div>
    </div>
  </template>
  
  <script>
  import StudentComponent from '../components/StudentComponent.vue'
  
  export default {
    components: { StudentComponent },
    data() {
      return {
        students: [],
        newStudent: { name: '', course: '', year: null },
        posts: [],
        loading: false,
        error: null,
        showStudents: true,
      }
    },
    computed: {
      filteredStudents() {
        return this.students.filter(s =>
          s.name.toLowerCase().includes(this.newStudent.name.toLowerCase())
        )
      }
    },
    methods: {
      addStudent() {
        if (!this.newStudent.name || !this.newStudent.course || !this.newStudent.year) return
        this.students.push({ id: Date.now(), ...this.newStudent })
        this.saveStudents()
        this.newStudent = { name: '', course: '', year: null }
      },
      removeStudent(id) {
        this.students = this.students.filter(s => s.id !== id)
        this.saveStudents()
      },
      viewStudent(id) {
        this.$router.push(`/students/${id}`)
      },
      saveStudents() {
        localStorage.setItem('students', JSON.stringify(this.students))
      },
      loadStudents() {
        this.students = JSON.parse(localStorage.getItem('students')) || []
      },
      toggleList() {
        this.showStudents = !this.showStudents
      },
      async fetchPosts() {
        this.loading = true
        this.error = null
        try {
          const randomStart = Math.floor(Math.random() * 95)
          const res = await fetch(`https://jsonplaceholder.typicode.com/posts?_start=${randomStart}&_limit=5`)
          if (!res.ok) throw new Error('Failed to fetch posts')
          const data = await res.json()
          this.posts = data.map(post => ({
            id: post.id,
            title: post.title,
            body: post.body
          }))
        } catch (err) {
          this.error = err.message
        } finally {
          this.loading = false
        }
      }
    },
    mounted() {
      this.loadStudents()
      this.fetchPosts()
    }
  }
  </script>
  
  <style scoped>
  .students-page {
    font-family: Arial;
    height: 100vh;
    display: flex;
    flex-direction: column;
    padding: 0;
    margin: 0;
  }
  
  .hero {
    background: #f4f6f8;
    padding: 20px 30px;
    border-bottom: 2px solid #42b883;
  }
  .hero h1 { margin: 0; color: #2c3e50; }
  .hero p { margin: 5px 0 0; color: #555; }
  
  /* Dashboard container */
  .dashboard {
    display: flex;
    flex: 1;
    height: calc(100vh - 90px);
    overflow: hidden;
  }
  
  /* Left panel: Manage Students */
  .left-panel {
    flex: 3;
    padding: 20px;
    overflow-y: auto;
    background: #eef2f5;
  }
  
  /* Right panel: API posts */
  .right-panel {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
    background: #f9f9f9;
    border-left: 2px solid #42b883;
  }
  
  /* Form styles */
  .form-section h2 { margin-bottom: 10px; color: #2c3e50; }
  .form input { display: block; margin-bottom: 10px; padding: 8px; width: 100%; border-radius: 5px; border: 1px solid #ccc; }
  .form .btn { padding: 8px 14px; background: #42b883; color: white; border: none; border-radius: 5px; cursor: pointer; }
  .form .btn:hover { background: #369f6b; }
  
  /* Hide/Show Button */
  .toggle-section { margin: 10px 0; }
  .toggle-btn { background: #3498db; color: white; padding: 6px 12px; border: none; border-radius: 5px; cursor: pointer; }
  .toggle-btn:hover { background: #2874a6; }
  
  /* Students list */
  .students-list h2 { margin-bottom: 10px; color: #2c3e50; }
  .no-students { color: #888; margin-top: 10px; }
  
  /* API posts */
  .api-section h2 { margin-bottom: 10px; color: #2c3e50; }
  .posts-list { display: flex; flex-direction: column; gap: 10px; }
  .post-card { background: #fff; border-left: 5px solid #3498db; padding: 10px; border-radius: 6px; }
  .post-card h4 { margin-bottom: 5px; color: #3498db; }
  .error { color: red; }
  .btn.reload { margin-bottom: 10px; }
  </style>
  