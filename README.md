# projectdashbord
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project Dashboard</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .dashboard-container { margin-top: 50px; margin-bottom: 50px; }
        .loader { display: none; }
        .status-badge { font-size: 0.85rem; }
    </style>
</head>
<body>

<div class="container dashboard-container">
    <h2 class="mb-4 text-center">Project Dashboard</h2>

    <div class="row g-3 mb-4">
        <div class="col-md-6">
            <input type="text" id="searchInput" class="form-control" placeholder="Search by project name...">
        </div>
        <div class="col-md-4">
            <select id="statusFilter" class="form-select">
                <option value="All">All Statuses</option>
                <option value="Completed">Completed</option>
                <option value="Pending">Pending</option>
            </select>
        </div>
        <div class="col-md-2 d-grid">
            <button id="resetBtn" class="btn btn-secondary">Reset</button>
        </div>
    </div>

    <div id="loading" class="text-center my-5">
        <div class="spinner-border text-primary" role="status">
            <span class="visually-hidden">Loading...</span>
        </div>
        <p>Fetching projects...</p>
    </div>

    <div class="table-responsive bg-white shadow-sm rounded">
        <table class="table table-hover mb-0">
            <thead class="table-dark">
                <tr>
                    <th>ID</th>
                    <th>Project Name</th>
                    <th>Description</th>
                    <th>Status</th>
                </tr>
            </thead>
            <tbody id="projectTableBody">
                </tbody>
        </table>
    </div>

    <div id="noData" class="alert alert-warning mt-3 d-none text-center">
        No projects found matching your criteria.
    </div>

    <nav class="mt-4">
        <ul class="pagination justify-content-center" id="paginationControls">
            </ul>
    </nav>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

<script>
    const API_URL = 'https://674e84f1635bad45618eebc1.mockapi.io/api/v1/projects';
    
    let allProjects = [];
    let filteredProjects = [];
    let currentPage = 1;
    const recordsPerPage = 5;

    // DOM Elements
    const tableBody = document.getElementById('projectTableBody');
    const searchInput = document.getElementById('searchInput');
    const statusFilter = document.getElementById('statusFilter');
    const loadingDiv = document.getElementById('loading');
    const noDataDiv = document.getElementById('noData');
    const paginationUl = document.getElementById('paginationControls');
    const resetBtn = document.getElementById('resetBtn');

    // 1. Fetch Data from API
    async function fetchProjects() {
        showLoader(true);
        try {
            const response = await fetch(API_URL);
            if (!response.ok) throw new Error('Network response was not ok');
            allProjects = await response.json();
            filteredProjects = [...allProjects];
            renderDashboard();
        } catch (error) {
            console.error('Fetch error:', error);
            tableBody.innerHTML = `<tr><td colspan="4" class="text-center text-danger">Error loading data. Please try again later.</td></tr>`;
        } finally {
            showLoader(false);
        }
    }

    // 2. Filter & Search Logic
    function applyFilters() {
        const searchTerm = searchInput.value.toLowerCase();
        const selectedStatus = statusFilter.value;

        filteredProjects = allProjects.filter(project => {
            const matchesSearch = project.projectName.toLowerCase().includes(searchTerm);
            const matchesStatus = (selectedStatus === 'All') || (project.status === selectedStatus);
            return matchesSearch && matchesStatus;
        });

        currentPage = 1; // Reset to first page on search/filter
        renderDashboard();
    }

    // 3. Render Table and Pagination
    function renderDashboard() {
        tableBody.innerHTML = '';
        
        // Handle Empty State
        if (filteredProjects.length === 0) {
            noDataDiv.classList.remove('d-none');
            paginationUl.innerHTML = '';
            return;
        } else {
            noDataDiv.classList.add('d-none');
        }

        // Pagination Logic
        const startIndex = (currentPage - 1) * recordsPerPage;
        const endIndex = startIndex + recordsPerPage;
        const paginatedItems = filteredProjects.slice(startIndex, endIndex);

        paginatedItems.forEach(project => {
            const statusClass = project.status === 'Completed' ? 'bg-success' : 'bg-warning text-dark';
            const row = `
                <tr>
                    <td>${project.id}</td>
                    <td class="fw-bold">${project.projectName}</td>
                    <td>${project.description}</td>
                    <td><span class="badge rounded-pill ${statusClass} status-badge">${project.status}</span></td>
                </tr>
            `;
            tableBody.innerHTML += row;
        });

        renderPaginationControls();
    }

    function renderPaginationControls() {
        paginationUl.innerHTML = '';
        const totalPages = Math.ceil(filteredProjects.length / recordsPerPage);

        if (totalPages <= 1) return;

        for (let i = 1; i <= totalPages; i++) {
            const li = document.createElement('li');
            li.className = `page-item ${currentPage === i ? 'active' : ''}`;
            li.innerHTML = `<a class="page-link" href="#">${i}</a>`;
            li.addEventListener('click', (e) => {
                e.preventDefault();
                currentPage = i;
                renderDashboard();
            });
            paginationUl.appendChild(li);
        }
    }

    // Utility Functions
    function showLoader(show) {
        loadingDiv.style.display = show ? 'block' : 'none';
    }

    // Event Listeners
    searchInput.addEventListener('input', applyFilters);
    statusFilter.addEventListener('change', applyFilters);
    
    resetBtn.addEventListener('click', () => {
        searchInput.value = '';
        statusFilter.value = 'All';
        applyFilters();
    });

    // Initialize
    fetchProjects();
</script>

</body>
</html>
