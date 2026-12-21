# Choosing a Compute Backend

Several stages of the toolchain can run on more than one AWS compute service. This guide explains when to pick each one.

---

## The Options

| Backend | Best for | Limits |
|---------|----------|--------|
| [**AWS Deadline Cloud**](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/what-is-deadline-cloud.html) | Pipelines that split into independent tasks: data generation, evaluation matrices, single-node fine-tuning. One job holds many steps and tasks, and you can requeue a failed task without rerunning the job. | No tightly coupled multi-node training and no EFA. Each task runs on one worker. |
| [**AWS Batch**](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html) | Container jobs on an EC2 fleet you control. [Multi-node parallel](https://docs.aws.amazon.com/batch/latest/userguide/multi-node-parallel-jobs.html) jobs with [EFA](https://docs.aws.amazon.com/batch/latest/userguide/efa.html) for distributed training. Reuses existing ECS images. | Needs a VPC, a compute environment and a job queue. Job dependencies order the steps of a pipeline, but your code passes data between them. |
| [**Amazon SageMaker**](https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-training.html) | Managed training jobs with no infrastructure to keep. Pairs with the [model registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) for checkpoint promotion. | One training job per run. Sweeps and evaluation matrices become many jobs. |
| [**Amazon EKS**](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) / **OSMO** | Teams that already run Kubernetes. Long-running services (inference servers, Cosmos endpoints). OSMO's multi-cluster workflows across cloud, lab and edge. | The most to operate: a cluster, node groups, GPU operators. |

---

## By Workload

| Workload in this repo | Deadline Cloud | AWS Batch | SageMaker | EKS / OSMO |
|-----------------------|----------------|-----------|-----------|------------|
| Synthetic data generation, headless Isaac Sim | ✅ One task per scene or seed | ✅ Array jobs | ➖ | ✅ |
| Imitation-learning fine-tune (GR00T, single node) | ✅ | ✅ | ✅ | ✅ |
| RL training, multi-node with EFA | ❌ | ✅* | ✅* | ✅* |
| RL sweeps, single node per run | ✅* One task per sweep point | ✅ | ➖ One job per point | ✅ |
| Evaluation matrix (checkpoint × environment × seed) | ✅* One job, one task per cell | ✅ Array jobs | ➖ One job per cell | ✅ |
| Cosmos generation per clip | ✅* One task per clip | ✅ | ➖ | ✅ Also for long-running endpoints |
| End-to-end pipeline (capture to evaluated policy) | ✅ Steps with dependencies in one job | ➖ Job dependencies, with your own data passing | ➖ With SageMaker Pipelines | ✅ With OSMO |

✅ good fit · ➖ works with extra glue · ❌ not supported · \* supported, not validated in this repo

---

## Deadline Cloud in Practice

- **Jobs:** a job is a [job bundle](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/build-job-bundle.html): an [Open Job Description](https://github.com/OpenJobDescription/openjd-specifications) template plus its scripts. Steps declare dependencies, and parameter ranges expand a step into tasks.
- **Software:** by default, a queue environment installs [conda packages](https://docs.aws.amazon.com/deadline-cloud/latest/developerguide/provide-applications.html) for each job. To run tasks in a container instead, use a Docker queue environment, as [SimFoundry](../simfoundry-on-aws/queue_environments/docker_bedrock.yaml) does.
- **Fleets:** [service-managed fleets](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/smf-manage.html) (SMF) are GPU instances that AWS provisions and scales. [Customer-managed fleets](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/manage-cmf.html) (CMF) run the worker agent on hosts you own, including on-premises machines.
- **Monitoring:** the [Deadline Cloud monitor](https://docs.aws.amazon.com/deadline-cloud/latest/userguide/working-with-deadline-monitor.html) shows each task's status, logs and retries.
- **Examples:** [Quest 3 to policy](../physical-ai-on-aws-deadline-cloud/) (16 steps, conda), [GR00T fine-tuning](../isaac-gr00t-on-aws/README.md#run-on-aws-deadline-cloud) (one task, conda) and [SimFoundry](../simfoundry-on-aws/) (one task, container).

---

## Switching Backends

[GR00T fine-tuning](../isaac-gr00t-on-aws/README.md#run-on-aws-deadline-cloud) runs on AWS Batch or Deadline Cloud. Set `compute_backend = "deadline"` in Terraform and pass `--backend deadline` to the submit script. Batch is the default. Both run the same training script and write checkpoints to the same S3 layout.

To add Deadline Cloud to another component, use the shared [Terraform module](../foundation/infra/modules/deadline-cloud/).
