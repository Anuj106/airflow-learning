# airflow-learning
A simple airflow image.
I checked the official Apache Airflow releases. As of 29 December 2026, the latest stable release is Apache Airflow 3.4.1, released on 11 December 2026.
Latest stable
Apache Airflow 3.4.1

We'll use the official Docker image, not build a custom image immediately. First, let's understand how Airflow works; then we'll build our own image and add providers.

Sources: 
Apache Airflow+1

1. Understand what we're installing
One important Airflow 3 concept: Airflow isn't just one container. It has several components.
Airflow API Server

Web UI and REST API · Port 8080

Scheduler

Schedules tasks


DAG Processor

Parses DAG files


Worker

Executes tasks


Triggerer

Handles deferrable tasks



PostgreSQL metadata database

Stores DAG runs, task states, connections and other metadata

Redis

Message broker for Celery workers


The official Docker Compose quick-start uses this multi-container architecture with CeleryExecutor. 
Airflow 3.4.1 Documentation


Important distinction for our project:

We'll have two PostgreSQL roles:
- Airflow's PostgreSQL: stores Airflow's internal metadata.
- Your existing PostgreSQL container: acts as a database that Airflow DAGs connect to and execute SQL against.
They are separate databases, even though both use PostgreSQL.
2. Create your new Git repository
Create a new empty GitHub repository, for example:

airflow-learning

Then open Ubuntu (WSL 2).
mkdir -p ~/projects
cd ~/projects

git clone https://github.com/<your-username>/airflow-learning.git

cd airflow-learning


If you haven't created the GitHub repository yet, create it first, then clone it.

Our initial folder structure will be:
airflow-learning/
├── docker-compose.yaml
├── .env
├── .gitignore
├── dags/
├── logs/
├── plugins/
└── config/


3. Download the official Airflow 3.4.1 Docker Compose file
Run this from your repository directory:
curl -LfO \
  'https://airflow.apache.org/docs/apache-airflow/3.4.1/docker-compose.yaml'


This downloads the official Compose configuration.

It defines the Airflow components, PostgreSQL metadata database and Redis broker.

You can inspect it:
cat docker-compose.yaml


Don't worry if the file looks large. We'll understand it section by section as we progress.

Official reference: Airflow 3.4.1 Docker Compose installation guide.
4. Create the required directories
mkdir -p dags logs plugins config


These directories have different purposes:
Directory	Purpose
dags	Your Python DAG files
logs	Task execution logs
plugins	Custom Airflow plugins
config	Airflow configuration customizations
5. Create your .env file
Since you're using WSL 2, run:
echo "AIRFLOW_UID=$(id -u)" > .env


Check it:
cat .env


It should contain something like:
AIRFLOW_UID=1000


This helps Airflow create files with appropriate ownership when using mounted directories.
6. Create .gitignore
We don't want logs, generated configuration or local environment settings committed to Git.
cat > .gitignore <<'EOF'
.env
logs/
config/airflow.cfg
__pycache__/
*.pyc
.DS_Store
EOF


Keep your DAGs and intentional plugin/configuration source files in Git.
7. Initialize Airflow
Before starting everything, initialize Airflow's metadata database.

Run:
docker compose up airflow-init


This step:
- Initializes the metadata database.
- Runs database migrations.
- Creates the initial Airflow administrator account.
Wait until initialization completes successfully.

You should see the initialization container exit with code 0.
8. Start Airflow
Now run:
docker compose up -d


This starts the Airflow services in the background.

Check:
docker compose ps


You should see services such as:
- airflow-apiserver
- airflow-scheduler
- airflow-dag-processor
- airflow-worker
- airflow-triggerer
- postgres
- redis
The exact container names may differ slightly.
9. Access the Airflow UI
Airflow Web UI
Local

localhost:8080
Open Airflow Initial login

Username: airflow

Password: airflow

These are the default credentials in the official quick-start configuration. Change them before using anything beyond a local learning environment.

10. Useful commands
Task	Command
Start	docker compose up -d
Stop	docker compose stop
Restart	docker compose restart
View containers	docker compose ps
View all logs	docker compose logs -f
Scheduler logs	docker compose logs -f airflow-scheduler
Stop and remove containers	docker compose down
Avoid docker compose down -v unless you deliberately want to delete the metadata database and other Compose-managed volumes.
11. Check Docker resources
Airflow needs more resources than our PostgreSQL container.

The official documentation recommends at least 4 GB of memory, with 8 GB preferable. 
Airflow 3.4.1 Documentation


In Docker Desktop:
- Settings → Resources
- Ensure sufficient memory is allocated.
- Keep enough memory available for Windows itself.
12. Commit your Airflow setup to Git
Once everything works:
git add .
git commit -m "Initialize Apache Airflow 3.4.1 using Docker Compose"
git push


What we'll build next
I suggest following this sequence rather than installing everything at once.
1. Install Airflow 3.4.1
   
   Get the official Docker Compose environment running.
2. Understand Airflow internals
   
   API server, scheduler, DAG processor, executor, worker, triggerer and metadata database.
3. Build a custom Airflow image
   
   Start from apache/airflow:3.4.1, install providers and understand every Dockerfile instruction.
4. Connect your existing PostgreSQL container
   
   Use a shared Docker network and create an Airflow connection.
5. Build your first DAG
   
   Pass SQL to an Airflow SQL operator and retrieve the query result.
6. Add MinIO and Vault
   
   Create S3 workflows and retrieve credentials securely.
One architectural decision: We'll initially keep the official Airflow Compose setup's PostgreSQL and Redis in the Airflow repository. Your existing PostgreSQL project will remain separate. Later, we'll connect the two projects through a shared Docker network.

Start with steps 2–9. Once Airflow opens in your browser, we'll examine the Compose file and understand exactly why each container exists before writing our first DAG.