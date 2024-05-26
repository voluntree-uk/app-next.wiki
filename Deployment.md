# Continuous Deployment

This document explains the Continuous Integration and Continuous Deployment (CI/CD) setup for the Voluntree application, which is built using Next.js and React.js, and deployed using AWS Amplify.

* [Deployment Process](#deployment-process)
  * [How It Works](#how-it-works)
  * [Triggering Deployments](#triggering-deployments)
* [Managing AWS Amplify](#managing-aws-amplify)
  * [Prerequisites](#prerequisites)
  * [Manage Environment Variables](#manage-environmentvariables)
  * [Manage Environments](#manage-environments)
  * [Log Access](#log-access)


## Deployment Process

### Overview

The Voluntree application is automatically deployed to AWS Amplify whenever changes are pushed to the `main` branch of the GitHub repository ([app-next](https://github.com/voluntree-uk/app-next)). AWS Amplify handles the build and deployment process, ensuring that the latest version of the application is always live.

### How It Works

* The GitHub repository for the Voluntree application is connected to AWS Amplify. This connection allows Amplify to monitor the `main` branch for any new commits.
* AWS Amplify uses an [amplify.yml](https://github.com/voluntree-uk/app-next/blob/main/amplify.yml) file for build settings. This file is located in the root of the repository and contains the necessary commands to install dependencies, build the application, and deploy the build artifacts.

### Triggering Deployments

* Make your changes in a feature branch and thoroughly test them locally.
* Once changes are ready, create a pull request and merge it into the `main` branch after reviews.
* Pushing changes to the `main` branch triggers the AWS Amplify CI/CD pipeline, initiating a new build and deployment to the [dev](https://platform-dev.voluntree.net) environment.


## Managing AWS Amplify

### Overview

This section explains how to manage AWS Amplify for the Voluntree application, including changing environment variables, adding new environments, and troubleshooting issues.

### Prerequisites

Ensure you have access to the following:

* AWS Amplify Console (contact [@mika018](github.com/mika018) if you don't have an AWS account)
* GitHub repository for the Voluntree application: [app-next](https://github.com/voluntree-uk/app-next)

### Manage Environment Variables

#### Accessing Environment Variables

* Go to the AWS Amplify Console
* Navigate to the application and select the "Environment variables" section under App settings

#### Adding/Updating Variables

* Add or update environment variables as needed
* Save changes and redeploy the application to apply the new variables
* Document the new environment variables in the repository README

### Manage Environments

#### Create a New Environment

* In the AWS Amplify Console, navigate to the application
* Select “Environments” and click “Create new environment”
* Follow the prompts to configure the new environment settings

#### Deploy to the New Environment

* Connect the new environment to the appropriate branch in our GitHub repository
* AWS Amplify will automatically build and deploy the application to the new environment

### Log Access

* Navigate to the AWS Amplify Console and select the relevant environment
* Click on “Builds” to view detailed logs for each build and deployment process