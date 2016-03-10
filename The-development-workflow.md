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

Notably, Bob **never pushes directly to pioneers/website**. He only pushes to his own repository, bob/website, and from there creates a pull request to get those changes into pioneers/website.

### Testing/demonstrating changes
[GitHub project pages](https://help.github.com/articles/creating-project-pages-manually/) are optional, but very useful for testing and showing your changes to people before actually making a pull request.

Setting up your project page:

1. `cd` into the `website/` directory on your VM. If you followed the Getting Started guide, this should be in the `shared/` directory on your VM.
2. Run `git checkout -b gh-pages` to create and switch to a new branch called `gh-pages`. If it worked, you should see the message: `Switched to a new branch 'gh-pages'`. 
3. Now you need to change 2 variables in `_config.yml` so that the website demo will work:
    1. `baseurl:"/<your forked repo name>"`
    2. `url:"<your github username>.github.io"`
4. Add and commit your change:
    5. `git add _config.yml`
    6. `git commit -a -m "Changed _config.yml variables"`
5. Push your changes to your GitHub repo by running  `git push -u origin gh-pages`. Note that you may have to [verify your email address](https://help.github.com/articles/verifying-your-email-address/) in order to trigger automatic builds of your project website.
6. You should now see a working demo of your website at `http://<your github username>.github.io/website`. Congrats!

Updating your project page:

1. Switch to your `gh-pages` branch with `git checkout gh-pages`.
2. Run `git merge master` to merge the changes from your `master` branch into your `gh-pages` branch.
3. This should bring up a window with some default commit message like "Merge branch 'gh-pages' into 'master'". This is normal, just save and exit.
    4. If the message shows up in Vim: type `:wq`
    5. If the message shows up in Emacs: type `ctrl-x ctrl-c`
4. `git push origin gh-pages` to push the changes to your GitHub repo.