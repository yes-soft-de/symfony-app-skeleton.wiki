# Continues Deployment for Flutter Projects

This is a git action document, for flutter project. The goal is to make sure that the app reaches the client with minimal effort.

We will split this document into an outline (this document) and a workflow document.

## Android CD

Although Android deployment using GitAction can be done to the extent of deploying and app directly to production environment, it's highly discouraged to do so.

But we have developed a 3-stages deploy process depending on Git Actions.

1. Deploy to assets cache.
2. Deploy as a GitHub release.
3. Deploy as a Google Play draft.

And those are advised to work as follows.

### Artifacts

This can be considered as an internal build. this build is uploaded to the artifacts folder inside the build pipeline.

![](./artifacts.png)

A big advantage of this build is that it can be deleted. And the artifact can be used in later build stages, for example if we wanted to create a Robo test in Firebase.

A big disadvantage however is that this build is for the development team. outsiders typically face problems when downloading this package. and another one is that the release download is unresumable.

## Release

This is a release that can be found in the repo home folder.

![Release](./release.png)

This is usually a convenient way to release a review copy of the app. note that this shows at the home page of the repo. It can be considered a release, although I recommend using the `pre-release` tag until we can get a finished version. and then creating a latest release only in the `dev-mobile`, `dev` and `master` branches.

The release download is resumable (in most of the cases) and follows the same visibility of the repo.

Note: This is the current way of delivery followed in Yes-Soft.

### Play Store Internal Test Release 

This is an internal release, deployed on Google Play. Usually we can specify an internal testing team list, and we release only to them. when it checks out, we can advance this release to the next stages like public beta and production full release. We recommend advancing the release manually for maximum confidence.

### Release Pipeline

This is done using the following pipeline that we will explain later in the workflow document.

![Pipeline](./pipeline.png)



## iOS CD

Although this can be done in 2 ways, we used only 1 of those. the process is time consuming and intensive.

<b>Note!!!!</b> if you don't have access to a MacOS stop now. you <b>must</b> have an access to xCode to make this pipeline works. at least at the early stages.

This can be fixed by deploying multiple workflows and automate the process, but I did not create it and I don't think it really worth the time. especially since most companies and firms work on 2-3 project an any given time. a work day to prepare the environment is not a lot of time.

### The Process

To create an iOS app from flutter first add fastlane to the project, and then get the dependencies file by running a `flutter build ios` command. note that this doesn't have to finish, as soon as the `Podfile` is created it should be enough.

After that we do a configuration which we will discuss in a later document. After that we produce a app on TestFlight. and lastly we sign the app using fastlane match.

Unfortunatly, most of the job is done using a single step. it can be divided. But we haven't done so yet. splitting it may save 0-45 minutes of build time depending on the project.

Finally we upload the built IPA to TestFlight.

![ios pipeline](./pipeline-ios.png)