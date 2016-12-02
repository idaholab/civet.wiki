In this scenario you want to run your own client to test a repository but you
want the results to be hosted on [moosebuild](https://www.moosebuild.org).
You will first need to create recipes that will be activated for your
repository that you are interested in testing. See the "Adding recipes" section above.
In each of the recipes you will need to set `build_user` to your username and `repository`
to the full git path of the repository. For example `git@github.com:username/new_repo`.

##### Webhook

We try to automatically install the correct webhook on your repository to notify moosebuild when an event occurs.
If we don't have access to do that on your repository then you will need to install a webhook
manually on your repository. Go to your repository on GitHub and then to `Settings->Webhooks & services->Add webhook`.

* Payload URL: https://www.moosebuild.org/github/webhook/YOUR_BUILD_KEY/
* Content type: application/json
* Secret: blank
* Keep SSL verification disabled.
* Events: Pull request, Push

Once that is enabled moosebuild.org will receive pull request and push events and setup the appropriate jobs to be run
by your client.
Then you should be able to run your own client, see "Running your own client" above.
