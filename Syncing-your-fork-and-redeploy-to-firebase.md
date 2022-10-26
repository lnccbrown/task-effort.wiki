If you have a fork that you have initially configured to deploy to your own firebase, but need to bring some changes from the initial repository, then you can proceed as follows:

## 1. Sync `main` branch

If your `main` branch is behind that of your fork, Github will let you know!

![image](https://user-images.githubusercontent.com/1238840/198115573-c4ccdef6-f1c5-46bc-90e7-3e4dddd0b227.png)

Go ahead an click - sync branch

![image](https://user-images.githubusercontent.com/1238840/198115705-bbed2cf0-5758-4aa2-b0b6-e979e9d28610.png)

## 2. Pull updated `main` to your local repo

* Go to your local repository, (assuming you've checked it out before , if not then just clone it)
* Make sure you checkout the main branch
* Pull new changes
* Switch to your labs branch
* Merge `main` into your branch. If you are using GitHub Desktop got to Branch -> Merge into. Select Main. At the bottom it should say what branch you are merging from and into

![image](https://user-images.githubusercontent.com/1238840/198116714-e5b69b4e-7fa2-4183-85db-461318a95723.png)

* Resolve any conflicts, commit and push. If there are no conflicts, then you'll only need to pus

## 3. Re-deploy

You can follow instructions to deploy to QA and Production channels as done in [this article](https://github.com/lnccbrown/task-effort/wiki/Deploying-a-fork-to-Firebase#9-deploy-a-test-first) 

