<template>
    <header class="header">
      <h2>Student Info App</h2>
      <nav>
        <router-link to="/" exact-active-class="active">Home</router-link>
        <router-link to="/students" exact-active-class="active">Students</router-link>
      </nav>
    </header>
  </template>
  
  <style scoped>
  .header {
    background: #2c3e50;
    color: white;
    padding: 15px 30px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 3px solid #42b883;
  }
  
  nav a {
    color: white;
    margin-left: 20px;
    text-decoration: none;
    font-weight: bold;
    padding-bottom: 2px;
  }
  
  nav a.active {
    border-bottom: 2px solid #42b883;
  }
  </style>
  