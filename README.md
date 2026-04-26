<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Job Portal App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      margin: 0;
      padding: 20px;
    }
    header {
      text-align: center;
      margin-bottom: 20px;
    }
    input {
      width: 60%;
      padding: 10px;
      margin-right: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      padding: 10px 15px;
      border: none;
      border-radius: 5px;
      background: #2196F3;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #1976D2;
    }
    .jobs {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
      margin-top: 20px;
    }
    .card {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .card h3 {
      margin-top: 0;
    }
    .apply-btn {
      margin-top: 10px;
      background: #4CAF50;
    }
    .apply-btn:hover {
      background: #388E3C;
    }
  </style>
</head>
<body>
  <header>
    <h1>Job Portal</h1>
    <input type="text" id="searchInput" placeholder="Search jobs...">
    <button onclick="searchJobs()">Search</button>
  </header>

  <div class="jobs" id="jobsContainer"></div>

  <script>
    const jobs = [
      { title: "Frontend Developer", company: "TechCorp", location: "Remote", desc: "Build UI components with React." },
      { title: "Backend Developer", company: "CodeWorks", location: "Delhi", desc: "Work with Node.js and databases." },
      { title: "UI/UX Designer", company: "DesignHub", location: "Mumbai", desc: "Create user-friendly designs." },
      { title: "Data Analyst", company: "Insights Inc.", location: "Bangalore", desc: "Analyze datasets and build reports." }
    ];

    const jobsContainer = document.getElementById("jobsContainer");

    function renderJobs(filteredJobs) {
      jobsContainer.innerHTML = "";
      filteredJobs.forEach(job => {
        const card = document.createElement("div");
        card.className = "card";
        card.innerHTML = `
          <h3>${job.title}</h3>
          <p><strong>Company:</strong> ${job.company}</p>
          <p><strong>Location:</strong> ${job.location}</p>
          <p>${job.desc}</p>
          <button class="apply-btn" onclick="applyJob('${job.title}')">Apply</button>
        `;
        jobsContainer.appendChild(card);
      });
    }

    function searchJobs() {
      const query = document.getElementById("searchInput").value.toLowerCase();
      const filtered = jobs.filter(job =>
        job.title.toLowerCase().includes(query) ||
        job.company.toLowerCase().includes(query) ||
        job.location.toLowerCase().includes(query)
      );
      renderJobs(filtered);
    }

    function applyJob(title) {
      alert(`You applied for the ${title} position!`);
    }
    renderJobs(jobs);
  </script>
</body>
</html>
