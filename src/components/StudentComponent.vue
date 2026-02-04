<template>
    <div class="student-card">
      <div class="info">
        <h3>{{ name }}</h3>
        <p><strong>Course:</strong> {{ course }}</p>
        <p><strong>Year:</strong> {{ year }}</p>
      </div>
      <div class="actions">
        <button class="btn-view" @click="$emit('view', id)">View</button>
        <button class="btn-delete" @click="$emit('delete', id)">Remove</button>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    props: {
      id: Number,
      name: String,
      course: String,
      year: Number
    }
  }
  </script>
  
  <style scoped>
  .student-card {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #f9f9f9;
    padding: 15px;
    border-left: 5px solid #42b883;
    margin-bottom: 10px;
    border-radius: 6px;
  }
  
  .info h3 {
    margin-bottom: 5px;
  }
  
  .actions button {
    margin-left: 10px;
    padding: 6px 10px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
  
  .btn-view {
    background: #3498db;
    color: white;
  }
  
  .btn-view:hover {
    background: #2980b9;
  }
  
  .btn-delete {
    background: #e74c3c;
    color: white;
  }
  
  .btn-delete:hover {
    background: #c0392b;
  }
  </style>
  