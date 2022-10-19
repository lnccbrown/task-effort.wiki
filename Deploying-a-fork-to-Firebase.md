If your lab plans on deploying this task to your own Firebase, but you do not expect to develop further changes and only deploy changes as developed by Brown, you can proceed as follows:

## 1. Fork this repository

<img width="1043" alt="fork-repo" src="https://user-images.githubusercontent.com/1238840/196708638-1278aa6c-3e3d-4416-a8c7-1e7711e1d8cd.png">


<img width="875" alt="forking-questions" src="https://user-images.githubusercontent.com/1238840/196708203-8ab699ea-f4fa-42e0-a1b3-ab8cbf87a657.png">


* When forking the repository you may be asked to install GitHub Desktop App. This is a convenient way to do it, so follow those instructions.
* Forking only the main branch is sufficient
* Make sure that if you work in a lab you chose the lab's organization as the owner

## 2. Clone your fork

In Github, clone your fork via the Desktop app




You will now be asked you how you'll be using this fork. Select, > for my own purposes

<img width="473" alt="image" src="https://user-images.githubusercontent.com/1238840/196709824-a2f868a3-721f-4e78-abde-9273e8178def.png">



2. If your fork is out of sync, you can syn it following [these instructions](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

2. Create a Firebase project

3. Install the Firebase Command Line Tools . Instructions [here](https://firebase.google.com/docs/cli)

4. Make a new branch to host your Firebase details

In Github Desktop App, select Branch -> New. Type your lab name, and select to start it from `main`

![Create new branch for your lab](create-branch.png?raw=true "Create new branch for your lab  ")

5. Open the repository, and make sure you are in your lab's branch

6. Fill-in the details for your Firebase project in the `env/.env.firebase-<lab>` file

You can follow the instructions detailed [here](https://brown-ccv.github.io/honeycomb-docs/docs/firebase#3-copying-web-app-credentials)

7. Change the project-id inside the `.firebaserc` file to correspond to your firebase project

7. Commit and push your changes.

8. Use Firebase CLI to create a service account

With the terminal open in your branch, type 

```
firebase login
```

Then type:

```
firebase init hosting:github
```

You may need to grant Firebase access to your Github organization or user. read instructions in the command prompts carefully and 

This will alter existing actions. You will need to discard those changes. However, this will create a service account as a secret in your github project that will be used for deployment. To confirm, in GitHub visit Settings -> Secrets



9. Deploy

Go to the actions Tab.

Enable 

Hit firebase-deploy-merge-demand

Choose your lab's branch. If you are testing choose `qa` channel. If you want to go live, choose `live` channel.
