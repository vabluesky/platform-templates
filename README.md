# Platform Templates Repository

This repository contains Jinja2 templates for rendering Kubernetes manifests based on TrueFoundry application specifications.

## Directory Structure

```
platform-templates/
├── templates/
│   ├── service/          # Templates for service-type applications
│   │   ├── deployment.yaml.j2
│   │   ├── service.yaml.j2
│   │   ├── virtualservice.yaml.j2
│   │   └── hpa.yaml.j2
│   └── job/              # Templates for job-type applications
│       └── job.yaml.j2
└── README.md
```

## Template Types

### Service Templates

Used for long-running applications (web services, APIs, etc.)

- **deployment.yaml.j2**: Kubernetes Deployment manifest
- **service.yaml.j2**: Kubernetes Service manifest
- **virtualservice.yaml.j2**: Istio VirtualService for ingress routing
- **hpa.yaml.j2**: HorizontalPodAutoscaler for auto-scaling

### Job Templates

Used for one-time or batch jobs

- **job.yaml.j2**: Kubernetes Job manifest

## How It Works

1. User defines application spec in `deployment.yaml` in their application repo
2. Argo Workflow reads the spec and clones this templates repo
3. Python script renders templates using Jinja2 with values from the spec
4. Rendered manifests are deployed to Kubernetes

## Adding New Template Types

To add a new application type (e.g., `cronjob`):

1. Create directory: `templates/cronjob/`
2. Add Jinja2 templates with `.j2` extension
3. Update the Argo Workflow to support the new type

