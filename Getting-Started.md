# Getting Started

Created by: [Andrew Chen Wang](https://github.com/Andrew-Chen-Wang/)

This repo was created on 13 Apr 2020 with the intent to have a somewhat complete methodology for deploying a cookiecutter-django project to AWS ECS with a Blue/Green deployment using an Application Load Balancer ([for Blue/Green deployment](https://aws.amazon.com/blogs/devops/use-aws-codedeploy-to-implement-blue-green-deployments-for-aws-fargate-and-amazon-ecs/)).

Assuming you've got an AWS _root_ account already, let's begin.

---
## Pre-configuration

There are certain configuration steps that need to be taken in order to deploy in the first place.

1. Get a new domain on Route 53 without domain renewal.
    - I would want to get a free domain from no-ip, per usual, but I'm not entirely sure how to using AWS load balancers. Instead, I'm purchasing a domain at the cheapest price. Try to use a random domain name; those usually are the cheapest, e.g. asdfasd.de.
    - Tip: when registering your domain, instead of having the default `.com - $12`, select `.de - $9`. I've seen an $8 domain before. Most are typically $12.
    - Do not purchase from anywhere else. Registering in Route 53 is a. more convenient for tying in with the rest of the service and b. transferring a domain will take awhile since you still need to tie in your AWS services.
2. Create a new GitHub token for read access to a repository and add it to your repository's settings/secrets with the key GITHUB_TOKEN
2. Create a new IAM credential under a group with the following.
    - https://docs.aws.amazon.com/AmazonECS/latest/developerguide/codedeploy_IAM_role.html

---
## Additions and Removals

I have made several additions and removals in certain files which I will list here. I mostly used the default cookiecutter-django files, but the following files have some extra things that most be dealt with. The list of files I've changed:

```
- Dockerfile # ECR only works with one Dockerfile. No docker-compose.
- .travis.yml  # Deploy only if status is green. 
- .github/workflows/aws.yml
- config/settings/production.py
- compose/production/traefik/traefik.yml
```

---
## AWS Configuration

The following expects you to already have an AWS account.

1. Download the AWS CLI: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html
2. Create an IAM user with `AdministratorAccess`. This is your default account that you'll just use for your local machine/computer. Make sure you DO NOT EXIT THAT TAB or you can download the csv file. Just don't lose those secrets.
3. In your command line, run `aws configure`.
    - Add your IAM credential's access and secret key.
    - Your region can be `N. Virginia` which `us-east-1` or Ohio which is `us-east-2`.
    - Default output can be json.
    - Now you can exit that tab:)
4. Let's set up another IAM user. This time with very certain permissions, though.

---
## AWS Services Configuration

Now's the fun part: setting up our services.

1. Go to the AWS console and search for Container Service (ECS).
2. Make a new cluster with the following configurations (this is also my first time...)