<html><head></head><body><h1>Docker and Architecture</h1>
<p>How our subsystem runs, in development and in Docker. Full team guide (PDF): <strong>Docker-and-Backend-Guide.pdf</strong></p>
<h2>Run it</h2>
<pre><code class="language-bash">docker compose up --build     # first build: 5–10 min, wait for "Started EventsResourcesApplication"
# open http://localhost:8080  (page + API on the same port)
docker compose down           # stop (keeps data)
docker compose down -v        # stop and wipe the database (after a schema.sql change)
</code></pre>
<p>Day-to-day coding is unchanged: <code>npm run dev</code> (frontend) and <code>./mvnw spring-boot:run</code> (backend).</p>
<h2>Development vs. Docker</h2>
<pre><code class="language-mermaid">flowchart LR
  subgraph DEV["Development"]
    B1[Browser] --&gt;|/api/events| V["Vite :5173&lt;br/&gt;React page + proxy"]
    V --&gt;|/events| S1["Spring Boot :8080"]
    S1 --&gt; P1[("PostgreSQL&lt;br/&gt;localhost:5432")]
  end
</code></pre>
<pre><code class="language-mermaid">flowchart LR
  B2[Browser] --&gt;|"/events  (port 8080)"| A
  subgraph NET["docker compose network"]
    A["container: app&lt;br/&gt;Spring Boot serves&lt;br/&gt;/ = React page&lt;br/&gt;/events = API"] --&gt;|db:5432| D[("container: db&lt;br/&gt;PostgreSQL 17")]
  end
</code></pre>
<ul>
<li><strong>Dev:</strong> Vite's proxy forwards <code>/api/...</code> to Spring Boot, so <code>BASE_URL</code> in <code>eventsApi.js</code> is <code>"/api"</code>.</li>
<li><strong>Docker:</strong> no Vite. Spring Boot serves the page and the API, so <code>BASE_URL</code> is <code>""</code>.</li>
<li>Inside Docker the backend reaches the database by its service name, <code>db</code>, not <code>localhost</code>.</li>
</ul>
<h2>How the image is built</h2>
<pre><code class="language-mermaid">flowchart LR
  F["1. frontend&lt;br/&gt;node:22&lt;br/&gt;npm ci, npm run build"] --&gt;|dist/| BK["2. backend&lt;br/&gt;temurin 17 JDK&lt;br/&gt;dist → static/, mvnw package"]
  BK --&gt;|app.jar| R["3. final image&lt;br/&gt;temurin 17 JRE&lt;br/&gt;java -jar app.jar :8080"]
</code></pre>
<p>Only stage 3 is kept, so the final image has no Node, Maven or source code.</p>
<h2>Backend layers</h2>
<pre><code class="language-mermaid">flowchart TD
  REQ[HTTP request] --&gt; AI["AuthInterceptor&lt;br/&gt;token check → 401 / 403"]
  AI --&gt; C["Controller&lt;br/&gt;reads URL, returns JSON"]
  C --&gt; SV["Service&lt;br/&gt;rules and validation"]
  SV --&gt; RP["Repository&lt;br/&gt;SQL with JdbcTemplate"]
  RP --&gt; DB[("PostgreSQL&lt;br/&gt;schema.sql, data.sql")]
  EH["ErrorHandler&lt;br/&gt;any error → {error, code, detail}"]
</code></pre>

Layer | File | Like in React
-- | -- | --
AuthInterceptor | common/AuthInterceptor.java | a route guard
Controller | controller/EventController.java | a page that wires things together
Service | service/EventService.java | form validation
Repository | repository/EventRepository.java | eventsApi.js: the one place that talks to the outside
Model | model/Event.java | the event object your form builds
ErrorHandler | common/ErrorHandler.java | the catch that shows an error message


<h2>Ports</h2>
<p><code>"8080:8080"</code> in <code>docker-compose.yml</code> means <em>laptop port : container port</em>. If 8080 is busy on your laptop, change only the <strong>left</strong> number.</p></body></html>