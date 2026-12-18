<div align="center">
  <h1>End-to-End DevOps Deployment &amp; Monitoring</h1>
  <p><strong>AWS EC2 &bull; Ubuntu &bull; Nginx &bull; Docker &bull; Docker Hub &bull; Prometheus &bull; Grafana &bull; Node Exporter</strong></p>
  <p><em>Deploying a containerized personal portfolio website on AWS EC2 with full-stack observability across CPU, memory, disk, and network utilization.</em></p>
</div>

<hr />

<h2>📌 Project Overview</h2>
<p>This project implements a complete 5-phase DevOps workflow across two AWS EC2 Ubuntu instances:</p>
<ol>
  <li><strong>Application Server (<code>portfolio-server</code>)</strong>: Hosts a personal portfolio website initially deployed with Nginx, then containerized using Docker (<code>nginx:alpine</code>), pushed to Docker Hub, and exposed via a running container on port <code>8000</code> while reporting system metrics through <strong>Node Exporter</strong> on port <code>9100</code>.</li>
  <li><strong>Monitoring Server (<code>monitoring-server</code>)</strong>: Runs <strong>Prometheus</strong> (<code>:9090</code>) to scrape metrics from the application server over its private IP address, and <strong>Grafana</strong> (<code>:3000</code>) to visualize real-time infrastructure health using Dashboard ID <code>1860</code> (<em>Node Exporter Full</em>).</li>
</ol>

<hr />

<h2>🏗️ Project Architecture</h2>
<pre><code class="language-text">                        ┌───────────────────────────────────────┐
                        │               Internet                │
                        │   Browser: :80/:8000 | :9090 | :3000  │
                        └───────────────────┬───────────────────┘
                                            │
              ┌─────────────────────────────┴─────────────────────────────┐
              ▼                                                           ▼
┌───────────────────────────────┐                           ┌───────────────────────────────┐
│     EC2: portfolio-server     │                           │    EC2: monitoring-server     │
│        (Private IP)           │                           │         (Private IP)          │
│                               │                           │                               │
│  ┌─────────────────────────┐  │                           │  ┌─────────────────────────┐  │
│  │ Docker Container        │  │                           │  │ Grafana                 │  │
│  │ portfolio-container     │  │                           │  │ Dashboards on :3000     │  │
│  │ Nginx (8000 -&gt; 80)      │  │                           │  └────────────┬────────────┘  │
│  └─────────────────────────┘  │                           │               │               │
│                               │                           │               ▼               │
│  ┌─────────────────────────┐  │     Scrape :9100          │  ┌─────────────────────────┐  │
│  │ Node Exporter           │◄─┼───────────────────────────┼──┤ Prometheus              │  │
│  │ Metrics on :9100        │  │    (AWS Private IP)       │  │ Server on :9090         │  │
│  └─────────────────────────┘  │                           │  └─────────────────────────┘  │
│                               │                           │                               │
│  Ports: 22, 80, 8000, 9100    │                           │  Ports: 22, 3000, 9090        │
└───────────────┬───────────────┘                           └───────────────────────────────┘
                │
                ▼
      Docker Hub Registry
  (salmanu87/portfolio:v1)
</code></pre>

<hr />

<h2>🛠️ Tech Stack</h2>
<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Technology</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Cloud Provider</strong></td>
      <td>AWS (EC2, VPC, Security Groups, EBS)</td>
    </tr>
    <tr>
      <td><strong>Operating System</strong></td>
      <td>Ubuntu Server LTS</td>
    </tr>
    <tr>
      <td><strong>Web Server</strong></td>
      <td>Nginx (Host deployment &amp; containerized <code>nginx:alpine</code>)</td>
    </tr>
    <tr>
      <td><strong>Containerization</strong></td>
      <td>Docker Engine &amp; Dockerfile</td>
    </tr>
    <tr>
      <td><strong>Container Registry</strong></td>
      <td>Docker Hub (<code>salmanu87/portfolio:v1</code>)</td>
    </tr>
    <tr>
      <td><strong>Monitoring &amp; Scraping</strong></td>
      <td>Prometheus &amp; Node Exporter</td>
    </tr>
    <tr>
      <td><strong>Visualization</strong></td>
      <td>Grafana (Dashboard ID <code>1860</code> – <em>Node Exporter Full</em>)</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🔒 Security Group Configuration</h2>
<table>
  <thead>
    <tr>
      <th>Instance</th>
      <th align="center">Port</th>
      <th align="center">Protocol</th>
      <th>Purpose</th>
      <th>Source</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>portfolio-server</code></td>
      <td align="center"><code>22</code></td>
      <td align="center">TCP</td>
      <td>SSH Access</td>
      <td>My IP</td>
    </tr>
    <tr>
      <td><code>portfolio-server</code></td>
      <td align="center"><code>80</code></td>
      <td align="center">TCP</td>
      <td>Nginx (Phase 1)</td>
      <td>Anywhere (<code>0.0.0.0/0</code>)</td>
    </tr>
    <tr>
      <td><code>portfolio-server</code></td>
      <td align="center"><code>8000</code></td>
      <td align="center">TCP</td>
      <td>Docker Container (Phase 2)</td>
      <td>Anywhere / Permitted IP</td>
    </tr>
    <tr>
      <td><code>portfolio-server</code></td>
      <td align="center"><code>9100</code></td>
      <td align="center">TCP</td>
      <td>Node Exporter Metrics</td>
      <td><code>monitoring-server</code> Security Group ID (<code>sg-...</code>)</td>
    </tr>
    <tr>
      <td><code>monitoring-server</code></td>
      <td align="center"><code>22</code></td>
      <td align="center">TCP</td>
      <td>SSH Access</td>
      <td>My IP</td>
    </tr>
    <tr>
      <td><code>monitoring-server</code></td>
      <td align="center"><code>9090</code></td>
      <td align="center">TCP</td>
      <td>Prometheus Web UI</td>
      <td>My IP</td>
    </tr>
    <tr>
      <td><code>monitoring-server</code></td>
      <td align="center"><code>3000</code></td>
      <td align="center">TCP</td>
      <td>Grafana Web UI</td>
      <td>My IP</td>
    </tr>
  </tbody>
</table>

<blockquote>
  <p><strong>Security Note:</strong> Port <code>9100</code> on <code>portfolio-server</code> is strictly restricted to the <code>monitoring-server</code> Security Group over the AWS private network—never exposed to the public internet.</p>
</blockquote>

<hr />

<h2>🚀 Implementation Phases</h2>

<h3>Phase 1 — AWS EC2 &amp; Nginx Deployment (<code>portfolio-server</code>)</h3>
<ul>
  <li>Provisioned an Ubuntu EC2 instance named <code>portfolio-server</code> with SSH (<code>22</code>) and HTTP (<code>80</code>) enabled.</li>
  <li>Installed, started, and enabled <strong>Nginx</strong> on boot (<code>sudo systemctl enable --now nginx</code>).</li>
  <li>Deployed personal portfolio source code (<code>index.html</code>) to <code>/var/www/html/</code> and verified external browser access on port <code>80</code>.</li>
</ul>

<h3>Phase 2 — Docker Installation &amp; Containerization (<code>portfolio-server</code>)</h3>
<ul>
  <li>Stopped, disabled, and purged host <strong>Nginx</strong> (<code>sudo apt purge nginx nginx-common -y</code>).</li>
  <li>Organized application files inside <code>~/portfolio/</code>.</li>
  <li>Installed <strong>Docker Engine</strong>, added <code>ubuntu</code> to the <code>docker</code> group (<code>sudo usermod -aG docker ubuntu</code>), refreshed group membership with <code>newgrp docker</code>, and verified non-root execution with <code>docker run hello-world</code>.</li>
  <li>Created the <code>Dockerfile</code> using <code>nginx:alpine</code>:</li>
</ul>

<pre><code class="language-dockerfile">FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY index.html /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
</code></pre>

<ul>
  <li>Built the image (<code>docker build -t portfolio:v1 .</code>), tagged, and pushed it to Docker Hub (<code>salmanu87/portfolio:v1</code>).</li>
  <li>Launched the container mapped from host port <code>8000</code> to container port <code>80</code>:</li>
</ul>

<pre><code class="language-bash">docker run -d --name portfolio-container -p 8000:80 portfolio:v1
</code></pre>

<ul>
  <li>Verified external access in the browser at <code>http://&lt;PORTFOLIO_SERVER_PUBLIC_IP&gt;:8000</code>.</li>
</ul>

<h3>Phase 3 — Monitoring Server Setup (<code>monitoring-server</code>)</h3>
<ul>
  <li>Provisioned a second Ubuntu EC2 instance named <code>monitoring-server</code> (4 GB RAM, 30 GB EBS).</li>
  <li>Installed, started, and enabled <strong>Prometheus</strong> (<code>:9090</code>) and <strong>Grafana</strong> (<code>:3000</code>).</li>
  <li>Restricted inbound access on ports <code>22</code>, <code>9090</code>, and <code>3000</code> to the administrator's public IP address.</li>
</ul>

<h3>Phase 4 — Node Exporter &amp; Prometheus Scraping</h3>
<ul>
  <li>Installed and started <code>prometheus-node-exporter</code> (<code>:9100</code>) on <code>portfolio-server</code>.</li>
  <li>Added an inbound rule allowing TCP <code>9100</code> from <code>monitoring-server</code>'s Security Group ID.</li>
  <li>Configured <code>/etc/prometheus/prometheus.yml</code> on <code>monitoring-server</code> to scrape <code>portfolio-server</code>'s private IP:</li>
</ul>

<pre><code class="language-yaml">  - job_name: 'portfolio-server'
    static_configs:
      - targets: ['&lt;PORTFOLIO_SERVER_PRIVATE_IP&gt;:9100']
</code></pre>

<ul>
  <li>Validated syntax using <code>promtool check config /etc/prometheus/prometheus.yml</code>, restarted Prometheus, and verified the target status as <strong>UP</strong> along with live metrics (<code>node_cpu_seconds_total</code>, <code>node_memory_MemAvailable_bytes</code>, <code>node_filesystem_avail_bytes</code>).</li>
</ul>

<h3>Phase 5 — Grafana Dashboard &amp; Live Monitoring</h3>
<ul>
  <li>Added <strong>Prometheus</strong> (<code>http://localhost:9090</code>) as a Grafana data source and verified the API connection.</li>
  <li>Imported the <strong>Node Exporter Full</strong> dashboard (ID <strong><code>1860</code></strong>).</li>
  <li>Monitored live CPU, RAM, root filesystem/disk I/O, and network traffic metrics for <code>portfolio-server</code> using the <code>Last 5 minutes</code> window.</li>
</ul>

<hr />

<h2>📁 Repository Structure</h2>
<pre><code class="language-text">devops-deployment-monitoring/
├── Dockerfile                     # Container build definition (nginx:alpine)
├── index.html                     # Portfolio website source code
├── project screenshots/           # Step-by-step verification screenshots
└── README.md                      # Project documentation
</code></pre>

<hr />

<h2>✅ Deliverables Checklist</h2>
<ul>
  <li><input type="checkbox" checked disabled /> <code>portfolio-server</code> Ubuntu EC2 instance running</li>
  <li><input type="checkbox" checked disabled /> Portfolio website hosted using Nginx (Phase 1)</li>
  <li><input type="checkbox" checked disabled /> Host Nginx stopped, disabled, and uninstalled</li>
  <li><input type="checkbox" checked disabled /> Application files organized inside <code>~/portfolio/</code></li>
  <li><input type="checkbox" checked disabled /> Docker Engine installed &amp; configured for non-sudo use</li>
  <li><input type="checkbox" checked disabled /> <code>Dockerfile</code> created &amp; image <code>portfolio:v1</code> built</li>
  <li><input type="checkbox" checked disabled /> Image pushed to Docker Hub (<code>salmanu87/portfolio:v1</code>)</li>
  <li><input type="checkbox" checked disabled /> <code>portfolio-container</code> running &amp; accessible on port <code>8000</code></li>
  <li><input type="checkbox" checked disabled /> <code>monitoring-server</code> EC2 instance provisioned (4 GB RAM, 30 GB EBS)</li>
  <li><input type="checkbox" checked disabled /> Prometheus (<code>:9090</code>) &amp; Grafana (<code>:3000</code>) installed &amp; running</li>
  <li><input type="checkbox" checked disabled /> Node Exporter (<code>:9100</code>) installed &amp; secured via Security Group ID</li>
  <li><input type="checkbox" checked disabled /> Prometheus scraping <code>portfolio-server</code> over Private IP (<strong>UP</strong>)</li>
  <li><input type="checkbox" checked disabled /> Grafana Dashboard <code>1860</code> displaying live CPU, memory, disk &amp; network metrics</li>
</ul>

<hr />

<div align="center">
  <p><strong>Author:</strong> Muhammed Salman &bull; <strong>Docker Hub:</strong> <a href="https://hub.docker.com/u/salmanu87"><code>salmanu87</code></a> &bull; <strong>GitHub:</strong> <a href="https://github.com/iamsalmanpkty-art"><code>iamsalmanpkty-art</code></a></p>
</div>
