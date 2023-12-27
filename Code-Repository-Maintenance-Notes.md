### Overview
This page provides notes on how to use github to maintain SWIM.  The [installation instructions](Installation) (Step 1) refer to cloning the the repository to your computer.  But what does that entail and how do you approach the cloning process in the ODOT environment.  This page gives a handful of notes and tips to follow.  First, the user needs to have [Git Bash](https://gitforwindows.org/) installed on the machine that will be connecting to the code repository.  The way this is setup now, this is typically the SWIM "boxes" (Thing 1 and 2), but it can be any machine where the linkage will be maintained.  At the time of writing this, I like keeping the code repo connection under the C:\Work folder of the "Thing" machines.  Anyway, step 1 is to have git bash installed on the machine you plan to use.  Let's move on from there.

### Using Git Bash and Cloning
After you have Git Bash, the first thing you are going to want to do is to "Clone" the code Repository.  The "Code Repo" is an online cloud storage solution that helps version control the code and allow team members from all over the world (literally) to access and help maintain the SWIM code base.  ODOT is one of those maintaining members.  To help maintain the code, ODOT needs to have a local copy, which is a clone of the cloud copy.  Git Bash helps keep the local and the cloud copies in sink.  In the following sections we will learn how to use Git Bash to do this.  In this first step with Git Bash the user first needs to establish a local copy by "Cloning" the repo.  To do this (after Git Bash is installed):
  - right-click in the file explorer window where the cloned local copy will live (I like using C:\Work)
  - right-clicking should include the option "Git Bash Here" which, when selected, will open a Git Bash command line window pointing to the folder that you right-clicked in.  Choose "Git Bash Here" to open the Git Bash environment in this location.
  - Now, you just need to clone - super easy.  Just type the following into Git Bash:

```git clone https://github.com/tlumip/tlumip```

Note, while you are here cloning things, you might also want to clone some of the other SWIM (tlumip) related code repositories.  I think the most important additional one is the wiki:

```git clone https://github.com/tlumip/tlumip.wiki```

But you might also be interested in some of the other repos that make up the full body of work within SWIM (note - you don't need to clone these to run SWIM, this is more developer level - if you are going to work on these sub-components of SWIM specifically):

```git clone https://github.com/tlumip/tlumip_dependencies```
```git clone https://github.com/tlumip/swimctr```
```git clone https://github.com/tlumip/swimr```
```git clone https://github.com/tlumip/model-dev-report```

Hopefully you are seeing that pattern that cloning a Github code repository is as simple as knowing the web-address of that repo and typing git clone [web-address] in Git Bash.  With the repo cloned, you now have a local copy and can make changes and maintain (contribute to) the code base.

### Making Changes (Maintaining) the Code Base
This set of the instructions assumes that you have a github account and that your github account has been elevated within the code repository to a contributor.  Perhaps in the future an instruction set on this can be written as needed.  This would be a one-time thing.  For now, please work with the team maintaining SWIM to get you setup with a user name and proper permissions.  When you have your account and permissions, you will need to remember your Git Hub log-in credentials when making changes to the repo, to sign in as yourself to push changes to the code from your local copy to the cloud.  Depending on how you sign in to Git Bash, you will probably just be asked once for your credentials (or asked again if you password changes).  But just know that from time-to-time you might need to put in your credentials - signing in every once in a while is part of the process.

Assuming that you have the credentials, making changes is almost as easy as making changes to files on your computer the way you would be commonly used to.  