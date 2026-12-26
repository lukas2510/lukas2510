# Lukas Häußler

Graduate student in **Informatics** at the Technical University of Munich,
currently on an exchange year at UPC Barcelona

Software engineer at Radical Dot, building the company's experiment-data
platform. Co-first author of an empirical study on flaky tests with BMW and
the University of Passau.

Based in Barcelona and Munich ·
[Website](https://lukas2510.github.io) ·
[LinkedIn](https://www.linkedin.com/in/lukas-haeussler/)

---

## Selected work

### [Recommenditos: used-car prices as an ML system in production](https://github.com/lukas2510/car-price-mlops)

Team project of five at UPC that trains a LightGBM price model on 118,382
listings and serves it as a versioned FastAPI service with a calibrated price
range. My work covered the repository and MLflow setup, CI and quality
assurance, and almost all of the code. Includes drift monitoring, retraining
and the one criterion the model misses (cars older than 20 years).

**Python · LightGBM · FastAPI · DVC · MLflow · Prometheus · Grafana**

### [Artwork classification with CNNs trained from scratch](https://github.com/lukas2510/pytorch-artwork-classification)

Two CNNs, designed and trained without pretrained weights, that classify
museum artworks into 29 materials and techniques. The residual network reaches
85.4% mean per-class accuracy, on par with the best published
ImageNet-pretrained model for this dataset (85.1%). Built with a fellow student
at UPC; the test split was evaluated exactly once per model.

**Python · PyTorch · SLURM · NVIDIA H100**

### [Runtime admission control for Docker containers](https://github.com/lukas2510/docker-admission-control)

Bachelor's thesis at Siemens. A proxy between dockerd and containerd turns
every container creation into an admission request that OPA policies decide,
the way Kubernetes admission control does. Of 39 insecure configurations it
blocks all 20 whose settings the proxy translates; 12 of the other 19 get
through, and the thesis explains why.

**OPA/Rego · Docker · containerd · Terraform · Ansible**

---

## Technical focus

- **Software and data:** Python (FastAPI), TypeScript (Next.js), PostgreSQL, C# (.NET)
- **Machine learning:** PyTorch, LightGBM, MLflow, DVC
- **Cloud and tools:** Kubernetes, Helm, Docker, CI/CD, Claude Code, MCP
