### Where changes come from and where they go
<!-- The "central source of truth" for our website code is the pioneers/website repository, which should look as identical as possible to the website actually running on our server. Each developer will create their own fork of the website repository, clone it to their computer/VM, and propose changes to the central pioneers/website repository via pull requests.  -->

The general workflow should look like this:

1. Bob the Developer makes changes in the `website/` directory in the VM on his local machine.
2. Bob makes sure his code is up to date with the pioneers/website repository by running `git pull pioneers master` (assuming he set up the pioneers/website repository as a remote called "pioneers").
2. Bob pushes the changes to his GitHub repository, bob/website, via `git push origin master`.
3. Bob goes to his repository on GitHub and creates a pull request (there's a green button for this that says "new pull request").
4. Once the pull request is merged into the pioneers/website repository, it gets pushed to the production server.

The general flow of code looks like:

pioneers/website → Bob's computer → bob/website → pioneers/website

Bob **never pushes directly to pioneers/website**. He only pushes to his own repository, bob/website, and from there creates a pull request to get those changes into pioneers/website.

Basically, for **pulling changes from the pioneers repo**, run `git pull pioneers master`. For pushing changes, do `git push origin master` (or whatever branch you're working on).

### Testing/demonstrating changes
[GitHub project pages](https://help.github.com/articles/creating-project-pages-manually/) are optional, but very useful for testing and showing your changes to people before actually making a pull request.

Before we added Jekyll plugins, creating demos of changes was easy. Now the process is a bit more involved: [Creating a GitHub Pages demo](Creating-a-GitHub-Pages-demo-(the-gritty-details))

<!--
Setting up your project page:

1. `cd` into the `website/` directory on your VM. If you followed the Getting Started guide, this should be in the `shared/` directory on your VM.
2. Run `git checkout -b generate-site` to create and switch to a new branch called `generate-site`. If it worked, you should see the message: `Switched to a new branch 'generate-site'`. Steps 3-8 will take place on this branch in your `website/` directory.
3. Now you need to change 2 variables in `_config.yml` so that the website demo will work:
    1. `baseurl:"/<your forked repo name>"`
    2. `url:"<your github username>.github.io"`
4. You also need to add a `robots.txt` to your `generate-site` branch. Add a `robots.txt` to the `website/` directory at the same level as the README which looks like [this robots.txt](https://github.com/cwang395/website/blob/generate-site/robots.txt).
5. Also create a Rakefile in your `website/` repo at the same level as the README. Copy into it the contents of [this Rakefile](https://github.com/cwang395/website/blob/generate-site/Rakefile), replacing the `ORIGIN_REPO` with the URL of your repo.
6. From within your `website/` directory (you should still be on the `generate-site` branch!) run `rake build_gh_pages`. This script does the following:
    7. Creates a `compiled_site/` directory outside your `website/` directory.
    8. Initializes a Git repository in `compiled_site/`.
    9. Adds your repo as a remote called `origin`.
    10. Builds the Jekyll site in your `website/` directory.
    11. Copies the compiled site files into `compiled_site/`.
    12. Copies the most recent commit message from your git log in `website/` and makes that the commit message when committing in `compiled_site/`.
    13. Pushes your changes from `compiled_site/` to your repo's `gh-pages` branch.
7. The terminal may prompt you for your GitHub username and password at this point. Go ahead and fill those in.
8. You should now see a working demo of your website at `http://<your github username>.github.io/website`. Congrats!

Updating your project page:

1. Switch to your `gh-pages` branch with `git checkout gh-pages`.
2. Run `git merge master` to merge the changes from your `master` branch into your `gh-pages` branch.
3. This should bring up a window with some default commit message like "Merge branch 'gh-pages' into 'master'". This is normal, just save and exit.
    4. If the message shows up in Vim: save and exit by typing `:wq`
    5. If the message shows up in Emacs: save and exit by typing `ctrl-x ctrl-c`
4. `git push origin gh-pages` to push the changes to your GitHub repo.
-->