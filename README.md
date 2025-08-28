<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mini Web Project</title>
  <style>
    /* General Styling */
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f9f9f9;
      color: #333;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 30px;
      background: #007bff;
      color: white;
    }
    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
    }
    nav a:hover {
      text-decoration: underline;
    }

    /* Layout with CSS Grid */
    .container {
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 20px;
      padding: 20px;
    }
    section {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    /* Contact Form */
    form input, form textarea, form button {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 6px;
      border: 1px solid #ccc;
    }
    form button {
      background: #007bff;
      color: white;
      border: none;
      cursor: pointer;
    }
    form button:hover {
      background: #0056b3;
    }
    .error {
      color: red;
      font-size: 0.9em;
    }

    /* To-Do List */
    .todo-container input {
      width: 70%;
      padding: 10px;
      margin-right: 5px;
    }
    .todo-container button {
      padding: 10px;
      background: #007bff;
      border: none;
      color: white;
      cursor: pointer;
      border-radius: 5px;
    }
    .todo-container ul {
      margin-top: 15px;
      list-style: none;
      padding: 0;
    }
    .todo-container li {
      background: #f4f4f4;
      margin: 5px 0;
      padding: 10px;
      border-radius: 6px;
      display: flex;
      justify-content: space-between;
    }
    .remove {
      cursor: pointer;
      color: red;
      font-weight: bold;
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      .container {
        grid-template-columns: 1fr;
      }
      header {
        flex-direction: column;
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <!-- Navigation -->
  <header>
    <h2>My Mini Project</h2>
    <nav>
      <a href="#contact">Contact</a>
      <a href="#todo">To-Do List</a>
    </nav>
  </header>

  <!-- Grid Layout -->
  <div class="container">
    <!-- Main Content -->
    <section id="contact">
      <h3>Contact Form</h3>
      <form id="contactForm">
        <input type="text" id="name" placeholder="Your Name">
        <input type="email" id="email" placeholder="Your Email">
        <textarea id="message" placeholder="Your Message"></textarea>
        <p class="error" id="errorMsg"></p>
        <button type="submit">Send</button>
      </form>
    </section>

    <!-- Sidebar (To-Do List) -->
    <section id="todo" class="todo-container">
      <h3>To-Do List</h3>
      <input type="text" id="taskInput" placeholder="Enter task...">
      <button onclick="addTask()">Add</button>
      <ul id="taskList"></ul>
    </section>
  </div>

  <script>
    //  Contact Form Validation 
    document.getElementById("contactForm").addEventListener("submit", function(e){
      e.preventDefault();
      let name = document.getElementById("name").value.trim();
      let email = document.getElementById("email").value.trim();
      let msg = document.getElementById("message").value.trim();
      let error = "";

      if(name === "" || email === "" || msg === ""){
        error = "All fields are required!";
      } else if(!/^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/.test(email)){
        error = "Enter a valid email!";
      }

      document.getElementById("errorMsg").textContent = error;

      if(error === ""){
        alert("Form submitted successfully!");
        this.reset();
      }
    });

    // To-Do List
    function addTask(){
      let input = document.getElementById("taskInput");
      let taskText = input.value.trim();
      if(taskText === "") return;

      let li = document.createElement("li");
      li.innerHTML = taskText + " <span class='remove' onclick='removeTask(this)'>x</span>";
      document.getElementById("taskList").appendChild(li);

      input.value = "";
    }
    function removeTask(el){
      el.parentElement.remove();
    }
  </script>
</body>
</html>
