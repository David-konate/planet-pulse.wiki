<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>PlanetPulse — Architecture and Naming Conventions</span></h1><h2><span>1. Architecture Overview</span></h2><p><span>PlanetPulse is organized into three main parts: the frontend, the backend, and the database. Each part has a specific responsibility to ensure separation of concerns, maintainability, and scalability.</span></p><h3><span>1.1 Project Structure</span></h3><pre><code><span>planetpulse/
├── backend/
├── database/
├── frontend/
├── README.md
└── .gitignore</span></code></pre><ul><li><p><strong><span>Frontend:</span></strong><span> Displays the user interface and handles user interactions.</span></p></li><li><p><strong><span>Backend:</span></strong><span> Processes requests, applies business rules, and exposes the REST API.</span></p></li><li><p><strong><span>Database:</span></strong><span> Stores and manages application data.</span></p></li></ul><h2><span>2. Frontend Architecture</span></h2><p><span>The frontend is developed using native JavaScript, JavaScript modules, Web Components, HTML, CSS, and Bootstrap.</span></p><p><span>It follows a Multi-Page Application (MPA) approach, with separate HTML pages for different screens.</span></p><pre><code><span>frontend/
├── index.html
├── pages/
│   ├── countries-page.html
│   ├── countries-page.js
│   └── ...
├── js/
│   ├── components/
│   │   └── NavBar.js
│   └── services/
│       └── countries-services.js
├── css/
└── assets/</span></code></pre><h3><span>Responsibilities</span></h3><ul><li><p><strong><span>pages/:</span></strong><span> Contains the HTML pages and their associated JavaScript logic.</span></p></li><li><p><strong><span>js/components/:</span></strong><span> Contains reusable interface components implemented with Web Components.</span></p></li><li><p><strong><span>js/services/:</span></strong><span> Handles communication with the backend API using </span><code><span>fetch()</span></code><span>.</span></p></li><li><p><strong><span>css/:</span></strong><span> Contains application-specific styles, in addition to Bootstrap.</span></p></li><li><p><strong><span>assets/:</span></strong><span> Stores static resources such as images, logos, and icons.</span></p></li></ul><h2><span>3. Backend Architecture</span></h2><p><span>The backend uses Java, Spring Boot, and Maven. The application follows a layered architecture organized by business domain.</span></p><pre><code><span>backend/src/main/java/com/planetpulse/
├── PlanetPulseApplication.java
├── country/
│   ├── Country.java
│   ├── CountryController.java
│   ├── CountryService.java
│   ├── CountryRepository.java
│   └── dto/
├── note/
├── indicator/
├── target/
├── report/
└── common/</span></code></pre><h3><span>3.1 Application Entry Point</span></h3><p><code><span>PlanetPulseApplication.java</span></code><span> is the main entry point of the Spring Boot application.</span></p><h3><span>3.2 Domain Packages</span></h3><p><span>Each domain has its own package to group related classes and responsibilities.</span></p><ul><li><p><strong><span>country/:</span></strong><span> Manages country-related operations.</span></p></li><li><p><strong><span>note/:</span></strong><span> Manages environmental monitoring notes.</span></p></li><li><p><strong><span>indicator/:</span></strong><span> Handles environmental indicators.</span></p></li><li><p><strong><span>target/:</span></strong><span> Manages environmental targets.</span></p></li><li><p><strong><span>report/:</span></strong><span> Handles report generation, including integration with an AI service.</span></p></li><li><p><strong><span>common/:</span></strong><span> Contains shared components, such as custom exceptions and global error handling.</span></p></li></ul><h3><span>3.3 Backend Layers</span></h3><p><span>Within each domain, classes are organized according to their responsibilities.</span></p>
Layer | Responsibility | Example
-- | -- | --
Controller | Receives HTTP requests and returns HTTP responses | CountryController
Service | Implements business logic | CountryService
Repository | Handles data access | CountryRepository
Entity / Model | Represents domain data | Country
DTO | Transfers data between application layers or through the API | CountryDTO

<p><span>Database naming must remain consistent with the existing schema and its constraints.</span></p><h3><span>5.6 Directory and File Names</span></h3><ul><li><p><span>Use lowercase names for directories.</span></p></li><li><p><span>Use descriptive names based on the feature or technical responsibility.</span></p></li><li><p><span>Use </span><code><span>kebab-case</span></code><span> for frontend files and page names.</span></p></li><li><p><span>Use the standard Java package structure for backend code.</span></p></li><li><p><span>Keep database scripts grouped by domain or shared responsibility.</span></p></li></ul><h3><span>5.7 API Routes</span></h3><p><span>All backend REST API routes must use the </span><code><span>/api/</span></code><span> prefix.</span></p><p><span>The prefix must be defined at the controller level using Spring Boot's </span><code><span>@RequestMapping</span></code><span> annotation. Method-level mappings such as </span><code><span>@GetMapping</span></code><span>, </span><code><span>@PostMapping</span></code><span>, </span><code><span>@PutMapping</span></code><span>, and </span><code><span>@DeleteMapping</span></code><span> define the remaining path.</span></p><p><strong><span>Rules:</span></strong></p><ul><li><p><span>All backend API routes must start with </span><code><span>/api/</span></code><span>.</span></p></li><li><p><span>Define the common prefix at the controller level whenever possible.</span></p></li><li><p><span>Do not repeat </span><code><span>/api/</span></code><span> in method-level mappings when it is already defined at the controller level.</span></p></li><li><p><span>Use clear and descriptive resource names in endpoint paths.</span></p></li><li><p><span>Keep route naming consistent across all controllers.</span></p></li></ul><p><strong><span>Example:</span></strong></p><pre><code><span>@RestController
@RequestMapping("/api/targets")
public class TargetController {

    @GetMapping
    public ResponseEntity&lt;?&gt; getAllTargets() {
        // ...
    }

    @GetMapping("/{id}")
    public ResponseEntity&lt;?&gt; getTargetById(@PathVariable Long id) {
        // ...
    }
}</span></code></pre><p><span>The resulting endpoints are:</span></p><ul><li><p><code><span>GET /api/targets</span></code></p></li><li><p><code><span>GET /api/targets/{id}</span></code></p></li></ul><p><span>The </span><code><span>/api/</span></code><span> prefix is inherited from the controller mapping. Method-level mappings define only the additional path.</span></p><h2><span>6. Design Principles</span></h2><p><span>PlanetPulse follows these architectural principles:</span></p><ul><li><p><strong><span>Separation of concerns:</span></strong><span> Each layer has a clearly defined responsibility.</span></p></li><li><p><strong><span>Modularity:</span></strong><span> Features are grouped into domain-specific packages.</span></p></li><li><p><strong><span>Reusability:</span></strong><span> Shared frontend components and backend utilities should be reused when appropriate.</span></p></li><li><p><strong><span>Maintainability:</span></strong><span> Consistent structure and naming make the code easier to understand and modify.</span></p></li><li><p><strong><span>Security:</span></strong><span> Credentials and sensitive configuration must not be committed to the repository.</span></p></li><li><p><strong><span>Consistency:</span></strong><span> All contributors should follow the same architectural and naming conventions.</span></p></li></ul><h2><span>7. Team Agreement</span></h2><p><span>All contributors should follow the architecture and naming conventions documented on this page.</span></p><p><span>Any proposed changes to the project structure or naming rules should be discussed and agreed upon by the team before being applied consistently across the codebase.</span></p></body></html><!--EndFragment-->
</body>
</html>