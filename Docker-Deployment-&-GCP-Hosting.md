# Docker Deployment 

This is an easy to watch tutorial that explains how to containerize Next.js 14 apps
- https://www.youtube.com/watch?v=0QSfULgEQ8Y

This explains a little bit of how docker works
- https://www.youtube.com/watch?v=3OP-q55hOUI

## Dockerfile
###### docker comments are hashtags, but GitHub sees hashtags as headers so I am using '//'
###### also don't use quotes in your files

//specify what image is needed to run our code
// we can use node alpine, a smaller version of node

FROM node:18-alpine 

// Specifies what directory has all of our code. 

// adds all our code to the image

WORKDIR /app

// specifies where the packages are so they can be installed

COPY package.json .

// shell command

RUN npm install

COPY . .

ARG AZURE_AD_CLIENT_ID

ARG AZURE_AD_CLIENT_SECRET

ARG AZURE_AD_TENANT_ID

ARG NEXTAUTH_URL

ENV AZURE_AD_CLIENT_ID=${AZURE_AD_CLIENT_ID}

ENV AZURE_AD_CLIENT_SECRET=${AZURE_AD_CLIENT_SECRET}

ENV AZURE_AD_TENANT_ID=${AZURE_AD_TENANT_ID}

ENV NEXTAUTH_URL=${NEXTAUTH_URL}

RUN npm run build

// exec form, array of strings
CMD ["npm", "start"]
`

This portion of the code is only needed when uploading to GCP since the .env file is not included in the build
`
ARG AZURE_AD_CLIENT_ID

ARG AZURE_AD_CLIENT_SECRET

ARG AZURE_AD_TENANT_ID

ARG NEXTAUTH_URL

ENV AZURE_AD_CLIENT_ID=${AZURE_AD_CLIENT_ID}

ENV AZURE_AD_CLIENT_SECRET=${AZURE_AD_CLIENT_SECRET}

ENV AZURE_AD_TENANT_ID=${AZURE_AD_TENANT_ID}

ENV NEXTAUTH_URL=${NEXTAUTH_URL}`

## .dockerignore file 
`
node_modules
.next
cloudbuild.yaml
`
https://www.youtube.com/watch?v=MM4viHa7k4w

Use the following commands to build the dockerfile and run the image locally
- docker build -t tutoreasy-docker .

This commands runs the container and outputs the files to localhost:3000 
- docker run -p 3000:3000 tutoreasy-docker

This commands stops the container
- docker kill containerid

This command shows you all your containers
- docker ps or docker ls

***

# GCP Artifact Registration and Cloud Run

Overview of Cloud Build
- https://cloud.google.com/build/docs/overview

Overview of Artifact Registry
- https://cloud.google.com/blog/products/application-development/understanding-artifact-registry-vs-container-registry

QuickStart guide for Cloud Deploy
- https://cloud.google.com/run/docs/quickstarts/frameworks/deploy-nextjs-service

First step is to install the Google Cloud CLI 
- https://cloud.google.com/sdk/docs/install#linux
- curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-x86_64.tar.gz
- tar -xf google-cloud-cli-linux-x86_64.tar.gz

This video explains how to deploy of Cloud Run
- https://www.youtube.com/watch?v=7CvD6oHmYxU&t=224s

This explains the cost and benefits of using the Free tier of Cloud Run
- https://www.youtube.com/watch?v=0FUsQkZyd48

In the same folder as your project run. This will log you into your account
- gcloud init 

Then select what project you are working on.

## cloudbuild.yaml
`
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: [
      'build',
      '-t', 'us-central1-docker.pkg.dev/$PROJECT_ID/tutoreasyv1/tutoreasyimage:tag1',
      '--build-arg', 'NEXTAUTH_URL=$_NEXTAUTH_URL',
      '--build-arg', 'AZURE_AD_CLIENT_ID=$_AZURE_AD_CLIENT_ID',
      '--build-arg', 'AZURE_AD_CLIENT_SECRET=$_AZURE_AD_CLIENT_SECRET',
      '--build-arg', 'AZURE_AD_TENANT_ID=$_AZURE_AD_TENANT_ID',
      '.'
      ]
  
images:
- 'us-central1-docker.pkg.dev/$PROJECT_ID/tutoreasyv1/tutoreasyimage:tag1'

substitutions:
  _AZURE_AD_CLIENT_ID: ''
  _AZURE_AD_CLIENT_SECRET: ''
  _AZURE_AD_TENANT_ID: ''
  _NEXTAUTH_URL: ''
`

Then run this command once you have pasted in the cloudbuild.yaml
- gcloud artifacts repositories create tutoreasyv1 --repository-format=docker     --location=us-central1 --description="Docker repo for Tutor Easy version 0.1"

- gcloud builds submit --region=us-central1 --config cloudbuild.yaml .

This tells you what the ID is of the project you are in
- gcloud config get-value project
