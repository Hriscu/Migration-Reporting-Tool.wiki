<html>
<body>
<!--StartFragment--><html><head></head><body><p> <h1>MiRT (Migration Reporting Tool)</h1></p>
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
<li>⌛ Follows modern web engineering practices (documentation, TDD, modularity, etc.) with source code managed via platforms like GitHub.</li>
<li>⌛ Valid HTML5 code with schema.org and RDFa constructs.</li>
<li>✔️ Resources will have generated URLs and/or QR codes.</li>
<li>✔️ Open-source licensing under Creative Commons and relevant software licenses.</li>
</ul>
<p><h3> Advanced Requirements </h3></p>
<ul>
<li>⌛ Use of exotic programming paradigms (functional, distributed, parallel, reactive).</li>
<li>⌛ Cloud-based solutions for RDF data storage and app deployment.</li>
<li>⌛ Application of specific design patterns in architecture and knowledge modeling.</li>
<li>✔️ Creativity and social impact are evaluated.</li>
<li>✔️ Teamwork is essential, with penalties for solo projects.</li>
<li>✔️ Implementation maturity assessed via quality checklists.</li>
<li>⌛ Overall impression based on usability, performance, and further development potential.</li>
</ul>
<p><h2> Deliverables &amp; Calendar </h2></p>
<p>At the end of semester week #17, teams must deliver:</p>
<ol>
<li>⌛ A public wiki documenting the project’s progress, tagged with <code inline="">project</code>, <code inline="">infoiasi</code>, <code inline="">wade</code>, and <code inline="">web</code>.</li>
<li>✔️ General service-oriented architecture and design diagrams. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Software%20architecture%20diagrams">Architecture Diagrams</a></li>
<li>✔️ OpenAPI specification or GraphQL schema with usage examples. <a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/OpenAPI_Swagger">OpenAPI Documentation</a></li>
<li>⌛ Scholarly HTML technical report covering:
<ul>
<li>Internal data structures</li>
<li>API technical details (REST/GraphQL)</li>
<li>RDF knowledge models</li>
<li>External data usage (DBpedia, Wikidata)</li>
<li>User guide with case studies and demo video</li>
</ul>
</li>
<li>⌛ Fully implemented and deployed cloud-based solution.</li>
</ol>
<p><a href="https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Technical%20report%20%2B%20user%20guide">Technical Report &amp; User Guide</a></p>
<p><h2> 💎 Bonuses </h2></p>
<ul>
<li>⌛ SHACL for RDF validation</li>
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
<p><h2> Progress </h2>
Documented in milestones with completion dates and responsible team members.</p>
<p><h2> Tech Stack </h2></p>
<ul>
<li><strong>Client:</strong> <a href="https://reactjs.org/">React.js</a></li>
<li><strong>Server:</strong> <a href="https://www.djangoproject.com/">Django</a></li>
<li><strong>Database:</strong> <a href="https://www.mongodb.com/products/platform/atlas-database">MongoDB</a></li>
<li><strong>DevOps:</strong> Cloud deployment (Heroku)</li>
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
</ul></body></html><!--EndFragment-->
</body>
</html>= MiRT (Migration Reporting Tool) =

<h2> Overview </h2>
Considering observations provided by users (e.g., messages posted on a social network) or various sensors, MiRT is an intelligent web system capable of generating in real-time an interactive map regarding migrations performed by various entities (birds, humans, robots, extraterrestrial beings) in specific contexts (season, work, political factors, calamities).

Migration-related events can be reported directly, with GPS information and optional metadata, through the platform or using the **#mig-here** hashtag on existing social web applications (Instagram, Twitter, Vimeo). The platform offers statistics and visualizations on migratory habits, covering geographical areas, climate, seasons, user comments, images, videos, etc., accessible via a SPARQL endpoint enhanced with knowledge from DBpedia and/or Wikidata.

*Bonus:* The project includes a stream processing approach. [[Stream Processing Details](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Bonus_stream)](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Bonus_stream)

<h2> Requirements </h2>

<h3> Core Requirements </h3>
* ✔️ A (micro-)service-based web application using social and semantic web technologies.
* ✔️ Project proposal adoption limited to 4 teams, each with 2 members.
* ✔️ Full functionality must be demonstrated as per project specifications discussed in WADe labs.
* ⌛ Follows modern web engineering practices (documentation, TDD, modularity, etc.) with source code managed via platforms like GitHub.
* ⌛ Valid HTML5 code with schema.org and RDFa constructs.
* ✔️ Resources will have generated URLs and/or QR codes.
* ✔️ Open-source licensing under Creative Commons and relevant software licenses.

<h3> Advanced Requirements </h3>
* ⌛ Use of exotic programming paradigms (functional, distributed, parallel, reactive).
* ⌛ Cloud-based solutions for RDF data storage and app deployment.
* ⌛ Application of specific design patterns in architecture and knowledge modeling.
* ✔️ Creativity and social impact are evaluated.
* ✔️ Teamwork is essential, with penalties for solo projects.
* ✔️ Implementation maturity assessed via quality checklists.
* ⌛ Overall impression based on usability, performance, and further development potential.

<h2> Deliverables & Calendar </h2>

At the end of semester week #17, teams must deliver:

1. ⌛ A public wiki documenting the project’s progress, tagged with `project`, `infoiasi`, `wade`, and `web`.
2. ✔️ General service-oriented architecture and design diagrams. [[Architecture Diagrams](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Software%20architecture%20diagrams)](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Software%20architecture%20diagrams)
3. ✔️ OpenAPI specification or GraphQL schema with usage examples. [[OpenAPI Documentation](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/OpenAPI_Swagger)](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/OpenAPI_Swagger)
4. ⌛ Scholarly HTML technical report covering:
   * Internal data structures
   * API technical details (REST/GraphQL)
   * RDF knowledge models
   * External data usage (DBpedia, Wikidata)
   * User guide with case studies and demo video
5. ⌛ Fully implemented and deployed cloud-based solution.

[[Technical Report & User Guide](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Technical%20report%20%2B%20user%20guide)](https://github.com/Hriscu/Migration-Reporting-Tool/tree/main/docs/Technical%20report%20%2B%20user%20guide)

<h2> 💎 Bonuses </h2>
* ⌛ SHACL for RDF validation
* ⌛ Decentralized approach using Solid
* ✔️ Machine learning for LDA topic modeling (Reddit comments)
* ✔️ User experience enhancements (responsive design, user personas, color schemes)
* ⌛ Statecharts for system modeling
* ⌛ Focus on interoperability, performance, security

<h2> Tags </h2>
* `project`
* `infoiasi`
* `wade`
* `web`

<h2> Progress </h2>
Documented in milestones with completion dates and responsible team members.

<h2> Tech Stack </h2>
* **Client:** [[React.js](https://reactjs.org/)](https://reactjs.org)
* **Server:** [[Django](https://www.djangoproject.com/)](https://www.djangoproject.com/)
* **Database:** [[MongoDB](https://www.mongodb.com/products/platform/atlas-database)](https://www.mongodb.com/products/platform/atlas-database)
* **DevOps:** Cloud deployment (Heroku)

<h2> Color Reference </h2>
| Color             | Hex      |
|-------------------|----------|
| Primary Color     | #FFFFFF  |
| Secondary Color   | #491c81  |
| Accent Color      | #008000  |
| Text Color        | #491c81  |

</h2> Environment Variables </h2>
* `API_KEY`
* `REDDIT_CLIENT_ID`
* `REDDIT_CLIENT_SECRET`
* `REDDIT_USER_AGENT`
* `MONGO_URI`
* `MONGO_DB_NAME`

<h2> License </h2>
Distributed under the MIT License. [[See LICENSE](https://github.com/Hriscu/Migration-Reporting-Tool/blob/main/LICENSE)](https://github.com/Hriscu/Migration-Reporting-Tool/blob/main/LICENSE)

<h2> Contact </h2>
* **Hriscu Alexandru-Gabriel:** [hriscu853@gmail.com](mailto:hriscu853@gmail.com)
* **Iațu Antonio:** [antonio.iatu@yahoo.com](mailto:antonio.iatu@yahoo.com)
* [[Project Repository](https://github.com/Hriscu/Migration-Reporting-Tool)](https://github.com/Hriscu/Migration-Reporting-Tool)

<h2> Acknowledgements </h2>
* [[Swagger](https://swagger.io/)](https://swagger.io/)
* [[drawio](https://app.diagrams.net/)](https://app.diagrams.net/)
* [[geoPy](https://geopy.readthedocs.io/en/stable/)](https://geopy.readthedocs.io/en/stable/)
* [[spaCy](https://spacy.io/)](https://spacy.io/)
* [[MongoDB Atlas](https://www.mongodb.com/docs/atlas/)](https://www.mongodb.com/docs/atlas/)
* [[Django](https://www.djangoproject.com/)](https://www.djangoproject.com/)
* [[Vite](https://vite.dev/guide/)](https://vite.dev/guide/)
* [[LDAvis](https://github.com/cpsievert/LDAvis)](https://github.com/cpsievert/LDAvis)
* [[PRAW](https://praw.readthedocs.io/en/stable/)](https://praw.readthedocs.io/en/stable/)
* [[Async PRAW](https://asyncpraw.readthedocs.io/en/stable/)](https://asyncpraw.readthedocs.io/en/stable/)