<html>
<body>
<!--StartFragment--><html><head></head><body><p><h1> MiRT (Migration Reporting Tool)</h1></p>
<p><h2>Overview</h2>
Considering observations provided by users (e.g., messages posted on a social network) or various sensors, MiRT is an intelligent web system capable of generating in real-time an interactive map regarding migrations performed by various entities (birds, humans, robots, extraterrestrial beings) in specific contexts (season, work, political factors, calamities).</p>
<p>Migration-related events can be reported directly, with GPS information and optional metadata, through the platform or using the <strong>#mig-here</strong> hashtag on existing social web applications (Instagram, Twitter, Vimeo). The platform offers statistics and visualizations on migratory habits, covering geographical areas, climate, seasons, user comments, images, videos, etc., accessible via a SPARQL endpoint enhanced with knowledge from DBpedia and/or Wikidata.</p>
<p><em>Bonus:</em> The project includes a stream processing approach. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Bonus_stream">Stream Processing Details</a></p>
<p><h2> Requirements </h2></p>
<p><h3> Core Requirements </h3></p>
<ul>
<li>✔️ A (micro-)service-based web application using social and semantic web technologies.</li>
<li>✔️ Project proposal adoption limited to 4 teams, each with 2 members.</li>
<li>✔️ Full functionality must be demonstrated as per project specifications discussed in WADe labs.</li>
<li>✔️ Follows modern web engineering practices (documentation, TDD, modularity, etc.) with source code managed via platforms like GitHub.</li>
<li>✔️ Valid HTML5 code with schema.org and RDFa constructs.</li>
<li>✔️ Resources will have generated URLs and/or QR codes.</li>
<li>✔️ Open-source licensing under Creative Commons and relevant software licenses.</li>
</ul>
<p><h3> Advanced Requirements </h3></p>
<ul>
<li>⌛ Use of exotic programming paradigms (functional, distributed, parallel, reactive).</li>
<li>✔️ Cloud-based solutions for RDF data storage and app deployment.</li>
<li>⌛ Application of specific design patterns in architecture and knowledge modeling.</li>
<li>✔️ Creativity and social impact are evaluated.</li>
<li>✔️ Teamwork is essential, with penalties for solo projects.</li>
<li>✔️ Implementation maturity assessed via quality checklists.</li>
<li>⌛ Overall impression based on usability, performance, and further development potential.</li>
</ul>
<p><h2> Deliverables &amp; Calendar </h2></p>
<p>At the end of semester week #17, teams must deliver:</p>
<ol>
<li>✔️ A public wiki documenting the project’s progress, tagged with <code inline="">project</code>, <code inline="">infoiasi</code>, <code inline="">wade</code>, and <code inline="">web</code>.</li>
<li>✔️ General service-oriented architecture and design diagrams. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Software%20architecture%20diagrams">Architecture Diagrams</a></li>
<li>✔️ OpenAPI specification or GraphQL schema with usage examples. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/OpenAPI_Swagger">OpenAPI Documentation</a></li>
<li>✔️ Scholarly HTML technical report covering:
<ul>
<li>Internal data structures</li>
<li>API technical details (REST/GraphQL)</li>
<li>RDF knowledge models</li>
<li>External data usage (DBpedia, Wikidata)</li>
<li>User guide with case studies and demo video</li>
</ul>
</li>
<li>✔️ Fully implemented and deployed cloud-based solution. <a href="https://youtu.be/T-z76QYaOJA">Demo MIRT app</a></li>
</ol>
<p><a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Technical%20report%20%2B%20user%20guide">Technical Report &amp; User Guide</a></p>
<p><h2> 💎 Bonuses </h2></p>
<ul>
<li>✔️ SHACL for RDF validation (birds and locations)</li>
<li>⌛ Decentralized approach using Solid</li>
<li>✔️ Machine learning for LDA topic modeling (Reddit comments)</li>
<li>✔️ User experience enhancements (responsive design, user personas, color schemes)</li>
<li>⌛ Statecharts for system modeling</li>
<li>⌛ Focus on interoperability, performance, security</li>
</ul>
<p><h2> Tags </h2></p>
<ul>
<li><code inline="">project</code></li>
<li><code inline="">infoiasi</code></li>
<li><code inline="">wade</code></li>
<li><code inline="">web</code></li>
</ul>
<h2>Progress</h2>

The project is being developed in multiple phases:

### Create Repository for the Project on GitHub
   * **Completed on:** 16/10/2024
   * **Handled by:** Hriscu Alexandru-Gabriel

### Early Development of README and UI
   * **Completed on:** 06/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### UI Refinements and Interactive Map Fixes
   * **Completed on:** 22–24/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Reddit Data Collector API
   * **Completed on:** 28/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Backend Testing
   * **Completed on:** 28/01/2025
   * **Handled by:** Iațu Antonio

### Heroku Testing
   * **Completed on:** 28/01/2025
   * **Handled by:** Iațu Antonio

### Reddit Data Collector API - Stream Processing Approach
   * **Completed on:** 29/01/2025
   * Handled by: Hriscu Alexandru-Gabriel

### Multiple Tests Fuseki - Heroku
   * **Completed on:** 30/01/2025
   * **Handled by:** Iațu Antonio

### Machine Learning with LDA for Topic Modeling
   * **Completed on:** 30/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Test MongoDB - Heroku
   * **Completed on:** 30/01/2025
   * **Handled by:** Iațu Antonio

### Applying ML with LDA for Topic Modeling over Comments
   * **Completed on:** 31/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### DBpedia and Insert to Fuseki
   * **Completed on:** 31/01/2025
   * **Handled by:** Iațu Antonio

### Posts and Comments in Fuseki
   * **Completed on:** 31/01/2025
   * **Handled by:** Iațu Antonio

### Fix Functionalities of UI
   * **Completed on:** 31/01/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Make Relations and Send Them to Fuseki
   * **Completed on:** 01/02/2025
   * **Handled by:** Iațu Antonio

### Fix Aspect of UI
   * **Completed on:** 01/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Integrate LICENSE MIT and Work on README
   * **Completed on:** 01/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Endpoint for Frontend
   * **Completed on:** 02/02/2025
   * **Handled by:** Iațu Antonio

### Preparing Software Diagrams
   * **Completed on:** 02/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Preparing Personas
   * **Completed on:** 02/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Preparing User Guide
   * **Completed on:** 02-03/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel & Iațu Antonio

### Preparing Technical Report
   * **Completed on:** 02-03/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel & Iațu Antonio

### Making OpenAPI specification for the REST API (Swagger)
   * **Completed on:** 03/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Test UserMonitor cloud
   * **Completed on:** 03/02/2025
   * **Handled by:** Iațu Antonio

### Making schema.org and RDFa
   * **Completed on:** 03/02/2025
   * **Handled by:** Iațu Antonio

### Fix UI
   * **Completed on:** 03/02/2025
   * **Handled by:** Iațu Antonio

### Preparing Wiki
   * **Completed on:** 03/02/2025
   * **Handled by:** Hriscu Alexandru-Gabriel

### Making Video demonstration
   * **Completed on:** 03/02/2025
   * **Handled by:** Iațu Antonio

### Adopting SHACL to validate RDF data (birds and locations)
   * **Completed on:** 03/02/2025
   * **Handled by:** Iațu Antonio

<p><h2> Tech Stack </h2></p>
<ul>
<li><strong>Client:</strong> <a href="https://reactjs.org/">React.js</a></li>
<li><strong>Server:</strong> <a href="https://www.djangoproject.com/">Django</a></li>
<li><strong>Database:</strong> <a href="https://www.mongodb.com/products/platform/atlas-database">MongoDB</a>, <a href="https://jena.apache.org/documentation/fuseki2/">Fuseki</a>, <a href="https://cloud.google.com/compute/docs/instances">Google Cloud VM Instances</a></li>
<li><strong>DevOps:</strong> Cloud deployment (<a href="https://devcenter.heroku.com/">Heroku</a>)</li>
</ul>
<p><h2> Color Reference </h2></p>

Color | Hex
-- | --
Primary Color | #FFFFFF
Secondary Color | #491c81
Accent Color | #008000
Text Color | #491c81


<p><h2> Environment Variables </h2></p>
<ul>
<li><code inline="">API_KEY</code></li>
<li><code inline="">REDDIT_CLIENT_ID</code></li>
<li><code inline="">REDDIT_CLIENT_SECRET</code></li>
<li><code inline="">REDDIT_USER_AGENT</code></li>
<li><code inline="">MONGO_URI</code></li>
<li><code inline="">MONGO_DB_NAME</code></li>
</ul>
<p><h2> License </h2>
Distributed under the MIT License. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/blob/main/LICENSE">See LICENSE</a></p>
<p><h2> Contact </h2></p>
<ul>
<li><strong>Hriscu Alexandru-Gabriel:</strong> <a href="mailto:hriscu853@gmail.com">hriscu853@gmail.com</a></li>
<li><strong>Iațu Antonio:</strong> <a href="mailto:antonio.iatu@yahoo.com">antonio.iatu@yahoo.com</a></li>
<li><a href="https://github.com/Hriscu/Migration-Reporting-Tool">Project Repository</a></li>
</ul>
<p><h2> Acknowledgements </h2></p>
<ul>
<li><a href="https://swagger.io/">Swagger</a></li>
<li><a href="https://app.diagrams.net/">drawio</a></li>
<li><a href="https://geopy.readthedocs.io/en/stable/">geoPy</a></li>
<li><a href="https://spacy.io/">spaCy</a></li>
<li><a href="https://www.mongodb.com/docs/atlas/">MongoDB Atlas</a></li>
<li><a href="https://www.djangoproject.com/">Django</a></li>
<li><a href="https://vite.dev/guide/">Vite</a></li>
<li><a href="https://github.com/cpsievert/LDAvis">LDAvis</a></li>
<li><a href="https://praw.readthedocs.io/en/stable/">PRAW</a></li>
<li><a href="https://asyncpraw.readthedocs.io/en/stable/">Async PRAW</a></li>
<li><a href="https://devcenter.heroku.com/categories/reference">Heroku</a></li>
<li><a href="https://github.com/RDFLib/sparqlwrapper">sparqlwrapper</a></li>
<li><a href="https://cloud.google.com/compute/docs/instances/">Google Clound VM Instances</a></li>
<li><a href="https://github.com/seatgeek/fuzzywuzzy">fuzzywuzzy</a></li>
<li><a href="https://github.com/RDFLib/pySHACL">pySHACL</a></li>
<li><a href="https://jena.apache.org/documentation/javadoc.html">Fuseki</a></li>
<li><a href="https://protege.stanford.edu/software.php">Protégé</a></li>
</ul></body></html><!--EndFragment-->