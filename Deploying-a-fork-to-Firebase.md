If your lab plans on deploying this task to your own Firebase, but you do not expect to develop further changes and only deploy changes as developed by Brown, then these instructions are for you!

## 1. Fork this repository

The first step consists of creating a fork of this repository that you will use to add Firebase configuration changes and trigger the automation for deployement.

To create a fork, first click on the fork button on the upper right corner of the repository's landing page

<img width="1043" alt="fork-repo" src="https://user-images.githubusercontent.com/1238840/196708638-1278aa6c-3e3d-4416-a8c7-1e7711e1d8cd.png">

You will be asked for the owner, name of the fork and whether to fork only the main branch or all branches.

<img width="875" alt="forking-questions" src="https://user-images.githubusercontent.com/1238840/196708203-8ab699ea-f4fa-42e0-a1b3-ab8cbf87a657.png">

### Notes:

* When forking the repository you may be asked to install GitHub Desktop App. This is a convenient way to do it, so follow those instructions.
* Forking only the main branch is sufficient
* Make sure that if you work in a lab you chose the lab's organization as the owner

## 2. Clone your fork

Now that you have a fork in you lab's Github org, you want to clone that fork into your local computer to start making few changes.

In Github, expand the `Code` dropdown and select `Open with GitHub Desktop`

<img width="422" alt="image" src="https://user-images.githubusercontent.com/1238840/196711965-20850c8f-4f74-428d-a98b-5b7599560a3e.png">

In addition to the location to save your clone, you will also be asked how you'll be using this fork. Select, `for my own purposes` and then `Continue`

<img width="473" alt="image" src="https://user-images.githubusercontent.com/1238840/196709824-a2f868a3-721f-4e78-abde-9273e8178def.png">


2. If your fork is out of sync, you can syn it following [these instructions](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

## 3. Create a Firebase project

To create a project, first visit the firebase console - https://console.firebase.google.com. Look for the `+` icon

<img width="312" alt="image" src="https://user-images.githubusercontent.com/1238840/196713720-19daae64-73db-4ff9-b009-5b51d99a79e4.png">

Fill up the details and continue with prompts. (Google Analytics can be disabled)

<img width="715" alt="image" src="https://user-images.githubusercontent.com/1238840/196713980-9d096b2a-eceb-4e77-89fa-00c903114da0.png">


3. Install the Firebase Command Line Tools . Instructions [here](https://firebase.google.com/docs/cli)

## 4. Make a new branch to host your Firebase details

In Github Desktop App, select Branch -> New. Type your lab name, and select to start it from `main`

<img width="385" alt="image" src="https://user-images.githubusercontent.com/1238840/196714590-c5a547d8-f212-43cb-8e85-0e6601dc36e6.png">

You can then publish your new branch and open your code on VSCode

<img width="1279" alt="image" src="https://user-images.githubusercontent.com/1238840/196716599-bb6ca40b-ca71-4c3f-87f2-2f5eaa3612ca.png">

## 5. Add your Firebase specific environment variables

At this point you will need to add a new file (or use an existing one if there is already a file with your lab's name). You will need to fill-in the environment variables needed for deployment in a `env/.env.firebase-<lab>` file. You can use `env/.env.firebase-lncc` as a guide

To find the Firebase details for your project, follow the instructions detailed [here](https://brown-ccv.github.io/honeycomb-docs/docs/firebase#3-copying-web-app-credentials)

## 6. Check/Update `project-id`  

The correct project-id is needed inside the [`.firebaserc`](https://github.com/lnccbrown/task-effort/.firebaserc) and [`.github/workflows/firebase-hosting-merge.yml`](https://github.com/lnccbrown/task-effort/blob/8102308fc2a7c0e8ec15dae5d44bd5ca49c181ba/.github/workflows/firebase-hosting-merge.yml#L50)

## 7. Commit and push your changes and publish branch

If these operations aren't very familiar to you, please use the GitHub Desktop App as it will set up the correct branches in the remote to track for you in an intuitive way.

Note: You should not merge this branch to `main` branch. In the future, you will be bringing changes from the `main` branch to your branch and this is where you'll work and deploy from.

## 8. Use Firebase CLI to create a service account

With the terminal open in your branch, type 

```
firebase login
```

Then type:

```
firebase init hosting:github
```

You may need to grant Firebase access to your Github organization or user. Read instructions in the command prompts carefully and 

This will alter existing actions. You will need to discard those changes. However, this will create a service account as a secret in your github project that will be used for deployment. To confirm, in GitHub visit Settings -> Secrets



## 9. Deploy (a test first)

Go to the actions Tab.

Enable 

Hit firebase-deploy-merge-demand

Choose your lab's branch. If you are testing choose `qa` channel. If you want to go live, choose `live` channel.
