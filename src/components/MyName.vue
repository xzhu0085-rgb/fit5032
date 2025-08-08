<template>
    <section class="card">
      <h2>👋 Hi, I'm {{ name }}</h2>
      <p>Student ID: {{ sid }}</p>
      <p>Unit: FIT5032 / Vue Lab Week 1</p>
    </section>
  </template>
  
  <script setup>
  const name = 'xianwen zhuang'
  const sid = '34803424'
  </script>
  
  <style scoped>
  .card {
    margin: 16px 0; 
    padding: 16px;
    border-radius: 12px;
    box-shadow: 0 6px 20px rgba(0,0,0,.08);
    background: #fff;
    color: #1f2937;       
    opacity: 1 !important;
  }
  .card h2 {
    margin: 0 0 8px;
    font-weight: 700;
  }
  .card p {
    margin: 0;
  }
  </style>
  