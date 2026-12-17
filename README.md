# AWS-CodePipeline-S3-AWS-CodeDeploy-Linux

Use this sample when creating a simple pipeline in AWS CodePipeline while following the Simple Pipeline Walkthrough tutorial.

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

My run of the AWS **CodePipeline → CodeDeploy** "simple pipeline" walkthrough: a static `index.html` is deployed to Amazon Linux EC2 instances running Apache.

### Architecture diagram

```mermaid
flowchart LR
    SRC["Source<br/>GitHub / S3 bucket"] --> CP["AWS CodePipeline"]
    CP --> CD["AWS CodeDeploy<br/>appspec.yml"]
    CD --> H1["BeforeInstall hooks<br/>install_dependencies (yum install httpd)<br/>start_server"]
    H1 --> EC2["EC2 instances (Amazon Linux)<br/>/var/www/html/index.html"]
    CD --> H2["ApplicationStop hook<br/>stop_server"]
```

### Basic workflow

1. A change to the source (GitHub or an S3 bucket) starts **CodePipeline**.
2. CodePipeline hands the revision to **CodeDeploy**.
3. CodeDeploy reads `appspec.yml`, runs the hook scripts (install Apache, start it), and copies `index.html` to `/var/www/html/` on each EC2 instance.
4. The `s3-setup-buckets.sh` and `s3-set-cache-control-max-age.sh` scripts prepare the S3 source bucket.

### Tech stack

| Part | Technologies |
|---|---|
| CI/CD | AWS CodePipeline, AWS CodeDeploy |
| Compute | Amazon EC2 (Amazon Linux), Apache `httpd` |
| Storage | Amazon S3 |
| Scripts | Bash |

No algorithms or ML models are used; this is a deployment-pipeline exercise.
<!-- ARCH-OVERVIEW:END -->
